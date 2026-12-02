# SanCapWeather.com (Davis Vantage Vue / Cumulus) — Historical Weather Data

This directory is the archive of the weather data that Cumulus recorded at our house on
Osprey Ct in Sanibel, Florida, just off Sanibel-Captiva Road.

We moved into the house in 2020. The first SanCapWeather.com, built in 2020/2021 from
[InstallSCW.com](https://github.com/jkozik/InstallSCW.com), used an Ambient Weather
WS-2000 and the Saratoga templates. After three big hurricanes the WS-2000 became
unreliable. It still runs, and that site is now old.sancapweather.com. In 2025 I added a
Davis Vantage Vue and built a new sancapweather.com from this repository with the same
Saratoga templates. The Vantage Vue needed Cumulus, running on a Windows 10 VM, to read
the station, produce the graphs and reports, and FTP them to the website.

In late 2026 I replaced Cumulus with WeeWX ([InstallSCWvueWeewx.com](https://github.com/jkozik/InstallSCWvueWeewx.com)),
which now runs sancapweather.com. This Cumulus history was imported into WeeWX before
the VM was shut down. This copy is the final snapshot of the files as Cumulus left them.

## Provenance

- **Station:** Davis Vantage Vue on the deck of the house in Sanibel, FL, received by a
  Davis Envoy and relayed by a WiFiLogger.
- **Software:** Cumulus 1 (Windows), which polled the station, logged the data, and
  generated the reports and realtime files used by the website in this repository.
- **Source:** `C:\Cumulus\data` and `C:\Cumulus\Reports` on the Cumulus Windows 10 VM
  (192.168.100.173). The `*.orig` folders on the VM (`data.orig`, `Reports.orig`, ...)
  are leftovers from setting up Cumulus and are not part of this archive.
- **Copied:** December 2, 2026. Zipped with PowerShell `Compress-Archive`, transferred
  with `scp` (SHA256 of the zip `660c8f27ae895779033014c06b4e8d24258eccb46e6a540112510c482a21fc3e`),
  and committed unmodified. `Cumulus.ini`, which holds the FTP settings, was not copied.

## Coverage

- **Readings:** June 30, 2025 (10:50) through December 2, 2026 (11:40).
- **Monthly log files:** 19 files, one for every month from June 2025 (one day) to
  December 2026 (two days).
- **Daily summaries (`dayfile.txt`):** 500 lines covering 476 distinct days of the 520
  between June 30, 2025 and December 1, 2026. 44 days are missing. The big gap is
  **Aug 17 – Sep 28, 2026 (42 days)**, when the internet at the Sanibel house went down while we were in
  Naperville (July 5 – end of September). The Cumulus VM in Naperville could not reach the
  station's WiFiLogger until we got back and restored the connection. Apr 17 and Aug 13,
  2026 are also missing. 24 days appear twice, written when Cumulus was restarted.
- **NOAA reports:** monthly reports from Jun 2025 to Dec 2026 and yearly reports for
  2025 and 2026.

## Files

### `data/`

| File | Contents |
|------|----------|
| `MmmYYlog.txt` (e.g. `Aug25log.txt`) | Monthly logs, one comma-separated line per 10-minute logging interval: date, time, temperature, humidity, dew point, wind, rain, pressure, etc. |
| `dayfile.txt` | One line per day with daily highs/lows and the times they occurred, rain, wind run, etc. |
| `alltime.ini`, `monthlyalltime.ini` | All-time records, overall and by calendar month. |
| `year.ini`, `month.ini`, `today.ini`, `yesterday.ini` | Records for the current year, month, and day at the time Cumulus stopped. |
| `alltimelog.txt` | Log of when all-time records were set or changed. |
| `log.xml` | Cumulus weather diary (empty). |

### `Reports/`

| File | Contents |
|------|----------|
| `NOAAMOmmyy.txt` | NOAA-style monthly climate summary. |
| `NOAAYRyyyy.txt` | NOAA-style yearly climate summary. |

The file formats are documented in the Cumulus 1 help and the Cumulus wiki
(https://cumuluswiki.org/), under "dayfile.txt" and "Monthly log files".

## Notes on the data

- **Units:** Fahrenheit, mph, inches of mercury, and inches of rain.
- **Dates** in the log files and `dayfile.txt` use `dd/mm/yy` format. The `.ini` files
  use US `m/d/yyyy` format.
- **No UV or solar:** the Vantage Vue has no UV or solar sensors. Solar radiation is
  always 0, and the UV field holds a meaningless 14.2 (or 0). Ignore both.
- **Restart glitches:** on several days when Cumulus restarted (Feb 16, Apr 19, Apr 22,
  Aug 15, Sep 28 and Sep 29, 2026), `dayfile.txt` records a low temperature of 0.0°F and
  a low pressure of 0.000 inHg. These are not real readings. They also show up in the
  NOAA reports (e.g. 0.0°F lows in Feb and Apr 2026), and the 95°F "high daily temp
  range" in `alltime.ini` comes from one of them.
- **`alltimelog.txt` is noisy:** about 15,000 of its 25,000 lines are "Low dew point"
  records that kept resetting. They are artifacts, not real records.
- **`Aug26log.txt`** contains a run of 132 NUL bytes after the 13:00 reading on Aug 2,
  2026, from an unclean shutdown. Git treats the file as binary because of it. The rest of
  the file reads normally.
- **NOAA report header** shows the longitude as `E 082° 09' 36"`. It should be West.
  This was a Cumulus setting, kept as found. The degree signs are Latin-1 (Windows) characters.
- **Some highlights:** high 98.3°F on Jul 23, 2026; low 38.1°F on Feb 2, 2026; 8.72 in
  of rain on Aug 10, 2025; 19.42 in for the month of August 2025; and a peak gust of
  27 mph on Mar 16, 2026.
