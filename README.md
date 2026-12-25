<div align="center">

<img src="docs/images/icon.png" width="96" alt="Circuit Workbench icon">

# Circuit Workbench

**Draw a circuit, press Run, see what it does.**<br>
Then build it on a breadboard, a perfboard or a printed circuit board, all in one program.

[![Latest release](https://img.shields.io/github/v/release/PoisonTheIgiData/Circuit-Workbench-?label=download&style=for-the-badge&color=22b8cf)](https://github.com/PoisonTheIgiData/Circuit-Workbench-/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/PoisonTheIgiData/Circuit-Workbench-/total?style=for-the-badge&color=495057)](https://github.com/PoisonTheIgiData/Circuit-Workbench-/releases)
![Windows and Linux](https://img.shields.io/badge/runs_on-Windows%20%7C%20Linux-495057?style=for-the-badge)

Created by **Igor Mehandjiski** · Instagram [**@igi.bites**](https://www.instagram.com/igi.bites/)

<br>

<img src="docs/images/hero.png" alt="A 555 flasher running in Circuit Workbench, with the oscilloscope showing the capacitor voltage and the output" width="100%">

</div>

<br>

## Contents

- [What it is](#what-it-is)
- [Download and install](#download-and-install)
- [A tour in five minutes](#a-tour-in-five-minutes)
- [Tutorial 1: your first circuit, from drawing to circuit board](#tutorial-1-your-first-circuit-from-drawing-to-circuit-board)
- [Tutorial 2: microcontrollers and code](#tutorial-2-microcontrollers-and-code)
- [Tutorial 3: control an LED strip from a web page](#tutorial-3-control-an-led-strip-from-a-web-page)
- [Tutorial 4: make a MOSFET circuit waste less power](#tutorial-4-make-a-mosfet-circuit-waste-less-power)
- [Everything it can do](#everything-it-can-do)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Questions and problems](#questions-and-problems)
- [Credits and licence](#credits-and-licence)

<br>

## What it is

Circuit Workbench is a desktop program for designing and testing electronics. You draw a schematic and the built-in simulator runs it live:

- **Wires** colour by voltage, with moving dots showing the current.
- **Outputs** behave like the real thing: LEDs light, motors spin, displays show text, and parts warm up and can even burn out.
- **Microcontrollers** run real Arduino, ESP32 and Raspberry Pi Pico code.

When the circuit works, the same design becomes a breadboard build guide, a soldered perfboard or a manufacturable PCB, with 3D views of every one.

<table>
<tr>
<td width="50%"><img src="docs/images/breadboard.png" alt="Breadboard view with numbered build steps"></td>
<td width="50%"><img src="docs/images/perfboard-3d.png" alt="Perfboard in 3D"></td>
</tr>
<tr>
<td align="center"><b>Breadboard</b>: step-by-step build guide</td>
<td align="center"><b>Perfboard</b>: laid out and wired for you</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/pcb.png" alt="Routed two-layer PCB"></td>
<td width="50%"><img src="docs/images/pcb-3d.png" alt="PCB in 3D"></td>
</tr>
<tr>
<td align="center"><b>PCB</b>: auto place, auto route, Gerbers</td>
<td align="center"><b>3D</b>: see the finished board before you make it</td>
</tr>
</table>

<br>

## Download and install

Get the newest version from the **[Releases page](https://github.com/PoisonTheIgiData/Circuit-Workbench-/releases/latest)**.

| Your computer | Download | How to install |
|---|---|---|
| **Windows** 10 / 11 | `CircuitWorkbench-X.Y.Z-windows-x64.zip` | Unzip it anywhere (Desktop, Documents…) and double-click **CircuitWorkbench.exe**. Nothing else to install. |
| **Linux** (Ubuntu 20.04, Debian 11, Mint 20 or newer) | `circuit-workbench_X.Y.Z_amd64.deb` | `sudo apt install ./circuit-workbench_X.Y.Z_amd64.deb`. It then appears in your applications menu. |
| **Linux** (any other from 2020 on) | `circuit-workbench-X.Y.Z-linux-x86_64.tar.gz` | Unpack it and run `circuit-workbench`. Run `install.sh` from the same folder to add it to your menu. |
| **macOS** | Not available yet | A Mac version is planned. |

> [!NOTE]
> **"Windows protected your PC"**: Windows shows this for programs that are new and not code-signed. Click **More info → Run anyway**. You only need to do this once.

### Updates

The program checks this page for a newer release when it starts and every 12 hours after that. When there is one:

1. A small card appears in the top-right corner, and an **Update to X** button sits next to the menus.
2. Click it to read what's new, then click **Download and install**.
3. Click **Restart now**. It asks you to save first.

Before it replaces anything, the program checks that the download is exactly the file published on the Releases page (by its SHA-256 checksum), and starts the new version once to see that it runs. If either goes wrong, the version you have stays as it is and the window says why.

You can check by hand with **Help → Check for updates…**, and turn automatic checks off in that same window. If you installed the `.deb` package, the program can't replace itself and opens the download page instead.

<br>

## A tour in five minutes

On the first start a short **guided tour** points out the main parts of the window (you can take it again from **Help → Take the tour**). The quickest way in is an example:

1. **Open an example.** Use **File → Examples** (or press `Ctrl+Shift+P` and type a name). Try **555 flasher**.
2. **Press Run** (or `Space`). The LEDs blink and the wires show voltage and current.
3. **Click a part** to see and change its values in the panel on the right. Changes apply immediately, even while it runs.
4. **Hover over a pin** to see its name, for example a MOSFET's *Gate* or a microcontroller's *GPIO5*.
5. **Look at the graph** at the bottom. Switch it from **Chart** to **Scope**, **FFT** or **Logic**.
6. **Switch views** with the tabs at the top: **Schematic · Breadboard · Perfboard · PCB**.

<img src="docs/images/light-theme.png" alt="The light theme" width="100%">

<sub>Light and dark themes: switch with the sun / moon button in the top-right corner.</sub>

### Finding your way around

| Area | What it's for |
|---|---|
| **Header** (top) | File name, menus, the view tabs, a problem counter, and **Run / Step / Reset** with the speed control. |
| **Parts** (left) | Every part, grouped by kind. Type in **Search parts** (`/`) to find one. |
| **Tool rail** (floating) | Select, wire, rotate, flip, delete, fit to screen, zoom, check the circuit. |
| **Inspector** (right) | The selected part's settings and live readings. With nothing selected it shows circuit-wide settings. The breadboard, perfboard and PCB keep their settings on the right too. |
| **Graph** (bottom) | Readings over time. Drag the small bar on top of it to make it taller. |

**Need more room?** Every side panel folds away: click the small **«** or **»** in its top corner and it becomes a thin strip with its name on it; click the strip to bring it back. The program remembers this, in every view, and **View → Parts panel / Settings panel** does the same.

<img src="docs/images/panels-folded.png" alt="The perfboard in 3D with both side panels folded away" width="100%">

<br>

## Tutorial 1: your first circuit, from drawing to circuit board

You'll build the classic **555 flasher**: two LEDs blinking in turn. Then you'll measure it, build it on a breadboard and turn it into a circuit board.

### Step 1: place the parts

Start with **File → New**. Then add these parts:

| Part | Where to find it | Value |
|---|---|---|
| Battery | Power | 9 V |
| 555 timer | ICs | – |
| Resistors ×4 | Passive | 10 kΩ, 100 kΩ, 470 Ω, 470 Ω |
| Electrolytic capacitor | Passive | 10 µF |
| LEDs ×2 | Output | one green, one red |
| Ground | Connectors | – |

**Two ways to place a part:**

- Click it in the **Parts** list, then click on the sheet. It stays picked up so you can place several; press `Esc` to stop.
- Or **double-click an empty spot** and type its name, then press `Enter`.

<img src="docs/images/quick-add.png" alt="Double-click an empty spot and type a part's name" width="100%">

Press `R` to rotate and `F` to flip while placing (or later, with the part selected). Click a part and type a new value in the inspector, for example `100k`, `10u` or `470`. Units and prefixes are understood.

### Step 2: wire it up

Click a pin, click again to make a corner, and finish on another pin or on a wire. A wire ending on another wire joins it. Press `W` to start a wire anywhere.

Connect it like this:

- **Battery +** → **VCC** and **RST** of the 555, and to the top of **R1 (10 kΩ)**.
- **R1** → **DIS** → **R2 (100 kΩ)** → **THR** and **TRIG** together → **C1 (+)**.
- **C1 (−)**, **GND** of the 555 and **battery −** → **ground**.
- **OUT** → **R3 (470 Ω)** → **green LED** → ground. This LED lights when the output is high.
- **Battery +** → **red LED** → **R4 (470 Ω)** → **OUT**. This one lights when the output is low.

> [!TIP]
> Not sure about a connection? Press the **✔** button in the tool rail. The wiring check points out loose pins, outputs fighting each other and parts with no power, with a badge on the drawing.

### Step 3: run it and measure

Press **Run** (`Space`). The capacitor charges and discharges, and the LEDs take turns.

- **Multimeter** (`M`): click two points to read the voltage between them, or click a part to read its current.
- **Probes**: right-click a wire and choose **Add probe here**. It shows its voltage on the drawing and adds a line to the graph.
- **Oscilloscope**: switch the graph to **Scope**. Choose the trigger, the level and the time per division. Readings like Vpp, Vrms and frequency appear under it.

<img src="docs/images/scope.png" alt="Oscilloscope view of the 555 capacitor and output" width="100%">

Try changing **R2** to 47 kΩ while it runs: it blinks faster. Use the speed menu next to Run to slow time down or speed it up. If the circuit can't keep up with the speed you chose, a small **slow ×…** note appears by the clock; click it (or look at **What slows the simulation** at the top of the Circuit panel) to see which parts take the time, what keeps the steps small, and what to change.

**Battery life:** with nothing selected, the circuit panel estimates how long the battery lasts at the current the circuit really draws, and which parts use the most. Set the battery's capacity (mAh) in its settings.

### Step 4: build it on a breadboard

Open the **Breadboard** tab. The circuit is placed on a real breadboard with resistor colour bands and jumper wires. On the right is a numbered list of **build steps**: tick them off as you go, and click a step to see where that part goes. Type in **Find a part** (or press `/`) to ring a part on the boards.

Press **Check against the schematic** to make sure the breadboard joins exactly what your drawing joins.

### Step 5: put it on a perfboard

Open the **Perfboard** tab and press **Lay out the schematic**. The parts are packed tightly and joined with bare-wire traces on the solder side, with insulated wires only where no trace fits.

<img src="docs/images/perfboard.png" alt="The 555 flasher laid out on a perfboard" width="100%">

Then you can change it by hand:

- **Drag** parts to move them, or nudge the selected one a hole at a time with the arrow keys. `R` rotates, and `F` moves a part to the underside of the board.
- **See the solder side:** press `F` with nothing selected (or the ⇆ button) and the board is shown from below, mirrored. Press it again to turn back.
- **Bend wires:** draw them with the wire tool, drag a wire's corner points, and `Shift`+click a wire to add or remove a bend.
- **Rewire:** **Auto route** connects everything again around the parts; **Wire what's missing** adds only the connections still missing and keeps your own wiring; **Remove tracks** removes every wire and trace.
- **Hover a hole** to see which part and pin it belongs to.
- **3D view** shows the board as it will look. Click a part there and drag it to move it hole by hole. **Check (DRC)** compares the board with the schematic.
- **Export:** a picture, a parts list, a wiring list and 3D models. Files are named after your circuit, for example `Flasher_PerfBoard.glb` (or `perfboard.glb` before you've saved it).

If you add parts to the schematic later, the tab shows how many are waiting (**Perfboard · 2**). A banner offers to place them next to what they connect to; then **Wire what's missing** connects just those.

### Step 6: make a printed circuit board

Open the **PCB** tab. The parts are placed automatically; press **Auto route** and the tracks are drawn on one to six layers, in the background (press **Stop** to cancel). The first time you open the tab, a short tour shows where everything is (**Help → Tour of the circuit board** brings it back).

<img src="docs/images/pcb-zones.png" alt="A four-layer board with a ground plane, a copper zone, a keep-out, a slot, a QR code and a dimension" width="100%">

- **Board shape:** pick a template (Arduino Uno shield, Raspberry Pi HAT, Pico, Eurocard, round 50 mm) or draw any outline, round board, cutouts and slots. Auto place keeps every part inside the shape.
- **Layers:** 1, 2, 4 or 6 copper layers with an editable stackup. The router uses all of them, routes at 45°, adds wire links on one-layer boards (with the copper at the top or at the bottom) and, if you allow it, blind and buried vias.
- **Zones:** draw a copper zone (a ground plane, for example) with its net, priority, clearance and thermal reliefs; its pads count as connected, so no tracks are drawn for them. Keep-out areas keep tracks, vias, copper or parts away.
- **Track** is an interactive router: *Shove* pushes other tracks aside, *Walk around* goes round them, `V` puts a via where the track has reached and carries on on the other layer. **Pair** routes differential pairs; the auto router also routes them side by side and evens out their lengths.
- **Moving parts:** drag them in 2D or in the 3D view, or nudge them with the arrow keys. With **Re-route while moving** on (the default), their tracks are routed again live as you go.
- **Best of 8:** places and routes the board eight times, each placement a little different, and keeps the one that routes best: fewest connections left, then fewest vias, then the shortest tracks. It runs in the background. On a crowded or single-sided board it often finishes what one try can't.
- **Parts on both sides:** `F` turns the selected part over to the bottom; its SMD pads go to the bottom copper and its silkscreen to the bottom. With nothing selected, `F` turns the whole view over so you see the board **from below**, in 2D (mirrored) and in 3D.
- **Snapping:** two separate switches under *Show*. **Snap parts to the grid** makes dragged parts land on the grid; turn it off to place them anywhere. **Snap tracks and tools** makes tracks, vias, text and holes jump to pads, track ends and the board edge, with line-up guides; turn it off to put them exactly where you click, or set how close the pointer must come.
- **Check (DRC)** finds clearances, the board edge, courtyards, annular rings, drill sizes, keep-outs, silk over pads and more; with *Live check* on, problems are marked as you work. Step through them with `N`, or mark one as fine with a note.
- **Fine-pitch chips:** for chips with pads very close together (a bare ESP32, QFN, small QFP) the auto router first brings a short thin track out of every pad, then goes on from there. The finer width and clearance are net classes of their own (*Fine pitch*), so you can see and change them, and the KiCad export brings them along.
- **Sensor modules:** the holes for a plug-in module follow the pin row printed on the real one (`AO G + DO` for a KY-038, `VCC GND DO AO` for an MQ-2…), with the names on the silkscreen. Makers differ, so compare with yours: if its pins are in another order, type them into **Pins on your module** as they are printed, and the PCB, the perfboard and the KiCad netlist follow.
- **Opening an older board:** if a part's footprint has changed since the board was made, a note lists those parts and what no longer fits. **Mend it** routes the connections concerned again (others only where they are in the way), **Show me** marks the parts, **Leave it** keeps the board as it is (and doesn't ask again once you save). Boards made before 2.34 with a Nano, Micro, Pro Mini, Pico, ESP32, ESP8266 or MKR module on them need this: their footprints were mirror images.
- **Right-click** anything on the board for what you can do with it; **Ctrl+C / Ctrl+V / Ctrl+D** copy, paste and duplicate drawings, zones, text and holes.
- **3D view** shows real-looking parts, zones, silkscreen drawings, QR codes and logos. Choose the solder mask colour and pad finish.
- **KiCad libraries:** under **KiCad libraries…** add whole footprint libraries (`.pretty` folders) and 3D model folders once. Then search every footprint and press **Use** to give the selected part that footprint, with its 3D model when one of your model folders has it.
- **Getting it made:** *Manufacturing files* writes Gerber X2 for every layer with a job file, drill files, pick-and-place, a parts list, an IPC-D-356 netlist, a drill map and an **assembly drawing**: a printable PDF with a page per side showing every part's outline, reference, value and pin 1, plus the parts list. *JLCPCB files* and *PCBWay files* zip it all in their format, with LCSC part numbers. Panels (V-score or tabs with mouse bites), PDF and SVG plots and a KiCad board are there too, and KiCad boards and footprints can be imported. Files are named after your circuit, for example `Flasher_PCB-assembly.pdf` (or `pcb-…` before you've saved it).
- **3D exports** (GLB, STEP) are built in the background, so the program never freezes while it works.

<table>
<tr>
<td width="50%"><img src="docs/images/pcb-round.png" alt="A round four-layer board, routed at 45 degrees"></td>
<td width="50%"><img src="docs/images/pcb-zones-3d.png" alt="The four-layer board in 3D with its copper zone and QR code"></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/pcb-bottom.png" alt="The board seen from below, mirrored, after pressing F with nothing selected"></td>
</tr>
<tr>
<td colspan="2" align="center">Press <code>F</code> with nothing selected to see the board from below</td>
</tr>
</table>

<br>

## Tutorial 2: microcontrollers and code

Open the example **Arduino Uno: button fades an LED** and press **Run**.

<img src="docs/images/serial-monitor.png" alt="An Arduino Uno running, with its serial monitor" width="100%">

Click the board. Its panel shows that it is running, and the **Serial monitor** shows what the sketch prints; you can send text back to it. Hold the push switch while it runs and the LED fades up.

**Edit sketch** (or double-click the board) opens the code editor:

<img src="docs/images/sketch-editor.png" alt="The sketch editor" width="100%">

- **Verify** checks the code without changing anything, and **Upload ▶** (`Ctrl+S`) loads it into the running board.
- The list on the right shows what is simulated on this board.
- **Debug** sets breakpoints, steps line by line and shows your variables.

**What runs:**

- **Boards:** Arduino Uno, Nano, Mega and others, ESP32 boards (DevKitC, C3 SuperMini, S3…), ESP8266, Raspberry Pi Pico (C++ or MicroPython), and bare chips like the ATmega328P.
- **Pins:** `pinMode`, `digitalWrite` / `digitalRead`, `analogRead` / `analogWrite`, real PWM frequencies (`analogWriteFrequency`, ESP32 LEDC), interrupts (`attachInterrupt`), hardware timers, `tone`, `millis` / `delay`.
- **Text and memory:** `Serial`, `String`, C strings (`sprintf`, `strcpy`…), `PROGMEM`, raw string literals, lambdas.
- **C++:** `#if` and macros, structs and classes, pointers and references, overloaded functions, simple templates, `std::vector`. Not yet: `goto`, `union`, `try`, `std::map`, and sketches in several files.
- **Common libraries:** Servo, Stepper, AccelStepper, Encoder, LiquidCrystal, Adafruit SSD1306 / NeoPixel, DHT, HX711, MPU6050, BME280, DS18B20, Keypad, EEPROM / Preferences, WiFi, web servers, and more.

A function the simulator doesn't know does nothing and leaves a note in the serial monitor, instead of stopping your sketch.

> [!TIP]
> A pin that drives too much current, a board on the wrong supply voltage or a missing pull-up resistor all show up as warnings. Real hardware would fail the same way.

<br>

## Tutorial 3: control an LED strip from a web page

ESP32 sketches can serve web pages, and Circuit Workbench shows them.

1. Open the example **LED strip: brightness from a web page (ESP32-C3)** and press **Run**.
2. Click the **ESP32** and press **Open its web page** in its panel.
3. Move the slider, untick **Strip on**, or press **Full brightness**. The sketch receives each request and the strip on the schematic changes.

<p align="center"><img src="docs/images/web-page.png" alt="The ESP32's web page inside Circuit Workbench" width="470"></p>

**What works:**

- **Libraries:** `WebServer` (with `server.handleClient()` in `loop()`) and `AsyncWebServer`.
- **Templates:** `%PLACEHOLDER%` values filled in by a processor function.
- **Requests:** arguments, redirects and forms.
- **The page:** links, buttons, sliders, checkboxes, drop-downs and forms all work, and the page's **JavaScript runs**: click and change handlers, `fetch` and `XMLHttpRequest`, timers that poll the board every few seconds, and text the script updates.
- **Anything else:** type any address into the address bar. **</>** shows the page's HTML.

WebSockets aren't simulated, so pages that rely on them for live updates won't receive them.

<br>

## Tutorial 4: make a MOSFET circuit waste less power

Click any MOSFET while the circuit runs. Below its properties, a **Ratings and losses** card appears:

<table>
<tr>
<td width="300"><img src="docs/images/mosfet-card.png" alt="Ratings and losses card of a MOSFET" width="300"></td>
<td>

**Most it can take**: the limit between each pair of pins (drain–source, gate–source either way, gate–drain), plus current and power. Bars show how close your circuit gets.

**On-resistance**: RDS(on) at the gate voltage your circuit really gives. A gate that only reaches 4 V can mean several times the resistance of the datasheet's 10 V figure.

**Losses**: the power lost while fully on, and while switching or only half on. PWM edges are counted.

**Make it more efficient**: what to change, for example:
- drive the gate higher, or pick a logic-level part
- charge the gate faster (a smaller gate resistor or a driver)
- move an N-channel MOSFET from the high side to the low side
- use a part with less resistance (**Use …** swaps it in)
- add a heatsink (**Fit that heatsink**)

</td>
</tr>
</table>

Parts heat up from the real power they lose (**Parts warm up, overheat and fail** in the circuit panel, on by default). Hot parts glow and show their temperature; one that gets too hot smokes and fails like the real thing. Right-click it and choose **Replace burnt part** to try again.

<br>

## Everything it can do

<details>
<summary><b>Schematic and simulation</b></summary>

<br>

- **Live simulation:** wire colours by voltage, current shown as moving dots. Edits while running keep the circuit's state. Fast enough for microcontrollers with LED strips and web pages running together.
- **Interactive parts:** click switches and buttons, scroll over pots, light sensors, knobs and supplies to change them.
- **Real failures:** parts heat up, overheat, smoke and fail. Capacitors fail when reversed or over their voltage.
- **Ratings:** power ratings for resistors, diodes and transistors, with a warning and the next size up when exceeded.
- **Capacitor types:** ceramic (Y5V, X7R, C0G), film, mica, tantalum and supercaps, each behaving like the real type.
- **Inputs that change over time:** any setting can follow a ramp, a sine, steps, random values or your own table.
- **Optional effects:** heat spreading between parts, electrical noise from motors and PWM, and magnetic fields acting on Hall sensors and reed switches.
- **Several sheets per circuit**, with tidy-up and align tools, and **hierarchical sheets**: select part of a circuit and turn it into a block you can open (Tools → Selection → hierarchical sheet).
- **Schematic structure like KiCad:** buses (`D[0..7]`), no-connect flags, gates and op-amps sharing one chip (U1A, U1B…), automatic reference numbering, a title block and frame, and the schematic as a **PDF** with every sheet.
- **Design variants:** one schematic, several builds, where parts are not fitted (DNP) or have other values. The active variant is what the simulator runs and what the parts list contains.
- **Design blocks:** save a piece of schematic (a power supply, a USB input…) and drop it into any circuit.
- **On the breadboard and the PCB too:** while it runs, LEDs light, switches and buttons can be clicked, current runs along the leads and the copper, and hovering a pad shows its voltage and current.

</details>

<details>
<summary><b>Instruments and analysis</b></summary>

<br>

- **Graph** with Chart, Scope (trigger, level, edge, measurements), FFT and Logic modes. Logic decodes UART, I²C, SPI, WS2812 and DHT traffic.
- **Multimeter**, voltmeters and ammeters, and an **Oscilloscope** part with its own window.
- **Analyze window:** frequency response, AC analysis (gain, phase, impedance, noise), parameter and temperature sweeps, Monte Carlo tolerances (as one number per run, or as the whole waveform's spread over time — **Tools → Tolerance check**), **loop gain (FRA)** for switching converters, **poles and zeros**, **sensitivity**, **distortion** (THD and harmonics) and **S-parameters** (saved as Touchstone). Sweeps run on every core.
- **Measurements and formulas:** graph formulas such as `V(out)*I(R1)`, and LTspice-style `.meas` lines (average, RMS, peak-to-peak, rise time, frequency, duty, find-when, trig/targ), `.four` and `.tf`.
- **SPICE:** import manufacturers' models (`.model`, `.subckt`, `.lib` with their `.include` files) as parts that simulate with their own circuit; controlled sources (E, G, F, H), behavioural B sources and transmission lines. The **SPICE netlist** window shows the circuit as text, and runs any netlist you type or open (`.op`, `.tran`, `.meas`, `.temp`, `.ic`, string parameters, `.savebias` / `.loadbias`). The simulation state can be saved and started from.
- **Front panels:** the signal generator, the bench supply and the new **word generator** open as real-looking instruments with knobs and displays, over any view.
- **Checks:** the wiring check (like KiCad's ERC), and **Problems**, every check in one list.
- **Design helper** (describe it: "low-pass at 1 kHz", "LED from 12 V"), resistor calculator, part-number lookup.
- **Learning:** challenges and fault finding, where one part is secretly broken and you find it.

</details>

<details>
<summary><b>Parts library</b></summary>

<br>

- Batteries, supplies, solar cells, regulators, buck and boost converters.
- Resistors, pots, capacitors, inductors, crystals, fuses.
- Diodes, Schottky diodes, zeners and TVS, LEDs, transistors, MOSFETs and JFETs, op-amps, comparators and regulators. Choose an **exact part** from the side panel's searchable list — 1N4148, 1N4007, SS34, BZX55C5V1, P6KE18A, a 5 mm blue or a 3 W UV LED, 2N3904, IRLZ44N, J201, TL072, LM393, AMS1117-3.3 and nearly 1,000 more — with its real datasheet behaviour.
- Logic gates with 2–8 inputs, 555, op-amps, comparators, shift registers, IC sockets.
- 63 sensors and digital sensor modules (BME280, DS18B20, MPU6050, VL53L0X…).
- Motors, servos, steppers and drivers, relays, solenoids, speakers and buzzers.
- Displays (LCD, OLED, 7-segment, NeoPixels), LED strips (single colour and RGB) and pin headers.
- **KiCad's whole library, built in:** all 20,689 symbols and 13,249 footprints of KiCad 7.0.11, sorted into the parts list's own sections (Power → Linear regulators, Microcontrollers → STM32F4, Sensors → Temperature…; a ✓ marks the ones that simulate), the parts search and **Tools → KiCad library**. About 670 of them are parts the program already has — KiCad's generic resistor, capacitor and transistor symbols, power symbols, the NE555, 78xx regulators, an ATmega328P, Arduino boards, pin headers — so they are not listed twice: picking one (from search) places the program's own part with the exact values, the part number and KiCad's footprint. KiCad's part-numbered transistors, MOSFETs, diodes, Schottkys, zeners, LEDs, bridge rectifiers, thyristors and 8-pin op-amps (about 2,000 in all) are not separate parts either: they are in the **Exact part** list on the right of the matching part — select an NPN transistor and pick BC546, or an op-amp and pick AD8021 — which gives it KiCad's package and pinout on the board (and the model, where the program has one). Selecting a KiCad part shows its description, datasheet, footprint, pins and what the simulator makes of it. About 5,800 of them simulate: resistors, capacitors, diodes, zeners, LEDs, transistors and MOSFETs become the built-in parts, and chips keep KiCad's drawing with their behaviour built inside from the program's own parts — every gate and flip-flop of 74xx and 4000-series logic, every amplifier of a dual or quad op-amp or comparator, linear and switching regulators, voltage references, optocouplers, digital isolators, current and temperature sensors, DC-DC and AC-DC modules and resistor networks, each powered from the chip's own supply pins (an unpowered 74HC00 does nothing). The rest (microcontrollers, interface chips) connect and go on the breadboard, perfboard and PCB. Each part gets KiCad's footprint, with all its pads, slots and locating holes, and KiCad's own 3D model — all 6,622 of KiCad's models are built in; the parts KiCad has no model for get one made for what they are (valves, relays, jacks, RJ45 and USB sockets, QFN and BGA chips with their leads or balls, modules, displays…), and beside the breadboard they are drawn as they look from above. Your own `.kicad_sym` libraries, or the libraries of a newer KiCad on your computer, can be added too.
- **Fritzing parts, built in:** about 1,240 parts from the Fritzing parts library (sensors, breakout boards, modules, shields, development boards, connectors, displays, SparkFun and Adafruit parts) with Fritzing's own schematic and breadboard drawings, its copper pads, and a 3D model of what it is (a breakout board in its maker's colour on its header pins, a chip with its leads, a connector, a display…). They are sorted into the parts list's own sections, next to KiCad's parts of the same kind (Sensors → Motion & position, Modules → GPS, Microcontrollers → Shields and add-on boards…), and are in the parts search and the library manager. About 300 Fritzing parts that the program already has (capacitors in other packages, pin headers, the DS18B20, 74HC595, steppers, servos…) are left out.
- **Exact parts with datasheet models:** about 1,000 open models written from datasheet figures — 83 op-amps (LM358, TL072, NE5532, OP07, MCP6002…), comparators, 97 regulators (fixed, low-dropout, adjustable like the LM317, LM350 and LM338, and negative like the 79xx and LM337), 13 shunt references (TL431, TLV431…), 147 diodes and Schottky diodes, 341 zeners and TVS, 62 LEDs, JFETs and every BJT and MOSFET of the transistor library. Each is in the matching part's **Exact part** list on the right (select a Voltage regulator and pick LM317, or a Shunt reference and pick TL431), with its own lead order on the board. The same models are written as a SPICE library (`spec/spice/cw-models.lib`, under **Import SPICE models → The built-in library**), and LTspice-style B sources are read as LTspice writes them.
- Microcontroller boards and bare chips, programmed in code or with a **flowchart** (right-click the board → Program with a flowchart…), which becomes an Arduino sketch or MicroPython.
- **Custom parts:** draw your own, write their behaviour, import one from a datasheet or a SPICE model.
- **Library manager** (Tools): built-in parts, your own parts, design blocks and plugins in one place, shared as a `.cwlib` file.

</details>

<details>
<summary><b>Breadboard, perfboard and PCB</b></summary>

<br>

- **Breadboard:** automatic layout, numbered build steps, colour bands, and a check against the schematic.
- **Perfboard:** automatic layout and wiring, parts on either side, movable and bendable wires, pin names on hover, and a check.
- **PCB:** KiCad-style board design. Any board shape (templates, outlines, cutouts, slots), 1–6 copper layers with a stackup, through, blind, buried and micro vias, parts on both sides. Auto place that keeps parts on the board, and an auto router on every layer with rip-up and retry, 45° tracks, wire links on single-sided boards and differential pairs. **Best of 8** tries several placements and keeps the best routed one; tracks re-route live while you move a part, in 2D or 3D. KiCad footprint libraries and 3D model folders can be added and used. An interactive router (shove, walk around, pairs, length tuning). Copper zones and planes with thermal reliefs, keep-outs, drawings, dimensions, QR codes and logos. Net classes and rules with a **graphical rule editor** (clearance matrix, a drawing of each rule, what it finds now; via drill, annular ring and edge-clearance rules, wildcard names), a full design-rule check (live while you work), **pad stacks** (other pad sizes on the inner layers and the back), **pin and gate swapping** that goes back into the schematic, snapping, align and distribute, a net inspector, and calculators for track width, via current, impedance and clearance.
- **Looks:** change any part's schematic symbol, footprint, breadboard drawing or 3D model. Real model files work (STEP, WRL, STL, OBJ, GLB).
- **3D:** realistic, clean and technical styles, parts you can drag, a view from below, with export to PNG, GLB and STEP (built in the background).
- **Manufacturing:** Gerber X2 with a job file, drill files per via span, pick-and-place, BOM, IPC-D-356, drill map, assembly drawing (PDF), PDF / SVG plots, panels, JLCPCB / PCBWay order files, **IPC-2581** and **ODB++**, KiCad board export and import. The Gerbers are checked against gerbv, an independent Gerber viewer.

</details>

<details>
<summary><b>Files and safety nets</b></summary>

<br>

- **Files:** circuits are saved as `.circuit.json`. A file is written completely before it replaces the old one, so a full disk or a crash in the middle never costs you the last good version; if saving fails, the program says so and offers another place. Damaged or odd files (circuits, KiCad, SPICE, 3D models…) end in a message instead of closing the program.
- **Version history:** automatic snapshots while you work, and named versions (`Ctrl+Shift+S`).
- **Crash recovery:** if the program closes unexpectedly, your unsaved work is offered back next time, and a window explains what went wrong with a **Report it…** button that fills in the details for you.
- **Exports:** parts list (BOM), SPICE and KiCad netlists, schematic PDF, SVG / PNG pictures, graph data (CSV).
- **Check against a real board:** *Tools → Check against a real board…* gives you a sketch for your Arduino or ESP32, and compares what it prints with what the simulator gives, line by line.
- **Imports:** KiCad, SPICE, Altium / Protel, Cadence Allegro (Telesis) and PADS netlists, and Eagle schematics and boards (parts, connections and, for boards, where the parts sit). Board files are named after your circuit (`Name_PCB…`, `Name_PerfBoard…`, `Name_Breadboard.png`).
- **Report a problem** in the Help menu: see [Questions and problems](#questions-and-problems).

</details>

<details>
<summary><b>Teaching, scripting and languages</b></summary>

<br>

- **Courseware:** the lesson editor makes lessons of pages, each with text, the circuit to start from, and a task (a question, or a value the circuit must read). Students open the `.cwlesson` file and work through it beside the circuit.
- **Classroom mode:** full screen, larger, side panels away, with pens, a highlighter and a laser pointer over the circuit (Tools → Classroom mode).
- **Scripts and plugins:** JavaScript with a `cw` object that reads and changes the circuit, runs the simulator and reads voltages (`cw.add`, `cw.wire`, `cw.set`, `cw.simulate`, `cw.v('OUT')`, `cw.check()`). Save a script as a plugin to run it again.
- **Languages:** menus and windows in English, Deutsch, Español, Français, Italiano, Português and Македонски (View → Language). **Make a translation file** writes every text to translate, for your own language.

</details>

<details>
<summary><b>Claude AI helpers (optional)</b></summary>

<br>

With your own Anthropic API key (**Tools → Claude…**), the ✦ buttons can:

- write a guided tour of your circuit
- model any part number
- read a whole datasheet into a custom part, including its symbol, footprint and 3D look

Everything else works without a key.

</details>

<br>

## Keyboard shortcuts

Press `?` in any view for the shortcuts of that view, or `Ctrl+Shift+P` to find any command by name.

**Everywhere** (schematic, breadboard, perfboard and PCB):

| Keys | Does |
|---|---|
| `Space` | Run / pause |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo (`Ctrl+Shift+Z` redoes too) |
| `Ctrl+S` / `Ctrl+O` / `Ctrl+N` | Save / open / new |
| `Ctrl+Shift+S` | Save a named version |
| `Ctrl+Shift+P` | All commands |
| `/` or `Ctrl+K` | Find a part in this view |
| `?` | The shortcuts of this view |
| `Esc` | Cancel / clear the selection |
| `0` or `Home` | Fit to the window |
| Right-drag, wheel | Pan, zoom |

**Schematic:**

| Keys | Does |
|---|---|
| Double-click | On empty space: add a part there. On a part: edit it |
| Right-click | Actions for a part, wire or the sheet |
| Wheel | Zoom, or adjust a pot, light sensor or supply under the cursor |
| `W` | Wire tool |
| `M` | Multimeter |
| `R` / `Shift+R` | Rotate right / left |
| `F` | Flip |
| Arrow keys | Nudge the selection (`Shift` for 5 steps) |
| `Del` / `Backspace` | Delete |
| `Ctrl+C` / `X` / `V` | Copy / cut / paste |
| `Ctrl+D` | Duplicate |
| `Ctrl+A` | Select all |

**Breadboard:** `Del`, `Ctrl+C` / `X` / `V`, `Ctrl+D` and `Ctrl+A` work on the circuit (the boards follow). Parts are placed from the schematic, so turn and move them there.

**Perfboard:**

| Keys | Does |
|---|---|
| `R` | Turn the selected part (or the one you're placing) |
| `F` | Turn the part over to the other side. Nothing selected: see the board from the other side |
| Arrow keys | Nudge the part one hole (`Shift` for 5) |
| `Del` | Take the part or wire off the board |
| `A` | New wires go round the parts / straight as drawn |

**PCB:**

| Keys | Does |
|---|---|
| `S` / `X` / `T` / `M` | Select / route a track / text / measure |
| `V` | A via (while routing: here, then on the other layer) |
| `Z` / `D` | Draw a copper zone / a dimension |
| `H` | Highlight the net under the pointer |
| `R` | Turn the part (or the selected group) |
| `F` | Turn the part over to the other side. Nothing selected: see the board from below (2D and 3D) |
| Arrow keys | Nudge the part one grid step (`Shift` for 5); its tracks are routed again |
| `Ctrl+A` | Select every part |
| `N` / `Shift+N` | Next / previous design-check problem |
| `Ctrl+C` / `Ctrl+V` / `Ctrl+D` | Copy / paste at the pointer / duplicate drawings, zones, text and holes |
| Ctrl-click, drag a box | Select several parts |
| Right-click | What you can do with what is under the pointer |

<br>

## Questions and problems

<details>
<summary><b>The program won't start, or the 3D view is blank</b></summary>

<br>

The program needs OpenGL 3.1 or newer, which every graphics card from the last ten years has. Update your graphics driver. If the 3D view still fails, the program falls back to drawing it without the graphics card. It is slower but works.

</details>

<details>
<summary><b>A side panel is gone</b></summary>

<br>

It was folded away. Click the thin strip at the left or right edge of the window (it shows the panel's name), or use **View → Parts panel / Settings panel**.

</details>

<details>
<summary><b>"Circuit Workbench closed unexpectedly"</b></summary>

<br>

The program stopped because of a mistake in it the last time it ran. Your unsaved work is kept every minute and offered back when it starts. Press **Report it…** in that window: the details of what went wrong are filled in for you, so it can be fixed.

</details>

<details>
<summary><b>My sketch says something "is not simulated"</b></summary>

<br>

That function or library isn't part of the simulation yet. It does nothing, and the rest of the sketch keeps running. If it matters for your project, report it (below) and it may be added.

</details>

<details>
<summary><b>The web page says "No answer"</b></summary>

<br>

- **With `WebServer`:** make sure `loop()` calls `server.handleClient()` regularly, without long `delay()`s.
- **With `AsyncWebServer`:** make sure `server.begin()` is called in `setup()`.
- **Either way:** the circuit must be running.

</details>

<details>
<summary><b>The simulation is slow</b></summary>

<br>

The simulation runs on its own processor thread, so the window stays smooth even when a circuit is heavy, and since version 2.26 it uses a sparse matrix solver and exact transistor models that make it several times faster with the same results. Version 2.36 made it faster again, above all on Windows, and the 3D views with it. Microcontroller sketches keep their own exact clock, so their timing does not change with the simulation speed or step size. The **What slows the simulation** card in the Circuit panel shows where the time goes. Switching converters and large circuits still need many small time steps. For microcontroller PWM, keep **Circuit panel → Simulation → PWM** on **Fast** (the default): LEDs, strips and motors get the same average power with far fewer steps. Choose **Exact** only to see the real PWM frequency on the scope or to measure switching losses.

</details>

### Reporting a problem

Use **Help → Report a problem…** in the program:

1. Describe what happened and what you expected.
2. The program adds its version, your system, the circuit's warnings and any sketch errors.
3. Press **Open the report on GitHub**. It opens a new issue here with everything filled in.
4. Drag the saved circuit file (it is put in your Downloads folder) into the issue, so the problem can be reproduced.

You need a free GitHub account to send it. Or open an issue yourself on the [Issues page](https://github.com/PoisonTheIgiData/Circuit-Workbench-/issues).

<br>

## Credits and licence

<div align="center">

**Circuit Workbench** is created by **Igor Mehandjiski**<br>
Instagram [**@igi.bites**](https://www.instagram.com/igi.bites/)

© 2026 Igor Mehandjiski. All rights reserved.

</div>

<br>

Circuit Workbench is **free to use and free to share**. It isn't open source: the source code is not published.

| You may | You may not |
|---|---|
| use it free of charge, at home, at school and at work, on as many computers as you like | change it, add code to it, or share a changed version |
| give complete, unchanged copies to others, free of charge | rename it, remove the author's name, or present it as your own work |
| keep, publish and sell what you make with it: circuits, boards, files | sell it, or pack it together with other software or advertising |
| add your own parts, plugins and translations with the tools in the program | take it apart to get at its code, except where the law allows that anyway |

The table is a summary. The `LICENSE` file in every download has the exact terms; from version 2.37.1 on it is also in the program, under **Help → About Circuit Workbench**. For anything beyond it, ask [@igi.bites](https://www.instagram.com/igi.bites/).

**Download it only from the [Releases page](https://github.com/PoisonTheIgiData/Circuit-Workbench-/releases).** GitHub shows a SHA-256 sum next to every file there. If you got a copy from somewhere else, compare its sum: when it differs, the file has been changed, and you shouldn't run it. On Windows, this shows the sum of a file:

```
certutil -hashfile CircuitWorkbench-2.37.1-windows-x64.zip SHA256
```

### Made by others

These parts keep their own licences, which come with every download:

- **KiCad libraries** (symbols, footprints, 3D models): © the KiCad Library Team and contributors, CC-BY-SA 4.0 with the KiCad library exception. Designs you make with them are not bound by that licence.
- **Fritzing parts:** © Fritzing and their authors, CC-BY-SA 3.0.
- **Mathematics:** the simulator's exp, ln and pow follow ARM's optimized-routines (MIT) and FreeBSD's msun library.
- **Fonts:** Barlow Semi Condensed and JetBrains Mono (SIL Open Font Licence), and part of DejaVu Sans (Bitstream Vera licence).
- **Interface:** drawn with [egui](https://github.com/emilk/egui). All libraries are listed with their licences in `licences/THIRD-PARTY.txt`.

The program's own SPICE models were written for it and may be used freely (CC0).

<div align="center">
<br>
<sub>Arduino, ESP32, Raspberry Pi, KiCad, Fritzing and LTspice are trademarks of their respective owners. Circuit Workbench is not affiliated with them.</sub>
</div>
