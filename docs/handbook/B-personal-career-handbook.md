# Anti Sleep Alarm
# Personal Career and Learning Handbook

| | |
|---|---|
| Document | B — career and revision |
| Version | 1.0 |
| Date | 29 December 2026 |
| Companion | [A-internal-master-handbook.md](A-internal-master-handbook.md) |
| Scope | What you can say in an interview without inventing metrics |

This file leaves out teammate ID numbers, private tokens, and any claim that was not measured. The full file paths and function notes stay in Document A.

---

## 1. Say this first

**One sentence.** I built and explained a driver-drowsiness desk prototype: an Arduino watches an eye sensor, beeps at 3 seconds, and stops a demonstration wheel at 5 seconds through a relay.

**Internship dates.** Not written in the repository. Say the dates only if you know them yourself. Do not copy a guessed range onto a resume.

**Team versus Git.** The classroom project names four people, and the written role for Ankit Biswas is documentation. In the Git repository that publishes the work, all 23 commits are under one author name, Biswas, Ankit, from 11 August 2026 to 3 December 2026. Use both sentences.

---

## 2. Charts you can stand behind

```mermaid
pie showData
  title Share of 23 commits by subject prefix
  "Style" : 8
  "Feature" : 7
  "Fix" : 4
  "Docs" : 2
  "Refactor" : 1
  "Chore" : 1
```

```mermaid
xychart-beta
  title "Emergency stop threshold"
  x-axis ["Earlier firmware", "Current firmware"]
  y-axis "Milliseconds" 0 --> 6000
  bar [4000, 5000]
```

| What the chart is | What it is not |
|---|---|
| 8 style, 7 feature, 4 fix, 2 docs, 1 refactor, 1 chore | A personality score or an ownership percentage of the classroom hardware |
| 4000 ms became 5000 ms | A faster website or a faster API |

Formula for the delay change: `(5000 - 4000) / 4000 × 100 = 25%` longer stop delay. The quiet gap after the beep grew from 1 second to 2 seconds, which is a 100% longer gap. Both numbers come from constants, not from a timer in a lab report.

Commit share of this repository: `23 / 23 × 100 = 100%`. Say “of this Git history,” not “of the whole product team.”

---

## 3. What you can claim you did

Verified from commits:

- Packaged the prototype into a readable repository and a one-page site (`2a0736e`, `e6cf6f2`, `7b76f47`).
- Published it as a static site and fixed the sketch display on that host (`3d92479`, `2023d6e`).
- Fixed nav contrast on a dark hero (`6dc98bf`).
- Set the emergency stop to 5 seconds in firmware, simulation, site text, and docs (`26900f4`).
- Redrew the flowchart so it says 5 seconds and the arrows meet the diamond points (`8dffb13`).
- Removed the student ID and course from the public credits and restyled that section (`147e439`).
- Put distinct backgrounds on the two video cards (`147e439`).
- Replaced the cardboard prototype photo with the clean bench photo (`55ae081`).

Not verified, so do not claim:

- A measured drop in page load, memory, or CPU.
- A bug-ticket resolution rate.
- Test coverage.
- That you personally soldered or designed every original academic circuit unless you did, outside this Git record.

---

## 4. STAR stories

**Diagram disagreed with the code.** The firmware stop was already 5 seconds, but the picture on the site still said 4 seconds and the arrows did not touch the decision diamonds. I treated the PNG as part of the product, redrew it, and updated both the diagram folder and the file the website loads. Result: the public figure matches the constant `5000`. No speed change.

**The hosted page could not show the sketch reliably.** The commit that repaired Vercel asset paths also embedded the sketch in a script and kept a text-file fallback. Result: the code block does not depend on a single fragile fetch.

**Dark hero, unreadable menu.** One CSS commit changed nav contrast. Result: the menu stays readable on the hero. I did not restyle the whole site in that commit.

**The stop time itself.** I changed `STOP_THRESHOLD_MS` from 4000 to 5000 and updated every user-facing sentence that described the live behavior. Result: warning at 3 seconds, stop at 5 seconds. The old 4-second figure remains only where the docs are explicitly talking about the earlier AIM.

---

## 5. Skills grid

| Skill | Where you used it | Proof | Interview use |
|---|---|---|---|
| State machine | Four firmware states | Sketch `SystemState` | “One state, one output policy” |
| Non-blocking time | `millis` instead of a blocking wait | `handleDrowsiness` | “The loop keeps sampling” |
| Debounce | 50 ms | `SENSOR_DEBOUNCE_MS` | “Noise is not a blink” |
| Relay isolation | 9V motor off the GPIO | Wiring doc | “The pin switches a coil, not the motor current” |
| HTML/CSS/JS | One page, no framework | `website/` | “Right-sized for a static explanation” |
| Static hosting | Vercel, empty build | `vercel.json` | “The host serves files; it does not compile an app” |
| Consistency | Sketch, page, picture | `26900f4` then `8dffb13` | “A second artifact can lie after the code is fixed” |
| Git | Linear history on `main` | 23 commits | “I can show the hash” |
| Technical writing | README, docs, credits | Academic role plus doc commits | “The reader’s path is part of the product” |

You were exposed to Wokwi and highlight.js. You did not add a test framework. Say that gap before an interviewer does.

---

## 6. One hundred questions

Answers are short on purpose. If you need the file names, open Document A.

1. **What is the project?** A desk prototype that warns and then stops a hobby-motor wheel when an eye stays closed.
2. **Why does it exist?** To demonstrate drowsiness detection without claiming to be a real vehicle brake.
3. **Who uses it?** A demonstrator, a reviewer, and readers of the portfolio site.
4. **What problem does it point at?** Drivers who stop watching the road because they are asleep.
5. **What does it not do?** It does not steer, brake a car, or call for help.
6. **What is the sensor?** An infrared blink sensor on spectacles. Shut eye is documented as HIGH.
7. **Which board?** Arduino UNO.
8. **Which pins?** D2 sensor, D12 buzzer, D13 relay.
9. **Why a relay?** So the 9V motor current does not go through the Arduino pin.
10. **What is NC?** Normally closed: the motor path conducts until the relay is energized.
11. **When does the buzzer start?** At 3000 ms of stable closure.
12. **When does the wheel stop?** At 5000 ms.
13. **What happens if the eye opens?** Buzzer off, motor allowed, state returns to Normal, timer cleared.
14. **What are the state names?** Normal, Eye closed, Warning, Emergency stop.
15. **Why check 5 seconds before 3 seconds?** A long closure is also past 3 seconds. The stop check has to win.
16. **What is debounce?** Wait 50 ms before trusting a new sensor level.
17. **What is `millis`?** A running clock in milliseconds that does not freeze the program.
18. **Why avoid `delay` for this timing?** A blocking wait would stop reading the sensor.
19. **What is `RELAY_ACTIVE_LOW`?** A switch in the sketch if the module’s “on” level is inverted.
20. **What is the default relay assumption?** HIGH on D13 means stop.
21. **How do you debug the board?** Serial at 115200 when `SERIAL_DEBUG` is true.
22. **What does the website do?** Explains hardware, logic, safety, shows the sketch, and links videos.
23. **Is there a login?** No.
24. **Is there a database?** No.
25. **Is there an API in this repo?** No application API. The page links to GitHub and Google Drive.
26. **How is the site built?** It is not compiled. Vercel serves the `website` folder.
27. **How does the code block get its text?** From `window.FIRMWARE_SOURCE`, with a file fetch as backup.
28. **What does `app.js` change on scroll?** Nav style and the active section link.
29. **How does Copy work?** Clipboard API with the loaded sketch text.
30. **What is highlight.js?** A browser library that colors the sketch. It is loaded from a CDN.
31. **What is Wokwi here?** A simulator. A button replaces the eye sensor.
32. **Why is the simulation polarity different?** The button is pressed as LOW. The real sensor’s shut level is HIGH.
33. **Do the simulated thresholds match?** Yes. 3 seconds and 5 seconds.
34. **What is in the credits section now?** Name, documentation role, skill tags, and the four team names. No student ID.
35. **Why remove the student ID?** The public page was updated after university so it would read as a portfolio credit.
36. **Name the team.** Sudeep Dutta, Dipanwita Sen, Ankit Biswas, Pratik Maity.
37. **What was your documented classroom role?** Documentation.
38. **What does Git show?** Every commit in this repo is authored by Biswas, Ankit.
39. **How many commits?** 23.
40. **What percentage of commits is that?** 100% of this repository, which is a single-author history.
41. **Does 100% mean you invented the hardware alone?** No.
42. **Date range of commits?** 11 August 2026 through 3 December 2026.
43. **Were there pull requests?** None in this clone.
44. **Were there tickets?** None in the repo.
45. **How many fix-labeled commits?** 4 of 23, about 17%.
46. **How many feature-labeled commits?** 7 of 23, about 30%.
47. **How many style-labeled commits?** 8 of 23, about 35%.
48. **What did the 25% figure measure?** The stop constant grew from 4 seconds to 5 seconds.
49. **Did you reduce page load by a percentage?** No measurement exists. Do not invent one.
50. **Did you raise test coverage?** There is no test suite, so no.
51. **What bug left the diagram wrong?** The code changed to 5 seconds and the PNG still said 4 seconds.
52. **How did you fix that diagram?** Replaced the SVG and both PNG copies, and lined the arrows up with the diamond tips.
53. **What else did a fix commit repair?** Hosted sketch display, nav contrast, and missing diagram files in the repo view.
54. **Which fix was CSS-only?** The nav contrast commit.
55. **What is a state machine in one line?** A variable that names the current mode, plus rules for the next mode.
56. **What enters `handleDrowsiness`?** Whether the eye is closed, and the current time.
57. **What leaves it?** Pin writes and possibly a new state.
58. **What is a side effect?** Changing a pin or printing Serial, not only returning a value.
59. **What is active HIGH?** The device turns on when the pin is HIGH.
60. **What is isolation?** The motor’s power loop is separate from the logic pins.
61. **What voltage is the logic side?** 5 volts for the Arduino peripherals.
62. **What voltage is the motor?** 9 volts through the relay.
63. **What must you never do?** Power the hobby motor from an Arduino GPIO pin.
64. **What if the motor behavior is backwards?** Flip `RELAY_ACTIVE_LOW` and upload again.
65. **What is the safety copy on the site?** Prototype only. Not for a real braking system.
66. **Where are the videos?** Google Drive links. Playback depends on sharing permissions.
67. **What backgrounds do the video cards use?** One hardware banner and one diagram banner, with a dark fade so the titles stay readable.
68. **What photo is on the overview now?** The clean bench photo: spectacles, Arduino, relay, battery, wheel.
69. **What is firmware-source.js?** A JavaScript string of the sketch so the page can render it.
70. **Why is that file dangerous?** It can drift from the `.ino`.
71. **What did the folder refactor do?** Moved firmware, hardware, docs, and website into clear directories.
72. **What is in `docs/wiring.md`?** Pinout and the two power domains.
73. **What is in `docs/testing.md`?** Manual checks for 3 seconds, 5 seconds, and recovery.
74. **Is there CI?** No GitHub Actions workflow in the repo.
75. **How do you run the site locally?** Open the HTML file or serve the folder with any static server.
76. **How does the Arduino get new code?** Upload from the Arduino IDE. Deploying the website does not reprogram the board.
77. **What is a CDN?** Another site hosts highlight.js. The page loads it over the network.
78. **What is static hosting?** The server sends files as they are. It does not run your C++.
79. **What is a portfolio site?** A public explanation of work, not the control loop itself.
80. **What would you improve?** One generated sketch for the website and the simulator, plus a hardware-in-the-loop check or at least a unit test of the threshold comparisons.
81. **What edge case matters?** A blink shorter than 3 seconds must not alarm. Noise shorter than 50 ms must not reset the story.
82. **What if the sensor starts closed?** The timer starts once the stable reading says closed. Explain `setup` only if you have reread it.
83. **What is Serial used for?** State-change logs, not control.
84. **What is F() in the sketch?** Arduino stores those strings in flash. Mention it only as a memory detail, not as a feature you benchmarked.
85. **What is a flowchart diamond?** A decision. The vertical arrow should hit the top point.
86. **Why did arrow alignment matter?** A gap made the decision look disconnected from the previous step.
87. **What is Git author versus team credit?** Author is who the commit records. Team credit is who the report names.
88. **How do you avoid stealing credit?** Say the classroom role and the commit record separately.
89. **What soft skill does the doc role show?** Making a technical story readable.
90. **What soft skill does the diagram fix show?** Checking the artifact the user actually sees.
91. **What would a bad resume line look like?** “Improved performance by 40%” with no measurement.
92. **What is a good resume line?** “Changed the emergency-stop threshold from 4 s to 5 s and updated the public diagram that still showed 4 s.”
93. **Which languages did you touch?** Arduino C++, HTML, CSS, JavaScript, Markdown.
94. **Which framework did you not use?** React, Angular, Django, Spring. Do not list them as skills from this repo.
95. **What is Vercel in this project?** The host for the static site.
96. **What is the output directory?** `website`.
97. **What does an empty build command mean?** There is no compile step.
98. **How would you explain data flow?** Sensor level, debounce, elapsed milliseconds, state, two pins. No database.
99. **How would you test a change?** Upload, close the eye for just over 3 seconds, then just over 5 seconds, then open the eye. Repeat in Wokwi if you cannot use the spectacles.
100. **Why should someone take this work seriously?** You can explain the safety boundary, the timing rules, the electrical split, and the difference between a measured constant change and a made-up performance percentage.

Follow-ups an interviewer may add: “Show me the constant.” “What if the relay board is active low?” “Why isn’t this a car product?” “Who else was on the team?”

---

## 7. Resume text

### Short project blurb

Anti Sleep Alarm is an Arduino desk prototype and portfolio page. A spectacle-mounted sensor times eye closure, sounds a buzzer at 3 seconds, and opens a relay to stop a 9V hobby motor at 5 seconds. The public site documents the wiring, the sketch, and the safety limits.

### ATS lines you may use

- Implemented a four-state Arduino timing loop that warns at 3 seconds of eye closure and stops a relay-switched demonstration motor at 5 seconds.
- Raised the emergency-stop threshold from 4 seconds to 5 seconds (25% longer delay) and corrected the public flowchart that still showed 4 seconds.
- Published a static documentation site and fixed sketch loading on the host by embedding the source with a file fallback.
- Corrected navigation contrast on a dark hero in a single stylesheet change.
- Reorganized firmware, hardware notes, simulation, and the website into separate folders.
- Rewrote the public credits so they describe the documentation role and the team without a student ID.
- Replaced the prototype photograph and added separate backgrounds for the working-video and explanation-video cards.

### Do not print these

- Any percentage about speed, errors per day, or test coverage.
- “Sole inventor of the academic robot” without the team sentence.
- Student ID numbers.

### Spoken version

I took a classroom drowsiness demo and made the public explanation match the hardware rules. The behavior I stand behind is simple: beep at three seconds, stop the wheel at five. When the diagram lagged the code, I fixed the picture people actually see. I can also show a Git history where the hosting and contrast bugs are separate commits. I will not quote a performance percentage I never measured.

### LinkedIn

Documented and published an Arduino drowsiness-detection prototype: infrared eye sensor, buzzer warning at 3 seconds, relay stop of a demonstration motor at 5 seconds, and a static site that explains the wiring and limits. Updated the stop timing, the flowchart, the credits, and the photos so the public page matches the sketch.

---

## 8. Seven-day revision

| Day | Goal | Read | Check yourself |
|---|---|---|---|
| 1 | Purpose and words | Document A sections 1–3 | Explain warning versus stop without notes |
| 2 | Stack | Document A section 4 | Name what is absent: database, API, tests |
| 3 | Architecture | Document A section 5 and the sequence diagram | Draw sensor to pins from memory |
| 4 | Modules | Document A section 3 | List website sections and the simulation difference |
| 5 | Code | Document A sections 7–8 | Say why the 5-second check comes first |
| 6 | Your commits | Document A sections 11–13 and this file’s charts | Recalculate 25% on paper |
| 7 | Interview | Questions 1–25 aloud, then any you hesitate on | Record a 2-minute answer |

---

## 9. Thirty-minute cheat sheet

- Prototype, not a car product.
- D2 sensor HIGH when shut, D12 buzzer, D13 relay, 9V motor on COM/NC.
- 3 s beep, 5 s stop, eye open resets.
- Debounce 50 ms. `millis`, not a blocking delay, for the main timing.
- Website is static HTML/CSS/JS on Vercel. No login, no database, no app API.
- Simulation button is electrically opposite the real sensor.
- Git: 23/23 commits, one author, 11 Aug 2026–3 Dec 2026.
- Classroom role: documentation, on a four-person team.
- Only solid percentage: stop delay +25% (4 s to 5 s). Diagram fix is correctness, not speed.
- Four fix commits: contrast, hosted sketch, missing diagrams, flowchart.
- Improvement you would still make: one sketch source and a real test of the comparisons.

**Last-minute paragraph.** It is a spectacle sensor and an Arduino that beeps at three seconds and drops a hobby-motor wheel at five seconds through a relay. I can walk the states, the two power supplies, and the reset. The site is a static explanation I helped publish and correct. The only percentage I calculate is the threshold change from four seconds to five, and I do not pretend that is a performance benchmark.

---

## 10. Self-check

Answer without the repo. If you cannot, reread Document A before you claim it.

| Level | Question | A good answer includes |
|---|---|---|
| Beginner | What stops the wheel? | Relay opens the 9V path at 5 seconds |
| Beginner | What is the warning? | Buzzer at 3 seconds, wheel still allowed |
| Intermediate | Why two power domains? | Logic pins must not carry motor current |
| Intermediate | Why can copies of the sketch disagree? | Website embeds a second copy |
| Advanced | Why is 100% of commits not 100% of the invention? | Single-author Git history versus a four-person report |
| Advanced | Which impact numbers are illegal to invent? | Load time, error rate, coverage, ticket closure |

You do not get an “understanding score” from this file. The checklist is the test.
