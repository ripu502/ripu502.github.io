# Skill: Add Dashboard Block

Use this skill to add a new block (card) to the ripu502.github.io dashboard.

## Trigger

Invoke this skill when:
- The user runs the slash command `/add-dashboard-block`, or
- The user says something like "add new block", "add block", "add a card", "new block" or similar.

## Execution Contract (MUST FOLLOW)

Treat this workflow as a strict state machine:
- Execute STEP 1 -> STEP 2 -> STEP 3 -> STEP 4 -> STEP 5 -> STEP 6 -> STEP 7 in order.
- Do not skip, merge, reorder, or auto-complete steps.
- Do not jump to git actions before completing all prior steps.
- Ask all 6 STEP 1 questions every time (one by one with `ask_user`), even if the user already provided some details in free text. In that case, ask the same question as a confirmation question.
- Never proceed to the next STEP 1 question until the current one is answered.
- Never commit or push until explicit approval is received in STEP 6.

## Step-by-Step Workflow

Follow every step in order. Do not skip or merge steps.

---

### STEP 1 — Gather info (one question at a time, use ask_user tool)

Ask these questions one at a time and wait for each answer before asking the next:

1. **Visibility** — Ask: "Should this block be **public** or **private**?" with choices: `["Public", "Private"]`
2. **Title** — Ask: "What is the title of this block?" (freeform)
3. **URL** — Ask: "What URL should this block open when clicked?" (freeform)
4. **Category / Tag** — Ask: "What category or tag label should appear on the card? (e.g. Finance, Fitness, Coding, Private)" (freeform)
5. **Description** — Ask: "Write a short one-line description for this block." (freeform)
6. **Color theme** — Ask: "Pick a color theme for the card thumbnail." with choices: `["Red", "Blue", "Green", "Purple", "Orange", "Gray", "Dark"]`
7. **SVG idea** — Ask: "Do you have a specific idea/concept for the thumbnail SVG (e.g. an icon, shape, layout, or visual metaphor), or should I use the default card layout?" (freeform). If the user describes an idea, that description MUST drive the SVG design in STEP 3 instead of the default template. If the user says "default"/"no"/"you decide", use the default template as-is.

If the user provided any of these values before being asked, still ask that question in sequence and treat their earlier value as unconfirmed until they answer.

---

### STEP 2 — Resolve color theme

Map the chosen theme to gradient + accent colors for the SVG thumbnail:

| Theme  | Gradient start | Gradient end | Accent (stroke/text) | Text on thumb bg |
|--------|---------------|-------------|----------------------|------------------|
| Red    | #b91c1c       | #7f1d1d     | #ef4444              | #fee2e2          |
| Blue   | #1e3a8a       | #1e40af     | #3b82f6              | #eff6ff          |
| Green  | #14532d       | #166534     | #22c55e              | #dcfce7          |
| Purple | #4c1d95       | #5b21b6     | #a78bfa              | #ede9fe          |
| Orange | #7c2d12       | #9a3412     | #f97316              | #fff7ed          |
| Gray   | #1f2937       | #374151     | #9ca3af              | #f9fafb          |
| Dark   | #0f172a       | #1e293b     | #94a3b8              | #e2e8f0          |

Pick a unique `id` for the SVG gradient: use a camelCase version of the block title + "Bg" (e.g. `gymBg`, `myToolBg`).

---

### STEP 3 — Generate the card HTML

If the user gave a specific SVG idea in STEP 1 (Q7), design the `<svg>` block inside the `.thumb` div to match that idea (custom shapes/icon/layout) instead of the default inner-panel layout, while still:
- keeping `viewBox="0 0 800 450"`
- using the resolved gradient (`{{GRADIENT_ID}}`, `{{GRAD_START}}`, `{{GRAD_END}}`) as the background fill
- using `{{ACCENT}}` and `{{THUMB_TEXT_BG}}` for foreground details so it matches the chosen color theme
- keeping the `role="img"` and `aria-label="Thumbnail for {{TITLE}}"` attributes
Before finalizing, show the user the SVG markup (or describe it) and confirm it matches their idea; iterate if they ask for changes.

If the user said to use the default (no specific idea), use the template below. Fill every `{{placeholder}}`:

```
<!-- {{TITLE}} block -->
        <a
          class="card{{PRIVATE_CLASS}}"
          href="{{URL}}"
          target="_blank"
          rel="noopener noreferrer"
          data-title="{{TITLE}}"
          data-tags="{{TAGS}}"
          aria-label="Open {{TITLE}}"
        >
{{PRIVATE_DOT}}          <div class="thumb" aria-hidden="true">
            <svg viewBox="0 0 800 450" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Thumbnail for {{TITLE}}">
              <defs>
                <linearGradient id="{{GRADIENT_ID}}" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0%" stop-color="{{GRAD_START}}"/>
                  <stop offset="100%" stop-color="{{GRAD_END}}"/>
                </linearGradient>
              </defs>
              <rect width="800" height="450" fill="url(#{{GRADIENT_ID}})"/>
              <rect x="70" y="62" width="660" height="326" rx="24" fill="#111827" stroke="{{ACCENT}}" stroke-width="2"/>
              <rect x="110" y="120" width="280" height="200" rx="16" fill="#1e293b"/>
              <rect x="130" y="150" width="200" height="18" rx="9" fill="{{ACCENT}}"/>
              <rect x="130" y="185" width="160" height="14" rx="7" fill="{{THUMB_TEXT_BG}}" opacity="0.5"/>
              <rect x="130" y="213" width="190" height="14" rx="7" fill="{{THUMB_TEXT_BG}}" opacity="0.4"/>
              <rect x="130" y="241" width="140" height="14" rx="7" fill="{{THUMB_TEXT_BG}}" opacity="0.3"/>
              <rect x="430" y="140" width="230" height="160" rx="16" fill="{{THUMB_TEXT_BG}}"/>
              <text x="460" y="250" fill="#111827" font-size="52" font-weight="700" font-family="Satoshi, Arial, sans-serif">{{ICON_LETTER}}</text>
              <text x="432" y="360" fill="{{THUMB_TEXT_BG}}" font-size="26" font-weight="700" font-family="Satoshi, Arial, sans-serif">{{TITLE}}</text>
            </svg>
          </div>
          <div class="content">
            <span class="tag" style="background:{{TAG_BG}};color:{{TAG_COLOR}};">{{CATEGORY}}</span>
            <h3>{{TITLE}}</h3>
            <p>{{DESCRIPTION}}</p>
          </div>
        </a>
```

**Placeholder rules:**

- `{{PRIVATE_CLASS}}` → ` card-private` if private, empty string if public
- `{{PRIVATE_DOT}}` → `          <span class="private-dot" title="It is Private and only accessible to owner." aria-label="It is Private and only accessible to owner."></span>\n` if private, empty string if public
- `{{TAGS}}` → lowercase words from title + category, space-separated (add "private" if private)
- `{{GRADIENT_ID}}` → camelCase title + "Bg" (e.g. `gymBg`)
- `{{ICON_LETTER}}` → first letter of the title, uppercase
- `{{TAG_BG}}` / `{{TAG_COLOR}}` → derive a light/dark pair from the theme:
  - Red: bg `#fee2e2` / color `#991b1b`
  - Blue: bg `#eff6ff` / color `#1e3a8a`
  - Green: bg `#dcfce7` / color `#166534`
  - Purple: bg `#ede9fe` / color `#4c1d95`
  - Orange: bg `#fff7ed` / color `#9a3412`
  - Gray: bg `#e5e7eb` / color `#374151`
  - Dark: bg `#e2e8f0` / color `#0f172a`
- `{{DESCRIPTION}}` → the one-line description from Step 1, ending with "in a new tab." if it doesn't already

---

### STEP 4 — Create a new git branch

Run this in the terminal (PowerShell), replacing `{{BRANCH_NAME}}` with `block/{{slug}}` where `{{slug}}` is the lowercase-hyphenated title:

```powershell
git -C "C:\Users\ripsingh\Desktop\CodeBase\ripudaman\ripu-dashboard\ripu502.github.io" checkout main
git -C "C:\Users\ripsingh\Desktop\CodeBase\ripudaman\ripu-dashboard\ripu502.github.io" pull origin main
git -C "C:\Users\ripsingh\Desktop\CodeBase\ripudaman\ripu-dashboard\ripu502.github.io" checkout -b block/{{slug}}
```

---

### STEP 5 — Insert the card into index.html

Open `index.html` and insert the generated card HTML **just before** this closing comment block:

```html
        <!-- END OF CARDS -->
```

If that comment does not exist, insert it **just before** this line:

```html
      </div>

      <div class="empty" id="emptyState">
```

Use the `edit` tool to make the insertion.

---

### STEP 6 — Ask for review

Tell the user:
> "✅ Card added to `index.html` on branch `block/{{slug}}`. Please review the change — open the file or the browser preview to confirm it looks right. Reply **'looks good'** (or similar) to commit and push, or tell me what to change."

Then ask one explicit approval question using `ask_user` with choices:
- `["Looks good - commit and push", "Needs changes"]`

Then **stop and wait** for the user's response.

---

### STEP 7 — After approval: commit and push

Run this step only if the user explicitly approved in STEP 6 (for example: "Looks good - commit and push", "looks good", "approved", "go ahead").

Once approved, run:

```powershell
git -C "C:\Users\ripsingh\Desktop\CodeBase\ripudaman\ripu-dashboard\ripu502.github.io" add index.html
git -C "C:\Users\ripsingh\Desktop\CodeBase\ripudaman\ripu-dashboard\ripu502.github.io" commit -m "Add {{TITLE}} block" -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>"
git -C "C:\Users\ripsingh\Desktop\CodeBase\ripudaman\ripu-dashboard\ripu502.github.io" push origin block/{{slug}}
```

Then tell the user the branch was pushed and they can open a PR from `block/{{slug}}` → `main`.

---

## Important Rules

- Always ask questions one at a time using `ask_user`.
- Always ask all STEP 1 questions, including the SVG idea question. No exceptions.
- If the user gave an SVG idea, the generated thumbnail must reflect that idea, not the generic default layout. Confirm the SVG design with the user before inserting it.
- Never invent values — use exactly what the user provides.
- Never commit before the user explicitly approves.
- The SVG `id` attributes for gradients must be unique across the file — check if the chosen `{{GRADIENT_ID}}` already exists in index.html before inserting; if it does, append a number (e.g. `gymBg2`).
- Keep all existing cards intact; only insert, never remove or edit anything else.
