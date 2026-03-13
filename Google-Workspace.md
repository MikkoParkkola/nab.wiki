# Google Workspace

nab extracts content from Google Docs, Sheets, and Slides using the Google Export API with browser cookie authentication.

## Prerequisites

You must be logged in to Google in a supported browser. nab uses your browser session cookies to authenticate with the export API.

```bash
# Requires --cookies flag pointing to a browser where you're logged in to Google
nab fetch --cookies brave "https://docs.google.com/document/d/DOCID/edit"
```

Without cookies, Google redirects to a login page and the provider falls through to standard HTML fetch.

## Google Docs

Exports the document as HTML via the export API, converts to markdown, then fetches the OOXML (docx) version to extract comments and suggested edits.

```bash
nab fetch --cookies brave "https://docs.google.com/document/d/1ABC123/edit"
```

**Output includes:**
- Full document text as markdown
- Comments with author and timestamp
- Suggested edits (insertions/deletions)

**Limitation:** Multi-tab documents export only the default tab. Google renders tab metadata via JavaScript, making tab IDs unavailable from the initial HTML response.

## Google Sheets

Exports as XLSX, parses all sheets with proper names and cell data, and renders as markdown tables. Falls back to CSV export if XLSX parsing fails.

```bash
nab fetch --cookies brave "https://docs.google.com/spreadsheets/d/1ABC123/edit"
```

**Output includes:**
- All sheets, each as a separate markdown table with the sheet name as heading
- Cell values and formatting
- Comments (from XLSX metadata)

## Google Slides

Exports as plain text via the export API, plus OOXML (pptx) for comments.

```bash
nab fetch --cookies brave "https://docs.google.com/presentation/d/1ABC123/edit"
```

**Output includes:**
- Slide text content
- Speaker notes
- Comments

## How Cookie Auth Works with Google

Google uses multiple cookies for authentication (SID, HSID, SSID, etc.). nab extracts all Google-domain cookies from your browser and sends them with the export API request.

The flow:

1. nab parses the Google Workspace URL to extract the document ID and type
2. Constructs the export URL (e.g., `https://docs.google.com/document/d/ID/export?format=docx`)
3. Injects all cookies matching `.google.com` from the specified browser
4. Downloads the export, converts to markdown
5. For Docs and Slides, also fetches the OOXML version to extract comments

If Google returns a 302 redirect (indicating authentication failure), the provider returns `None` and nab falls through to standard HTML fetching.

## URL Patterns

| Document Type | URL Pattern |
|---------------|-------------|
| Google Docs | `docs.google.com/document/d/*/edit` |
| Google Sheets | `docs.google.com/spreadsheets/d/*/edit` |
| Google Slides | `docs.google.com/presentation/d/*/edit` |

## Troubleshooting

**"Provider fell through to HTML fetch"** -- Your cookies may be expired or the browser you specified isn't logged in to Google. Try `--cookies chrome` or another browser where you're authenticated.

**Empty document** -- Verify the document ID in the URL is correct and that you have read access to the document.

**Missing comments** -- Comments are extracted from the OOXML export. If the OOXML download fails (e.g., very large document), the markdown content will still be present but without comments.

See also: [Cookie Authentication](Cookie-Authentication) | [Site Providers](Site-Providers)
