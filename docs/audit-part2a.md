# Cold Caller audit — Part 2 (Sections 3–5)

Source: `docs/index.html` only. No Sections 1–2. No file listings. No `verify.html` paste.

---

## SECTION 3 — KEY CODE EXCERPTS

### 3.1 CSS rules containing `position: fixed`, `100vh`, `100dvh`, `100svh`, `-webkit-fill-available`, or `box-shadow: 0 100vh`

**Line 268:**

```css
html {
      height: 100%;
      min-height: 100%;
      min-height: 100svh;
      min-height: 100dvh;
      background: var(--bg);
      background-color: var(--bg);
      touch-action: manipulation;
    }
```

**Line 277:**

```css
body {
      font-family: -apple-system, sans-serif;
      background: var(--bg);
      background-color: var(--bg);
      color: var(--text);
      font-size: 16px;
      line-height: 1.45;
      min-height: 100%;
      min-height: 100svh;
      min-height: 100dvh;
      touch-action: manipulation;
      -webkit-text-size-adjust: 100%;
      text-size-adjust: 100%;
      overflow-x: hidden;
    }
```

**Line 292:**

```css
.app {
      max-width: 480px;
      margin: 0 auto;
      min-height: 100%;
      min-height: 100svh;
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
      padding-top: 0;
      padding-bottom: calc(var(--bar) + 24px);
    }
```

**Line 1038:**

```css
.sms-saved-toast {
      position: fixed;
      left: 50%;
      bottom: calc(var(--bar, 80px) + 16px + env(safe-area-inset-bottom, 0px));
      transform: translateX(-50%) translateY(12px);
      z-index: 10050;
      padding: 10px 16px;
      border-radius: 999px;
      border: 1px solid rgba(31, 170, 82, 0.45);
      background: var(--toast-bg);
      color: var(--toast-fg);
      font-size: 14px;
      font-weight: 600;
      font-family: inherit;
      letter-spacing: 0.01em;
      box-shadow: var(--menu-shadow);
      opacity: 0;
      pointer-events: none;
      transition: opacity .18s ease, transform .18s ease;
    }
```

**Line 1375:**

```css
#tpl-editor {
      position: fixed;
      inset: 0;
      top: 0 !important;
      right: 0 !important;
      bottom: 0 !important;
      left: 0 !important;
      width: 100% !important;
      height: 100% !important;
      min-height: 100% !important;
      max-height: none !important;
      z-index: 10010;
      display: flex;
      flex-direction: column;
      color: var(--text);
      box-sizing: border-box;
      overflow: hidden;
      overscroll-behavior: none;
      background: var(--bg);
      padding-bottom: 0 !important;
      /* reach past short iOS layout box toward physical bottom */
      margin-bottom: 0 !important;
    }
```

**Line 1399:**

```css
/* When editor is open, never let Dial/Templates/Bulk peek through */
    html.tpl-editor-open,
    body.tpl-editor-open {
      /* IMPORTANT: do NOT set overflow:hidden on html/body — on iOS it clips
         position:fixed/absolute footers that sit on the bottom edge. */
      overflow: visible !important;
      overscroll-behavior: none;
      touch-action: none;
      height: 100% !important;
      height: 100dvh !important;
      min-height: 100% !important;
      min-height: 100dvh !important;
      min-height: -webkit-fill-available !important;
      width: 100% !important;
      background: var(--bg) !important;
    }
```

**Line 1415:**

```css
body.tpl-editor-open {
      position: fixed !important;
      inset: 0 !important;
      /* scroll lock without clipping the footer */
      overflow: visible !important;
    }
```

**Line 1621:**

```css
.tpl-field-name {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 10040;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: calc(env(safe-area-inset-top, 0px) + 24px)
               14px
               calc(env(safe-area-inset-bottom, 0px) + 24px);
      background: rgba(0, 0, 0, 0.55);
      -webkit-backdrop-filter: blur(10px);
      backdrop-filter: blur(10px);
      box-sizing: border-box;
      overflow: hidden;
      box-shadow: 0 100vh 0 100vh rgba(0, 0, 0, 0.55);
    }
```

**Line 1824:**

```css
.tpl-field-place {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 10040;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: calc(env(safe-area-inset-top, 0px) + 24px)
               14px
               calc(env(safe-area-inset-bottom, 0px) + 24px);
      background: rgba(0, 0, 0, 0.55);
      -webkit-backdrop-filter: blur(10px);
      backdrop-filter: blur(10px);
      box-sizing: border-box;
      overflow: hidden;
      box-shadow: 0 100vh 0 100vh rgba(0, 0, 0, 0.55);
    }
```

**Line 2039:**

```css
/* Field pick: centered card over blurred dim overlay (same strip-hide trick as .overlay). */
    .tpl-field-pick {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      min-height: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: calc(env(safe-area-inset-top, 0px) + 24px) 14px calc(env(safe-area-inset-bottom, 0px) + 24px);
      background: rgba(0, 0, 0, 0.55);
      -webkit-backdrop-filter: blur(10px);
      backdrop-filter: blur(10px);
      box-shadow: 0 100vh 0 100vh rgba(0, 0, 0, 0.55);
      overflow: hidden;
      z-index: 10050;
      margin: 0;
      box-sizing: border-box;
    }
```

**Line 3145:**

```css
.bar {
      position: fixed;
      left: 0; right: 0;
      bottom: 0;
      z-index: 200;
      padding: 12px 16px;
      padding-bottom: max(12px, env(safe-area-inset-bottom, 0px));
      background: var(--bg);
      border-top: 1px solid var(--bar-border);
      /* stable: no visualViewport transform — avoids up/down jump */
    }
```

**Line 3183:**

```css
.overlay {
      position: fixed; inset: 0;
      background: var(--overlay);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: max(12px, env(safe-area-inset-top, 0px))
               max(16px, env(safe-area-inset-right, 0px))
               max(12px, env(safe-area-inset-bottom, 0px))
               max(16px, env(safe-area-inset-left, 0px));
      z-index: 10000;
      box-sizing: border-box;
      overflow: hidden;
      /* if iOS leaves a band under the keyboard, keep dim cover there too */
      box-shadow: 0 100vh 0 100vh rgba(0, 0, 0, 0.55);
    }
```

**Line 4178:**

```css
/* Keep editor footer buttons unclipped after iOS keyboard (do not hide them). */
    #tpl-editor { overflow: visible !important; bottom: 0 !important; min-height: 100svh !important; }
```

**Line 4187:**

```css
.overlay,
    .tpl-field-pick,
    .tpl-field-name,
    .tpl-field-place {
      box-shadow: 0 100vh 0 100vh rgba(0, 0, 0, 0.55);
    }
```

### 3.2 Full CSS rules for requested selectors

#### `html`

**Line 122:**

```css
:root, html[data-theme="dark"] {
      --bg: #111113;
      --surface: #1c1c1f;
      --line: #2e2e32;
      --border: #3c3c42;
      --text: #eeeeef;
      --dim: #9a9aa0;
      --blue: #4d9fff;
      --green: #4d9fff;
      --red: #ff453a;
      --bar: 80px;
      --brand-title: #f2f7fb;
      --tab-on: #eaf6ff;
      --row-active: #1a2a3a;
      --called-bg: rgba(37, 211, 102, 0.09);
      --called-bg-strong: rgba(37, 211, 102, 0.14);
      --theme-meta: #0a1020;
      --brand-border: rgba(77, 159, 255, 0.32);
      --brand-glow: rgba(77, 159, 255, 0.90);
      --ver-fg: #4d9fff;
      --ver-bg: rgba(77, 159, 255, 0.16);
      --ver-bd: rgba(77, 159, 255, 0.48);
      --tab-on-bg: rgba(77, 159, 255, 0.18);
      --tab-on-bd: rgba(126, 214, 255, 0.14);
      --muted-2: #7a7a82;
      --muted-3: #55555c;
      --focus-muted: #c8c8ce;
      --placeholder: #666666;
      --overlay: rgba(0, 0, 0, 0.72);
      --bar-border: rgba(77, 159, 255, 0.12);
      --cta-fg: #ffffff;
      --switch-off: #3a3a40;
      --elevated: #1c1c1f;
      --card-shadow: none;
      --soft-fill: rgba(255, 255, 255, 0.04);
      --soft-fill-2: rgba(255, 255, 255, 0.06);
      --chip-on-bg: #4d9fff;
      --chip-on-fg: #ffffff;
      --chip-on-bd: #7eb8ff;
      --chip-off-fg: #c8c8ce;
      --chip-off-bg: #1a1a1d;
      --card-border: #3c3c42;
      --accent-soft: rgba(77, 159, 255, 0.16);
      --accent-soft-2: rgba(77, 159, 255, 0.08);
      --focus-bd: rgba(77, 159, 255, 0.65);
      --focus-ring: rgba(77, 159, 255, 0.18);
      --toast-bg: rgba(28, 28, 32, 0.94);
      --toast-fg: #ffffff;
      --menu-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
      --ghost-btn: rgba(255, 255, 255, 0.06);
      --ghost-btn-2: rgba(255, 255, 255, 0.12);
      --input-bg: var(--surface);
      --btn-primary-bg: var(--blue);
      --btn-primary-fg: #ffffff;
      --btn-secondary-bg: var(--surface);
      --btn-secondary-fg: var(--text);
      --btn-secondary-bd: var(--border);
      --btn-tertiary-fg: var(--dim);
      --btn-danger-bg: rgba(255, 69, 58, 0.12);
      --btn-danger-fg: var(--red);
      --btn-danger-bd: rgba(255, 69, 58, 0.28);
      --btn-h: 44px;
      --space-1: 4px;
      --space-2: 8px;
      --space-3: 12px;
      --space-4: 16px;
      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --hairline: rgba(255, 255, 255, 0.12);
      --sheet-overlay: rgba(0, 0, 0, 0.55);
    }
```

**Line 194:**

```css
html[data-theme="light"] {
      /* Premium Apple light — same sky hue as dark, readable fills */
      --bg: #f2f2f7;
      --surface: #ffffff;
      --line: #e5e5ea;
      --border: #c7c7cc;
      --text: #1c1c1e;
      --dim: #636366;
      --blue: #4d9fff;
      --green: #4d9fff;
      --red: #ff3b30;
      --bar: 80px;
      --brand-title: #1c1c1e;
      --tab-on: #ffffff;
      --row-active: rgba(77, 159, 255, 0.14);
      --called-bg: rgba(52, 199, 89, 0.12);
      --called-bg-strong: rgba(52, 199, 89, 0.18);
      --theme-meta: #f2f2f7;
      --brand-border: rgba(47, 127, 224, 0.28);
      --brand-glow: rgba(47, 127, 224, 0.72);
      --ver-fg: #2f7fe0;
      --ver-bg: rgba(47, 127, 224, 0.12);
      --ver-bd: rgba(47, 127, 224, 0.42);
      --tab-on-bg: #3b8aef;
      --tab-on-bd: #2f7fe0;
      --muted-2: #48484a;
      --muted-3: #636366;
      --focus-muted: #1c1c1e;
      --placeholder: #8e8e93;
      --overlay: rgba(0, 0, 0, 0.30);
      --bar-border: rgba(60, 60, 67, 0.14);
      --cta-fg: #ffffff;
      --switch-off: #e5e5ea;
      --elevated: #ffffff;
      --card-shadow: 0 1px 2px rgba(0, 0, 0, 0.05), 0 8px 24px rgba(0, 0, 0, 0.05);
      --soft-fill: #f2f2f7;
      --soft-fill-2: #e5e5ea;
      /* Filled accent: same sky family, deeper for white-on-blue contrast */
      --chip-on-bg: #3b8aef;
      --chip-on-fg: #ffffff;
      --chip-on-bd: #2f7fe0;
      --chip-off-fg: #1c1c1e;
      --chip-off-bg: #ffffff;
      --card-border: rgba(60, 60, 67, 0.16);
      --accent-soft: rgba(77, 159, 255, 0.12);
      --accent-soft-2: rgba(77, 159, 255, 0.07);
      --focus-bd: #3b8aef;
      --focus-ring: rgba(77, 159, 255, 0.20);
      --toast-bg: rgba(28, 28, 30, 0.92);
      --toast-fg: #ffffff;
      --menu-shadow: 0 10px 28px rgba(0, 0, 0, 0.14);
      --ghost-btn: #eaeaed;
      --ghost-btn-2: #dedee3;
      --input-bg: #ffffff;
      --btn-primary-bg: #3b8aef;
      --btn-primary-fg: #ffffff;
      --btn-secondary-bg: #ffffff;
      --btn-secondary-fg: #1c1c1e;
      --btn-secondary-bd: #c7c7cc;
      --btn-tertiary-fg: #48484a;
      --btn-danger-bg: rgba(255, 59, 48, 0.08);
      --btn-danger-fg: #d70015;
      --btn-danger-bd: rgba(255, 59, 48, 0.26);
      --btn-h: 44px;
      --space-1: 4px;
      --space-2: 8px;
      --space-3: 12px;
      --space-4: 16px;
      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --hairline: rgba(60, 60, 67, 0.14);
      --sheet-overlay: rgba(0, 0, 0, 0.30);
    }
```

**Line 268:**

```css
html {
      height: 100%;
      min-height: 100%;
      min-height: 100svh;
      min-height: 100dvh;
      background: var(--bg);
      background-color: var(--bg);
      touch-action: manipulation;
    }
```

**Line 3694:**

```css
html[data-theme="light"] .tabs button {
      color: var(--dim);
      font-weight: 600;
      min-height: 36px;
      background: transparent;
      box-shadow: none;
    }
```

**Line 3701:**

```css
html[data-theme="light"] .tabs button.on {
      background: color-mix(in srgb, #2f7fe0 14%, #ffffff);
      color: #2f7fe0;
      box-shadow: inset 0 0 0 1px rgba(47, 127, 224, 0.22);
    }
```

**Line 3706:**

```css
html[data-theme="light"] .tabs button:active {
      color: #2f7fe0;
    }
```

**Line 3710:**

```css
/* Cards / lists / modals */
    html[data-theme="light"] .num-list,
    html[data-theme="light"] .sms-card,
    html[data-theme="light"] .settings-card,
    html[data-theme="light"] .box,
    html[data-theme="light"] #tpl-editor .tpl-ed-sms-card {
      background: #ffffff;
      border-color: var(--card-border);
      box-shadow: var(--card-shadow);
    }
```

**Line 3720:**

```css
html[data-theme="light"] .sms-lang-toggle {
      background: #eef1f6;
      border: 1px solid var(--card-border);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.85);
    }
```

**Line 3725:**

```css
html[data-theme="light"] .sms-lang-toggle button {
      border: none !important;
    }
```

**Line 3728:**

```css
html[data-theme="light"] .sms-lang-toggle button + button {
      border-left: none !important;
    }
```

**Line 3731:**

```css
html[data-theme="light"] .sms-lang-toggle button.on {
      background: #ffffff;
      color: var(--blue);
      box-shadow:
        0 1px 3px rgba(20, 40, 80, 0.10),
        0 0 0 1px rgba(59, 138, 239, 0.18);
    }
```

**Line 3738:**

```css
html[data-theme="light"] .sms-lang-label {
      color: var(--dim);
    }
```

**Line 3741:**

```css
html[data-theme="light"] .box {
      border-radius: var(--radius-lg);
      max-width: 320px;
    }
```

**Line 3745:**

```css
html[data-theme="light"] .overlay {
      background: var(--overlay);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
    }
```

**Line 3751:**

```css
/* Primary / secondary / destructive buttons */
    html[data-theme="light"] .bar .go,
    html[data-theme="light"] .box .go,
    html[data-theme="light"] .tpl-ed-foot #tpl-ed-next,
    html[data-theme="light"] .tpl-ed-foot .tpl-ed-save {
      background: var(--btn-primary-bg);
      color: var(--btn-primary-fg);
      border-color: transparent;
      box-shadow: 0 1px 2px rgba(77, 159, 255, 0.22);
    }
```

**Line 3761:**

```css
html[data-theme="light"] .box .skip,
    html[data-theme="light"] .tpl-ed-foot #tpl-ed-back,
    html[data-theme="light"] .tpl-ed-x,
    html[data-theme="light"] .settings-actions button:not(.danger),
    html[data-theme="light"] .tools .tool-btns button:not(.red) {
      background: var(--btn-secondary-bg);
      color: var(--btn-secondary-fg);
      border: 1px solid var(--btn-secondary-bd);
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
    }
```

**Line 3771:**

```css
html[data-theme="light"] .box .skip:active,
    html[data-theme="light"] .tpl-ed-foot #tpl-ed-back:active,
    html[data-theme="light"] .settings-actions button:not(.danger):active,
    html[data-theme="light"] .tools .tool-btns button:not(.red):active {
      background: var(--soft-fill);
    }
```

**Line 3777:**

```css
html[data-theme="light"] .tools .tool-btns button.red,
    html[data-theme="light"] .tools > button.red,
    html[data-theme="light"] .settings-actions button.danger,
    html[data-theme="light"] .tpl-picker-del,
    html[data-theme="light"] .bar .stop {
      color: var(--btn-danger-fg);
      background: var(--btn-danger-bg);
      border: 1px solid var(--btn-danger-bd);
      box-shadow: none;
    }
```

**Line 3787:**

```css
html[data-theme="light"] .bar .stop {
      background: #ffffff;
      border-radius: var(--radius-md);
    }
```

**Line 3791:**

```css
html[data-theme="light"] .tpl-field-pick-cancel {
      color: var(--btn-tertiary-fg);
      background: transparent;
      border: none;
      min-height: 44px;
    }
```

**Line 3797:**

```css
html[data-theme="light"] .tpl-ed-add-main,
    html[data-theme="light"] .sms-card .tpl-edit-open,
    html[data-theme="light"] .tpl-fields-toolbar button {
      background: #ffffff;
      border: 1px dashed var(--border);
      color: var(--text);
      border-radius: var(--radius-md);
    }
```

**Line 3805:**

```css
html[data-theme="light"] .sms-add-btn {
      background: #ffffff;
      border: 1px dashed var(--border);
      color: var(--blue);
      border-radius: var(--radius-lg);
      box-shadow: none;
      min-height: var(--btn-h);
    }
```

**Line 3813:**

```css
html[data-theme="light"] .sms-add-btn:active {
      background: var(--soft-fill);
    }
```

**Line 3821:**

```css
html[data-theme="light"] .brand-settings {
      background: #ffffff;
      color: var(--text);
      border-color: var(--border);
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
    }
```

**Line 3827:**

```css
html[data-theme="light"] .brand-settings.on {
      background: var(--chip-on-bg);
      color: var(--chip-on-fg);
      border-color: var(--chip-on-bd);
    }
```

**Line 3832:**

```css
html[data-theme="light"] .bar {
      background: rgba(242, 242, 247, 0.92);
      backdrop-filter: saturate(180%) blur(16px);
      -webkit-backdrop-filter: saturate(180%) blur(16px);
      border-top-color: var(--hairline);
    }
```

**Line 3839:**

```css
/* Inputs / editors */
    html[data-theme="light"] .sms-text,
    html[data-theme="light"] textarea.sms-edit,
    html[data-theme="light"] .tpl-ed-textarea,
    html[data-theme="light"] .tpl-demo-inp,
    html[data-theme="light"] .offer-fields input.field-inp,
    html[data-theme="light"] .offer-fields select.field-inp {
      background: var(--soft-fill);
      border-color: var(--border);
      color: var(--text);
      border-radius: var(--radius-md);
    }
```

**Line 3851:**

```css
html[data-theme="light"] .tpl-ed-inp,
    html[data-theme="light"] #field-modal .box input,
    html[data-theme="light"] #field-modal .box select,
    html[data-theme="light"] #field-modal .box textarea {
      background: var(--soft-fill);
      border-color: var(--border);
    }
```

**Line 3858:**

```css
html[data-theme="light"] .num-list {
      overflow: visible;
    }
```

**Line 3861:**

```css
html[data-theme="light"] .num-row:active {
      background: var(--row-active);
    }
```

**Line 3865:**

```css
/* Chips / language / channel */
    html[data-theme="light"] .lim-pick button,
    html[data-theme="light"] .tpl-cur-units button,
    html[data-theme="light"] .lang-pick button,
    html[data-theme="light"] .tpl-demo-chip {
      background: var(--surface);
      border-color: var(--border);
      color: var(--text);
      font-weight: 600;
    }
```

**Line 3875:**

```css
html[data-theme="light"] .lim-pick button.on,
    html[data-theme="light"] .tpl-cur-units button.on,
    html[data-theme="light"] .lang-pick button.on,
    html[data-theme="light"] .tpl-demo-chip.on {
      background: var(--chip-on-bg);
      border-color: var(--chip-on-bd);
      color: var(--chip-on-fg);
      box-shadow: 0 1px 2px rgba(77, 159, 255, 0.18);
    }
```

**Line 3884:**

```css
html[data-theme="light"] .bulk-channel {
      background: var(--soft-fill);
      border-color: var(--border);
    }
```

**Line 3888:**

```css
html[data-theme="light"] .bulk-channel button {
      color: var(--dim);
      font-weight: 600;
    }
```

**Line 3892:**

```css
html[data-theme="light"] .bulk-channel button.on {
      background: var(--chip-on-bg);
      color: var(--chip-on-fg);
    }
```

**Line 3896:**

```css
html[data-theme="light"] .bulk-channel button.on[data-bulk-ch="wa"] {
      background: #34c759;
      color: #fff;
    }
```

**Line 3900:**

```css
html[data-theme="light"] .offer-check {
      background: #ffffff;
      border-color: var(--border);
    }
```

**Line 3904:**

```css
html[data-theme="light"] .offer-check:active {
      background: #ffffff;
    }
```

**Line 3907:**

```css
html[data-theme="light"] .offer-check:has(input:checked) {
      background: var(--accent-soft);
      border-color: var(--chip-on-bd);
    }
```

**Line 3917:**

```css
html[data-theme="light"] .theme-toggle button.on {
      background: var(--chip-on-bg);
      color: var(--chip-on-fg);
      box-shadow: 0 1px 2px rgba(59, 138, 239, 0.25);
    }
```

**Line 3922:**

```css
html[data-theme="light"] .settings-actions button.danger {
      color: var(--btn-danger-fg);
      background: var(--btn-danger-bg);
      border-color: var(--btn-danger-bd);
    }
```

**Line 3928:**

```css
/* Template wizard */
    html[data-theme="light"].tpl-editor-open,
    html[data-theme="light"] body.tpl-editor-open {
      background: var(--bg) !important;
    }
```

**Line 3933:**

```css
html[data-theme="light"] #tpl-editor {
      background: var(--bg);
    }
```

**Line 3936:**

```css
html[data-theme="light"] .tpl-ed-head {
      background: #ffffff;
      backdrop-filter: none;
      -webkit-backdrop-filter: none;
      border-color: var(--hairline);
    }
```

**Line 3942:**

```css
html[data-theme="light"] .tpl-ed-foot {
      background: var(--bg);
      border-color: var(--hairline);
    }
```

**Line 3946:**

```css
html[data-theme="light"] .tpl-ed-steps {
      gap: 6px;
      padding: 12px 12px 10px;
      background: var(--bg);
    }
```

**Line 3951:**

```css
html[data-theme="light"] .tpl-ed-step {
      background: #ffffff;
      border: 1px solid var(--border);
      color: var(--muted-2);
      box-shadow: 0 1px 1px rgba(0, 0, 0, 0.03);
    }
```

**Line 3957:**

```css
html[data-theme="light"] .tpl-ed-step.on {
      background: var(--chip-on-bg);
      color: var(--chip-on-fg);
      border-color: var(--chip-on-bd);
      box-shadow: 0 1px 2px rgba(77, 159, 255, 0.2);
    }
```

**Line 3963:**

```css
html[data-theme="light"] .tpl-ed-step.done {
      background: var(--accent-soft);
      color: var(--blue);
      border-color: var(--ver-bd);
    }
```

**Line 3968:**

```css
html[data-theme="light"] .tpl-ed-field-card {
      background: #ffffff;
      border: 1px solid var(--card-border);
      border-radius: var(--radius-md);
      box-shadow: var(--card-shadow);
    }
```

**Line 3974:**

```css
html[data-theme="light"] .tpl-ed-ico-btn {
      background: var(--surface);
      border-color: var(--border);
      color: var(--text);
      border-radius: var(--radius-sm);
    }
```

**Line 3980:**

```css
html[data-theme="light"] .tpl-ed-ico-btn:active {
      background: var(--soft-fill-2);
    }
```

**Line 3983:**

```css
html[data-theme="light"] .tpl-ed-save-top {
      border-color: transparent !important;
      background: #25d366 !important;
      color: #fff !important;
    }
```

**Line 3988:**

```css
html[data-theme="light"] .tpl-field-name-box,
    html[data-theme="light"] .tpl-field-place-box,
    html[data-theme="light"] .tpl-field-swap-box,
    html[data-theme="light"] .tpl-field-pick-box {
      background: #ffffff;
      box-shadow: var(--menu-shadow);
      border: 1px solid var(--card-border);
    }
```

**Line 3996:**

```css
html[data-theme="light"] .tpl-field-pick-box > button[data-add-field] {
      background: var(--soft-fill);
      border-color: var(--border);
    }
```

**Line 4000:**

```css
html[data-theme="light"] .tpl-field-pick-box > button[data-add-field]:active,
    html[data-theme="light"] .tpl-field-pick-box > button[data-add-field]:focus {
      background: var(--accent-soft);
      border-color: var(--ver-bd);
      outline: none;
    }
```

**Line 4006:**

```css
html[data-theme="light"] .tpl-demo-switch {
      background: var(--switch-off);
    }
```

**Line 4009:**

```css
html[data-theme="light"] .tpl-demo-switch.on {
      background: #34c759;
    }
```

**Line 4012:**

```css
html[data-theme="light"] .chat-dd-menu {
      background: #ffffff;
      box-shadow: var(--menu-shadow);
      border-color: var(--card-border);
    }
```

**Line 4017:**

```css
html[data-theme="light"] .sms-saved-toast {
      box-shadow: var(--menu-shadow);
    }
```

**Line 4020:**

```css
html[data-theme="light"] .empty,
    html[data-theme="light"] .sms-hint,
    html[data-theme="light"] #status,
    html[data-theme="light"] .box .lbl,
    html[data-theme="light"] .tpl-ed-hint,
    html[data-theme="light"] .tpl-ed-lbl,
    html[data-theme="light"] .settings-hint,
    html[data-theme="light"] .settings-label {
      color: var(--dim);
    }
```

**Line 4030:**

```css
html[data-theme="light"] .field-label {
      color: var(--muted-2);
      font-weight: 600;
    }
```

**Line 4034:**

```css
html[data-theme="light"] .box .num {
      color: var(--text);
    }
```

**Line 4037:**

```css
html[data-theme="light"] .tpl-picker-item {
      border-color: var(--border);
      background: #ffffff;
    }
```

**Line 4041:**

```css
html[data-theme="light"] .tpl-picker-item:active {
      background: var(--soft-fill);
    }
```

**Line 4044:**

```css
html[data-theme="light"] .row button {
      background: var(--btn-primary-bg);
      color: var(--btn-primary-fg);
      border-radius: var(--radius-sm);
      min-height: 34px;
      padding: 8px 12px;
    }
```

**Line 4051:**

```css
html[data-theme="light"] .num-row-actions button,
    html[data-theme="light"] .hist-actions button {
      border-radius: 8px;
      min-height: 28px;
    }
```

**Line 4056:**

```css
html[data-theme="light"] .tpl-ed-empty {
      background: var(--soft-fill);
      border: 1px solid var(--border);
    }
```

**Line 4060:**

```css
html[data-theme="light"] .field-tools button {
      background: var(--surface);
      border-color: var(--border);
      color: var(--text);
    }
```

**Line 4074:**

```css
html[data-theme="light"] .tpl-chip.unnamed {
      background: rgba(255, 59, 48, 0.10);
      border-color: rgba(255, 59, 48, 0.28);
      color: #c9342a;
    }
```

**Line 4079:**

```css
html[data-theme="light"] .tpl-ed-caret-hint {
      color: var(--dim);
      background: transparent;
    }
```

**Line 4083:**

```css
html[data-theme="light"] .tpl-ed-token {
      color: var(--blue);
      background: var(--accent-soft);
      border-color: var(--ver-bd);
    }
```

**Line 4088:**

```css
html[data-theme="light"] .tpl-pick-demo {
      background: var(--soft-fill);
      border-color: var(--border);
    }
```

**Line 4092:**

```css
html[data-theme="light"] .tpl-picker-edit {
      color: var(--blue);
      background: var(--accent-soft);
      border-color: var(--ver-bd);
    }
```

**Line 4097:**

```css
html[data-theme="light"] .tpl-picker-add-list {
      background: var(--soft-fill);
    }
```

**Line 4100:**

```css
html[data-theme="light"] .tpl-picker-add-list .tpl-add-item {
      background: #ffffff;
    }
```

**Line 4103:**

```css
html[data-theme="light"] .sms-card .sms-copy-btn,
    html[data-theme="light"] .sms-card .sms-edit-btn,
    html[data-theme="light"] .sms-card-head .sms-struct-btn,
    html[data-theme="light"] .sms-card-head .sms-pin-btn,
    html[data-theme="light"] .sms-card-head .sms-del-btn {
      background: var(--surface);
      border-color: var(--border);
      color: var(--dim);
      box-shadow: none;
    }
```

**Line 4113:**

```css
html[data-theme="light"] .sms-card .sms-copy-btn,
    html[data-theme="light"] .sms-card .sms-edit-btn {
      color: var(--text);
    }
```

**Line 4117:**

```css
html[data-theme="light"] .sms-card-head .sms-pin-btn.on {
      background: var(--chip-on-bg);
      border-color: var(--chip-on-bd);
      color: var(--chip-on-fg);
    }
```

**Line 4122:**

```css
html[data-theme="light"] .tpl-field-name-actions button:not(.ok),
    html[data-theme="light"] .tpl-field-place-actions button:not(.ok) {
      background: #ffffff;
      border-color: var(--border);
      color: var(--text);
    }
```

**Line 4128:**

```css
html[data-theme="light"] .chat-dd.open .chat-dd-toggle {
      border-color: rgba(0, 0, 0, 0.12) !important;
    }
```

**Line 4131:**

```css
html[data-theme="light"] .tpl-ed-title-h3:focus,
    html[data-theme="light"] .tpl-ed-sms-card .field-label.tpl-ed-label-inp:focus {
      background: var(--accent-soft-2);
    }
```

**Line 4137:**

```css
/* Light polish pass: contrast & definition (no structure change) */
    html[data-theme="light"] .lim-pick button:not(.on),
    html[data-theme="light"] .tpl-cur-units button:not(.on),
    html[data-theme="light"] .lang-pick button:not(.on),
    html[data-theme="light"] .tpl-demo-chip:not(.on) {
      background: var(--chip-off-bg);
      border: 1px solid var(--border);
      color: var(--chip-off-fg);
    }
```

**Line 4146:**

```css
html[data-theme="light"] .sms-text,
    html[data-theme="light"] textarea.sms-edit,
    html[data-theme="light"] .tpl-ed-textarea,
    html[data-theme="light"] .offer-fields input.field-inp,
    html[data-theme="light"] .offer-fields select.field-inp,
    html[data-theme="light"] .tpl-ed-inp,
    html[data-theme="light"] #field-modal .box input,
    html[data-theme="light"] #field-modal .box select,
    html[data-theme="light"] #field-modal .box textarea {
      border-color: var(--border);
      background: #f7f7fa;
    }
```

**Line 4158:**

```css
html[data-theme="light"] .sms-text:focus,
    html[data-theme="light"] textarea.sms-edit:focus,
    html[data-theme="light"] .tpl-ed-textarea:focus,
    html[data-theme="light"] .offer-fields input.field-inp:focus,
    html[data-theme="light"] .tpl-ed-inp:focus {
      background: #ffffff;
      border-color: var(--focus-bd);
    }
```

**Line 4166:**

```css
html[data-theme="light"] .sms-hint,
    html[data-theme="light"] #status,
    html[data-theme="light"] .field-label {
      color: var(--dim);
    }
```

**Line 4171:**

```css
html[data-theme="light"] .num-row-actions button:not(.row-wa) {
      background: var(--btn-primary-bg);
    }
```

**Line 4174:**

```css
html[data-theme="light"] .bar .go {
      box-shadow: 0 2px 8px rgba(59, 138, 239, 0.28);
    }
```

**Line 4185:**

```css
html.overlay-open[data-theme="light"], html[data-theme="light"] body.overlay-open { background: #7d7d82 !important; }
```

#### `body`

**Line 277:**

```css
body {
      font-family: -apple-system, sans-serif;
      background: var(--bg);
      background-color: var(--bg);
      color: var(--text);
      font-size: 16px;
      line-height: 1.45;
      min-height: 100%;
      min-height: 100svh;
      min-height: 100dvh;
      touch-action: manipulation;
      -webkit-text-size-adjust: 100%;
      text-size-adjust: 100%;
      overflow-x: hidden;
    }
```

**Line 1399:**

```css
/* When editor is open, never let Dial/Templates/Bulk peek through */
    html.tpl-editor-open,
    body.tpl-editor-open {
      /* IMPORTANT: do NOT set overflow:hidden on html/body — on iOS it clips
         position:fixed/absolute footers that sit on the bottom edge. */
      overflow: visible !important;
      overscroll-behavior: none;
      touch-action: none;
      height: 100% !important;
      height: 100dvh !important;
      min-height: 100% !important;
      min-height: 100dvh !important;
      min-height: -webkit-fill-available !important;
      width: 100% !important;
      background: var(--bg) !important;
    }
```

**Line 1415:**

```css
body.tpl-editor-open {
      position: fixed !important;
      inset: 0 !important;
      /* scroll lock without clipping the footer */
      overflow: visible !important;
    }
```

**Line 1421:**

```css
body.tpl-editor-open .app {
      visibility: hidden !important;
      pointer-events: none !important;
    }
```

**Line 1425:**

```css
/* Any blocking modal: stop background scroll (does not hide UI — overlay covers it) */
    html.cc-modal-lock,
    body.cc-modal-lock {
      overflow: hidden !important;
      overscroll-behavior: none;
    }
```

**Line 2493:**

```css
body.popup-open .tpl-ed-foot {
      display: none !important;
    }
```

**Line 2515:**

```css
body.tpl-editor-open #action-bar {
      display: none !important;
      visibility: hidden !important;
      pointer-events: none !important;
    }
```

**Line 4183:**

```css
/* Universal iOS shortfall strip: match page bg to dimmed overlay tone while any popup is open. */
    html.overlay-open, body.overlay-open { background: #070708 !important; }
```

**Line 4186:**

```css
body.overlay-open .app { visibility: visible; }
```

#### `.app`

**Line 292:**

```css
.app {
      max-width: 480px;
      margin: 0 auto;
      min-height: 100%;
      min-height: 100svh;
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
      padding-top: 0;
      padding-bottom: calc(var(--bar) + 24px);
    }
```
#### `.bar`

**Line 3145:**

```css
.bar {
      position: fixed;
      left: 0; right: 0;
      bottom: 0;
      z-index: 200;
      padding: 12px 16px;
      padding-bottom: max(12px, env(safe-area-inset-bottom, 0px));
      background: var(--bg);
      border-top: 1px solid var(--bar-border);
      /* stable: no visualViewport transform — avoids up/down jump */
    }
```

*(Continued in `docs/audit-part2b.md`.)*
