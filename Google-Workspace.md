# Google Workspace

nab reads Google Docs, Sheets and Slides through Google's export links, with the cookies of a browser where you are logged in to Google.

```bash
nab fetch --cookies brave "https://docs.google.com/document/d/DOCID/edit"
nab fetch --cookies brave "https://docs.google.com/spreadsheets/d/DOCID/edit"
nab fetch --cookies brave "https://docs.google.com/presentation/d/DOCID/edit"
```

| Type | What you get |
|------|--------------|
| Docs | The text as markdown, then comments and suggested edits |
| Sheets | Every sheet as a markdown table, then comments |
| Slides | The text of the presentation, then comments |

## Limits

- For a document with several tabs, only the default tab is exported.
- If Google does not accept the cookies, nab fetches the ordinary web page, which holds little useful text. Log in again in the browser and check that you named the right one.
- If the comments cannot be read, you still get the text.

See also [Cookie Authentication](Cookie-Authentication).
