# QuickVolt firmware releases

Firmware images for QuickVolt bench power supplies. Source is not published here; each release
lists the build it came from.

Download from [Releases](../../releases). Current: **0.1.0-beta.2** (beta: expect rough edges).

## Updating a board that already runs QuickVolt firmware

Your calibration, Wi-Fi settings, name and schedules are kept. If the new firmware fails its
self-test after the restart, the board goes back to the previous firmware on its own.

1. Download `quickvolt-<version>.bin` and check it:
   `sha256sum quickvolt-<version>.bin` (macOS: `shasum -a 256`), compare with the `.sha256` file.
2. Turn the output off. Turn Bluetooth off in the board's settings (an update with Bluetooth on can
   be refused with `low memory`); turn it back on afterwards.
3. **Updating from 0.1.0-beta.1 or older:** first do the input check below, while the board still
   runs the old firmware. Then install from a terminal. Close every browser tab showing the board
   first, then:
   ```
   curl -u admin:<board password> --data-binary @quickvolt-<version>.bin http://<board ip>/ota
   ```
   On Windows PowerShell type `curl.exe`, not `curl`. It replies `OTA OK - rebooting into new
   firmware` after 10-20 s. The board is back about 30 s later. Then set up its password
   (next section).
4. **Updating from 0.1.0-beta.2 or later:** sign in on the board's web page, open **Firmware**,
   pick the file and confirm. Keep that tab open until it says "Updated". (These versions no longer
   accept `curl -u`.)

## After updating from 0.1.0-beta.1 or older: set up the board's password

From 0.1.0-beta.2 each board has its own password; the old shared one no longer works. A board
updated from an older version has no password until you set one up, and its page will say so.
You need the provisioning tool (`qv_provision.py` and `qv_creds.py`, Python 3 on Linux or macOS;
ask for it if you did not receive it). Keep both files in one folder.

1. With the output off, press and hold **Down**, then press and hold **Enter** as well, for
   5 seconds. A 6-digit code appears on the display. It works once and lasts 5 minutes.
2. Run:
   ```
   python3 qv_provision.py --board-id <id> --net <board ip> --code -
   ```
   and type the code when asked. `<id>` is the 12-character id shown at
   `http://<board ip>/api/discover`. Add `--label label.svg` for a printable label (needs
   `pip install segno`).
3. The tool never prints the password. It saves the board's password and hotspot key in
   `~/.config/quickvolt/boards.json` (and the label, if asked). Keep a copy.
4. Open the board's page, sign in with that password, and choose your own if you like.

Forgot the password: "Forgot password?" on the sign-in sheet takes the same display code and puts
the board back on the password the tool gave it. Lost that too: provision it again over USB with
the same tool (`--usb <serial port>`).

## Input check (before updating from 0.1.0-beta.1 or older)

Power the board from a supply whose voltage you know and compare **Input (Vin)** on the web page.

- Within a few %: nothing to do.
- About 0.74x your supply (20 V reads ~14.9 V): your board has the 120k Vin/Vext dividers, and its
  stored calibration predates that setting. Record it once, while the old firmware is still
  running (the setting is kept by the update):
  ```
  curl -u admin:<board password> -X POST http://<board ip>/api/cal/vsense -d '{"ratio":0.076923}'
  ```
  Until then the output is capped about 1.5 V under the (under-read) input, so it fails safe.

## Reporting a problem

Note the version (the Firmware dialog on the web page, or `http://<board ip>/api/discover`), what
you did, and what the page showed. After an unexpected restart, the Firmware dialog's boot history
shows the reset reason; include it.
