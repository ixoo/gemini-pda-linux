# MT6797 modem (Gemini 4G / X25)

> **Status: 4G data works on one Gemini 4G (X25) with Linux 7.3.8, from Rakuten Mobile and IIJmio SIMs.
> The patches are ported to Linux 7.4 and build there; no 7.4 kernel with them has been started yet.** The
> [record](https://github.com/ixoo/gemini-pda-experiments/blob/main/2026-12-25-pdalinux-4g-enduser/README.md)
> has the tests.

The `mt6797-a53-release` profile includes the MT6797 MD1 CCCI/CLDMA driver and its power and calibration
parts, patches 1081 to 1104, through `patches/series-a53-release` and
`configs/gemini-a53-modem.fragment`. The station profile has neither.

The modem's device tree nodes, and its shared-memory reservation, are disabled (patch 1104). The Wi-Fi-only
and the 4G model share the device tree, and their bootloader hands over the same `ccci,modem_info_v2`: on a
Wi-Fi-only unit it reports MD1 loaded (flags 5) without an error, as on a 4G. So the kernel can't tell them
apart, and only a Gemini 4G's boot image turns the nodes on. Elsewhere no MD1 driver binds and
`/dev/mt6797-md1-fs-provider` is not created. Where the nodes are on, the modem still stays off until
userspace registers this unit's own calibration files through `/dev/mt6797-md1-fs-provider`.

## Where the driver comes from

The driver is georgewhewell's [linux-gemini](https://github.com/georgewhewell/linux-gemini) (GPL-2.0), as
carried in hzykiss's [PlanetGeminiPDALinux](https://github.com/hzykiss/PlanetGeminiPDALinux) at `4c794b57`.
Patches 1081 to 1095 are its modem parts, split by subject. They name their author and source commit, and a
note in each says what changed here. Neither source signed off its commits, so these patches have no
`Signed-off-by`. Left out are the driver of the CDMA modem (MD3), an older CLDMA driver, and hzykiss's
rewrite of the watchdog driver.

Patches 1096 to 1103 are fixes made on a Gemini 4G: waking on data, suspend, status messages while no
program has the port open, the left USB-C port as a serial line, sharing INFRACFG with CONSYS, and the supply
of the transmit amplifier.

## Command line

The release kernel command line includes
`mtk_mt6797_ccci.requested_radio_policy=10` (the non-CDMA radio set used
during bring-up; CDMA has no driver here). `mt6797_uart_mux=1` is **debug-only** for the left USB-C port
and is not part of the release command line: it takes that port away from USB
gadget mode and keeps it on UART0.

## What is not included

This repository does not include, and must never include:

- modem firmware or vendor `pcm_suspend.bin` (proprietary, not redistributable)
- the device's NVRAM/calibration files (`nvdata`, `protect1`, `protect2` `md/`
  trees), which contain the unit's IMEI and RF calibration
- a shared calibration backup; each unit must use **its own** stock partitions
- voice, SMS, eSIM, CDMA (MD3) or SIM PIN unlock support

## End-user flow in PDALinux

1. Install the PDALinux release image on a Gemini 4G (X25) as usual.
2. When mobile data goes on, or on boot where it was left on, `gemini-modem-calibration.service`
   reads the unit's stock `nvdata`,
   `protect1` and `protect2` partitions **read-only** (`ro,noload`), copies the
   contents of their `md/` directories into size-limited tmpfs (`md/NVRAM/...`
   becomes drive-root `Z:/NVRAM/...`) and registers them through
   `/dev/mt6797-md1-fs-provider`. Registration starts the modem once. It is
   attempted at most once per boot and never retries in the same boot.
   Status is written to `/run/gemini/modem-status` and the journal. Calibration
   contents and tree digests are not logged. With mobile data off the modem is not started, so the
   Gemini keeps deep sleep and SODI. Nothing can stop it once started: after "off" it runs on without
   its radio until a restart.
3. Switch mobile data on from its icon in the bar, or with `gemini modem connect`. Each time, the SIM is read
   and connected with the settings that fit it. The
   [gemini-pda-arch README](https://github.com/ixoo/gemini-pda-arch#gemini-4g-x25-modem) has the details.

The command performs the verified sequence: `AT+CFUN=0`, APN/authentication
(`AT+CGDCONT`, `AT+EGDCONT`, `AT+CGAUTH`, `AT+EAPNSYNC`, `AT+ERAT`),
`AT+CFUN=1`, `AT+EGTYPE=4`, polling `AT+CEREG?`/`AT+CGATT?` (up to 90 s),
`AT+CGPADDR=0`/`AT+CGCONTRDP=0`, `AT+CGDATA="M-CCMNI",0,1`, then IPv4 `/32`,
default route and carrier DNS on `wwan0` (via systemd-resolved when active,
otherwise `/etc/resolv.conf`).

`AT+CGATT=1` is **not** the correct attach path for this modem; wait at least
60–90 seconds after `AT+EGTYPE=4` before declaring failure. Rakuten took about
10 s and IIJmio tens of seconds to reach `CEREG` stat 1 with `CGATT: 1`.

## Suspend and wake

- With the modem active in the current boot, PDALinux's systemd-sleep hook
  selects **s2idle** for that sleep cycle (the verified modem-on suspend path)
  and restores the previous choice afterwards. Wi-Fi-only units and boots
  without a modem attempt keep the normal deep (`mem`) path.
- In-tree deep suspend (`mem`) with the modem powered is **not** supported:
  `mt6797-spm-sleep` refuses while `MD1_PWR_CON` is on. Patch 1100 preserves
  CLDMA rings across a future deep resume, but modem-on deep validation used an
  out-of-tree test module with `allow_modem_suspend=1` and private vendor
  `pcm_suspend.bin`; neither is part of this repository.
- `s2idle` supports RTC wake and LTE inbound data wake with the modem on.

## Failure model and safety

- The modem cold start is allowed once per boot; a failure latches until
  reboot. The driver also latches on modem WDT, CLDMA error or CCCI protocol
  failure; `wwan0at0` disappears until a platform reboot. There is no automatic
  in-boot recovery or retry loop.
- When a partition or its `md/` tree is absent, as expected on Wi-Fi-only units, the
  calibration service records `modem=unsupported` and exits without starting
  the modem or blocking boot.
- `wdt_fatal` defaults to treating a modem watchdog interrupt as terminal.
  Do not loop CFUN or cold starts.
- Release images use the normal charging guard and DTB. Bring-up test DTBs
  without the guard must stay out of distribution images; keep tests short and
  watch temperature, battery and kernel anomalies (`MD1 WDT irq`,
  `MT6797_CCCI_TERMINAL_FAILURE`, Oops, WARNING, BUG, panic).
- Direct raw writes to an active boot partition did not reliably update it;
  any boot-image update should use a recovery/installer path and verify the
  readback hash.

## Scope and what is open

- In scope: LTE data with a single APN, IPv4 with IPv6 best effort. `wwan0` takes its IPv6 address and route
  from the network's router advertisements; Linux gives that route the same metric as Wi-Fi's (1024), so
  gemini-pda-arch turns IPv6 on `wwan0` on only while nothing else is connected. Out of scope: voice, SMS, eSIM, CDMA (MD3),
  a SIM PIN, roaming and multiple APNs.
- Not tested: Linux 7.4, a Wi-Fi-only unit with this kernel, a completed s2idle on battery, other operators.
- The modem's device tree nodes need bindings for `dtbs_check`.
- Everything is built in, because the start code and the driver can't be modules yet.
- The watchdog has no interrupt before it resets (1087): the modem refuses to start while it has one. A hang then
  resets the Gemini after about 31 s. Released images were like that already: their device tree deletes the interrupt.
- While the modem is on, `mt6797-spm-sleep` refuses SODI, the deep idle state, so it costs battery.
- What raises the PMIC's over-current flag on the transmit supply (1103) is not known.

## Manual bring-up reference (developers only)

The calibration loader used by the service is
[`gemini-pda-arch/image/tools/md1-fs-register.py`](https://github.com/ixoo/gemini-pda-arch/blob/main/image/tools/md1-fs-register.py).
It copies the **contents** of each `md/` directory to the drive root (for
example `nvdata/md/NVRAM/...` becomes `Z:/NVRAM/...`), not below an extra `md/`
directory. For a developer dry run:

```sh
sudo python3 md1-fs-register.py /path/to/nvdata-copy \
  /path/to/protect1-copy /path/to/protect2-copy
sudo python3 md1-fs-register.py /path/to/nvdata-copy \
  /path/to/protect1-copy /path/to/protect2-copy \
  --register --confirm-modem-start
```

Expected results: `root=Z ... files=1097 ...`, `root=X ... files=3 ...`,
`root=Y ... files=2 ...`, `registered=Z,X,Y provider=/dev/mt6797-md1-fs-provider`,
and dmesg shows `MD1 accepted CCCI HS1 v2`, `MD1 completed CCCI HS2`, and
`/dev/wwan0at0`. If the cold start fails, reboot before trying again. Do not
retry the cold start in the same boot.
