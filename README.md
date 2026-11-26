# The Locker — redesigned birthday template

Open index.html in a modern browser. Sample code: 1408. This is a single HTML file with inline CSS/SVG/JavaScript and the exact supplied gift-wrapper JPG embedded as a data URI. No network decoration or external dependencies.

## Configuration
The first script contains CONFIG. Preserve the structure and change recipientName, birthday (DDMM), favouriteCake (chocolate / red velvet / butterscotch / strawberry), cakeGreeting, openingMessage, closingMessages and items (4–6). Each letter has type, title, message; each photo has type, title, src, caption. Photos use embedded data:image/jpeg;base64, data:image/png;base64, or data:image/webp;base64 URLs. Empty or invalid sources show a labelled placeholder. This version does not add an upload editor. showCandles defaults to true; candleCount is clamped to 1–8. Birthday digits are represented by four cake emojis; DDMM is not private authentication.

## Microphone
Access is requested only by pressing Blow using microphone. Audio levels are analysed locally, not recorded or uploaded. Sustained loud breath-like input extinguishes the candles. This is level detection, not breath classification: other loud sounds can also trigger it. A 15-second timeout, cancellation, manual extinguishing, pagehide and switching away stop audio tracks. Permission denied or unavailable leaves the manual button usable. A late permission result after cancellation is stopped immediately. Real-device microphone sensitivity has not been measured. Microphone use needs a secure context (HTTPS or localhost).

## Existing integration
ownership/build.cjs discovers this standalone HTML automatically for /the-locker/. No additional marketplace registration was found or added. Existing checkout/customization services are not present in this collection. The real-cake option remains hidden and disabled, including when its flag is set. No fulfilment or payment changes. CHERMO notice is retained. No deploy, commit or push.

## Verification
Browser checks: 320, 360, 375, 390 and 430 pixel mobile widths and 1280 desktop. At 375x667 the greeting and keypad have no horizontal or vertical page overflow; keypad ends around y=522. Six memories at 320px scroll naturally. Correct/incorrect codes, two-error hint, keyboard/delete, four-emoji cap, attached door rotation and camera translation, individual modals, Escape/focus restoration, Continue gate, manual candle extinguishing and final greeting checked. Browser console has no observed errors.

Automated DOM/audio mocks: four flavours, four and six memories, three configurable candles, incorrect codes, repeated submission guard, missing-photo placeholders, gated progression, denied microphone access, cancellation followed by late permission resolution, local audio-level success and track cleanup. These mocks do not verify audible sound fidelity or physical microphone quality. Reduced-motion app flow is tested in the harness; CSS disables animations/transitions under the OS preference.

Screenshots and test harness live in the Codex workspace, not the template folder. Project files changed: index.html, README.md. Original HTML backup is locker-before-redesign.html in the Codex workspace.
