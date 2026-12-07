# Word HTML fixtures

Real HTML from Word, used to test `normalizeWord` and the converters against what Word
actually sends (not hand-written HTML).

## How to add one

The task pane's "Show selection" developer tool was removed (replaced by a user guide).
To see Word's HTML now, log it in the backend for a moment:

1. In `backend/src/mapping/convertFields.ts`, add `console.log(field.html);` as the first line
   inside `fields.map(...)`.
2. Start the backend (`npm run dev` in `backend/`) and the add-in (`npm start` in
   `word-umbraco-connector/`).
3. In Word, mark the text you want, click **Fill Field** on any text field and save as draft.
4. Copy the HTML from the backend's terminal and save it here as a new `.html` file with a name
   that says what it contains.
5. Remove the `console.log` again.

(The old developer tool is still in the git history, commit `3e19ee0`, if you want it back.)

## Suggested fixtures

| File | What to mark in Word |
|---|---|
| `heading.html` | One line formatted as **Heading 1** |
| `bold-italic.html` | A paragraph with some **bold** and some *italic* words |
| `bullet-list.html` | A bullet list with 3 items |
| `numbered-list.html` | A numbered list with 3 items |
| `link.html` | A sentence with a hyperlink |
| `mixed.html` | Heading + paragraphs + list together (like a short article) |

Tip: write down which Word version (Windows / Mac / web) each file came from, e.g. in the
file name (`bullet-list.windows.html`). Word's HTML can differ between them.
