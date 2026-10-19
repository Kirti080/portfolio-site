# portfolio-site reviewer notes

## Architecture
A small client-side portfolio site implemented with vanilla JavaScript. `script.js` directly manipulates page elements for chat visibility and messages, dark-mode state, and a looping typing animation; there is no framework, module system, or backend behavior shown.

## Conventions
- Use direct DOM APIs and event listeners rather than a framework: `getElementById`, `querySelector`, and `addEventListener` are used throughout `script.js`.
- UI state is represented with CSS classes or inline display state: dark mode toggles the `dark` class on `document.body`, while chat visibility switches `#chat-body.style.display` between `"block"` and `"none"` (`script.js`).
- Chat input is trimmed and empty messages are ignored before appending (`respondChat` in `script.js`).
- The typing animation keeps its state in module-level variables (`i`, `j`, `isDeleting`) and cycles through the fixed `phrases` array rather than fetching content dynamically (`script.js`).
- Initialization that depends on page markup is deferred through `DOMContentLoaded` for the typing animation (`script.js`).

## Watch out for
- `respondChat` inserts the raw input into `innerHTML` via `` `<strong>You:</strong> ${msg}` `` (`script.js`). This is an XSS risk; reviewer changes should use `textContent` or safely construct DOM nodes unless the input is explicitly sanitized.
- The script assumes `#chat-body`, `#darkModeToggle`, and `.typing-text` always exist. Markup changes that remove or rename these elements will cause null-reference errors, especially because the dark-mode listener is registered immediately, before the explicit `DOMContentLoaded` handler.
- The typing loop schedules recursive `setTimeout` calls indefinitely. Avoid introducing duplicate initialization or additional listeners that would create multiple concurrent animation loops.
- Chat visibility compares the inline `style.display` value, not computed CSS. Changes that move the initial visibility into a stylesheet may make the first toggle behave unexpectedly.
- Dark mode is only toggled in memory through the body class; do not assume persistence across reloads unless storage handling is added deliberately.