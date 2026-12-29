# Anti Sleep Alarm
# Internal Master Project Knowledge Handbook

| | |
|---|---|
| Document | A — Internal master handbook |
| Version | 1.0 |
| Date | 29 December 2026 |
| Repository | `Ankit2004-web/anti-sleep-alarm` |
| Branch examined | `main` at `55ae081` |
| Confirmed Git identity | Biswas, Ankit `<Ankit.Biswas@nmrk.com>` |
| Other Git identities found | None. Nothing to combine. |
| Internship start / end | **Not in the repository.** Do not invent dates. |
| Pull requests, tickets, CI | **None found.** No `.github` workflows. No issue tracker in the repo. |

This handbook explains the project from zero. It does not change application code. Claims are marked **Verified**, **Code-derived**, **Inferred**, or **Not measurable**.

---

## 1. What this project is

**Anti Sleep Alarm** is a small academic robotics prototype. It watches whether a person’s eye stays closed. If the eye stays closed for **3 seconds**, a buzzer sounds. If it stays closed for **5 seconds**, a relay cuts power to a hobby motor so a demonstration wheel stops. When the eye opens again, the buzzer stops and the motor is allowed to run.

It is **not** a certified car safety product. The motor is a desk demonstration of “the wheel should stop,” not a real brake.

### Real-world problem

Drivers who fall asleep at the wheel cause crashes. A real product would need certified sensors, a real vehicle interface, and safety testing. This project only **demonstrates the idea**: detect prolonged eye closure, warn, then stop a stand-in motor.

### Who it is for

| Audience | How they use it |
|---|---|
| You (portfolio / interviews) | Explain the prototype, the firmware state machine, and the public website |
| A reviewer or interviewer | See the site, the wiring notes, and the Arduino sketch |
| Someone building the desk demo | Follow `docs/wiring.md` and upload the `.ino` |
| The original academic team | Named on the site: Sudeep Dutta, Dipanwita Sen, Ankit Biswas, Pratik Maity |

The academic report says Ankit Biswas’s documented team role was **documentation**. The Git history of **this** repository is a separate fact: every commit is authored by Biswas, Ankit. Do not collapse those two facts into “I wrote every original academic line alone.”

### Three ways to explain it

**30 seconds.** It is a desk prototype that uses an infrared blink sensor, an Arduino, a buzzer, and a relay. Eyes open: a small wheel runs. Eyes closed for 3 seconds: the buzzer warns. Eyes closed for 5 seconds: the wheel stops. Eyes open: it resets. It is a student demonstration, not a real car system.

**2 minutes.** The sensor sits on spectacles and reports eye shut as a digital HIGH on pin D2. The Arduino runs a non-blocking state machine: Normal, Eye closed, Warning, Emergency stop. Warning turns on the buzzer at 3 seconds and leaves the motor running. Emergency stop energizes the relay at 5 seconds so the 9V motor path opens. The 9V battery never feeds the motor through an Arduino pin. A static website explains the hardware, shows the sketch, and links to two Google Drive videos. There is no login, no database, and no mobile app.

**5–10 minutes.** Walk the listener through power domains, pins, thresholds, debounce, relay polarity, the `loop()` switch, the website sections, the Wokwi simulation (button instead of the real sensor), and the difference between the old 4-second stop and the current 5-second stop. Then separate team credit from Git credit, and only quote percentages that are in Chapter 17.

---

## 2. Business words, in plain language

There is no company workflow, invoice, or customer record. The “business” is driver-drowsiness **demonstration**.

| Term | Meaning | Why it matters here | Where it lives |
|---|---|---|---|
| Drowsiness | The driver is too sleepy to watch the road | The problem the demo points at | Website overview, project report |
| Blink / eye closure | The eye is shut long enough to count | The only input | Sensor on D2, `updateEyeClosedSensor` |
| Warning | Audible alert before the stop | Gives a chance to wake up | 3000 ms, buzzer on D12 |
| Emergency stop | Cut the demonstration motor | The safety action in the demo | 5000 ms, relay on D13 |
| Relay | An electrically controlled switch | Lets a small pin control a separate 9V circuit | D13, COM/NC wiring |
| Normally closed (NC) | The motor path conducts when the relay is resting | Motor runs by default; energizing the relay stops it | `docs/wiring.md` |
| State machine | The program is always in exactly one named mode | Makes warning and stop easy to explain | `SystemState` in the sketch |
| Debounce | Ignore tiny sensor glitches | Stops noise from looking like a blink | `SENSOR_DEBOUNCE_MS` = 50 |
| Prototype | A learning build, not a product you sell as safe | Sets the safety boundary | Safety section of the site |
| Portfolio site | A public page that explains the build | How other people see the work | `website/` on Vercel |

Lifecycle the demo supports:

1. Power on in Normal (motor allowed, buzzer off).
2. Eye closes. Timer starts.
3. Before 3 s: still only “eye closed.”
4. At 3 s: Warning.
5. At 5 s: Emergency stop.
6. Eye opens: back to Normal.

```mermaid
stateDiagram-v2
  [*] --> NORMAL
  NORMAL --> EYE_CLOSED: eye closes
  EYE_CLOSED --> NORMAL: eye opens
  EYE_CLOSED --> WARNING: closed for 3 s
  WARNING --> NORMAL: eye opens
  WARNING --> EMERGENCY_STOP: closed for 5 s
  EMERGENCY_STOP --> NORMAL: eye opens
```

---

## 3. What the system actually does

There is one product behavior and one public website. There are no user accounts, forms, or saved records.

### Module: Firmware behavior

| Item | Fact |
|---|---|
| Purpose | Decide buzzer and motor from how long the eye has been closed |
| User | The person wearing the spectacles, or anyone bench-testing the sensor |
| Inputs | Digital read of D2. No typed fields |
| Rules | Eye shut = HIGH. Buzzer active HIGH. Stop at `STOP_THRESHOLD_MS` (5000). Warn at 3000. Debounce 50 ms |
| Output | D12 buzzer, D13 relay |
| Code | `firmware/anti_sleep_alarm/anti_sleep_alarm.ino` |
| Errors | Wrong relay polarity is handled by flipping `RELAY_ACTIVE_LOW` and uploading again. No on-screen error |
| Edge | Short blinks under 3 s must not alarm. Noise shorter than 50 ms must not change the stable reading |

Journey:

Sensor voltage → `digitalRead` → debounce → `handleNormalState` or `handleDrowsiness` → compare milliseconds → `setBuzzer` / `setMotorRunning` → pin levels.

### Module: Public website

Single page `website/index.html`. Sections: Overview, Architecture, Hardware, Logic, Diagrams, Firmware, Videos, How to run, Safety, Credits.

| User action | What happens |
|---|---|
| Scroll | Nav marks the current section. Blocks fade in |
| Menu button on a narrow screen | Opens or closes the link list |
| Copy | Copies the embedded sketch to the clipboard |
| Open on GitHub / Drive | Leaves the site. Drive playback depends on sharing settings |

No validation, no API, no database.

### Module: Simulation

`simulation/wokwi/` is a browser simulator. A push-button stands in for the eye sensor and reads **LOW when pressed**, which is the opposite polarity of the real sensor. Thresholds match the hardware sketch (3 s / 5 s).

### Module: Documentation

Markdown under `docs/`, `hardware/`, `firmware/`, and `README.md` explains wiring, tests, and limits. Some older sentences still describe the original AIM timing of about 4 seconds. The **running** constants are 3 s and 5 s. That mismatch is called out in Chapter 26.

---

## 4. Technology stack

Nothing here is a Node, Python, or database application. Versions below are what the repo states, not a package lock.

| Technology | Version | Category | Purpose | Why it is here | Where | Used by the Git author |
|---|---|---|---|---|---|---|
| C++ (Arduino sketch) | Arduino language, UNO target | Firmware | State machine | The board runs an `.ino` | `firmware/anti_sleep_alarm/` | Yes. Threshold commit `26900f4` |
| Arduino UNO | Board named in docs | Hardware | Controller | Course hardware | Wiring docs | Team hardware. Repo explains it |
| HTML | Static page | Website | Content | No build step | `website/index.html` | Yes |
| CSS | Hand-written | Website | Layout and theme | No framework | `website/css/styles.css` | Yes |
| JavaScript | Browser, no bundler | Website | Nav, copy, highlight | Small page | `website/js/app.js` | Yes. Firmware loader fixed in `2023d6e` |
| highlight.js | 11.9.0 from CDN | Website | Color the sketch | Readable code block | Script tag in `index.html` | Used by the page |
| Vercel | Static hosting | Deploy | Publish `website/` | `vercel.json` | Root and `website/vercel.json` | Yes. `3d92479`, `2023d6e` |
| Git | Local + GitHub | History | 23 commits on `main` | Only remote is GitHub | — | Sole author |
| Wokwi diagram JSON | version 1 | Simulation | Virtual UNO, button, buzzer, relay, motor | Try timing without the spectacles | `simulation/wokwi/diagram.json` | Present in repo |
| SVG / PNG | Diagrams and photos | Media | Explain circuit and flow | README and site | `hardware/diagrams`, `website/assets` | Yes. Flowchart `8dffb13`, photo `55ae081` |
| Markdown | — | Docs | Human explanation | — | `docs/`, READMEs | Yes |

**Not used:** React, a backend framework, SQL or NoSQL, authentication, automated tests, CI, Docker, a package manager lockfile.

**Inferred, not written down as a decision record:** static HTML was chosen because the page only explains a hardware project. The firmware uses `millis()` instead of `delay()` so the loop can keep reading the sensor. That reason is visible in `docs/software.md` and in the sketch comments.

Interview ideas: digital input, active level, relay isolation, debounce, non-blocking timing, state machines, static hosting versus an application server.

---

## 5. Architecture

```mermaid
flowchart LR
  Eye[Eye and IR sensor] --> D2[Arduino D2]
  D2 --> SM[State machine]
  SM --> D12[D12 buzzer]
  SM --> D13[D13 relay coil]
  Bat[9V battery] --> Relay[Relay COM / NC]
  Relay --> Motor[Hobby motor and wheel]
  D13 --> Relay
  Pages[Static website] --> Reader[A person reading the portfolio]
```

### Layers that exist

| Layer | Responsibility | Files |
|---|---|---|
| Sensing | Turn eye state into HIGH or LOW | Physical IR module, D2 |
| Decision | Time the closure and pick a state | `.ino` `loop`, handlers |
| Actuation | Buzzer and relay | D12, D13, `setBuzzer`, `setMotorRunning` |
| Motor power | Separate 9V path | Battery, relay COM/NC, motor |
| Explanation | Tell the story in a browser | `website/` |
| Simulation | Same timing with a button | `simulation/wokwi/` |
| Hosting | Serve the static folder | Vercel config |

### Layers that do not exist

No authentication, authorization, middleware, database, cache, API gateway, or multi-service backend. Do not describe them in an interview.

### Request path of the website

Browser asks Vercel for the site → `index.html` → CSS → `firmware-source.js` sets `window.FIRMWARE_SOURCE` → `app.js` paints that string into the code block and highlights it. If that string were missing, `app.js` would fetch `assets/anti_sleep_alarm.txt` or `.ino`.

### Firmware data path

```mermaid
sequenceDiagram
  participant Sensor
  participant Loop as loop
  participant Debounce as updateEyeClosedSensor
  participant Logic as handleDrowsiness
  participant Pins as D12 and D13
  Sensor->>Loop: level on D2
  Loop->>Debounce: raw closed?
  Debounce-->>Loop: stable closed?
  alt eye open
    Logic->>Pins: buzzer off, motor allowed
  else closed under 3 s
    Logic->>Pins: buzzer off, motor allowed
  else closed 3 s to just under 5 s
    Logic->>Pins: buzzer on, motor allowed
  else closed 5 s or more
    Logic->>Pins: buzzer on, motor stopped
  end
```

### Deployment

`vercel.json` at the repo root sets `outputDirectory` to `website` and an empty build command. The site is static. Pushing `main` is what this project uses to publish, when the GitHub repo is connected to Vercel. The Arduino board does **not** update from that deploy. You still upload the sketch from the Arduino IDE.

---

## 6. Folder map

| Folder | Purpose | Important files | Depends on |
|---|---|---|---|
| `/` | Entry for a human on GitHub | `README.md`, `LICENSE`, `vercel.json`, `.gitignore` | All other folders |
| `firmware/anti_sleep_alarm/` | Sketch you upload | `anti_sleep_alarm.ino` | Arduino UNO, wiring |
| `website/` | Portfolio page | `index.html`, `css/styles.css`, `js/app.js`, `js/firmware-source.js` | Assets, Vercel |
| `website/assets/` | Images and a copy of the sketch | Photos, flowchart, `.ino`, `.txt` | Must match the real sketch or the page lies |
| `website/js/` | Browser behavior | `app.js`, `firmware-source.js` | DOM ids in `index.html` |
| `hardware/diagrams/` | Drawn architecture, circuit, flowchart | SVG and PNG | README and the site |
| `hardware/images/` | Photos and the original scanned circuit | `project-photo.png`, `original-circuit-diagram.png` | README |
| `docs/` | Longer explanations | wiring, software, testing, architecture | Should match firmware constants |
| `simulation/wokwi/` | Virtual board | `.ino`, `diagram.json` | Wokwi, not the physical sensor |
| `archive/` | Pointer to the original academic PDF | `archive/README.md` | PDF may be local or gitignored by name pattern |
| `docs/handbook/` | This handbook | Documents A and B | Does not affect the device |

How to navigate: start at `README.md`, then the sketch, then `docs/wiring.md`, then `website/index.html`. Change a threshold only if you update the sketch, the Wokwi copy, the embedded website source, and the words on the page together. The 4-second flowchart bug happened because those copies drifted.

---

## 7. File inventory

Logic files are described below the table. Photos and logos are binary; their job is to be shown, not executed.

| File | Path | Purpose | Called / used by | Git author touched it |
|---|---|---|---|---|
| Sketch | `firmware/anti_sleep_alarm/anti_sleep_alarm.ino` | Real device logic | Arduino IDE, copied to the website | Yes, including `26900f4` |
| Wokwi sketch | `simulation/wokwi/anti_sleep_alarm.ino` | Same timing, inverted sensor level | Wokwi | Yes |
| Wokwi board | `simulation/wokwi/diagram.json` | Virtual parts and wires | Wokwi | In repo history |
| Page | `website/index.html` | All visible sections | Browser | Yes |
| Styles | `website/css/styles.css` | Theme, nav, video cards, credits | `index.html` | Yes |
| Page script | `website/js/app.js` | Scroll, menu, copy, load sketch | `index.html` | Yes |
| Embedded sketch | `website/js/firmware-source.js` | `window.FIRMWARE_SOURCE` | `app.js` | Yes |
| Sketch copies | `website/assets/anti_sleep_alarm.ino` and `.txt` | Fallback if the JS string is missing | `app.js` | Yes |
| Hosting | `vercel.json`, `website/vercel.json` | Static publish rules | Vercel | Yes |
| Flowchart | `hardware/diagrams/system-flowchart.svg` and `.png`, `website/assets/system-flowchart.png` | Stop decision picture | Site and README | Yes, `8dffb13` |
| Circuit drawing | `hardware/diagrams/circuit-diagram.svg` and `.png` | Logic versus 9V motor | Site and README | In history |
| Scanned circuit | `hardware/images/original-circuit-diagram.png` | Original wiring figure | README | In history |
| Prototype photo | `hardware/images/project-photo.png`, `website/assets/project-photo.png` | Bench photo | Site and README | Yes, `55ae081` |
| Video banners | `website/assets/working-video-bg.jpg`, `explanation-video-bg.jpg` | Card backgrounds | `styles.css` | Yes, `147e439` |
| Docs | `docs/*.md`, root and folder READMEs | Explanation | Humans | Yes |

`firmware-source.js` is one generated string of the sketch. If you edit only the `.ino` and forget this file, the website keeps showing the old sketch.

---

## 8. Functions that matter

### Firmware

| Function | File | Role | Inputs | Output / effect |
|---|---|---|---|---|
| `setup` | hardware sketch | Pin modes, safe outputs, optional Serial at 115200 | none | Calls `resetAlarm` |
| `loop` | same | One pass of sense and decide | none | Calls debounce then one handler |
| `readEyeClosedRaw` | same | Compare D2 to `EYE_CLOSED_LEVEL` | none | `bool` |
| `updateEyeClosedSensor` | same | 50 ms debounce | `nowMs` | stable `bool` |
| `handleNormalState` | same | Wait for the eye to close, then start the timer | eye flag, time | May enter `EYE_CLOSED` |
| `handleDrowsiness` | same | Warn, stop, or reset | eye flag, time | Pin changes and state |
| `enterState` | same | Change state once and log | next state, elapsed ms | Serial line if debug is on |
| `setBuzzer` | same | Write D12 | `bool` | HIGH or LOW |
| `setMotorRunning` | same | Map “motor should run” through relay polarity | `bool` | D13 |
| `motorOn` / `motorOff` | same | Names for that mapping | none | call `setMotorRunning` |
| `activateWarning` | same | Buzzer on only | none | D12 |
| `activateMotorStop` | same | Motor off and buzzer on | none | D13 and D12 |
| `resetAlarm` | same | Buzzer off, motor allowed, state Normal, timer cleared | none | pins and globals |
| `stateName` / `debugState` | same | Text for Serial | state | printed line or nothing |

`handleDrowsiness` order is important. It checks stop **before** warning, because 5 seconds is also greater than 3 seconds. If the checks were reversed, a long closure would stay in Warning forever.

Wokwi’s sketch repeats the timing idea with `EYE_CLOSED_LEVEL = LOW` because the button uses `INPUT_PULLUP`.

### Website script

`app.js` is an immediately running function, not a module export.

| Piece | What it does |
|---|---|
| `onScroll` | Adds `scrolled` on the nav after 24 px |
| Menu click | Toggles `.open` and `aria-expanded` |
| `setActive` | Highlights the nav link for the section under the scroll position |
| `IntersectionObserver` | Adds `.in` so `.reveal` elements animate once |
| `renderFirmware` / `loadFirmware` | Prefer `window.FIRMWARE_SOURCE`, else fetch the asset copies |
| Copy button | `navigator.clipboard.writeText` |

There is no global state library. The only remembered text is `firmwareText` for the copy button.

---

## 9. APIs and data storage

**HTTP APIs implemented by this project:** none.

**External links the page calls:** GitHub blob URL for the sketch, two Google Drive file links, highlight.js on a CDN. Those are other people’s services. This repo does not define their request bodies.

**Database:** none. The only “data” is constants in the sketch and files on disk. Nothing is saved when the eye closes.

---

## 10. End-to-end walks

### A. Eye closes long enough to stop the wheel

1. `loop` reads `millis()`.
2. `updateEyeClosedSensor` returns true after the level has been stable for 50 ms.
3. If the previous state was Normal, `handleNormalState` stores `eyeClosedSinceMs` and enters `EYE_CLOSED`.
4. Later passes call `handleDrowsiness`.
5. `closedMs = now - eyeClosedSinceMs`.
6. If `closedMs >= 5000`, `activateMotorStop` then `STATE_EMERGENCY_STOP`.
7. Else if `closedMs >= 3000`, buzzer on, motor still allowed, `STATE_WARNING`.
8. D13 HIGH (default polarity) energizes the relay and opens the NC motor path. **Verified** from `setMotorRunning` and `docs/wiring.md`.

### B. Eye opens after the stop

1. Stable reading becomes “not closed.”
2. `handleDrowsiness` calls `resetAlarm`.
3. Buzzer off, motor allowed, state Normal, timer zero.
4. Serial prints `eye opened -> reset to NORMAL` when debug is on.

### C. Visitor copies the sketch

1. `firmware-source.js` loads first.
2. `loadFirmware` copies that string into `#firmwareCode`.
3. highlight.js colors it.
4. Copy button writes `firmwareText`.

---

## 11. Who made the commits

| Fact | Evidence | Confidence |
|---|---|---|
| One author name and one email on all commits | `git shortlog -sn --all` shows only Biswas, Ankit | High |
| 23 commits, all on `main` | `git rev-list --count HEAD` | High |
| No other branches, no pull requests in the local repo | `git branch -a` shows only `main` and `origin/main` | High for this clone |
| Dates from 11 Aug 2026 through 3 Dec 2026 | `git log` | High |
| Internship dates | Not stored | Unavailable |
| Academic team of four, Ankit’s written role was documentation | `docs/project-report.md` and the credits section | High as a document, not as a line-count |
| Text lines in the author’s commits: 4717 added, 771 deleted | Sum of non-binary numstat | Medium. Binaries are excluded from that sum. This is not “value” |

Do not say “I owned 100% of the product” because the commit percentage is 100%. Say “In this Git repository, every commit is under my author name. The original classroom project was a team build, and my documented role there was documentation.”

### Commit timeline

| Date | Hash | Subject | Type |
|---|---|---|---|
| 2026-08-11 | `2a0736e` | complete anti-sleep alarm robotics project | Feature (initial import) |
| 2026-08-11 | `7a5e3dd` | clarify project logo usage | Docs |
| 2026-08-11 | `8c600c0` | point website CTA to renamed repo | Docs |
| 2026-08-11 | `d23d0ac` | align theme with logo colors | Style |
| 2026-08-11 | `390076b` | make architecture visible on GitHub | Fix |
| 2026-08-11 | `e6cf6f2` | rebuild documentation website | Feature |
| 2026-08-11 | `52f6851` | custom hero background | Feature |
| 2026-08-11 | `7b76f47` | reorganize into beginner-friendly folders | Refactor |
| 2026-08-11 | `a613dd9` | circular logo | Style |
| 2026-08-11 | `3d92479` | Vercel config | Chore |
| 2026-08-11 | `2023d6e` | repair Vercel asset paths and firmware display | Fix |
| 2026-08-11 | `2fd5b3b` through `66e74ea` | hero and type styling (6 commits) | Style |
| 2026-08-11 | `6dc98bf` | nav text contrast on dark hero | Fix |
| 2026-08-12 | `37026f9` | circular app logo and favicon | Feature |
| 2026-12-03 | `26900f4` | emergency stop 4 s to 5 s | Feature |
| 2026-12-03 | `8dffb13` | flowchart showed 4 s and missed diamond tips | Fix |
| 2026-12-03 | `147e439` | credits without student id; video backgrounds | Feature |
| 2026-12-03 | `55ae081` | replace prototype photo | Feature |

Style commits on 11 Aug 2026, counted from subjects: `d23d0ac`, `a613dd9`, `2fd5b3b`, `f9646f9`, `fbf4204`, `26ed045`, `ca5a071`, `66e74ea` = **8**.

### Prefix counts

| Prefix | Count | Share of 23 |
|---|---|---|
| style | 8 | 34.8% |
| feat | 7 | 30.4% |
| fix | 4 | 17.4% |
| docs | 2 | 8.7% |
| refactor | 1 | 4.3% |
| chore | 1 | 4.3% |

```mermaid
pie showData
  title Commits by subject prefix
  "Style" : 8
  "Feature" : 7
  "Fix" : 4
  "Docs" : 2
  "Refactor" : 1
  "Chore" : 1
```

```mermaid
xychart-beta
  title "Commits by subject prefix"
  x-axis ["Feature", "Style", "Fix", "Docs", "Refactor", "Chore"]
  y-axis "Commits" 0 --> 10
  bar [7, 8, 4, 2, 1, 1]
```

These charts count **commit subjects**, not hours, not bugs found by QA, and not business value.

---

## 12. Fixes you can defend

### 12.1 Flowchart still said 4 seconds

| | |
|---|---|
| Evidence | `8dffb13` |
| Expected | Picture matches the 5 s firmware |
| Actual | PNG/SVG still showed “Closed >= 4s?” and arrows stopped short of the diamond points |
| Cause | The live diagram is a picture, not the `.ino` constant. Changing `STOP_THRESHOLD_MS` did not redraw it |
| Change | Redrew the flowchart. Label “Closed >= 5s?”. Arrow tips meet the diamond vertices. Copied the PNG into `website/assets/` |
| Test | Visual check of the PNG and a center-column pixel check that the connector was continuous |
| Runtime speedup | **Not measurable.** This was correctness of a drawing |
| STAR | The site diagram lagged the firmware. I treated the image as a second source of truth, regenerated it, and published the same file the page loads |

### 12.2 Firmware code block failed on the hosted site

| | |
|---|---|
| Evidence | `2023d6e` — `app.js`, `firmware-source.js`, `anti_sleep_alarm.txt`, both `vercel.json` files, `index.html`, `styles.css` |
| Actual, from the message | Asset paths and the firmware display were broken on Vercel |
| Change | Embedded the sketch in JavaScript and added a plain-text copy plus header rules for `.txt` and `.ino` |
| Root-cause line numbers | **Not re-derived beyond the commit contents.** Say that plainly if asked |
| STAR | Static hosting did not serve the sketch the way the first page expected. I put the source in a script the page can read without a fragile fetch, and kept a file fallback |

### 12.3 Navigation text disappeared into the hero

| | |
|---|---|
| Evidence | `6dc98bf`, only `website/css/styles.css` (32 insertions, 4 deletions) |
| Actual | Nav text had poor contrast on the dark hero |
| Change | CSS contrast fix |
| STAR | After the hero went dark, the menu failed contrast. I changed the nav colors in the stylesheet only |

### 12.4 Diagrams missing where GitHub readers looked

| | |
|---|---|
| Evidence | `390076b` added diagram binaries and edited `README.md`, an architecture SVG, `docs/architecture.md`, and `website/index.html` |
| Change | Checked the images into the paths the README and site display |
| STAR | The explanation depended on images that were not visible in the repo view people opened. I stored the diagrams with the text that references them |

### Not a bug

`26900f4` changes the stop from 4000 ms to 5000 ms because that was the requested behavior. The old 4 s value matched an earlier AIM note. The theory text had said about 5 s. Treat this as a **requirement change**, then treat the leftover flowchart as the defect in 12.1.

---

## 13. Percentages you may say out loud

| Metric | Mine | Total | Percentage | Formula | Class | Confidence |
|---|---|---|---|---|---|---|
| Commits on this repo | 23 | 23 | 100% | 23/23×100 | Verified | High, **repo scope only** |
| Commits whose subject starts with `fix` | 4 | 4 | 100% of fix-labeled commits | 4/4×100 | Code-derived | Medium. A prefix is not a QA database |
| Feature-labeled commits | 7 | 23 | 30.4% of commits | 7/23×100 | Code-derived | Medium |
| Style-labeled commits | 8 | 23 | 34.8% of commits | 8/23×100 | Code-derived | Medium |
| Emergency stop delay | 5000 ms after, 4000 ms before | — | **25% longer** delay | (5000−4000)/4000×100 | Code-derived | High for the constant. Not a speedup |
| Assigned-ticket resolution rate | — | — | — | Cannot divide | Not measurable | No tickets |
| Page load, API time, bundle, memory, CPU | — | — | — | — | Not measurable | No benchmark |
| Test coverage | — | — | — | — | Not measurable | No test suite |
| Production error rate | — | — | — | — | Not measurable | No logs |

```mermaid
xychart-beta
  title "Stop threshold in milliseconds"
  x-axis ["Before 26900f4", "After 26900f4"]
  y-axis "Milliseconds" 0 --> 6000
  bar [4000, 5000]
```

**Do not say** you reduced load time, API calls, duplicate lines by a percentage, or manual business steps. Those baselines were never measured.

**You may say** you increased the emergency stop threshold by 25% of its previous duration so the demo matches a 5-second stop, and you fixed the diagram that still showed 4 seconds.

Warning remains 3000 ms. The gap between warning and stop grew from 1000 ms to 2000 ms. That is (2000−1000)/1000×100 = **100% longer warning window** before the stop. Code-derived. It is a timing choice, not a performance win.

---

## 14. Skills this repo can support

| Skill | Where it shows up | Do not overclaim |
|---|---|---|
| Embedded timing | `millis`, thresholds | You did not publish a scope trace |
| State machines | Four states in the sketch | — |
| Electrical isolation | Relay and 9V notes | Say you followed the documented NC wiring |
| Static front end | HTML, CSS, small JS | Not a React app |
| Hosting | Vercel static config | — |
| Keeping copies in sync | `.ino`, embedded JS, PNG | The flowchart bug is the example |
| Writing for readers | README, docs, credits | Matches the academic “documentation” role |
| Git | 23 commits on one branch | No PR review record |

Professional habits you can describe only if they are true for you personally: asking for a behavior change, checking the live page against the code, and not shipping a diagram that disagrees with the firmware. The commits support the last of these. They do not prove a standup process or a ticket board.

---

## 15. Setup, in the order a new person needs

1. Read `README.md` and `docs/wiring.md`.
2. Install Arduino IDE. Open `firmware/anti_sleep_alarm/anti_sleep_alarm.ino`.
3. Board: Arduino UNO. Select the COM port. Upload.
4. Wire D2 sensor, D12 buzzer, D13 relay. Motor and 9V only through relay COM/NC.
5. If the motor runs when it should stop, flip `RELAY_ACTIVE_LOW` and upload again.
6. Serial Monitor at 115200 if `SERIAL_DEBUG` is true.
7. Website: open `website/index.html` or use a static server. Production is the Vercel project pointed at this repo.
8. Simulation: import `simulation/wokwi` into Wokwi. Hold the button for 5 seconds.

There is no install script, no `.env`, and no test command. `.gitignore` keeps build hex files, editor folders, virtualenvs, and local PDF scratch out of Git.

---

## 16. Honest review

| Observation | Evidence | Kind |
|---|---|---|
| Several copies of the sketch can drift | Firmware, Wokwi, `firmware-source.js`, assets | Confirmed risk. Already happened with the flowchart |
| Docs still mention the old 4 s AIM in historical tables | `docs/software.md`, `docs/project-report.md`, README timing note | Confirmed. Historical notes are useful if they stay labeled historical |
| No automated test proves the 3 s / 5 s behavior | No test files | Confirmed gap |
| Relay polarity is easy to get backwards | Comment on `RELAY_ACTIVE_LOW` | Confirmed operational risk |
| Website is appropriate for a one-page explanation | Static files, empty build | Inferred fit, not a written ADR |
| Safety copy is clear that this is not a vehicle product | Safety section | Confirmed strength |

---

## 17. Coverage of this handbook

Inventory used: source, config, docs, and the binary assets named in Chapter 7. Generated junk and `node_modules` are not part of the project.

| Category | Discovered | Documented here | Coverage | Missing |
|---|---|---|---|---|
| Behavioral modules | 4 (firmware, site, simulation, docs) | 4 | 100% | — |
| HTTP APIs owned by the repo | 0 | 0 | n/a | — |
| Database tables | 0 | 0 | n/a | — |
| Firmware functions listed in Chapter 8 | 14 | 14 | 100% | Helpers are short wrappers, not separate designs |
| Website behaviors in `app.js` | 6 groups | 6 | 100% | — |
| Major workflows | 3 | 3 | 100% | — |
| Commits | 23 | 23 listed by hash or grouped style batch | 100% of hashes named in the timeline | Six style commits are grouped, not each given a case study |
| Ticketed bugs | 0 | 0 | n/a | No tracker |
| Fix-labeled commits | 4 | 4 case studies | 100% | Deep line-by-line root cause only for the flowchart |
| Runtime performance metrics | 0 measured | 0 claimed | n/a | Do not fill with guesses |

---

## 18. What to say if you only remember one page

Anti Sleep Alarm is a spectacle-mounted blink sensor on an Arduino UNO. Three seconds of eye closure beeps a buzzer. Five seconds opens a relay and stops a 9V hobby motor. Opening the eye resets both. The public site is static HTML on Vercel. I am the only Git author in this repository, and the classroom write-up still credits a four-person team with my role as documentation. The number I can calculate is the stop threshold: 4 seconds became 5 seconds, a 25% increase in that delay, and the diagram was updated so it no longer showed 4 seconds.
