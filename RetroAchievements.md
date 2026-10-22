[Home](Home) > RetroAchievements
---

Target: open_agb_firm runs rcheevos' `rc_client` alongside the GBA, identifies
the ROM, evaluates achievements every frame, shows unlocks and submits them —
without touching the AGB block's timing budget.

The design is split between the host harness in `ra/` and the firmware work that
does not exist yet. This page is the map of both.

## What rcheevos needs from the host

`rc_client` is built for this shape of integration. Six hooks:

| hook | API | what we provide |
|---|---|---|
| memory reads | `rc_client_create(read_memory, server_call)` | GBA address space → 3DS views |
| HTTP | `server_call` gets `rc_api_request_t {url, post_data, content_type}` and answers `rc_api_server_response_t {body, http_status_code}` | TLS + HTTP/1.1 on ARM11 |
| time | `rc_client_set_get_time_millisecs_function` | any monotonic timer; RTC for `time()` |
| game identity | `rc_client_begin_identify_and_load_game(…, RC_CONSOLE_GAMEBOY_ADVANCE, path, data, size, …)` | the **unpatched** ROM image in FCRAM, or its MD5 |
| frame tick | `rc_client_do_frame`, `rc_client_idle` | once per captured GBA frame |
| persistence | `rc_client_serialize_progress_sized` / `deserialize` | sidecar file next to the `.sav` |

Console id: `RC_CONSOLE_GAMEBOY_ADVANCE = 5`. GBA hashing is the whole-file MD5
path, so the hash is MD5 over the file as it sits on the SD card.

Also needed: an event handler for `ACHIEVEMENT_TRIGGERED`,
`LEADERBOARD_*`, `PROGRESS_INDICATOR_*`, `DISCONNECTED`/`RECONNECTED`,
`GAME_COMPLETED` and `RESET`.

## Reading GBA memory

This is the whole difficulty. From [AGB memory windows](Memory-Windows):

| GBA range | contents | accessible? |
|---|---|---|
| `0x08000000`–`0x09FFFFFF` | ROM | **yes, directly** — FCRAM at `0x20000000` |
| `0x03000000`–`0x03007FFF` | IWRAM | **yes** — AHB RAM `0x080B8000` (ARM9 only) |
| `0x0E000000`–`0x0E00FFFF` | save | only with `gba_save_map` flipped to ARM9 — **do not** during gameplay |
| `0x02000000`–`0x0203FFFF` | EWRAM | **unknown** — the experiment in [Memory windows](Memory-Windows#the-ewram-question) decides it |
| `0x04000000`+ | IO, palette, VRAM, OAM | no |

Achievement scripts reference all of these. In practice EWRAM and IWRAM carry
most conditions, ROM carries "did you reach map X" checks often enough to be
useful, and IO/VRAM references are rare.

### Architecture: an ARM9 mirror service

ARM11 cannot see AHB RAM, so the ARM9 publishes IWRAM (and EWRAM, if visible)
into FCRAM:

```
ARM9, once per VBlank (or every N frames, N configurable):
    seq++                       // odd = update in progress
    memcpy32(fcram_mirror_iwram, 0x080B8000, 32*1024)
    memcpy32(fcram_mirror_ewram, <ewram window>, 256*1024)   // if mapped
    seq++                       // even = stable
    cache flush
```

* 32 KiB at AHB/FCRAM speeds is well under 1 ms; do it right after the VBlank
  IRQ, when the GBA is least likely to be mutating RAM.
* A double buffer plus a sequence counter lets ARM11 detect a torn read and
  retry once with the previous buffer. RA tolerates one-frame-stale data; it
  does not tolerate mixed halves.
* The mirror is read-only from ARM11's point of view, which keeps hardcore
  honest.

`read_memory` is then a pure function with a lock-free fast path:

```c
static uint32_t ra_read_memory(uint32_t addr, uint8_t *buf, uint32_t len, rc_client_t *client)
{
    if (addr >= 0x08000000 && addr + len <= 0x0A000000) {      /* ROM */
        memcpy(buf, (void*)(LGY_ROM_LOC + (addr - 0x08000000)), len);
        return len;
    }
    if (addr >= 0x03000000 && addr + len <= 0x03008000) {      /* IWRAM mirror */
        return mirror_read(mirror_iwram, addr - 0x03000000, buf, len);
    }
    if (addr >= 0x02000000 && addr + len <= 0x02040000) {      /* EWRAM, if present */
        return mirror_read(mirror_ewram, addr - 0x02000000, buf, len);
    }
    return 0;                                                   /* unavailable */
}
```

Returning 0 is defined behaviour ("address was invalid"): rcheevos skips the
condition rather than mis-evaluating it. That distinction matters — a wrong
value can false-unlock; an unavailable one cannot.

Fallback if EWRAM never becomes readable: identify the game and evaluate what
can be evaluated, and report the limitation in the UI rather than silently
dropping half the set.

## Frame loop and cost

`rc_client_do_frame` is designed to be called once per emulated frame; GBA is
59.73 Hz. Call it from the existing `gbaGfxHandler` task after the frame is
captured, not from an IRQ.

* budget: tens of microseconds on ARM11 at 268 MHz for a typical set; the
  memory reads are memcpys from FCRAM;
* `rc_client_idle` in the file browser and paused states;
* rate-limit submissions to one in flight. `rc_client` already queues unlocks
  while disconnected (`DISCONNECTED`/`RECONNECTED`); persist the queue so a
  power-off mid-session does not lose unlocks.

## Networking: the real dependency

`rc_api_request_t` gives a URL and a POST body; the default host is
`https://retroachievements.org`. **There is no TLS anywhere in this tree.**
open_agb_firm has no IP stack at all; AuroraOS has a working one
(`Net11.c`: WPA2 supplicant, DHCP, DNS, a single-connection TCP client, `Http.c`,
`Json.c`) and states plainly that TLS is not implemented.

Options, in order of preference:

1. **Port a small TLS client.** BearSSL fits a bare-metal ARM11 well (no dynamic
   allocation, ~100–200 KiB of code+state for a 1.2 client), and the 3DS has
   hardware AES/SHA to offload the symmetric side. Needs an RSA/ECDSA verify
   path and a small CA bundle (RA is fronted by Cloudflare: expect a 2-cert
   chain and an ECDSA leaf).
2. **mbedTLS** with a static allocator — more code, more config, faster to get
   right if size is not the constraint.
3. **Local relay** (PC or phone on the same network) that terminates TLS —
   acceptable as a bring-up scaffold, never as the shipped path.

Transport work that comes with it: HTTP/1.1 with `Content-Length` and chunked
responses, `Connection: keep-alive`, and either gzip support or no
`Accept-Encoding: gzip`. Do not enable HTTP/2 (ALPN); RA works over 1.1.

Credentials: `rc_client_begin_login_with_password` once, then store the returned
token in `sdmc:/3ds/open_agb_firm/ra.cfg` and use
`rc_client_begin_login_with_token`. The token is a bearer credential; say so in
the config docs.

## Correctness: hashing, patches, hardcore

* **Hash the file, not the ROM in FCRAM.** open_agb_firm rewrites the loaded
  image (`fixRomPadding`: `0xFF` padding, 1 MiB mirroring, open-bus filler) and
  may apply IPS/UPS patches. Any of that changes the bytes, so the hash must
  come from the SD file — or better, pass the untrimmed file data pointer to
  `rc_client_begin_identify_and_load_game`. The link shim's SIO patches must
  likewise be memory-only.
* **Trimmed ROMs will not identify.** That is expected; surface "ROM does not
  match RetroAchievements" instead of failing silently.
* **Hardcore** is on by default. The platform cannot cheat the ways hardcore
  polices (no save states, no cheats), but two of our own features interact: the
  memory mirror is read-only, and any future RAM-poking cheat must force
  `rc_client_set_hardcore_enabled(0)`. `RC_CLIENT_EVENT_RESET` asks the host to
  reset the console; handle it as "restart game" via the existing
  `power_off()`/relaunch route, or refuse the transition up front.
* **Progress** (`rc_client_progress_size` → serialize) goes to
  `…/ra/<gameid>.progress`, next to the `.sav`, so copying saves keeps
  achievement progress.

## UI

Reuse what exists: the bottom-screen console for login and status, and a small
GPU overlay via the existing command lists for unlock toasts. Minimum viable UI:

* pre-boot: login prompt in the file browser when `ra.cfg` has no token;
* during play: toast on `ACHIEVEMENT_TRIGGERED` (`title` + `description` from
  `rc_client_achievement_t`), progress toast for
  `ACHIEVEMENT_PROGRESS_INDICATOR_*`;
* pause/menu: achievement list with earned/locked state and the game summary
  (`rc_client_get_user_game_summary`);
* rich presence: `rc_client_get_rich_presence_message`, on a timer, not every
  frame.

## Milestones

1. **Host harness.** Build `rc_client` on a PC against a recorded memory dump,
   load a known game's data, assert an unlock. Proves the memory model before
   any 3DS code exists. (`cd ra && make test`)
2. **ARM11 integration, ROM + IWRAM.** Login, identify, evaluate; achievements
   needing EWRAM report unavailable.
3. **ARM9 mirror service.** IWRAM in place, torn-read guard, measured cost.
4. **EWRAM**, if the experiment succeeds → full-fidelity evaluation.
5. **TLS + HTTP.** End-to-end unlock submission; offline queue + reconnect.
6. **Hardcore, persistence, UI polish, leaderboards.**

## Non-goals

* No support for games whose ROM does not hash (patched hacks, trimmed dumps).
* No IO/VRAM/OAM reads: conditions on PPU registers cannot be evaluated.
* No save-state-based cheating, and therefore no RA "softcore" state tricks.
* No background memory reads (`rc_client_set_allow_background_memory_reads(0)`)
  until the mirror is proven race-free.
