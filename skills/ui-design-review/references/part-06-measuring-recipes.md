> From the Designer Agent Handbook ([full single file](../../../HANDBOOK.md)). References such as "Part 5.4" point to the other files in this folder; [SKILL.md](../SKILL.md) has the map.

## Part 6 — Measuring recipes that worked

These are the techniques behind the gate's numbers. Each one answers a question the eye or a model gets wrong. The code is short Python (Playwright and Pillow) or in-page JavaScript, as illustration: adapt it to your stack. All of it is read-only on the app. It changes nothing on disk or on the server, and it uses made-up data.

### 6.1 Capture the exact build: serve a copy from disk

**The problem:** the development server keeps changing while you check. A picture taken at 14:05 may come from a different build than one taken at 14:20, and then your "before and after" compare means nothing.

**The method:**
1. Copy the build folder the development server serves (its `index.html` and hashed assets).
2. Prove the copy is byte-identical: fetch `index.html` and each asset from the server, and compare their hashes with the copy's.
3. In the capture script, answer every request for the app's own address from the copy. App routes fall back to `index.html`, as a single-page app's server does. Requests to the API still go to the development server unless you stub them.
4. Write the build's file names in the record (for example `index-D9VEeY6w.js` and `index-Du8vfw-Z.css`).

```python
import mimetypes, pathlib
TYPES = {".js": "text/javascript", ".mjs": "text/javascript", ".css": "text/css", ".svg": "image/svg+xml",
         ".woff2": "font/woff2", ".json": "application/json", ".html": "text/html"}

def serve(page, dist, origin="http://localhost:5173"):
    """Answer every request for the app's origin from a copy of its build folder."""
    root = pathlib.Path(dist).resolve()
    def answer(route):
        path = route.request.url[len(origin):].split("?")[0].split("#")[0].lstrip("/")
        f = (root / path).resolve()
        if not path or not f.is_file() or root not in f.parents:
            f = root / "index.html"                       # app routes: the single-page app's entry
        kind = TYPES.get(f.suffix) or mimetypes.guess_type(f.name)[0] or "application/octet-stream"
        route.fulfill(status=200, body=f.read_bytes(), headers={"content-type": kind, "cache-control": "no-store"})
    page.route(origin + "/**", answer)
```

Set the content types explicitly, as `TYPES` does. Some systems map `.js` to `text/plain`, and the browser then refuses to run the app's module scripts.

### 6.2 Reach every state safely: stubs, storage and short waits

- **Stub one request, let the rest through.** For a step that would send an email, answer that request with a canned response:

  ```python
  page.route("**/api/auth/signup-code", lambda route: route.fulfill(
      status=202, content_type="application/json",
      body=json.dumps({"expires_in_minutes": 10, "resend_after_seconds": 60})))
  ```

  Use a handler that takes one parameter: Playwright passes `(route, request)` to handlers that take two. A glob like `**/api/items/42**` doesn't match `/api/items/42/pages/1`. Use a regular expression, `re.compile(r"/api/items/42")`, for "this and everything under it".
- **Record every request** the page makes (`page.on("request", …)`). The record then proves that no real email, payment or AI call was made.
- **Made-up data only:** names like "Test Teacher", addresses like `test.teacher@example.org`, and passwords generated in the script (`"made-up-" + secrets.token_hex(4)`). Never a real password, not even a test account's.
- **States that depend on stored values** (for example, arriving from an invitation link): set the value before the page loads, with a made-up token, and stub the request that would look it up:

  ```python
  ctx.add_init_script("try { sessionStorage.setItem('join-token', 'made-up-design-check-token') } catch (e) {}")
  page.route("**/api/invites/preview", lambda r: r.fulfill(status=200, content_type="application/json",
             body=json.dumps({"organization_name": "Example Academy", "state": "pending"})))
  ```

- **Time-based states:** shorten the wait in the stubbed answer, for example `resend_after_seconds: 2`, then wait 3 seconds to capture the state after the countdown ends.
- **The theme:** set the stored theme value before the page loads (an init script), and emulate the system theme too (Playwright's `color_scheme`). Then both the app's own switch and `prefers-color-scheme` agree.

### 6.3 Keyboard focus as a keyboard user sees it

The focus ring a keyboard user sees (`:focus-visible`) often doesn't appear when a script calls `element.focus()`. So reach focus the way a person does: press Tab until the target is focused, then capture.

```python
for _ in range(30):
    page.keyboard.press("Tab")
    if page.evaluate("document.activeElement.matches('#use-different-email')"):
        break
```

Capture focus states at the narrowest and widest widths in both themes, at least. In the live rounds this found a focus ring crowding a button and covering a separator dot, which no resting-page capture showed.

### 6.4 Tap probes: does a tap land where it should?

**The problem:** a tap area can be bigger than what's drawn. After a target-size fix (for example padding plus a negative margin on an inline link), the invisible tap area can reach into the next element. A tap on that element's top then hits the link above it instead.

**The method:** measure the tap areas' boxes, then ask the page which element is under points just inside the target's top edge:

```js
(sel) => {
  const target = document.querySelector(sel);
  const r = target.getBoundingClientRect();
  return [1, 2, 3, 4, 6, 10].map((d) => {
    const hit = document.elementFromPoint(r.left + r.width / 2, r.top + d);
    return { downPx: d, hitsTarget: !!hit && (hit === target || target.contains(hit)) };
  });
}
```

Also check the horizontal overlap of the two areas: an overlap of 0 px means the areas can't collide.

This is the browser's own hit test, not a finger. Phones' touch adjustment can pick the nearest target, so say so in the record's limits.

**Example (MST):**
- **The fix:** two links ("Use a different email" and "Send again") were given 44 px tap areas.
- **The overlap it caused:** in the invitation state only, a "Sign in" line sits under them, and the areas reached into it. The links are positioned, so their invisible tap area painted above the "Sign in" line and won the tap: a tap 1, 2 or 3 px into the top of "Sign in" hit "Use a different email".
- **The fix for that, tried first:** 28 px of space above the line (`.code-links + .signup { margin-top: 28px }`). Both tap areas then ended 8.6 px above "Sign in", and every probe at 1, 2, 3, 4, 6 and 10 px hit "Sign in", at all 8 views.

### 6.5 A focus ring's air, measured from pixels

**The problem:** a focus ring drawn as a 2 px border on a pseudo-element can straddle device pixels, and its edges are antialiased. Reading its position from the DOM gave nonsense: 0.5 px above and 0 px below at one width. What matters is the space the eye sees between the ring and the letters, and between the ring and the underline.

**The method:**
1. Take a screenshot clipped to the ring's box plus 6 px.
2. For each column inside the ring's side borders, take the column's median colour as the background, since letters and borders are a minority of rows.
3. Mark each pixel that differs from its column's background by more than 48 in any channel.
4. A row where more than 60% of columns differ is a border row.
5. Between the top and bottom borders, the first and last rows with 2 or more differing pixels are the ink: the letters and the underline.
6. The air above is the gap from the inside of the top border to the first ink row, and the air below is the gap from the last ink row to the inside of the bottom border. Divide by the device scale factor to get CSS px.

```python
import io
from PIL import Image

def lum(p): return 0.2126 * p[0] + 0.7152 * p[1] + 0.0722 * p[2]

def ring_air(page, ring, border=2, dsf=2, m=6):
    """ring: the ring's CSS box (left, top, right, bottom). Returns the air above the letters and below the ink."""
    l, t, r, b = ring
    clip = {"x": l - m, "y": t - m, "width": r - l + 2 * m, "height": b - t + 2 * m}
    im = Image.open(io.BytesIO(page.screenshot(clip=clip, animations="disabled"))).convert("RGB")
    W, H = im.size
    x0, x1 = round((m + border + 2) * dsf), W - round((m + border + 2) * dsf)    # inside the side borders
    bg = [sorted((im.getpixel((x, y)) for y in range(H)), key=lum)[H // 2] for x in range(x0, x1)]
    k = [sum(1 for i, x in enumerate(range(x0, x1))
             if max(abs(a - c) for a, c in zip(im.getpixel((x, y)), bg[i])) > 48) for y in range(H)]
    full = 0.6 * (x1 - x0)
    top = next(y for y in range(H) if k[y] > full)
    while k[top] > full: top += 1                                               # first row inside the ring
    bot = next(y for y in range(H - 1, -1, -1) if k[y] > full)
    while k[bot] > full: bot -= 1                                               # last row inside the ring
    ink = [y for y in range(top, bot + 1) if k[y] >= 2]
    return {"above": (ink[0] - top) / dsf, "below": (bot - ink[-1]) / dsf, "inside": (bot + 1 - top) / dsf}
```

**Example (MST):** as built, the ring had 7 px above the letters and 3 px below the underline, so it hugged the underline and read like a double underline. The fix, tried first, moved it 2 px (`inset: 0 -4px 16px` → `inset: 2px -4px 14px`). Measured at all 8 views it gave 5.0 px and 5.0 px, with the tap area unchanged.

### 6.6 Words, lines and phrases

Line breaks change with width, font loading and the theme toggle's own width. Measure them rather than reading them off a picture:

```js
// Is a phrase split across lines? (simple case: the phrase is inside one text node)
(el, phrase) => {
  const node = [...el.childNodes].find((n) => n.nodeType === 3 && n.textContent.includes(phrase));
  const i = node.textContent.indexOf(phrase);
  const r = document.createRange(); r.setStart(node, i); r.setEnd(node, i + phrase.length);
  return new Set([...r.getClientRects()].map((x) => Math.round(x.top))).size > 1;   // true = split
}
```

The polish script does this for every block: it groups words into lines by their rectangles' tops. That's how it finds widows ("one word on the last line") and split phrases ("4 / more tries", "Sign / in") without returning any text.

**Example (MST):**
- **A name split by its line break:** in an invitation banner, "Example / Academy." split the school's name at every width. The proposed fix was `text-wrap: balance`, with the name kept together by a no-break space or `white-space: nowrap`.
- **A hint with three shapes:** the hint "…Check spam or junk." left "junk." alone on a line at 768 and 1440, split "spam / or junk." at 390, and fitted at 1024. That was one sentence in three shapes. The proposed fix was two fixed short lines.

### 6.7 Gaps, padding and drawn shapes

- **Padding:** the card's box against its first and last children's boxes, on all four sides, at every width.
  - **Example (MST):** 24/24 px at 390, 36/36 at 768 and 1440, and 30 at 1024. The 1024 value was a deliberate short-window rule.
- **Gaps between elements:** the next element's top minus the previous element's bottom. Say whether you measured boxes or ink.
  - **Example (MST):** a critic measured the gaps round a banner from the text baselines (31.5 px above and 20.5 below). The boxes said 24 and 16, which come from the banner's own `margin: 0 16px`. Both readings agreed in direction, so the finding was real, but only the box numbers can be turned into a fix.
- **Shapes in an illustration** (SVG drawings, icons) have no useful DOM boxes. Measure them in pixels: scan one row or column of the picture for runs of colour, and measure the gap between runs. This is how a critic's "the document almost touches the circle" was checked. It was 1 px at 1024 and 1440, and the same as in the earlier build, so the problem was older than the change.

### 6.8 Try the fix before recommending it

Inject the proposed CSS into the captured page, then measure the same facts at every view:

```python
page.add_style_tag(content=".code-links .link-button { padding-block: 12px; margin-block: -12px; }")
```

- **Save the "tried" pictures** (crops of the component at every view). They're the evidence the built fix will be compared against (6.9).
- **Measure the neighbours too,** not just the fixed element: tap probes (6.4), gaps (6.7) and wrapping (6.6). Most regressions sit one element over.
- **Recommend only the exact rule you tried,** with its values.

### 6.9 Compare two runs: "built equals tried" and "nothing else moved"

For each picture with the same name in both runs:

```python
from PIL import Image, ImageChops
a, b = Image.open(old).convert("RGB"), Image.open(new).convert("RGB")
result = "size changed" if a.size != b.size else (ImageChops.difference(a, b).getbbox() or "identical")
# a box (x0, y0, x1, y1) in image px: divide by the scale factor for CSS px
```

For each view's measurements, walk every `[x, y, w, h]` box in both JSON files and list every box that changed by more than 0.5 px.

- **Built equals tried:** the built page's crops are pixel-identical to the tried crops. Then the Developer built exactly what was measured.
- **Nothing else moved:** every difference between this run and the last is one you expected (the fixed elements), or time-based (a countdown's digits). **Open every differing picture** to confirm, and list the expected differences in the record.
- **Example (MST):** every box in 36 views and every picture were compared with the previous run.
  - No box moved, and 50 pictures were identical.
  - The rest differed only where expected: the two fixes, plus 13 pictures with one countdown box of 16–59 × 22 image px ("0:57" against "0:58", "1:00" against "0:59"), because each screenshot was taken a second earlier or later.
  - All 13 were opened side by side on one contact sheet.

### 6.10 Contact sheets

A contact sheet is one image holding many pictures, each labelled with its file name. It lets you open 8 or 16 pictures in one look and makes it obvious when one is missing or odd.
- **Cards and crops:** 2 columns, 400 px wide each.
- **Phone pages:** 4 columns, 200 px wide each.
- **Wide pages:** 2 columns, about 410 px wide each.

Open each sheet. Then open any picture at full size where the sheet is too small to judge a detail, which applies to every crop that a claim is about.

### 6.11 Tooling traps we hit

- **A hidden browser pane** freezes page-enter fades, so pictures come out dim or blank while the page's text is complete. Check the page text before calling a screen blank, and capture headless or with the pane visible.
- **Scripts that rewrite records:** a newline inside a markdown table cell breaks the table. Join lines with `<br>`, and check the row count before and after any scripted edit of a shared file. Re-read a shared file just before editing it: other agents change it while you work.
- **Windows laptops writing files for Linux servers** can add CRLF line endings. A shell that rewrites backslash escapes (`\u…`, `\r`) can corrupt generated code. Write files with an editor tool, or as bytes, and count line endings from the bytes.
- **Times:** run `date -u` before writing any time. Estimated times drifted 15–25 minutes in one project.
- **Retries:** after a dropped connection, never re-run a whole remote script that calls paid services. Check what already ran, then run only what's missing.
