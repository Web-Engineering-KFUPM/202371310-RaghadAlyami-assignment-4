# 202371310-RaghadAlyami-assignment-4

Personal portfolio web application for **SWE363 – Web Engineering, Assignment 4 (Personal Web Application)**.
This is the final version of my portfolio. It builds on my [Assignment 3 portfolio](https://github.com/Web-Engineering-KFUPM/202371310-RaghadAlyami-Assignment3) and adds two interactive demonstrations based on my own past projects.

**Live website:** https://raghadalyami-portfolio.netlify.app/
**Repository:** https://github.com/Web-Engineering-KFUPM/202371310-RaghadAlyami-assignment-4

## Project Description

A responsive single-page portfolio that introduces me, shows my live GitHub profile, presents my projects, shows a quote from a public API, and includes a validated demonstration contact form. Visitors can switch between a light and a dark theme, and the site remembers their choice.

In Assignment 4, my two project cards became interactive. Visitors can now try a simplified version of my **Wasm** app design and run a simulation of my **FPGA pedestrian crossing** project directly in the browser.

It is a static website built with HTML, CSS, and vanilla JavaScript. There are no frameworks, libraries, backend, or build tools.

## Project Objectives

- Deliver a complete, polished, and responsive portfolio that is publicly deployed.
- Show my projects in an interactive way instead of only describing them.
- Keep all features from Assignments 1–3 working after the new additions.
- Keep the code clean, commented, and easy to run locally without any installation.

## What's New in Assignment 4

| Area | Assignment 3 | Assignment 4 |
|---|---|---|
| Wasm project card | Image, summary, tools, and description | Plus an **interactive service-ordering demo**: choose a service, see matching professionals, choose one, and get a sample order summary |
| FPGA project card | Image, summary, tools, and description | Plus an **interactive pedestrian crossing simulation** with five states, automatic timing, a countdown, and reset |
| Deployment | Run locally | **Live on Netlify** |

Everything else is inherited from Assignment 3 and was retested after the new features were added.

## Features

### New in Assignment 4

- **Wasm interactive demo**: inside the Wasm project card. It is based on three screens from my original Figma design (Start Service, Professionals, Orders Status).
  - Choose **Logo Design**, **Web Design**, or **Content Writing**, and optionally describe what you need (up to 300 characters)
  - **Find Professionals** shows matching sample profiles with rating, skill, and price
  - **Choose** creates a sample order with an order ID, price, your details, and 0% progress
  - **Start Another Order** resets the demo
  - The profiles are sample data for demonstration only. No real orders or payments are processed.
- **FPGA pedestrian crossing simulation**: inside the FPGA project card.
  - Vehicle and pedestrian signals with text labels (Go / Prepare to stop / Stop, Walk / Wait)
  - **Request Crossing** runs the cycle automatically: yellow (2 s) → all red (1 s) → pedestrians walk with a 5-second countdown and progress bar → all red (1 s) → back to normal traffic
  - Extra requests are ignored while a cycle is running
  - **Reset** stops the cycle at any point and returns to normal traffic
  - It is an educational simulation inspired by my Verilog/FPGA project. It is not a copy of the hardware design and not a real traffic controller.

### Inherited from Assignments 1–3

- **Time-based greeting**: good morning / afternoon / evening based on the visitor's clock.
- **GitHub profile card**: avatar, name, bio, number of public repositories, and join date from the GitHub REST API, with loading, error, and **Try again** states.
- **Expandable project cards**: **Show details / Hide details** on each card and **Expand all / Collapse all**, with animation and keyboard accessibility.
- **Quote of the Moment**: a random quote from the DummyJSON API, with loading, error, and **Try again** states.
- **Contact form validation**: step-by-step checks for empty fields, name length, email format, and message length. This is a demonstration form, so messages are **not** sent or stored.
- **Light / dark theme**: saved in `localStorage`, restored on the next visit, and following the device setting on a first visit.
- **Responsive and accessible layout**: works on phone, tablet, and desktop, with real buttons, focus outlines, and announced status messages.

## Technologies

- HTML5
- CSS3 (Grid, Flexbox, custom properties for theming, transitions, media queries)
- Vanilla JavaScript (DOM manipulation, event listeners, event delegation, array methods, `setTimeout` / `setInterval`, `fetch`, `async`/`await`, `AbortController`, `localStorage`)
- [GitHub REST API](https://docs.github.com/en/rest/users/users) (free, no API key)
- [DummyJSON Quotes API](https://dummyjson.com/docs/quotes) (free, no API key)
- Netlify (static hosting)
- Git and GitHub

## Folder Structure

```
202371310-RaghadAlyami-assignment-4/
├── README.md
├── index.html                  # page structure, both demos, early theme script
├── css/
│   └── styles.css              # theme variables, layout, Wasm and FPGA demo styles
├── js/
│   └── script.js               # greeting, form, cards, quote, GitHub, theme, Wasm demo, FPGA simulation
├── assets/
│   └── images/                 # optimized WebP project images
├── docs/
│   ├── ai-usage-report.md      # detailed AI usage report and declaration
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
```

## Setup: Run Locally

No installation, `npm install`, or build step is needed.

1. **Get the code**, either:
   - Clone it:
     ```
     git clone https://github.com/Web-Engineering-KFUPM/202371310-RaghadAlyami-assignment-4.git
     ```
   - or on GitHub select **Code → Download ZIP** and extract it.
2. **Open the project folder** (`202371310-RaghadAlyami-assignment-4`).
3. **Open `index.html`** in a modern browser such as Chrome or Edge by double-clicking it, or open the folder in VS Code, right-click `index.html`, and choose **Open with Live Server** (Live Server extension).
4. **Stay online**: the GitHub card and Quote of the Moment need an internet connection. The two demos, the form, and the theme work offline.

### Troubleshooting

| Problem | What to do |
|---|---|
| The GitHub card or quote shows an error | Check your internet connection and select **Try again**. GitHub allows 60 requests per hour without login, so after many reloads wait a while and try again. |
| The theme is not remembered after refresh | Some private/incognito modes block `localStorage`. The theme still switches, it just isn't saved. |
| The demos are not visible | They are inside the project cards. Select **Show details** or **Expand all** first. |
| Changes I made locally don't appear on the live site | The live site is deployed manually (see [Deployment](#deployment)). Open `index.html` locally to see local changes. |

## User Guide

1. **Open the portfolio** at https://raghadalyami-portfolio.netlify.app/ or locally. Use the navigation bar to jump to **About Me**, **GitHub**, **Projects**, **Quote**, or **Contact**.
2. **Switch the theme:** select **🌙 Dark mode** / **☀️ Light mode** in the header. Your choice is remembered next time.
3. **View GitHub information:** the profile card loads automatically. If it fails, read the message and select **Try again**.
4. **Expand project cards:** select **Show details** on a card, or **Expand all** to open both cards. The demos are inside the opened cards.
5. **Use the Wasm demo** (Wasm card):
   1. Choose a service from **Choose a Service**.
   2. Optionally type your idea in **Service Details**.
   3. Select **Find Professionals**. If no service is selected, the demo asks you to choose one first.
   4. Select **Choose** on a professional to see the sample order.
   5. Select **Start Another Order** to start again. Changing the service also clears old results.
6. **Use the FPGA demo** (FPGA Pedestrian Light card):
   1. At the start, vehicles have green and pedestrians have red.
   2. Select **Request Crossing** and watch the signals change by themselves.
   3. While pedestrians have green, the countdown and progress bar show the time left.
   4. After about nine seconds, normal traffic returns and you can request again.
   5. Select **Reset** at any time to stop the cycle.
7. **Load a quote:** select **New quote**, or **Try again** if loading failed.
8. **Use the contact form:** fill in Name, Email, and Message and select **Send Message**. The form tells you exactly what to fix. It is a demonstration and does not send anything.
9. **Keyboard:** press **Tab** to move between controls and **Enter** or **Space** to activate them. Closed card content is skipped until the card is opened.

## Testing Summary

Full test cases are in the [technical documentation](docs/technical-documentation.md#14-testing-methodology-and-results).

- Wasm demo: empty selection message, correct matches for each service (3 / 1 / 1), correct order details and price, empty-details fallback, HTML-like input shown as plain text, service change clears results, reset ✔
- FPGA simulation: every state transition, countdown and progress bar, ignored repeated requests, reset during yellow and during the countdown, repeated cycles ✔
- Regression: navigation, greeting, GitHub card, quote, form validation, Expand all / Collapse all, theme persistence ✔
- Light and dark mode; phone (≈375 px), tablet (≈768 px), and desktop (≈1440 px) without clipped content or horizontal scrolling ✔
- No JavaScript console errors ✔
- Lighthouse: 100 in all four categories, light and dark mode ✔

## Browser Compatibility

Tested in **Google Chrome** and **Microsoft Edge**.

The site uses only standard HTML, CSS, and JavaScript features. `localStorage` is wrapped in `try/catch`, so the theme still switches (without being remembered) where storage is blocked.

## Performance

- Project images are WebP (≈55 KB and ≈51 KB), lazy-loaded, with fixed `width` and `height` to avoid layout shifts.
- The GitHub avatar is requested at 176 px instead of the full-size image.
- The two demos use plain JavaScript and CSS only: no extra libraries, images, or network requests.
- **Lighthouse (Assignment 4, desktop, local Live Server):** 100 / 100 / 100 / 100 for Performance, Accessibility, Best Practices, and SEO in both light and dark mode. Details are in the [technical documentation](docs/technical-documentation.md#151-lighthouse-results-assignment-4).

## Deployment

The site is deployed on **Netlify** at https://raghadalyami-portfolio.netlify.app/.
I uploaded a folder containing only the website files (`index.html`, `css/`, `js/`, `assets/`) with **Netlify Drop** (manual deployment). The live site is **not** automatically connected to this repository, so after any change to the HTML, CSS, JavaScript, or images I upload the updated folder again. Details are in the [technical documentation](docs/technical-documentation.md#16-netlify-deployment-process).

## AI Use (summary)

- **ChatGPT (GPT-6.2):** planning, the design of both demos, fill-in-the-blank code templates (which I completed) and full reference code to check my answers, test checklists, debugging help (missing FPGA event listeners, Wasm empty-details test), and advice on the repository transfer and Netlify deployment.
- **Claude (Claude Opus 5.5):** first drafts and a final review of this README and the technical documentation, and a first draft of the presentation slides (including website screenshots it captured from my code), which I reviewed and edited.

I integrated and tested all code myself. All AI use, the Usage Log, and my declaration are in the **[AI usage report](docs/ai-usage-report.md)**.

## Documentation

- [Technical documentation](docs/technical-documentation.md)
- [AI usage report](docs/ai-usage-report.md)
- Presentation: [slides](presentation/slides.pdf) and [demo video](presentation/demo-video.mp4)

## Known Limitations

- The contact form does not send or store messages.
- The Wasm demo uses five sample profiles. There is no backend, real marketplace, payment, or saved orders, and refreshing the page resets it. Order progress always stays at 0%.
- The FPGA simulation shows the crossing logic in the browser only. It is not a verified copy of my Verilog design.
- The GitHub card and quote need an internet connection and depend on GitHub and DummyJSON. GitHub allows 60 requests per hour per visitor without login.
- Deployment is manual, so the live site only changes when I upload a new version.

## Future Improvements

- Connect the contact form to a real email service.
- Extend the Wasm demo with saved orders and progress updates (this would need a backend).
- Add a configurable crossing time or a short explanation of each state to the FPGA simulation.
- Connect Netlify to the repository for automatic deployment.

## Author

Raghad Alyami – 202371310 – KFUPM