# Repository Guidelines

## Code Generation Guidelines
- If a shell command fails because the sandbox cannot create a loopback network interface (bwrap: ... Failed RTM_NEWADDR: Operation not permitted), retry the same command using an approved shell or execution tool that does not require that setup. Treat this as an environment issue, not a reason to stop. Continue with the requested work and report only if all available execution methods fail.

## Project Structure
< discover project specific structure >

## Development Commands

Run `npm install` to install Prettier. Use `npm run format` or `npm run format:check` for root HTML, CSS, and JavaScript. Preview with `python3 -m http.server 8000`, then open `http://localhost:8000/`. There is no compile or bundling step.

## Style and Naming

Use two spaces for indentation. Preserve semantic HTML, accessible labels, and responsive CSS patterns. Keep scripts framework-free and shared presentation in `css/styles.css`. Use lowercase, descriptive filenames; keep standalone pages under `sites/`. Prettier is the formatter.

## UI Quality

Avoid these AI design tells: arrows on every button, dot separators between words, stacked eyebrow labels, cream page backgrounds by default, a single italicized word for emphasis in a headline, sparkle icons, wrapping every block in a card, filler words such as “quiet” and “real,” numbered sections, pulsing status dots, blurry glows behind the hero, decorative serif accents such as Instrument Serif, colored left borders, repeated three-icon card rows, pill labels above headlines, invented statistics, choppy two-word sentences, sections that fade in while scrolling, and image dithering. Keep decoration tied to a clear content or usability reason. Keep page backgrounds neutral; eggshell text on dark backgrounds is acceptable.

## Testing

There is no automated test framework or test script. Run `npm run format:check` and inspect affected pages at desktop and mobile widths. Check navigation and asset paths, especially under `sites/`.

## Commits and Pull Requests

Use a concise imperative summary such as `feat(web): Add project overview page`. Pull requests should explain the user-visible change, checks, and include screenshots for visual changes. Link related issues and flag unfinished legal placeholders or configuration.

## Configuration and Content

Review `js/script.js` before changing contact-form behavior. Contact email, form endpoint, and social links are configured there. Keep public privacy and Impressum copy aligned with the actual hosting, data handling, and site operator details; do not invent missing legal or contact information.

## Plan Mode User Input
- In Plan mode, ask me about all important design decisions before writing a plan.
- Always use the blocking `request_user_input` tool (never `request_user_input_async`).
- If the blocking question tool is unavailable or fails, ask your questions directly in chat and end your turn with the decision pending.
- Never assume defaults or finalize a plan until I have explicitly answered.
