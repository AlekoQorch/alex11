# Cold Caller audit — Part 2b (continuation)

Continues from `docs/audit-part2a.md`.

---


**Line 3156:**

```css
.bar .go {
      width: 100%;
      padding: 16px;
      border: none;
      border-radius: var(--radius-md);
      background: var(--green);
      color: var(--cta-fg);
      font-size: 17px;
      font-weight: 700;
      font-family: inherit;
      letter-spacing: -0.01em;
      box-shadow: 0 1px 2px rgba(77, 159, 255, 0.22);
      transition: transform .1s ease, opacity .12s ease, filter .12s ease;
    }
```

**Line 3170:**

```css
.bar .go:active { transform: scale(0.985); filter: brightness(0.96); }
```

**Line 3171:**

```css
.bar .go:disabled { opacity: 0.45; pointer-events: none; box-shadow: none; }
```

**Line 3172:**

```css
.bar .stop {
      width: 100%;
      padding: 14px;
      border: 1px solid var(--red);
      border-radius: 14px;
      background: transparent;
      color: var(--red);
      font-size: 16px;
      font-family: inherit;
    }
```
#### `#tpl-editor`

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

**Line 1398:**

```css
#tpl-editor.hide { display: none !important; }
```

**Line 4180:**

```css
#tpl-editor .tpl-ed-body { overflow-y: auto; }
```

#### `html.tpl-editor-open`

NOT FOUND

#### `body.tpl-editor-open`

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

**Line 2515:**

```css
body.tpl-editor-open #action-bar {
      display: none !important;
      visibility: hidden !important;
      pointer-events: none !important;
    }
```

#### `.tpl-ed-head`

**Line 1431:**

```css
.tpl-ed-head {
      flex: 0 0 auto;
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 12px 14px calc(12px);
      padding-top: calc(28px + env(safe-area-inset-top, 0px));
      border-bottom: 1px solid var(--line);
      background: var(--surface);
    }
```

**Line 1441:**

```css
.tpl-ed-head h2 {
      flex: 1;
      margin: 0;
      font-size: 15px;
      font-weight: 700;
      letter-spacing: 0.02em;
      text-align: center;
      line-height: 1.25;
      padding-top: 2px;
    }
```

#### `.tpl-ed-steps`

**Line 1469:**

```css
.tpl-ed-steps {
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 12px 12px 14px;
      background: var(--bg);
      /* overflow-x:auto ჭრის ღილაკების ქვედა რკალს — აქ არ გვჭირდება */
    }
```

#### `.tpl-ed-step`

**Line 1477:**

```css
.tpl-ed-step {
      flex: 1 1 0;
      box-sizing: border-box;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 0;
      min-height: 40px;
      padding: 10px 8px;
      border: 1px solid var(--border);
      border-radius: 999px;
      background: transparent;
      color: var(--dim);
      font-size: 12px;
      font-weight: 600;
      font-family: inherit;
      line-height: 1.35;
      white-space: nowrap;
      overflow: visible;
      cursor: pointer;
    }
```

**Line 1498:**

```css
.tpl-ed-step.on {
      border-color: var(--chip-on-bd);
      color: var(--chip-on-fg);
      background: var(--chip-on-bg);
    }
```

#### `.tpl-ed-body`

**Line 2220:**

```css
.tpl-ed-body {
      flex: 1 1 auto;
      min-height: 0;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      overscroll-behavior: contain;
      padding: 14px 14px 10px;
      padding-bottom: 90px;
      background: var(--bg);
    }
```

#### `.tpl-ed-foot`

**Line 2035:**

```css
.tpl-ed-foot #tpl-ed-back,
    .tpl-ed-foot #tpl-ed-next {
      flex: 1 1 0;
    }
```

**Line 2496:**

```css
.tpl-ed-foot button {
      flex: 1 1 0;
      margin: 0;
      padding: 11px 10px;
      border-radius: 10px;
      font-size: 15px;
      font-weight: 600;
      font-family: inherit;
      letter-spacing: -0.01em;
      border: 1px solid var(--border);
      background: var(--chip-off-bg);
      color: var(--text);
    }
```

**Line 2509:**

```css
.tpl-ed-foot .tpl-ed-save,
    .tpl-ed-foot #tpl-ed-next {
      border-color: transparent;
      background: var(--btn-primary-bg);
      color: var(--btn-primary-fg);
    }
```

**Line 4181:**

```css
.tpl-ed-foot { overflow: visible !important; padding-bottom: calc(env(safe-area-inset-bottom, 0px) + 34px) !important; }
```

#### `.overlay`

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

**Line 4187:**

```css
.overlay,
    .tpl-field-pick,
    .tpl-field-name,
    .tpl-field-place {
      box-shadow: 0 100vh 0 100vh rgba(0, 0, 0, 0.55);
    }
```

#### `.tpl-field-pick`

**Line 2059:**

```css
.tpl-field-pick.hide { display: none !important; }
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

#### `.tpl-field-pick-box`

**Line 2060:**

```css
.tpl-field-pick-box {
      flex: 0 1 auto;
      width: min(420px, 100%);
      max-height: 100%;
      min-height: 0;
      margin: 0;
      padding: 14px;
      border: 1px solid var(--border);
      border-radius: 16px;
      background: var(--elevated);
      overflow-x: hidden;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      box-sizing: border-box;
      box-shadow: 0 16px 40px rgba(0, 0, 0, 0.55);
    }
```

**Line 2083:**

```css
.tpl-field-pick-box > button[data-add-field] {
      display: flex;
      flex-direction: column;
      align-items: stretch;
      gap: 10px;
      width: 100%;
      margin: 0 0 8px;
      padding: 12px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: var(--bg);
      color: var(--text);
      font-family: inherit;
      text-align: left;
      cursor: pointer;
    }
```

**Line 2099:**

```css
.tpl-field-pick-box > button[data-add-field]:active {
      border-color: var(--focus-bd);
      background: var(--accent-soft-2);
    }
```

**Line 2421:**

```css
.tpl-field-pick-box {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
```

**Line 2432:**

```css
.tpl-field-pick-box > button[data-add-field] {
      display: flex;
      flex-direction: column;
      gap: 3px;
      padding: 13px 14px;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      background: var(--soft-fill);
      color: var(--text);
      font-family: inherit;
      text-align: left;
      cursor: pointer;
      transition: background .12s ease, border-color .12s ease, transform .1s ease;
    }
```

**Line 2446:**

```css
.tpl-field-pick-box > button[data-add-field]:active {
      transform: scale(0.99);
      background: var(--accent-soft);
      border-color: var(--ver-bd);
    }
```

**Line 2451:**

```css
.tpl-field-pick-box > button[data-add-field] strong { font-size: 14px; }
```

**Line 2452:**

```css
.tpl-field-pick-box > button[data-add-field] .tpl-pick-head span,
    .tpl-field-pick-box > button[data-add-field] .tpl-demo-label {
      font-size: 12px;
      color: var(--dim);
    }
```

**Line 2461:**

```css
.tpl-field-pick-box > button[data-add-field] .tpl-demo-chip.on {
      color: #fff;
      color: var(--chip-on-fg);
    }
```
#### `.tpl-field-name`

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

**Line 1640:**

```css
.tpl-field-name.hide { display: none; }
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

#### `.tpl-field-place`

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

**Line 1843:**

```css
.tpl-field-place.hide { display: none; }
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

#### `body.popup-open`

**Line 2493:**

```css
body.popup-open .tpl-ed-foot {
      display: none !important;
    }
```

#### `body.overlay-open`

**Line 4183:**

```css
/* Universal iOS shortfall strip: match page bg to dimmed overlay tone while any popup is open. */
    html.overlay-open, body.overlay-open { background: #070708 !important; }
```

**Line 4186:**

```css
body.overlay-open .app { visibility: visible; }
```

#### `html.overlay-open`

**Line 4185:**

```css
html.overlay-open[data-theme="light"], html[data-theme="light"] body.overlay-open { background: #7d7d82 !important; }
```

### 3.3 Full JS of requested functions / listeners

#### `layoutFieldPickCover`

Lines 5952–5956:

```javascript
5952|    function layoutFieldPickCover() {
5953|      const pick = $('tpl-field-pick');
5954|      if (!pick || pick.classList.contains('hide')) return;
5955|      if (pick.parentElement !== document.body) document.body.appendChild(pick);
5956|    }
```

#### `clearFieldPickCover`

Lines 5942–5944:

```javascript
5942|    function clearFieldPickCover() {
5943|      window.__ccPickMetrics = null;
5944|    }
```

#### `clearFieldPickShellOverrides`

Lines 5939–5941:

```javascript
5939|    function clearFieldPickShellOverrides() {
5940|      // No-op: never mutate html/body/#tpl-editor geometry from the field picker.
5941|    }
```

#### `openFieldPick`

Lines 5957–5973:

```javascript
5957|    function openFieldPick(opts = {}) {
5958|      const pick = $('tpl-field-pick');
5959|      if (!pick) return;
5960|      tplEditorState.insertAtCursor = !!opts.insertAtCursor;
5961|      const ed = $('tpl-ed-text');
5962|      if (tplEditorState.insertAtCursor) {
5963|        if (ed && (document.activeElement === ed || ed.contains(document.activeElement))) rememberTplCaret();
5964|      }
5965|      const title = $('tpl-field-pick-title');
5966|      if (title) {
5967|        title.textContent = tplEditorState.insertAtCursor ? uiT('pickFieldHere') : uiT('pickFieldAdd');
5968|      }
5969|      pick.classList.remove('hide');
5970|      pick.setAttribute('aria-hidden', 'false');
5971|      layoutFieldPickCover();
5972|      syncTplPopupOpenClass();
5973|    }
```

#### `closeFieldPick`

Lines 5974–5982:

```javascript
5974|    function closeFieldPick() {
5975|      const pick = $('tpl-field-pick');
5976|      if (!pick) return;
5977|      pick.classList.add('hide');
5978|      pick.setAttribute('aria-hidden', 'true');
5979|      tplEditorState.insertAtCursor = false;
5980|      clearFieldPickCover();
5981|      syncTplPopupOpenClass();
5982|    }
```

#### `bindFieldPickCover`

NOT FOUND

#### `syncTplModalToKeyboard`

Lines 6061–6101:

```javascript
6061|    function syncTplModalToKeyboard(overlayId, boxSel) {
6062|      const overlay = $(overlayId);
6063|      if (!overlay || overlay.classList.contains('hide')) return;
6064|      const vv = window.visualViewport;
6065|      const box = overlay.querySelector(boxSel || '.tpl-field-place-box, .tpl-field-name-box, .send-modal-inner, .box');
6066|      // NEVER shrink the overlay to visualViewport — that leaves a hole where
6067|      // Dial/Templates peek through under the keyboard. Keep full-screen cover;
6068|      // only constrain the dialog box and pad the bottom for the keyboard.
6069|      overlay.style.top = '';
6070|      overlay.style.left = '';
6071|      overlay.style.right = '';
6072|      overlay.style.bottom = '';
6073|      overlay.style.height = '';
6074|      overlay.style.width = '';
6075|      overlay.style.transform = '';
6076|
6077|      const layoutH = window.innerHeight || document.documentElement.clientHeight || 0;
6078|      const vvTop = vv ? Math.max(0, vv.offsetTop || 0) : 0;
6079|      const vvH = vv ? Math.max(180, Math.round(vv.height || layoutH)) : layoutH;
6080|      const kb = Math.max(0, layoutH - vvTop - vvH);
6081|      const keyboardOpen = kb > 72;
6082|      if (keyboardOpen) {
6083|        overlay.style.paddingBottom = (kb + 10) + 'px';
6084|      } else {
6085|        overlay.style.paddingBottom = '';
6086|      }
6087|
6088|      if (box) {
6089|        const apply = () => {
6090|          const cs = getComputedStyle(overlay);
6091|          const pt = parseFloat(cs.paddingTop) || 0;
6092|          const pb = parseFloat(cs.paddingBottom) || 0;
6093|          const byOverlay = Math.max(140, (overlay.clientHeight || 0) - pt - pb);
6094|          const byVisible = Math.max(140, vvH - 20);
6095|          box.style.maxHeight = Math.min(byOverlay, byVisible) + 'px';
6096|          box.style.height = '';
6097|        };
6098|        apply();
6099|        requestAnimationFrame(apply);
6100|      }
6101|    }
```

#### `syncTplPlaceToKeyboard`

Lines 6271–6276:

```javascript
6271|    function syncTplPlaceToKeyboard() {
6272|      // Never resize #tpl-editor here
6273|      clearTplEditorKeyboardLayout();
6274|      TPL_VIEWPORT_MODALS.forEach(m => syncTplModalToKeyboard(m.id, m.box));
6275|      syncModalScrollLockFromDom();
6276|    }
```

#### `bindTplPlaceKeyboard`

Lines 6277–6374:

```javascript
6277|    function bindTplPlaceKeyboard() {
6278|      if (window.__ccTplPlaceKbBound) return;
6279|      window.__ccTplPlaceKbBound = true;
6280|      const syncPopups = () => {
6281|        TPL_VIEWPORT_MODALS.forEach(m => syncTplModalToKeyboard(m.id, m.box));
6282|      };
6283|      const onVvScroll = () => {
6284|        if (document.body.classList.contains('tpl-editor-open')) {
6285|          try { window.scrollTo(0, 0); } catch (_) {}
6286|          return;
6287|        }
6288|        syncTplPlaceToKeyboard();
6289|      };
6290|      const onVvResize = () => {
6291|        if (!document.body.classList.contains('tpl-editor-open')) {
6292|          syncTplPlaceToKeyboard();
6293|          return;
6294|        }
6295|        const vv = window.visualViewport;
6296|        const vvH = vv ? (vv.height || 0) : 0;
6297|        const innerH = window.innerHeight || 0;
6298|        // Keyboard closed: visual viewport is back near full layout height.
6299|        if (vvH >= innerH - 5) {
6300|          restoreEditorAfterKeyboard();
6301|        } else {
6302|          // Keyboard open: keep frozen height, do not shrink.
6303|          applyTplEditorFrozenHeight();
6304|        }
6305|        syncPopups();
6306|      };
6307|      const onWinResize = () => {
6308|        if (!document.body.classList.contains('tpl-editor-open')) {
6309|          syncTplPlaceToKeyboard();
6310|          return;
6311|        }
6312|        if (isTplEditorEditable(document.activeElement)) {
6313|          applyTplEditorFrozenHeight();
6314|        } else {
6315|          freezeTplEditorHeight(false);
6316|          restoreEditorAfterKeyboard();
6317|        }
6318|        syncPopups();
6319|      };
6320|      if (window.visualViewport) {
6321|        window.visualViewport.addEventListener('resize', onVvResize);
6322|        window.visualViewport.addEventListener('scroll', onVvScroll);
6323|      }
6324|      window.addEventListener('resize', onWinResize);
6325|      window.addEventListener('pageshow', () => {
6326|        if (document.body.classList.contains('tpl-editor-open')) restoreEditorAfterKeyboard();
6327|      });
6328|      window.addEventListener('orientationchange', () => setTimeout(() => {
6329|        if (document.body.classList.contains('tpl-editor-open')) {
6330|          freezeTplEditorHeight(true);
6331|          restoreEditorAfterKeyboard();
6332|          syncPopups();
6333|          return;
6334|        }
6335|        syncTplPlaceToKeyboard();
6336|      }, 200));
6337|      document.addEventListener('focusin', e => {
6338|        const t = e.target;
6339|        if (!t || !t.closest) return;
6340|        if (!t.matches || !t.matches('input, textarea, select, [contenteditable="true"]')) return;
6341|        const inEditor = t.closest('#tpl-editor');
6342|        if (inEditor) {
6343|          clearTplEditorKeyboardLayout();
6344|          return;
6345|        }
6346|        const inScope = t.closest('#tpl-fill-modal, #field-modal, #tpl-field-name, #tpl-field-swap, #tpl-field-place');
6347|        if (!inScope) return;
6348|        setTimeout(() => {
6349|          try { t.scrollIntoView({ block: 'center', behavior: 'smooth' }); } catch (_) {}
6350|          onWinResize();
6351|        }, 80);
6352|        setTimeout(onWinResize, 320);
6353|      });
6354|      document.addEventListener('focusout', e => {
6355|        const t = e.target;
6356|        if (!isTplEditorEditable(t)) return;
6357|        scheduleRestoreEditorAfterKeyboard();
6358|      });
6359|      // Tap chrome (Done / outside field): blur first so keyboard closes before the action.
6360|      const blurEditorEditableOnChromeTouch = (e) => {
6361|        const active = document.activeElement;
6362|        if (!isTplEditorEditable(active)) return;
6363|        const target = e.target;
6364|        if (target && target.closest && target.closest('input, textarea, select, [contenteditable="true"]')) return;
6365|        try { active.blur(); } catch (_) {}
6366|      };
6367|      ['#tpl-ed-foot', '.tpl-ed-head', '.tpl-ed-steps'].forEach((sel) => {
6368|        document.querySelectorAll(sel).forEach((el) => {
6369|          if (el.__ccTplEdBlurBound) return;
6370|          el.__ccTplEdBlurBound = true;
6371|          el.addEventListener('touchstart', blurEditorEditableOnChromeTouch, { passive: true });
6372|        });
6373|      });
6374|    }
```

#### `clearTplEditorKeyboardLayout`

Lines 6167–6198:

```javascript
6167|    function clearTplEditorKeyboardLayout() {
6168|      // Fullscreen editor must stay full-viewport — never shrink to visualViewport.
6169|      // While open, preserve the frozen inline height/top so the keyboard cannot shrink it.
6170|      const ed = $('tpl-editor');
6171|      const editorOpen = !!(ed && !ed.classList.contains('hide') && document.body.classList.contains('tpl-editor-open'));
6172|      if (ed) {
6173|        ed.style.left = '';
6174|        ed.style.right = '';
6175|        ed.style.bottom = '';
6176|        ed.style.width = '';
6177|        ed.style.maxHeight = '';
6178|        ed.style.minHeight = '';
6179|        ed.style.transform = '';
6180|        if (editorOpen && tplEditorFrozenH) {
6181|          applyTplEditorFrozenHeight();
6182|        } else {
6183|          ed.style.removeProperty('height');
6184|          ed.style.removeProperty('min-height');
6185|          ed.style.removeProperty('top');
6186|          ed.style.removeProperty('bottom');
6187|          ed.style.removeProperty('max-height');
6188|        }
6189|      }
6190|      const body = document.body;
6191|      if (body) {
6192|        body.style.height = '';
6193|        body.style.minHeight = '';
6194|        body.style.top = '';
6195|        body.style.bottom = '';
6196|        body.style.transform = '';
6197|      }
6198|    }
```

#### `setTplEditorAppCover`

Lines 6206–6243:

```javascript
6206|    function setTplEditorAppCover(on) {
6207|      const root = document.documentElement;
6208|      const body = document.body;
6209|      const bar = $('action-bar');
6210|      if (on) {
6211|        if (!body.classList.contains('tpl-editor-open')) {
6212|          window.__ccTplEdScrollY = window.scrollY || window.pageYOffset || 0;
6213|        }
6214|        root.classList.add('tpl-editor-open');
6215|        body.classList.add('tpl-editor-open');
6216|        body.style.overflow = 'hidden';
6217|        // Keep Start bar out of the way — footer is inside #tpl-editor flex column
6218|        if (bar) bar.classList.add('hide');
6219|        try {
6220|          const meta = document.querySelector('meta[name="theme-color"]');
6221|          const cs = getComputedStyle(document.documentElement);
6222|          const bg = (cs.getPropertyValue('--bg') || '').trim();
6223|          if (meta && bg) meta.setAttribute('content', bg);
6224|        } catch (_) {}
6225|        clearTplEditorKeyboardLayout();
6226|      } else {
6227|        root.classList.remove('tpl-editor-open');
6228|        body.classList.remove('tpl-editor-open');
6229|        body.style.overflow = '';
6230|        body.style.top = '';
6231|        try { if (typeof applyTheme === 'function') applyTheme(currentTheme(), false); } catch (_) {}
6232|        clearTplEditorKeyboardLayout();
6233|        const y = window.__ccTplEdScrollY || 0;
6234|        requestAnimationFrame(() => { try { window.scrollTo(0, y); } catch (_) {} });
6235|        // restore dial/bulk bar visibility for current tab (same rule as goTab)
6236|        try {
6237|          if (bar) {
6238|            const v = document.querySelector('.tabs button.on')?.dataset?.v || 'dial';
6239|            bar.classList.toggle('hide', v !== 'dial' && v !== 'bulk');
6240|          }
6241|        } catch (_) {}
6242|      }
6243|    }
```

#### `syncModalScrollLockFromDom`

Lines 6244–6270:

```javascript
6244|    function syncModalScrollLockFromDom() {
6245|      const root = document.documentElement;
6246|      const body = document.body;
6247|      if (body.classList.contains('tpl-editor-open')) {
6248|        root.classList.remove('cc-modal-lock');
6249|        body.classList.remove('cc-modal-lock');
6250|        return;
6251|      }
6252|      const anyOpen = TPL_VIEWPORT_MODALS.some(m => {
6253|        const el = $(m.id);
6254|        return el && !el.classList.contains('hide');
6255|      });
6256|      if (anyOpen) {
6257|        if (!body.classList.contains('cc-modal-lock')) {
6258|          window.__ccModalScrollY = window.scrollY || window.pageYOffset || 0;
6259|        }
6260|        root.classList.add('cc-modal-lock');
6261|        body.classList.add('cc-modal-lock');
6262|        body.style.overflow = 'hidden';
6263|      } else if (body.classList.contains('cc-modal-lock')) {
6264|        root.classList.remove('cc-modal-lock');
6265|        body.classList.remove('cc-modal-lock');
6266|        body.style.overflow = '';
6267|        const y = window.__ccModalScrollY || 0;
6268|        requestAnimationFrame(() => { try { window.scrollTo(0, y); } catch (_) {} });
6269|      }
6270|    }
```

#### `restoreEditorAfterKeyboard`

Lines 6136–6152:

```javascript
6136|    function restoreEditorAfterKeyboard() {
6137|      const ed = document.getElementById('tpl-editor');
6138|      if (!ed || document.body.classList.contains('tpl-editor-open') === false) return;
6139|      try { window.scrollTo(0, 0); } catch (_) {}
6140|      if (!tplEditorFrozenH) {
6141|        tplEditorFrozenH = Math.max(window.innerHeight || 0, document.documentElement.clientHeight || 0);
6142|      }
6143|      tplEditorFrozenH = Math.max(
6144|        tplEditorFrozenH || 0,
6145|        window.innerHeight || 0,
6146|        document.documentElement.clientHeight || 0
6147|      );
6148|      applyTplEditorFrozenHeight();
6149|      try { document.documentElement.scrollTop = 0; } catch (_) {}
6150|      try { document.body.scrollTop = 0; } catch (_) {}
6151|      try { ed.scrollTop = 0; } catch (_) {}
6152|    }
```

#### `updateOverlayBg`

Lines 11976–11982:

```javascript
11976|      function updateOverlayBg() {
11977|        const anyOpen = !!document.querySelector(
11978|          '.overlay:not(.hide), .tpl-field-pick:not(.hide), .tpl-field-name:not(.hide), .tpl-field-place:not(.hide)'
11979|        );
11980|        document.documentElement.classList.toggle('overlay-open', anyOpen);
11981|        document.body.classList.toggle('overlay-open', anyOpen);
11982|      }
```

#### `updatePopupOpenClass`

NOT FOUND

#### `openTplEditor`

Lines 7117–7156:

```javascript
7117|    function openTplEditor(tplId, isNew) {
7118|      lockAllSmsEditing();
7119|      closeFieldPick();
7120|      clearFieldVals('__preview__');
7121|      tplEditorState.id = tplId || '';
7122|      tplEditorState.isNew = !!isNew;
7123|      tplEditorState.open = true;
7124|      tplEditorState.fromBuiltin = false;
7125|      if (isNew) {
7126|        tplEditorState.draft = emptyTplDraft();
7127|      } else {
7128|        const draft = draftFromExistingTpl(tplId);
7129|        if (!draft) return;
7130|        tplEditorState.draft = draft;
7131|        tplEditorState.fromBuiltin = !isCustomSmsId(tplId) && !!builtinCatalogEntry(tplId);
7132|      }
7133|      if ($('tpl-ed-heading')) {
7134|        $('tpl-ed-heading').textContent = isNew ? uiT('tplAdd') : uiT('tplEdit');
7135|        $('tpl-ed-heading').setAttribute('data-i18n', isNew ? 'tplAdd' : 'tplEdit');
7136|      }
7137|      if ($('tpl-ed-title')) {
7138|        $('tpl-ed-title').value = getTplDraft().title || '';
7139|        $('tpl-ed-title').readOnly = false;
7140|        $('tpl-ed-title').disabled = false;
7141|      }
7142|      if ($('tpl-ed-desc')) $('tpl-ed-desc').value = getTplDraft().description || '';
7143|      loadTplRichText(getTplDraft().text || '');
7144|      const ed = $('tpl-editor');
7145|      if (ed) {
7146|        ed.classList.remove('hide');
7147|        ed.setAttribute('aria-hidden', 'false');
7148|      }
7149|      setTplEditorAppCover(true);
7150|      bindTplPlaceKeyboard();
7151|      // Freeze full height BEFORE any focus — keyboard must not redefine this value.
7152|      tplEditorFrozenH = Math.max(window.innerHeight || 0, document.documentElement.clientHeight || 0);
7153|      applyTplEditorFrozenHeight();
7154|      setTplEditorStep(1);
7155|      // Do not auto-focus title — keep footer visible on first open (no keyboard yet).
7156|    }
```

#### `closeTplEditor`

Lines 7157–7186:

```javascript
7157|    function closeTplEditor({ discard } = {}) {
7158|      const id = tplEditorState.id;
7159|      const wasNew = tplEditorState.isNew;
7160|      closeFieldPick();
7161|      closeTplFieldNamePrompt();
7162|      hideTplFieldSwapUi();
7163|      closeTplFieldPlace();
7164|      clearFieldVals('__preview__');
7165|      tplEditorState.open = false;
7166|      tplEditorState.id = '';
7167|      tplEditorState.isNew = false;
7168|      tplEditorState.fromBuiltin = false;
7169|      tplEditorState.draft = null;
7170|      tplEditorState.step = 1;
7171|      const ed = $('tpl-editor');
7172|      if (ed) {
7173|        ed.classList.add('hide');
7174|        ed.setAttribute('aria-hidden', 'true');
7175|      }
7176|      clearTplEditorFrozenHeight();
7177|      setTplEditorAppCover(false);
7178|      if ($('field-modal') && !$('field-modal').classList.contains('hide')) {
7179|        document.body.style.overflow = 'hidden';
7180|      }
7181|      renderSmsList();
7182|      if (id && !discard && !wasNew) {
7183|        const card = document.querySelector(`.sms-card[data-id="${id}"]`);
7184|        if (card) card.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
7185|      }
7186|    }
```

#### `setTplEditorStep`

Lines 6948–6976:

```javascript
6948|    function setTplEditorStep(step) {
6949|      const s = Math.max(1, Math.min(4, Number(step) || 1));
6950|      tplEditorState.step = s;
6951|      document.querySelectorAll('#tpl-editor [data-tpl-step]').forEach(el => {
6952|        el.classList.toggle('hide', String(el.dataset.tplStep) !== String(s));
6953|      });
6954|      document.querySelectorAll('#tpl-editor [data-tpl-step-btn]').forEach(btn => {
6955|        btn.classList.toggle('on', String(btn.dataset.tplStepBtn) === String(s));
6956|      });
6957|      const back = $('tpl-ed-back');
6958|      const next = $('tpl-ed-next');
6959|      const save = $('tpl-ed-save');
6960|      if (back) back.classList.toggle('hide', s <= 1);
6961|      if (next) next.classList.toggle('hide', s >= 4);
6962|      if (save) save.classList.toggle('hide', s < 4);
6963|      if (s === 2) {
6964|        loadTplRichText(getTplDraft().text || '');
6965|        renderTplTokenBar();
6966|        setTimeout(() => {
6967|          const ed = $('tpl-ed-text');
6968|          if (!ed) return;
6969|          focusTplEditorField(ed);
6970|          rememberTplCaret();
6971|          updateTplCaretHint();
6972|        }, 40);
6973|      }
6974|      if (s === 3) renderTplEditorFields();
6975|      if (s === 4) refreshTplPreview();
6976|    }
```

#### `applyTheme`

Lines 8397–8415:

```javascript
8397|    function applyTheme(theme, persist) {
8398|      const t = theme === 'light' ? 'light' : 'dark';
8399|      document.documentElement.setAttribute('data-theme', t);
8400|      document.documentElement.style.colorScheme = t;
8401|      const meta = document.querySelector('meta[name="theme-color"]');
8402|      if (meta) {
8403|        const cs = getComputedStyle(document.documentElement);
8404|        meta.setAttribute('content', (cs.getPropertyValue('--theme-meta') || '').trim() || (t === 'light' ? '#f2f2f7' : '#0a1020'));
8405|      }
8406|      const scheme = document.querySelector('meta[name="color-scheme"]');
8407|      if (scheme) scheme.setAttribute('content', t);
8408|      document.querySelectorAll('#theme-toggle [data-theme-set]').forEach(b => {
8409|        b.classList.toggle('on', b.dataset.themeSet === t);
8410|      });
8411|      $('open-settings')?.classList.toggle('on', currentTab() === 'settings');
8412|      if (persist !== false) {
8413|        try { localStorage.setItem(THEME_KEY, t); } catch {}
8414|      }
8415|    }
```

#### MutationObserver / visualViewport / focusin / focusout / resize / pageshow

Listener keyword hits (`docs/index.html:line`):

```
6321:        window.visualViewport.addEventListener('resize', onVvResize);
6322:        window.visualViewport.addEventListener('scroll', onVvScroll);
6324:      window.addEventListener('resize', onWinResize);
6325:      window.addEventListener('pageshow', () => {
6337:      document.addEventListener('focusin', e => {
6354:      document.addEventListener('focusout', e => {
6693:      window.addEventListener('resize', () => {
11865:    window.addEventListener('pageshow', onAppVisible);
11965:      window.addEventListener('resize', settle);
11967:      window.addEventListener('pageshow', settle);
11984:        const mo = new MutationObserver(updateOverlayBg);
11987:      window.addEventListener('pageshow', updateOverlayBg);
```

Full `bindOverlayOpenBg` IIFE (MutationObserver + `pageshow` + startup `updateOverlayBg`):

Lines 11975–11989:

```javascript
11975|    (function bindOverlayOpenBg() {
11976|      function updateOverlayBg() {
11977|        const anyOpen = !!document.querySelector(
11978|          '.overlay:not(.hide), .tpl-field-pick:not(.hide), .tpl-field-name:not(.hide), .tpl-field-place:not(.hide)'
11979|        );
11980|        document.documentElement.classList.toggle('overlay-open', anyOpen);
11981|        document.body.classList.toggle('overlay-open', anyOpen);
11982|      }
11983|      try {
11984|        const mo = new MutationObserver(updateOverlayBg);
11985|        mo.observe(document.body, { subtree: true, attributes: true, attributeFilter: ['class'] });
11986|      } catch (_) {}
11987|      window.addEventListener('pageshow', updateOverlayBg);
11988|      updateOverlayBg();
11989|    })();
```

Note: `visualViewport` / `focusin` / `focusout` / `resize` / `pageshow` (editor) listeners live inside `bindTplPlaceKeyboard` above. Additional `pageshow` also in the IIFE above.

### 3.4 Grep results

#### `tplEditorFrozenH`

```
6102:    let tplEditorFrozenH = 0;
6110:      if (!ed || !tplEditorFrozenH) return;
6115:      ed.style.setProperty('height', tplEditorFrozenH + 'px', 'important');
6116:      ed.style.setProperty('min-height', tplEditorFrozenH + 'px', 'important');
6131:      if (force || !tplEditorFrozenH || h > tplEditorFrozenH) {
6132:        tplEditorFrozenH = h;
6140:      if (!tplEditorFrozenH) {
6141:        tplEditorFrozenH = Math.max(window.innerHeight || 0, document.documentElement.clientHeight || 0);
6143:      tplEditorFrozenH = Math.max(
6144:        tplEditorFrozenH || 0,
6157:      tplEditorFrozenH = 0;
6180:        if (editorOpen && tplEditorFrozenH) {
7152:      tplEditorFrozenH = Math.max(window.innerHeight || 0, document.documentElement.clientHeight || 0);
```

#### `kb-open`

NOT FOUND

#### `popup-open`

```
2493:    body.popup-open .tpl-ed-foot {
5950:      document.body.classList.toggle('popup-open', open);
```

#### `overlay-open`

```
4184:    html.overlay-open, body.overlay-open { background: #070708 !important; }
4185:    html.overlay-open[data-theme="light"], html[data-theme="light"] body.overlay-open { background: #7d7d82 !important; }
4186:    body.overlay-open .app { visibility: visible; }
11974:    /* Universal overlay strip tone: sync html/body.overlay-open with any open popup (no geometry). */
11980:        document.documentElement.classList.toggle('overlay-open', anyOpen);
11981:        document.body.classList.toggle('overlay-open', anyOpen);
```

#### `coverBottom`

NOT FOUND

#### `measureCssFillHeight`

NOT FOUND

#### `measureSafeAreaInsets`

NOT FOUND

#### `style.height`

```
6073:      overlay.style.height = '';
6096:          box.style.height = '';
6192:        body.style.height = '';
6382:      overlay.style.height = '';
6389:        box.style.height = '';
6401:        overlay.style.height = '';
6408:          box.style.height = '';
```

#### `style.minHeight`

```
6178:        ed.style.minHeight = '';
6193:        body.style.minHeight = '';
```

#### `style.top`

```
6069:      overlay.style.top = '';
6194:        body.style.top = '';
6230:        body.style.top = '';
6378:      overlay.style.top = '';
6397:        overlay.style.top = '';
6577:      hStart.style.top = (s.top - prect.top) + 'px';
6579:      hEnd.style.top = (e.bottom - prect.top) + 'px';
9307:        ta.style.top = '0';
```

#### `style.bottom`

```
6072:      overlay.style.bottom = '';
6175:        ed.style.bottom = '';
6195:        body.style.bottom = '';
6381:      overlay.style.bottom = '';
6400:        overlay.style.bottom = '';
```

#### `document.body.style.overflow`

```
7179:        document.body.style.overflow = 'hidden';
7290:      document.body.style.overflow = 'hidden';
9469:      document.body.style.overflow = 'hidden';
9703:      document.body.style.overflow = 'hidden';
9905:      document.body.style.overflow = 'hidden';
```

#### `:has(`

```
2635:    .sms-card:has(.chat-dd.open) { z-index: 6; }
2914:    .offer-fields .field-label:has(+ select.field-inp) {
2926:    .offer-fields .field-label:has(+ .lim-pick) {
3036:    .offer-check:has(input:checked) {
3073:    .offer-check:has(input:checked) .offer-check-hint {
3105:    .offer-check:has(input:checked) .offer-switch {
3108:    .offer-check:has(input:checked) .offer-switch::after {
3907:    html[data-theme="light"] .offer-check:has(input:checked) {
```

#### `scrollTo(`

```
6139:      try { window.scrollTo(0, 0); } catch (_) {}
6234:        requestAnimationFrame(() => { try { window.scrollTo(0, y); } catch (_) {} });
6268:        requestAnimationFrame(() => { try { window.scrollTo(0, y); } catch (_) {} });
6285:          try { window.scrollTo(0, 0); } catch (_) {}
```

---

## SECTION 4 — STATIC CHECKS

### 4.1 `uiT(` / `uiTf(` inside `UI_I18N` literal

(none)

### 4.2 Keys used via `uiT`/`uiTf` missing from ka / en

Missing in `UI_I18N.ka`:

```
noFillFields
```

Missing in `UI_I18N.en`:

```
noFillFields
```

### 4.3 Functions defined but never called

(Heuristic: identifier never appears elsewhere in `docs/index.html`.)

```
5153: looksGeorgian
5334: addCustomSmsTpl
5586: fieldTypeLabel
5592: fieldLayoutLabel
5939: clearFieldPickShellOverrides
6854: moveTplField
6865: reorderTplFieldTo
7281: openFieldModal
8198: translateKaToEn
8778: getDialNum
8866: syncSmsNum
9619: applyTemplateFieldsFromDraft
9961: draftFromCards
9995: msgLooksIncomplete
10385: finishBulkOne
10463: goNextBulk
10580: toggleSmsEditing
```

### 4.4 Duplicate CSS selectors

```
lines [446, 572]: .num-inp:focus
lines [2060, 2421]: .tpl-field-pick-box
lines [2076, 2426]: .tpl-field-pick-title
lines [2083, 2432]: .tpl-field-pick-box > button[data-add-field]
lines [2099, 2446]: .tpl-field-pick-box > button[data-add-field]:active
lines [2208, 2465]: .tpl-field-pick-cancel
```

### 4.5 `localStorage.*` not inside `try/catch`

(Brace-stack heuristic.)

```
8598:      localStorage.setItem('nums', getNumsText());
8909:      localStorage.removeItem('hist');
9020:      localStorage.setItem('hist', JSON.stringify(h.slice(0, 50)));
10120:      localStorage.setItem('bulk_nums', getBulkNumsText());
11813:    $('clr-hist').onclick = () => { localStorage.removeItem('hist'); showHist(); };
11883:    const saved = localStorage.getItem('nums');
11886:    const savedBulk = localStorage.getItem('bulk_nums');
11914:    if (!localStorage.getItem('permAsked')) {
11916:      localStorage.setItem('permAsked', '1');
```

### 4.6 Counts

- `confirm(`: **7**
- `window.prompt(`: **2**
- `alert(`: **0**

```
confirm:
8908:      if (!confirm(uiT('confirmClrHist'))) return;
8914:      if (!confirm(uiT('confirmClrNums'))) return;
8919:      if (!confirm(uiT('confirmClrBulk'))) return;
8924:      if (!confirm(uiT('confirmClrCustom'))) return;
11031:        if (!confirm(uiT('confirmDelTpl'))) return;
11055:        if (!confirm(uiT('confirmDelField'))) return;
11377:        if (!confirm(uiT('confirmDelField'))) return;
window.prompt:
11695:      const t = window.prompt('ჩასვი ნომრები აქ (თითო ხაზზე ან მძიმით):');
11795:      const t = window.prompt('ჩასვი ნომრები აქ (თითო ხაზზე ან მძიმით):');
alert:
NOT FOUND
```

### 4.7 `docs/index.html` size

- Bytes: **469989**
- Lines: **11994**

---

## SECTION 5 — KNOWN PROBLEM LOG

### 5.1 Path: open template editor → step 2 → tap `#tpl-ed-text` → close keyboard → tap “+ ველის დამატება”

No fixes. Code-derived path:

1. **`openTplEditor(...)`**
   - `#tpl-editor`: remove `hide`, set aria; `tplEditorState.open = true`
   - calls **`setTplEditorAppCover(true)`** → `html`/`body` **add** `tpl-editor-open`; may touch overflow via **`syncModalScrollLockFromDom`** (`cc-modal-lock` on `html`/`body` when other modals)
   - sets **`tplEditorFrozenH`** from `innerHeight` / `clientHeight`
   - **`setTplEditorStep(...)`** shows step UI

2. **Step 2** — `#tpl-ed-next` → `setTplEditorStep(step+1)`: toggles step panels / `tplEditorState.step`; `#tpl-ed-text` visible

3. **Tap `#tpl-ed-text`** — `focusin` in **`bindTplPlaceKeyboard`**: if inside `#tpl-editor` → **`clearTplEditorKeyboardLayout()`** then return. Viewport resize may call **`freezeTplEditorHeight`** / keep `tplEditorFrozenH` and set `#tpl-editor` `height`/`min-height` important

4. **Close keyboard** — `focusout` on editor editable → **`scheduleRestoreEditorAfterKeyboard()`** → delayed **`restoreEditorAfterKeyboard()`** (re-applies frozen height on `#tpl-editor` while `body.tpl-editor-open`). Chrome touch on `#tpl-ed-foot` / `.tpl-ed-head` / `.tpl-ed-steps` may `blur()` first. `visualViewport` resize/scroll, `window` resize/`pageshow` also call restore when editor open

5. **Tap `#tpl-ed-insert-field`**
   - `mousedown`/`touchstart`: **`rememberTplCaret()`**
   - `click`: **`openFieldPick({ insertAtCursor: true })`**

6. **`openFieldPick`**
   - `#tpl-field-pick`: remove `hide`, `aria-hidden=false`, title text
   - **`layoutFieldPickCover()`**: may `document.body.appendChild(pick)`
   - **`syncTplPopupOpenClass()`**: `body.classList.toggle('popup-open', ...)`

7. **CSS / observer side effects**
   - `body.popup-open` rules (e.g. `.tpl-ed-foot`)
   - `.tpl-field-pick` overlay + `box-shadow: 0 100vh …`
   - MutationObserver → **`updateOverlayBg()`** → `html`/`body` toggle **`overlay-open`** → background `#070708` / light `#7d7d82`

8. **NOT FOUND on path:** `bindFieldPickCover`, `updatePopupOpenClass` (actual: `syncTplPopupOpenClass`). `clearFieldPickShellOverrides` is no-op / unused.

Insert-field bindings:

```
11215|    const insertFieldBtn = $('tpl-ed-insert-field');
11216|    insertFieldBtn?.addEventListener('mousedown', e => {
11217|      e.preventDefault(); // ტექსტიდან ფოკუსი არ მოხსნას — კურსორი შენარჩუნდეს
11218|      rememberTplCaret();
11219|    });
11220|    insertFieldBtn?.addEventListener('touchstart', () => {
11221|      rememberTplCaret();
11222|    }, { passive: true });
11223|    insertFieldBtn?.addEventListener('click', e => {
11224|      e.preventDefault();
11225|      if (!tplEditorState.open) return;
11226|      openFieldPick({ insertAtCursor: true });
11227|    });
```
### 5.2 Places that add/remove classes on `html` or `body`

```
12:      document.documentElement.setAttribute('data-theme', theme);
15:      document.documentElement.setAttribute('data-theme', 'dark');
5950:      document.body.classList.toggle('popup-open', open);
6214:        root.classList.add('tpl-editor-open');
6215:        body.classList.add('tpl-editor-open');
6227:        root.classList.remove('tpl-editor-open');
6228:        body.classList.remove('tpl-editor-open');
6248:        root.classList.remove('cc-modal-lock');
6249:        body.classList.remove('cc-modal-lock');
6260:        root.classList.add('cc-modal-lock');
6261:        body.classList.add('cc-modal-lock');
6264:        root.classList.remove('cc-modal-lock');
6265:        body.classList.remove('cc-modal-lock');
8399:      document.documentElement.setAttribute('data-theme', t);
11980:        document.documentElement.classList.toggle('overlay-open', anyOpen);
11981:        document.body.classList.toggle('overlay-open', anyOpen);
```

Boot `data-theme` on `documentElement`:

```
12:      document.documentElement.setAttribute('data-theme', theme);
13:      document.documentElement.style.colorScheme = theme;
15:      document.documentElement.setAttribute('data-theme', 'dark');
16:      document.documentElement.style.colorScheme = 'dark';
```

*End of Part 2.*
