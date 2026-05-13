# Engineering Documentation & Quality Gate Standards

## 🎯 1. Validation Core Engines

To ensure absolute structural consistency, all documentation assets within this
organization must pass through two distinct automated verification gates in the
CI/CD pipeline:

1. **Linter Syntax Engine:** Powered by `markdownlint-cli2` (based on
   `markdownlint` rulesets). It monitors structure, style, and formatting.
2. **Broken Link Checker Gate:** Powered by `lychee` (Rust-based hyper-fast link
   checker). It validates all local files, fragment anchors, and external HTTP
   URLs.

---

## 📜 2. Exhaustive Engineering Directives

### 2.1 Mandatory Rules (What to Do)

- **Hard Line Wrapping (MD013):** Every line of text must be manually broken
  at exactly **80 characters maximum**. This ensures terminal-friendly parsing
  and scannable Pull Requests.
- **Header Isolation (MD022):** Every heading element (`#`, `##`, `###`) must
  be surrounded by exactly one empty line above and one empty line below.
- **List Boundary Separation (MD032):** Every list item block (`-` or `1.`)
  must be isolated from regular text paragraphs by a blank line.
- **Single Root Title (MD025):** Exactly one Header 1 (`#`) title is allowed at
  the very beginning of the document to serve as the unique metadata title.
- **URL Reference Integrity:** Every hyperlink must use exact, case-sensitive
  paths. GitHub Action runners run on Linux servers where `File.md` and
  `file.md` are different assets.

### 🚫 2.2 Strict Prohibitions (What NOT to Do)

- **Do Not Leave Trailing Spaces (MD009):** Never leave invisible spaces at
  the end of text lines. They pollute Git diff histories.
- **Do Not Use Multiple Blank Lines (MD012):** Consecutive empty lines must
  never exceed a count of one.
- **Do Not Use Trailing Punctuation in Headings (MD026):** Headings must never
  end with punctuation marks like `.`, `:`, `;` or `!`.
- **Do Not Use Inline HTML:** Raw HTML tags (`<br>`, `<img>`, `<div>`) are
  prohibited unless explicitly required for intricate layout design.
- **Do Not Use Dead or Flaky Anchors:** Avoid linking to dynamic sections or
  external URLs without verifying their uptime metrics.

---

## 🔍 3. Error Troubleshooting & Reference Logs

When a verification gate fails during local testing or dynamic CI integration,
developers must consult official ruleset definitions to resolve code violations:

1. **Syntax Codes (MDXXX):** For precise breakdowns of linter alerts (e.g.,
   understanding why MD032 triggers), consult the official
   [markdownlint Rules Documentation](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md).
2. **Link Violations (Lychee):** For handling link failure states, timeout
   tuning, or network exclusion parameterization, consult the official
   [Lychee Link Checker System](https://github.com/lycheeverse/lychee).
