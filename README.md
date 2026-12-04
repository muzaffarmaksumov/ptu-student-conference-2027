# PTU International Student Conference 2027 – website

The whole website is one file: **`index.html`**. Every change saved here goes live within about a minute.

## How to edit text

1. Open `index.html` in this repository and click the **pencil icon (Edit)**.
2. Press **Ctrl+F** and search for the text you want to change.
3. Change only the words between the tags, e.g. `<p>Registration will open soon</p>` → `<p>Registration is now open</p>`.
4. Click **Commit changes…**, write a short note (e.g. "Update registration date"), then **Commit changes**.
5. Check the website after about a minute (press Ctrl+F5 to refresh).

## Where things are

| What | Search for |
|---|---|
| Dates at the top | `class="facts"` |
| Key dates list | `id="dates"` |
| Tracks | `id="call"` |
| Submission, templates, upload link | `id="submission"` |
| Program | `id="program"` |
| Organizing team (names and roles) | `const team = [` |
| Contact details | `id="contact"` |

## Good to know

- Don't change anything inside `< >` unless you know HTML; one missing `>` can break the page.
- The long block of letters after `data:image/png;base64,` is the logo. Leave it unchanged.
- Made a mistake? Open **History** (clock icon) on `index.html`, pick the last good version and restore it, or ask Muzaffar.
- Template downloads and abstract uploads are links to the PTU OneDrive folder "Student Conference - 2027".
