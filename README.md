# JR East ATOS Rainmeter Board

A **Rainmeter** desktop widget styled after Japanese railway station LED departure boards (**発車標 / ATOS displays**), combining live system telemetry (clock, date, CPU, and RAM) with bilingual Japanese/English cycling and a scrolling LED status marquee.

## Features
- **JR East ATOS Layout:** Dual departure-style rows (`先発` / `次発`) with color-coded service badges, live clock/date header, segmented bar indicators, and a bottom scrolling LED marquee.
- **Bilingual Toggle:** Automatically alternates between Japanese and English labels (or toggles on click via Lua).
- **Zero External Image Dependencies:** Built using Rainmeter's native `Shape` and `String` meters plus a lightweight Lua script (`atos_board.lua`).
- **Easy Customization:** Adjust line colors, text labels, scroll speed, and toggle intervals directly inside `[Variables]`.

## Installation
1. Download or clone this repository into your Rainmeter skins folder:
   `Documents\Rainmeter\Skins\JREast_Board\`
2. Make sure `JREast_Board.ini` and `atos_board.lua` are in the same folder.
3. *(Recommended)* Install the free **DotGothic16** font on Windows for an authentic 16x16 pixel/LED look (`MS Gothic` or `Consolas` can be used as fallbacks).
4. Open **Rainmeter**, click **Refresh All**, and load `JREast_Board.ini`.

> **Encoding Note:** If Japanese characters render as garbled or wrong-script text (mojibake), save `JREast_Board.ini` as **UTF-16 LE** or **UTF-8 with BOM**, and save `atos_board.lua` as **UTF-8 with BOM**.

## Customization
Open `JREast_Board.ini` and edit the `[Variables]` section at the top to customize:
- Line theme & LED accent colors
- Service badge labels, platform text, and marquee messages
- Marquee scroll speed and bilingual switch timing

## License
MIT