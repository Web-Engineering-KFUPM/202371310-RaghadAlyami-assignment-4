# Technical Documentation – Assignment 4

**Student:** Raghad Alyami (202371310)
**Course:** SWE363 – Web Engineering
**Assignment:** Assignment 4 – Personal Web Application
**Live website:** https://raghadalyami-portfolio.netlify.app/
**Repository:** https://github.com/Web-Engineering-KFUPM/202371310-RaghadAlyami-assignment-4

## 1. Project Overview

This project is the final version of my personal portfolio website. Each assignment built on the previous one:

| Assignment | Main additions |
|---|---|
| 1 | Basic portfolio and time-based greeting |
| 2 | Expandable project cards and Quote of the Moment (DummyJSON API) |
| 3 | GitHub profile card, step-by-step form validation, light/dark theme, performance and accessibility optimization |
| 4 | **Wasm interactive demo**, **FPGA pedestrian crossing simulation**, and **public deployment on Netlify** |

The goal of Assignment 4 was to make the portfolio complete, polished, and publicly available, and to add something creative. Instead of adding unrelated features, I made my two existing projects interactive so visitors can *try* them, not only read about them:

1. **Wasm demo**: a simplified, working version of three screens from my Figma mobile app design.
2. **FPGA simulation**: a browser version of the pedestrian crossing logic from my FPGA hardware project.

## 2. Architecture

The website is a **static single-page application**. All logic runs in the visitor's browser. There is no backend, database, or build step.

- **Netlify** only serves the files (`index.html`, `styles.css`, `script.js`, images) over HTTPS.
- **GitHub** and **DummyJSON** provide live data through `fetch()`.
- **localStorage** keeps one value: the chosen theme.
- The **Wasm** and **FPGA** demos need no network. Their data and state are kept in JavaScript variables in memory.

## 3. File Organization and Responsibilities

| File | Responsibility |
|---|---|
| `index.html` | Page structure: header with navigation and theme button, About Me, GitHub, Projects (both demos are inside the project cards), Quote, Contact, footer. A small script in `<head>` applies the saved theme early. |
| `css/styles.css` | Theme variables (light and dark), layout, card / quote / GitHub styles, and **scoped** styles for `.wasm-demo` and `.fpga-demo` |
| `js/script.js` | Eight parts, in order: greeting, contact form, project cards, quote API, GitHub API, theme, **Wasm demo**, **FPGA simulation** |
| `assets/images/` | `Wasm.webp` (≈55 KB) and `pedestrian-light.webp` (≈51 KB) |
| `docs/` | This document and the AI usage report |
| `presentation/` | Slides (PDF) and demo video |
| `.gitignore` | Excludes OS/editor files, environment files, and the local `ai-evidence/` folder |

The greeting and contact form functions are at the top of `script.js`. The other six parts each start with a heading comment (for example `// ----- Wasm Interactive Demo -----`). The new code uses its own name prefixes (`wasm…`, `fpga…`), so it does not conflict with the older code.

## 4. Technologies and Web Engineering Concepts

| Technology / concept | Where it is used |
|---|---|
| Semantic HTML5 | `header`, `nav`, `main`, `section`, `article`, `figure`, real `<button>` and `<label>` elements |
| CSS Grid / Flexbox | Project grid, Wasm professional list, FPGA signal layout and controls |
| CSS custom properties | Light/dark theme; separate scoped variables for each demo |
| DOM manipulation | Creating professional cards, updating lights, labels, and countdown |
| Event listeners and delegation | Project cards and Wasm **Choose** buttons |
| Array methods | `filter()`, `find()`, `forEach()`, `every()` |
| Asynchronous JavaScript | `fetch` + `async`/`await` for APIs; `setTimeout` / `setInterval` for the FPGA timing |
| Finite-state machine | FPGA simulation |
| Web Storage API | Theme persistence |
| Static hosting | Netlify |

## 5. Existing Assignment 3 Functionality

These features are unchanged from Assignment 3. They were retested after the new demos were added (section 14).

- **Greeting:** `showGreeting()` uses `getHours()` to choose good morning / afternoon / evening.
- **Contact form:** `checkMessage()` checks, in order, empty fields (after `trim()`), name ≥ 2 characters, email pattern `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, and message ≥ 10 characters. Each failed rule shows one message and stops with `return`. The form has `novalidate` so my messages are shown instead of the browser's popups. It does not send anything.
- **Expandable cards:** one click listener on `.project-container` (event delegation) finds the clicked `.toggle-btn` with `closest()`. `setCardState()` updates `aria-expanded`, the label, the `open` class, and `panel.inert`, so closed content cannot be reached with Tab. The animation uses `grid-template-rows: 0fr → 1fr`.
- **Quote of the Moment** and **GitHub card:** see section 10.
- **Light / dark theme:** see section 8.

## 6. Wasm Interactive Demonstration

### 6.1 Purpose

Wasm was my Figma mobile app design that connects small business owners with creative professionals. I did not recreate the whole app. I chose three screens that show the main idea: **Start Service → Professionals → Orders Status**. The colors follow the prototype (maroon `#701e18`, dark teal `#0b4151`).

### 6.2 Data

The demo uses a fixed array of five sample profiles:

```js
const wasmProfessionals = [
    { id: 1, name: "Osamah Yousuf", service: "logo", rating: 4.25, price: 960, skill: "Brand identity design" },
    // ... 4 more (3 × logo, 1 × web, 1 × content)
];
```

The `service` values match the `value` attributes of the `<select>` options (`logo`, `web`, `content`). This is what makes filtering possible. These profiles are demonstration data inspired by the prototype, not real professionals or offers.

### 6.3 Flow

```
Choose service ─► Find Professionals ─► findWasmProfessionals()
                                          ├─ no service  → "Please select a service first."
                                          └─ filter() → forEach() → professional cards
Choose ─► (delegated click) ─► createWasmOrder(id) ─► order summary
Start Another Order ─► resetWasmDemo()
```

### 6.4 Filtering and dynamic rendering: `findWasmProfessionals()`

1. Reads `wasmService.value`.
2. Clears the old list, message, and order, and hides both result sections. This way, clicking the button twice never duplicates cards.
3. If the value is `""` (the placeholder option), shows a message and stops.
4. Uses `filter()` to keep only profiles whose `service` matches.
5. If the result is empty, shows "No professionals are available for this service." This cannot happen with the current data, but protects the code if the data changes.
6. Uses `forEach()` to build one card per profile with `createElement("div")`, `classList.add("wasm-professional")`, `innerHTML`, and `appendChild()`.
7. Each **Choose** button stores the profile's ID in `data-id="${professional.id}"`.

`innerHTML` is acceptable here because the inserted values come from my own fixed array, not from the visitor (see section 12).

### 6.5 Order selection: `createWasmOrder(professionalId)`

- `find()` returns the first profile with the matching `id`. If none is found, the function stops.
- The readable service name comes from the selected option: `wasmService.options[wasmService.selectedIndex].textContent` (for example "Logo Design" instead of `logo`).
- The optional details are cleaned with `trim()`.
- A sample order ID is built with `"WASM-" + Date.now().toString().slice(-6)`, the last six digits of the current time in milliseconds. It looks realistic, but it is **not guaranteed to be unique**, which is fine for a demo.
- Progress is fixed at `0` because a new order has not started. It is shown both as text and with a `<progress>` element.
- The summary is built with `innerHTML` and contains an empty `<p id="wasm-order-details">`. The visitor's text is then added separately with `textContent`:

```js
document.getElementById("wasm-order-details").textContent =
    "Details: " + (serviceDetails || "No details provided.");
```

  If the trimmed text is empty (`""` is falsy), the `||` fallback shows "No details provided.".
- Finally, the professionals list is hidden and the order section is shown.

### 6.6 Event handling

| Listener | Purpose |
|---|---|
| `wasmSearchBtn` click | Runs `findWasmProfessionals()` |
| `wasmProfessionalList` click | **Event delegation** for the Choose buttons (section 9) |
| `wasmService` change | Clears old results, so a list for one service is never shown under another service |
| `wasmResetBtn` click | Runs `resetWasmDemo()` |

### 6.7 Reset: `resetWasmDemo()`

Sets the select and textarea back to empty, clears the message, generated cards, and order summary, and hides both result sections. The demo returns to the same state as on page load.

## 7. FPGA Pedestrian Crossing Simulation

### 7.1 Purpose

My original project was a pedestrian crossing signal built with Verilog on an FPGA board. In Assignment 4, I wrote a JavaScript simulation of the same idea so visitors can see the logic working. It is **inspired by** the hardware project. It is not a line-by-line copy of the Verilog code and must not be used to control real signals.

### 7.2 Finite-state machine

The simulation is always in exactly one of five states, stored in `fpgaState`. A request moves it through the states in order, and **Reset** returns it to `idle` from any state:

| State | Vehicles | Pedestrians | Request button | Duration |
|---|---|---|---|---|
| `idle` | Green ("Go") | Red ("Wait") | Enabled | Until requested |
| `yellow` | Yellow ("Prepare to stop") | Red | Disabled | 2 s |
| `all-red` | Red ("Stop") | Red | Disabled | 1 s |
| `crossing` | Red | Green ("Walk") + countdown | Disabled | 5 s |
| `finishing` | Red | Red | Disabled | 1 s |

One full cycle takes about **9 seconds** (2 + 1 + 5 + 1). The all-red states before and after crossing mean vehicles and pedestrians are never green at the same time in this sequence.

### 7.3 Functions

**`setFpgaLights(carColor, pedColor)`**: removes the `active` class from all five lights, then adds it to the correct vehicle and pedestrian light and updates the text labels. The CSS `.active` rules give the light its bright color and glow. Clearing all lights first means two lights can never stay on together by mistake. The text labels also mean the state is not shown by color alone.

**`setFpgaState(state)`**: the central function. It saves the new state, hides the countdown panel by default, and uses a `switch` to set the lights, the status message, and (in `idle` and `yellow`) the request button. The button is disabled in `yellow` and simply stays disabled until `idle` enables it again. Because every state change goes through this one function, the screen always matches `fpgaState`.

**`requestFpgaCrossing()`**: starts the sequence with nested timeouts (shortened here; the full version is in `script.js`):

```js
if (fpgaState !== "idle") return;        // ignore requests during a cycle
setFpgaState("yellow");
fpgaTimeoutId = setTimeout(() => {
    setFpgaState("all-red");
    fpgaTimeoutId = setTimeout(() => {
        fpgaTimeoutId = null;
        startFpgaCountdown();
    }, 1000);
}, 2000);
```

The timer ID is always saved in `fpgaTimeoutId`, so reset can cancel whichever timer is waiting.

**`startFpgaCountdown()`**: enters `crossing`, sets `fpgaRemainingTime` to `FPGA_CROSSING_TIME` (5), and starts `setInterval()` once per second. Each tick decreases the time and updates the number and the `<progress>` bar. When the time reaches 0, it calls `clearInterval()`, switches to `finishing`, and uses one more `setTimeout()` to return to `idle` after 1 second.

**`resetFpgaSimulation()`**: calls `clearTimeout(fpgaTimeoutId)` and `clearInterval(fpgaIntervalId)`, sets both IDs to `null`, resets the countdown display to 5, and calls `setFpgaState("idle")`. Without cancelling the timers, an old timeout could still fire after reset and change the lights unexpectedly.

### 7.4 Preventing overlapping cycles

There are two protections:

1. The **Request Crossing** button is disabled from `yellow` until the cycle returns to `idle`.
2. `requestFpgaCrossing()` also checks `fpgaState !== "idle"` and returns early. So even if the function were called another way, two cycles could not run at once and create competing timers.

### 7.5 Initialization

At the end of the script, the buttons are connected and the simulation is initialized:

```js
fpgaRequestBtn.addEventListener("click", requestFpgaCrossing);
fpgaResetBtn.addEventListener("click", resetFpgaSimulation);
setFpgaState("idle");
```

During development, I left these lines out by mistake and none of the buttons worked, even though the state-machine functions were correct. This showed me that a function does nothing until it is connected to an event (see the AI usage report).

## 8. State Management

| State | Where it is stored | Lifetime |
|---|---|---|
| Theme (`"light"` / `"dark"`) | `data-theme` on `<html>` + `localStorage` key `theme` | Kept between visits |
| Card open/closed | `aria-expanded` on each toggle button | Current page only |
| Quote / GitHub view | `hidden` on the loading / success / error boxes (`showState`, `showGitHubState`) | Current page only |
| Last quote ID | `lastQuoteId` variable | Current page only |
| Wasm demo | The select/textarea values and the `hidden` result sections | Current page only (refresh resets it) |
| FPGA simulation | `fpgaState`, `fpgaTimeoutId`, `fpgaIntervalId`, `fpgaRemainingTime` | Current page only |

**Theme:** a script in `<head>` runs before the page is drawn. It uses the saved theme if there is one, and otherwise follows `prefers-color-scheme`, so dark-mode visitors never see a white flash. In `script.js`, `applyTheme()` sets `data-theme` and the button label, and each click saves the new value. All `localStorage` access is inside `try/catch`.

## 9. Event Handling and Event Delegation

Most buttons have a direct listener. Two places use **event delegation**, where one listener on a parent element handles clicks on its children:

| Parent element | Children | Why delegation |
|---|---|---|
| `.project-container` | Every `.toggle-btn` | One listener for all cards |
| `#wasm-professionals` | Every **Choose** button | The buttons are created **after** the page loads, so they cannot get listeners in advance |

```js
wasmProfessionalList.addEventListener("click", function (event) {
    const button = event.target.closest("button[data-id]");
    if (!button) return;                          // click was not on a Choose button
    const professionalId = Number(button.dataset.id);
    createWasmOrder(professionalId);
});
```

- `closest()` finds the button even if the click lands on text inside it.
- `dataset.id` is always a **string** (`"2"`), while the IDs in the array are **numbers** (`2`). `Number()` converts it, because `find()` uses strict equality (`===`) and `"2" === 2` is `false`.
- The list is cleared with `innerHTML = ""` before every search, but the listener is on the parent, so it keeps working for every new set of cards.

## 10. API Integration

| | GitHub profile card | Quote of the Moment |
|---|---|---|
| Endpoint | `GET https://api.github.com/users/Raghad25B` | `GET https://dummyjson.com/quotes/random` |
| Fields used | `login`, `name`, `bio`, `avatar_url`, `html_url`, `public_repos`, `created_at` | `id`, `quote`, `author` |
| API key | None | None |
| Function | `loadGitHubProfile()` | `loadQuote()` |

Both functions follow the same pattern:

```
show loading → start 8 s timeout (AbortController)
try:     fetch → if !response.ok throw "HTTP <status>" → response.json()
         → check the expected fields → fill the page with textContent → show success
catch:   console.error → friendly message → show error + Try again
finally: clearTimeout
```

- **GitHub:** missing `name` or `bio` uses a fallback (`user.login`, "No bio yet."). The info pills are rebuilt with `replaceChildren()` and `createElement("li")`, so **Try again** never duplicates them. The avatar is requested at 176 px (`&s=176`).
- **Quote:** up to two requests are made to avoid showing the same quote twice in a row. The button is disabled while loading.

## 11. Error Handling

| Situation | Handling |
|---|---|
| Offline | `navigator.onLine` is `false` → "You seem to be offline…" |
| Slow API (> 8 s) | `AbortController` cancels it → "…took too long to respond…" |
| HTTP 404 / 403 (GitHub) | "profile could not be found" / "request limit was reached (60 per hour)" |
| Unexpected response | Field check throws → general friendly message |
| Invalid form input | One clear message per rule; nothing is "sent" |
| Wasm: no service selected | "Please select a service first." |
| Wasm: no matches | "No professionals are available for this service." |
| Wasm: invalid ID | `createWasmOrder()` stops if `find()` returns `undefined` |
| FPGA: repeated requests | Disabled button + `fpgaState` check |
| FPGA: reset mid-cycle | All timers are cancelled before returning to `idle` |
| localStorage blocked | `try/catch`; the theme still switches but is not remembered |
| Mistyped panel ID (cards) | `setCardState()` returns early |

The only console output is `console.error` in the two API `catch` blocks, which is intentional. The temporary debug logs used during Wasm testing were removed.

## 12. Security Considerations

- **Visitor text is never inserted as HTML.** The Wasm details and all API text are shown with `textContent`. I tested this by typing HTML-like text (for example `<b>test</b>`): it appears as plain text and is not rendered.
- `innerHTML` is only used with **my own fixed data** (the profiles array, the option labels, a number-based order ID, and the progress value), and to clear containers (`innerHTML = ""`).
- The Wasm textarea has `maxlength="300"`.
- Neither API needs a key, so no secret is in the front-end code.
- External links use `target="_blank"` with `rel="noopener"`.
- No personal data is stored. The contact form and the Wasm demo do not send or save anything.

## 13. Responsive Design and Accessibility

**Responsive design**
- The project grid uses `repeat(auto-fit, minmax(300px, 1fr))`, so the cards sit side by side on desktop and stack on phones.
- Wasm professionals are a one-column grid inside the card. The select, textarea, and buttons fill the card width.
- FPGA signals use a two-column grid (`minmax(0, 1fr)`, which prevents overflow), and the controls use `flex-wrap` with `flex: 1 1 120px`, so the buttons wrap on narrow screens.

**Accessibility**
- All controls are real `<button>`, `<select>`, and `<textarea>` elements with `<label>`s.
- Status messages are announced: `role="status"` on the Wasm feedback and the FPGA status panel, `aria-live="polite"` on the Wasm order summary and the API sections, and `role="alert"` on API errors.
- The progress bars have `aria-label`s.
- FPGA lights also have text labels (Go / Stop / Walk / Wait), so color is not the only signal.
- The demos are inside the expandable cards, which use `inert` when closed, so keyboard users don't tab into hidden demo controls.
- Each demo has its own dark-theme variables (`[data-theme="dark"] .wasm-demo`, `[data-theme="dark"] .fpga-demo`) so the text stays readable.
- `prefers-reduced-motion` turns off animations.

## 14. Testing Methodology and Results

### 14.1 Method

All testing was **manual** in the browser with DevTools: the Console for errors, device mode for screen sizes, Application → Local Storage for the theme, and the Network tab (Offline / slow) for the API error states. Each new feature was tested on its own, then a full regression test was done before deployment. There are no automated tests.

Tested in: Google Chrome and Microsoft Edge.

### 14.2 Wasm demo

| # | Test | Expected result | Result |
|---|---|---|---|
| W1 | Page load | Professionals and order sections hidden | Pass |
| W2 | Find Professionals with no service | "Please select a service first." | Pass |
| W3 | Logo Design | 3 professionals | Pass |
| W4 | Web Design | 1 professional (Mohammad Ali) | Pass |
| W5 | Content Writing | 1 professional (Elaf Alharbi) | Pass |
| W6 | Choose a professional | Correct name, service, price, order ID, 0% | Pass |
| W7 | Details entered | Details shown in the order | Pass |
| W8 | Details empty or only spaces | "Details: No details provided." | Pass |
| W9 | HTML-like text in details | Shown as plain text | Pass |
| W10 | Change service after a search | Old results cleared | Pass |
| W11 | Start Another Order | Demo returns to its starting state | Pass |
| W12 | Light / dark mode, phone / tablet / desktop | Readable, nothing clipped | Pass |

### 14.3 FPGA simulation

| # | Test | Expected result | Result |
|---|---|---|---|
| F1 | Page load | Vehicles green, pedestrians red, button enabled | Pass |
| F2 | Request Crossing | Yellow, button disabled | Pass |
| F3 | After 2 s | All red | Pass |
| F4 | After 1 more s | Pedestrians green, countdown 5 visible | Pass |
| F5 | During crossing | Number and progress bar decrease each second | Pass |
| F6 | Countdown ends | All red ("Crossing completed…"), countdown hidden | Pass |
| F7 | After 1 more s | Back to idle, button enabled | Pass |
| F8 | Click Request during a cycle | Ignored | Pass |
| F9 | Reset during yellow | Idle; the old timer does not fire later | Pass |
| F10 | Reset during countdown | Idle; countdown stops and resets to 5 | Pass |
| F11 | Several cycles in a row | Each cycle works the same | Pass |
| F12 | Light / dark mode, phone / tablet / desktop | Readable, nothing clipped | Pass |

### 14.4 Regression and general

| # | Test | Result |
|---|---|---|
| R1 | Navigation links and greeting | Pass |
| R2 | GitHub card: load, error, Try again | Pass |
| R3 | Quote: load, New quote, error, Try again | Pass |
| R4 | Contact form: all validation rules and valid submit | Pass |
| R5 | Show/Hide details, Expand all / Collapse all | Pass |
| R6 | Theme toggle and persistence after refresh | Pass |
| R7 | ≈375 px, ≈768 px, ≈1440 px: no horizontal scrolling | Pass |
| R8 | No JavaScript errors in the Console | Pass |
| R9 | Live Netlify site shows both demos | Pass |
| R10 | Lighthouse in light and dark mode (section 15.1) | 100 in all four categories |

### 14.5 Issues found during testing

- **FPGA buttons did nothing:** the event listeners and `setFpgaState("idle")` were missing. I added them and retested (section 7.5).
- **Wasm empty-details test** did not behave as expected at first. I checked the `trim()` and fallback logic, removed extra whitespace from the textarea markup, and logged the raw value, trimmed value, and length while testing. After the fix, the test passed and I removed the temporary logs.
- **Known behaviour:** the countdown reaches 0 internally, but the panel is hidden as soon as `finishing` starts, so the visitor may not see "0".

## 15. Performance Optimization

From Assignment 3 (kept):
- WebP images (≈555 KB → ≈106 KB in total), `loading="lazy"`, and `width`/`height` attributes
- 176 px GitHub avatar instead of 460 px
- Inline SVG favicon (no extra request, no 404), meta description

For Assignment 4:
- Both demos are plain JavaScript and CSS: no libraries, no new images, and no network requests.
- The demo styles reuse CSS variables and are scoped to `.wasm-demo` and `.fpga-demo`.
- Timers only run during an FPGA cycle and are always cleared.

### 15.1 Lighthouse results (Assignment 4)

I reran Lighthouse 13.5.0 in Chrome DevTools on 28 Nov 2026 after both demos were added. The page was served locally with VS Code Live Server (`http://127.0.0.1:5500/index.html`) using the **desktop** mode.

| Theme | Performance | Accessibility | Best Practices | SEO | FCP | LCP | TBT | CLS |
|---|---|---|---|---|---|---|---|---|
| Light | 100 | 100 | 100 | 100 | 0.3 s | 0.6 s | 0 ms | 0 |
| Dark | 100 | 100 | 100 | 100 | 0.3 s | 0.3 s | 0 ms | 0 |

Adding the two demos did not lower any score. Lighthouse still suggests that `styles.css` and `script.js` are render-blocking (estimated saving about 70 ms). I left this as it is because the scores are already 100.

## 16. Netlify Deployment Process

1. My first Assignment 4 repository in the course organization was **private**, and organization members cannot change repository visibility.
2. I created a **public** repository in my personal account, added it as an extra Git remote, pushed my files and commit history, and **transferred** it to the Web-Engineering-KFUPM organization under a different name: `202371310-RaghadAlyami-assignment-4`. This public repository is my submission.
3. After the transfer, I did not have permission to set up GitHub Pages, so I used **Netlify**, which the assignment allows.
4. I made a deployment folder with only the website files:
   ```
   Assignment4-deployment/
   ├── index.html
   ├── css/styles.css
   ├── js/script.js
   └── assets/images/ (Wasm.webp, pedestrian-light.webp)
   ```
5. I uploaded it with **Netlify Drop** (drag and drop).
6. I opened https://raghadalyami-portfolio.netlify.app/ and checked that the page and both demos work.

**Updating the site:** deployment is manual. It is not connected to GitHub and there is no CI/CD. After any change to HTML, CSS, JavaScript, or images, I upload the updated folder to the same Netlify project. Changes to documentation or the presentation do not need a new deployment.

Because all paths are relative (`css/styles.css`, `js/script.js`, `assets/images/...`), the same files work locally and on Netlify.

## 17. Technical Limitations

- No backend: the contact form does not send messages, and the Wasm demo has no real professionals, orders, payments, accounts, or saved data.
- Wasm order progress always stays at 0%, and the order ID is not guaranteed to be unique.
- The FPGA simulation is not a verified copy of my Verilog design. Browser timers are also not exactly precise, so the timing is approximate.
- The countdown may not visibly show 0 before it is hidden.
- The GitHub card and quote need an internet connection. GitHub allows 60 unauthenticated requests per hour.
- Deployment is manual, so the live site and the repository can differ if I forget to re-upload.
- Testing was manual only.

## 18. Future Improvements

- Connect the contact form to an email service.
- Add a small backend so Wasm orders can be saved and their progress updated.
- Let visitors change the crossing time in the FPGA simulation, and show a short explanation for each state.
- Connect Netlify to the GitHub repository for automatic deployment.
- Add automated tests for the validation and state logic.

## References

- Course slides: HTML, CSS, JavaScript chapters
- MDN Web Docs: [Array.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter), [Array.find()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find), [textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent), [Event bubbling and delegation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Event_bubbling), [setTimeout()](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout), [setInterval()](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval)
- [GitHub REST API](https://docs.github.com/en/rest)
- [DummyJSON Quotes API](https://dummyjson.com/docs/quotes)
- [Netlify Drop](https://docs.netlify.com/start/quickstarts/netlify-drop-quickstart/)
- [Transferring a GitHub repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
- ChatGPT (GPT-6.2) and Claude (Claude Opus 5.5): see [`ai-usage-report.md`](ai-usage-report.md)