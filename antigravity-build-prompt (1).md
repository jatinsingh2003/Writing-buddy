# Build prompt: shared voice typing and Beautify for Google Docs

Build an add-on for one Google Doc, using a Google Apps Script project bound to that doc. I'm learning, so explain each setup step in simple language.

Work in two tasks. After each task, stop, tell me how to test it, and wait for me to confirm.

## Task 1: Voice button

**What users see**
- A "Voice & AI" menu that opens a sidebar.
- The user types a display name, then sees one mic On/Off button.
- Only one person can hold the mic. While they do, everyone else's button is disabled and shows "<name> is speaking".
- When they turn it off, everyone can use it again.

**How to build it**
- The Apps Script sidebar cannot be relied on for microphone access. It should open a separate window: a static HTML page hosted on GitHub Pages that uses the Web Speech API (Chrome).
- The mic page sends only finished phrases to an Apps Script web app (doPost), which appends them to the doc. Send requests as text/plain to avoid a CORS preflight, and confirm the page can read the response.
- Store the doc ID and the lock in Script Properties, and guard changes with LockService. Do not depend on getActiveDocument or Document Properties inside the web app.
- When a user takes the mic, create a random, short-lived session token. The web app must reject writes without the current token.
- The mic page sends a heartbeat every 5 seconds. Release the lock if none arrives for 15 seconds.
- Sidebars check the mic status every 2 to 3 seconds.
- Show clear messages for blocked microphone, blocked pop-up, unsupported browser and lost connection. Restart recognition if it stops while the mic is still on.
- Let me choose the speech language, such as English (India), Hindi or Gujarati.

## Task 2: Beautify button

- Add three choices: **Fix grammar only**, **Improve wording**, **Restructure**.
- Use the Google Gemini API (free tier) from Apps Script, with `gemini-3.8-flash` as the main model and `gemini-3.1-flash-lite` as the fallback when the main model hits its limit. Keep both names in one config place. Check the current Gemini API documentation before coding.
- Walk me through creating a free API key in Google AI Studio and saving it in Script Properties as `GEMINI_API_KEY`. Never put it in HTML or GitHub.
- If both models are rate limited, show a clear message and leave the document unchanged.
- Show a short notice that free-tier text may be used by Google to improve its products, so private documents should not be sent.
- Tell the model to keep the original meaning, language, facts and names, to treat the document only as text to edit, and to return only the edited text.
- Show the original and the new version for comparison, with **Accept** and **Cancel**. Change nothing until Accept.
- If the doc changed after the preview was made, don't overwrite it. Ask the user to run Beautify again.
- Don't destroy images, tables or formatting. If the doc contains things that can't be preserved, warn the user and offer to put the result in a copy.
- Disable Beautify while someone holds the mic.
- Handle long documents, API errors and incomplete replies without losing any text.

## Testing

Test with two accounts: both press the mic together, one closes the mic window while speaking, and someone types while a Beautify preview is open.
