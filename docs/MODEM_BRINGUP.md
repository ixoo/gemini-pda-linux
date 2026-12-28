# MT6797 modem (Gemini 4G / X25)

> **Status: 4G data works on one Gemini 4G (X25) with Linux 7.3.8, from Rakuten Mobile and IIJmio SIMs.
> The patches are ported to Linux 7.4 and build there; no 7.4 kernel with them has been started yet.** The
> record of the tests is in
> [gemini-pda-experiments pull request 1](https://github.com/ixoo/gemini-pda-experiments/pull/1).

The `mt6797-a53-release` profile includes the MT6797 MD1 CCCI/CLDMA driver and its power and calibration
parts, patches 1081 to 1103, through `patches/series-a53-release` and
`configs/gemini-a53-modem.fragment`. The station profile has neither.

## When the modem starts

Nothing touches the modem until userspace registers this unit's own calibration files through
`/dev/mt6797-md1-fs-provider`, which starts it once. Until then the driver has not even read a modem register
(1103), and deep sleep and SODI work as before.

The kernel can't tell a Gemini 4G from a Wi-Fi-only one, and neither can userspace from the files. Looked at on
a Wi-Fi-only Gemini, from a backup of its partitions and a boot of its vendor system:

- **Calibration files:** `nvdata`, `protect1` and `protect2` have the same `md/` trees as on the 4G model, with
  about as many files.
- **Modem firmware and the bootloader's table:** the same. The vendor system runs the modem there as well: it
  exchanges messages with it, its watchdog stays quiet, and the phone service reports it as powered.
- **Names and numbers:** Android's properties say "Gemini 4G" there too. `proinfo` has an IMEI, and the modem's own
  record in `nvdata` (`md/NVRAM/NVD_IMEI/MP0B_001`) has the same one in the first of its ten places.
- **Chip:** both the X25 and the X27 were sold with 4G.

The radio parts, the SIM slot and the antennas are only visible to the modem itself, so it has to be started once to
know. gemini-pda-arch does that one time, after the first start's questions. It takes the Gemini for a 4G model if a SIM
answers or the radio receives any network, and keeps the result. Without one, no later start registers the calibration.
What a Wi-Fi-only Gemini's modem answers with this kernel has not been seen yet.

## Where the driver comes from

The driver is georgewhewell's [linux-gemini](https://github.com/georgewhewell/linux-gemini) (GPL-2.0), as
carried in hzykiss's [PlanetGeminiPDALinux](https://github.com/hzykiss/PlanetGeminiPDALinux) at `4c794b57`.
Patches 1081 to 1094 are its modem parts, split by subject. They name their author and source commit, and a
note in each says what changed here. Neither source signed off its commits, so these patches have no
`Signed-off-by`. Left out are the driver of the CDMA modem (MD3), an older CLDMA driver, and hzykiss's
rewrite of the watchdog driver.

Patches 1095 to 1102 are fixes made on a Gemini 4G: waking on data, suspend, status messages while no
program has the port open, the left USB-C port as a serial line, sharing INFRACFG with CONSYS, and the supply
of the transmit amplifier. Patch 1103 leaves the modem alone until it is wanted.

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

1. Install the PDALinux release image on a Gemini 4G (X25) as usual, and put the SIM in.
2. After the first start's questions the system looks for a modem once; `sudo gemini modem try` does it again. This starts
   `gemini-modem-calibration.service`, which reads the unit's stock `nvdata`, `protect1` and `protect2`
   partitions **read-only** (`ro,noload`), copies the contents of their `md/` directories into size-limited
   tmpfs (`md/NVRAM/...` becomes drive-root `Z:/NVRAM/...`) and registers them through
   `/dev/mt6797-md1-fs-provider`. Registration starts the modem once. It is attempted at most once per boot and
   never retries in the same boot. Status is written to `/run/gemini/modem-status` and the journal. Calibration
   contents and tree digests are not logged.
3. Where it found a modem, mobile data has an icon in the bar. Turned on there, or with `sudo gemini modem connect`,
   the SIM is read and connected with the settings that fit it, and from then on at each boot. The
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
  and restores the previous choice afterwards. Boots without a modem attempt
  keep the normal deep (`mem`) path.
- In-tree deep suspend (`mem`) with the modem powered is **not** supported:
  `mt6797-spm-sleep` refuses while `MD1_PWR_CON` is on. Patch 1099 preserves
  CLDMA rings across a future deep resume, but modem-on deep validation used an
  out-of-tree test module with `allow_modem_suspend=1` and private vendor
  `pcm_suspend.bin`; neither is part of this repository.
- `s2idle` supports RTC wake and LTE inbound data wake with the modem on.

## Failure model and safety

- The modem cold start is allowed once per boot; a failure latches until
  reboot. The driver also latches on modem WDT, CLDMA error or CCCI protocol
  failure; `wwan0at0` disappears until a platform reboot. There is no automatic
  in-boot recovery or retry loop.
- When a partition or its `md/` tree is absent, the calibration service records
  `modem=unsupported` and exits without starting the modem.
- The driver cannot switch the modem off again. After a try that found none, it stays powered until the next restart,
  and sleep uses s2idle until then.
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

- In scope: LTE data with a single APN, IPv4 only: the release kernel has no IPv6. Out of scope: voice, SMS, eSIM,
  CDMA (MD3), a SIM PIN, roaming and multiple APNs.
- Not tested: Linux 7.4, leaving the modem alone until it is asked for (1103), a Wi-Fi-only unit with this kernel, a
  completed s2idle on battery, other operators.
- The modem's device tree nodes need bindings for `dtbs_check`.
- Everything is built in, because the start code and the driver can't be modules yet.
- The modem starts only with a watchdog that resets by itself, without an interrupt first. That is what the released
  device tree has, with or without the modem: a hang resets the Gemini after about 31 s. The base device tree of
  the development builds still has the interrupt, and there the modem refuses to start.
- While the modem is on, `mt6797-spm-sleep` refuses SODI, the deep idle state, so it costs battery.
- What raises the PMIC's over-current flag on the transmit supply (1102) is not known.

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
