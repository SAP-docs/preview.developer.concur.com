---
description: Release a new API — removes prerelease banner, adds to left nav, adds scopes, and adds release notes entry
---

# Release New API

Use this command to fully process a new API launch. Provide the details when invoking:

```
/release-new-api
API name: <display name, e.g. "Detokenizer v5">
Markdown file(s): <path(s) to .markdown files that contain the prerelease include, one per line>
Nav title: <title for api-reference.yml, e.g. "Detokenizer v5">
Nav url: <url for api-reference.yml, e.g. /api-reference/detokenizer/v5.detokenizer-get-started.html>
Published on BAH: <yes / no>
BAH URL: <if yes, e.g. https://hub.sap.com/api/ConcurExpenseDetokenizer/overview — omit if no>
New scopes: <list of scopes, or "none">
```

> **Note on BAH:** Only V4 and later APIs get an entry in `api-explorer.yml`. That entry is added only after the API has been published on the SAP Business Accelerator Hub. If not yet published, skip Step 3 and run `/release-new-api` again once it is live on BAH.

## Files to update

| File | Change |
|------|--------|
| All markdown file(s) listed above | Remove `{% include prerelease*.html %}` line |
| `src/_data/sidebars/api-reference.yml` | Add nav entry in alphabetical order |
| `src/_data/sidebars/api-explorer.yml` | Add BAH link entry — **only if V4+ AND published on BAH** |
| `src/api-reference/authentication/app-center-learn-more.markdown` | Add new scopes — **only if new scopes provided** |
| `src/tools-support/release-notes/api/YYYY-MM-DD.md` | Add release note entry under `## New This Month` |

---

## Step 1 — Remove prerelease banner

In each markdown file listed, find and remove the prerelease include line. It will be one of:

```
{% include prerelease.html %}
{% include prerelease-partners.html %}
{% include prerelease-web-services.html %}
```

Remove the line entirely, including any blank line immediately after it if it creates a double blank line.

---

## Step 2 — Add to left nav (api-reference.yml)

In `src/_data/sidebars/api-reference.yml`, add the entry in strict alphabetical order by title:

```yaml
- title: <NAV_TITLE>
  url: <NAV_URL>
```

If the API belongs to a group that already has children, add it as a child entry instead:

```yaml
      - title: <NAV_TITLE>
        url: <NAV_URL>
```

Match the indentation of the surrounding entries exactly.

---

## Step 3 — Add to left nav (api-explorer.yml)

**Skip this step if:** the API is V3 or earlier, or if `Published on BAH` is `no`.

In `src/_data/sidebars/api-explorer.yml`, find the version group that matches the API (e.g. `v5.0`) and add the entry in alphabetical order:

```yaml
      - title: <API display name without version>
        url: <BAH_URL>
```

If no matching version group exists, add one at the correct version position:

```yaml
- title: v5.0
  url: ''
  children:
      - title: <API display name without version>
        url: <BAH_URL>
```

---

## Step 4 — Add scopes

In `src/api-reference/authentication/app-center-learn-more.markdown`:

**If `New scopes` is provided:** add each new scope to the scopes table in alphabetical order. Each scope needs an anchor tag:

```markdown
<a name="scope-name"></a>scope.name | Description of what the scope allows. | <API NAME>
```

**If `New scopes` is `none`:** check whether the API uses any existing scopes already in the table. If so, add the API name to the **APIs** column of each relevant scope row. For example:

```markdown
expense.report.read | Get information about expense reports. | Comments v4, Reports v4, <API NAME>
```

If the APIs column does not exist in the current table format, add the API name as a note in the description cell.

---

## Step 5 — Update release notes

In the current month's RN file (`src/tools-support/release-notes/api/YYYY-MM-DD.md`):

**5a — Add "Now Available" entry**

Under `## New This Month`, add at the top:

```markdown
### Now Available: <API NAME>

<Use the same description text from the Preview entry, adjusted to present tense.>
```

**Style rules for the body text:**
- Use the Preview entry text as the base — adjust verb tenses to present (e.g. "provides" not "will provide")
- **Never use "now" in the body text** — the section title already says "Now Available"
- Do not write phrases like "is now available", "now provides", "now supports" — rewrite to avoid them
- Examples of what to avoid: ~~"The Trips v5 API now provides customers..."~~, ~~"Detokenizer v5 is now available..."~~
**5b — Remove from Previews table**

If the API had a Preview entry in prior months, find and remove its row from the Previews table in the current month's RN file. The row will look like:

```
|[Month YYYY](/tools-support/release-notes/api/YYYY-MM-DD.html)|Preview of <API NAME>|...|
```

Also check whether the same Preview row appears in any **future** RN files already created and remove it there as well.

---

## Rules

- Never delete prerelease `.html` include files from `src/_includes/` — only remove the `{% include %}` call from the API markdown
- Add nav entries in strict alphabetical order — check the surrounding titles to confirm placement
- Do not create a PR — present the changes for review first
- If the BAH entry is skipped (not yet published), note it clearly so the step is not forgotten
