---
name: web-browser-fetch
description: Use when a page cannot be read with a plain HTTP fetch — 403/429, a challenge page ("Just a moment...", Cloudflare, DDoS-Guard, QRATOR, servicepipe), a cookie/TLS check, or content that only appears after JavaScript. Also use for web research on such sites (marketplaces, classifieds, listing sites): driving the system chromium through patchright from a short script, learning the canonical filter URL, verifying a filter really applied, paginating, extracting JSON-LD instead of regex-ing text, and the human-in-the-loop step for a captcha. Triggers: 403 on fetch, "Just a moment", cloudflare block, anti-bot, "не открывается страница", "нужно прочитать форум", captcha, JS-only page, dump rendered text, "поиск объявлений", "спарси выдачу", site filters, JSON-LD extraction.
---

# Reading a page a plain fetch cannot reach

Order of attempts, cheapest first:

1. `webfetch` (plain HTTP). If it returns 200 with the content — stop.
2. If it returns 403 / a challenge page / an empty SPA shell, drive a real browser: below.

Do not guess that "the site is down" from a 403. A 403 from an anti-bot edge and a challenge
page are the normal case for forums, shops and government sites.

## One host, several mechanisms

Reachability is a property of the **page type**, not of the domain. Measured on one classifieds
site: listing pages came back through plain HTTP as 1.4 MB of server-rendered HTML with every card
and price in it, while a listing-detail page of the same host answered the same fetch with an
8196-byte challenge shell and no data at all.

So before scripting a run of 100 URLs, probe one URL of each type (listing, detail, API/JSON
endpoint) and pick the cheapest mechanism that works for that type. A single working listing page
is no evidence that detail pages are readable, and the reverse.

## Requirements

- `uv` on PATH.
- A chromium binary (`command -v chromium`; any Chromium/Chrome path works — pass it as
  `executable_path`).
- Run on the host, not inside a container: a container often has no working DNS, and a
  headed browser needs a display.

## The script

`patchright` is a Playwright build whose automation markers are removed; with the system chromium
it presents an ordinary browser. Save as `fetch.py`:

```python
import sys, pathlib, time
from patchright.sync_api import sync_playwright

outdir = pathlib.Path("/tmp/opencode/fetch")
outdir.mkdir(parents=True, exist_ok=True)
status = outdir / "status"
sentinel = outdir / "go"        # operator: "the page is ready / captcha solved"
closer = outdir / "close"       # operator: "you may close the window"

def report(word):
    status.write_text(word + "\n")

MARKERS = ("just a moment", "checking your browser", "verify you are human",
           "ddos-guard", "qrator", "servicepipe", "cloudflare", "attention required",
           "кто здесь", "все в порядке, но", "убедиться, что вы человек",
           "подтвердите, что вы не робот", "проверка браузера", "доступ ограничен")

def challenged(page):
    try:
        title = (page.title() or "").lower()
        body = page.evaluate("document.body ? document.body.innerText.slice(0, 600) : ''") or ""
    except Exception:
        return True                       # mid-navigation: not a page yet
    blob = title + " " + body.lower()
    return (not title) or any(m in blob for m in MARKERS)

def settle(page, rounds=15):
    """Lazy lists grow on scroll and on "load more"; scroll until neither helps."""
    last = -1
    for _ in range(rounds):
        grew = False
        for sel in ("text=Показать ещё", "text=Загрузить ещё", "text=Load more", "text=Show more"):
            try:
                el = page.locator(sel).first
                if el.count() and el.is_visible():
                    el.click(timeout=1500)
                    time.sleep(1.2)
                    grew = True
            except Exception:
                pass
        page.mouse.wheel(0, 20000)
        time.sleep(1.2)
        h = page.evaluate("document.body.scrollHeight")
        if h != last:
            last, grew = h, True
        if not grew:
            break
    return last

def save_pdf(ctx, page, path):
    """A snapshot that survives DOM quirks. page.pdf() is headless-only; the CDP call works headed."""
    import base64
    try:
        cdp = ctx.new_cdp_session(page)
        res = cdp.send("Page.printToPDF", {"printBackground": True})
        path.write_bytes(base64.b64decode(res["data"]))
        cdp.detach()
        return True
    except Exception as e:
        print("pdf failed:", e)
        return False

def clear_overlays(page):
    """Cookies/consent/subscribe modals cover the content; take them away before dumping."""
    page.keyboard.press("Escape")
    # only labels that CLOSE a dialog. "More options", "Continue", "Settings", "Learn more"
    # navigate away -- clicking them once sent a page to Google's cookie policy and I blamed the site.
    words = ("reject all", "accept all", "decline", "отклонить все", "принять все",
             "got it", "понятно", "close", "закрыть")
    clicked = 0
    for el in page.query_selector_all("button, [role=button], a"):
        try:
            if not el.is_visible():
                continue
            t = (el.inner_text() or "").strip().lower()
            if t and any(w in t for w in words) and len(t) < 40:
                before = page.url
                el.click(timeout=500)
                clicked += 1
                if page.url != before:          # the click navigated: undo it at once
                    page.goto(before, wait_until="domcontentloaded", timeout=60000)
                if clicked >= 6:
                    break
        except Exception:
            pass
    # last resort: hide big fixed/sticky layers that swallow the page
    hidden = page.evaluate("""() => {
        let n = 0;
        for (const el of document.querySelectorAll('body *')) {
            const r = el.getBoundingClientRect();
            const cs = getComputedStyle(el);
            if ((cs.position === 'fixed' || cs.position === 'sticky') &&
                r.width * r.height > 0.25 * innerWidth * innerHeight) {
                el.style.setProperty('display', 'none', 'important');
                n++;
            }
        }
        return n;
    }""")
    return clicked, hidden

def preflight(url):
    """Does the host answer HTTP at all from this exit? A TCP connect is not enough: a filtered
    port can open and the TLS/HTTP layer be reset (ERR_CONNECTION_CLOSED), which is exactly what a
    network-level block looks like. Any HTTP status means reachable, including 403."""
    import urllib.request, urllib.error
    req = urllib.request.Request(url, method="HEAD",
                                 headers={"User-Agent": "Mozilla/5.0"})
    try:
        urllib.request.urlopen(req, timeout=8)
        return True, ""
    except urllib.error.HTTPError as e:
        return True, f"HTTP {e.code}"      # answers, even if it refuses us
    except Exception as e:
        return False, f"{type(e).__name__}: {e}"

import os, errno, sys as _sys
LOCK = outdir / "run.lock"
try:
    _fd = os.open(LOCK, os.O_CREAT | os.O_EXCL | os.O_WRONLY)
    os.write(_fd, str(os.getpid()).encode())
    os.close(_fd)
except OSError as e:
    if e.errno == errno.EEXIST:
        report("busy: another run holds the profile")
        print("BUSY: another run holds the profile (touch /tmp/opencode/fetch/close to end it)")
        sys.exit(2)
    raise

def release():
    try:
        LOCK.unlink()
    except OSError:
        pass

for url in sys.argv[1:]:
    # The browser is the only authority on connectivity: it applies the operator's network
    # settings (proxy, DNS, QUIC). The urllib probe below is a rough guess, opt-in only.
    if not os.environ.get("PREFLIGHT"):
        break
    ok, why = preflight(url)
    if not ok:
        report("unreachable")
        print(f"{url}\tUNREACHABLE\t{why}")
        release()
        sys.exit(0)

with sync_playwright() as p:
    ctx = p.chromium.launch_persistent_context(
        "/tmp/opencode/browser-profile",
        executable_path="/usr/bin/chromium",
        headless=False,
        args=["--no-sandbox", "--disable-blink-features=AutomationControlled"],
        viewport={"width": 1280, "height": 1000},
    )
    page = ctx.pages[0] if ctx.pages else ctx.new_page()
    for url in sys.argv[1:]:
        name = url.rstrip("/").split("/")[-1][:80].replace("?", "_") or "page"
        try:
            report("loading")
            page.goto(url, wait_until="domcontentloaded", timeout=60000)
            for _ in range(1200):              # up to ~20 min, no deadline by design
                if not challenged(page) or sentinel.exists():
                    break
                report("challenge")
                time.sleep(1)
            if sentinel.exists():
                sentinel.unlink()
            time.sleep(3)
            # forums hide half of the page in spoilers: open them by class, then take both
            # representations -- innerText is structured but skips display:none, textContent
            # has everything but loses line breaks
            opened = page.evaluate("""() => {
                let n = 0;
                const sel = '[class*="spoil"], [class*="spoiler"], .collapsed, .collapsible';
                document.querySelectorAll(sel).forEach(e => {
                    try { if (e.tagName !== 'A') { e.click(); n++; } } catch (err) {}
                });
                document.querySelectorAll('details').forEach(d => { if (!d.open) { d.open = true; n++; } });
                return n;
            }""")
            time.sleep(1)
            # a consent wall is a *different* page that looks perfectly valid: compare URLs
            import urllib.parse as _up
            want = _up.urlparse(url)
            got = _up.urlparse(page.url)
            if got.hostname and want.hostname and not got.hostname.endswith(
                    want.hostname.split(".")[-2] + "." + want.hostname.split(".")[-1]):
                for label in ("Reject all", "Отклонить все", "Alle ablehnen",
                              "Tout refuser", "Rechazar todo"):
                    try:
                        b = page.get_by_role("button", name=label)
                        if b.count():
                            b.first.click(timeout=2000)
                            time.sleep(3)
                            break
                    except Exception:
                        pass
                got = _up.urlparse(page.url)
                reg = lambda h: ".".join(h.split(".")[-2:])
                if reg(got.hostname) != reg(want.hostname):
                    report("redirected: " + page.url)
                    print(f"{name}\tREDIRECTED\t{page.url}")
                    page.goto(url, wait_until="domcontentloaded", timeout=60000)
                    time.sleep(4)
            settle(page)
            dismiss = clear_overlays(page)
            time.sleep(1)
            txt = page.evaluate("document.body.innerText") or ""
            full = page.evaluate("document.body.textContent || ''")
            import re as _re
            full = _re.sub(r'[ \t]+', ' ', full)
            full = _re.sub(r'\n{3,}', '\n\n', full)
            # a preview + a counter the agent can judge semantically, not by marker lists
            title = page.title() or ""
            (outdir / "preview.txt").write_text(
                f"url: {page.url}\ntitle: {title}\nchars: {len(txt)} visible / {len(full)} with hidden"
                f"\nspoilers opened: {opened}\npopups: {dismiss}\n---\n" + txt[:500])
            (outdir / f"{name}.txt").write_text(txt)
            (outdir / f"{name}.full.txt").write_text(full)
            save_pdf(ctx, page, outdir / f"{name}.pdf")
            # "loaded" is not "real page": a challenge body is short and still a challenge
            blob = ((page.title() or "") + " " + txt).lower()
            if len(txt) < 3000 and any(m in blob for m in MARKERS):
                report("challenge_content")
            else:
                report("ok")
            print(f"{name}\t{len(txt)}\t{page.title()}")
        except Exception as e:
            report("error")
            print(f"{name}\tERR\t{e}")

    # The window stays open until the operator says it may close.
    for _ in range(7200):
        if closer.exists():
            closer.unlink()
            break
        time.sleep(1)
    ctx.close()
    release()
```

Run it:

```
uv run --python 3.13 --with patchright --no-project fetch.py URL [URL ...]
```

First run downloads patchright (a few tens of MB) and takes a minute; later runs are quick.
Run it in the background when a page may need a human: the script waits for the sentinel.

## The captcha is the one manual step, and it needs an open-ended window

A real captcha cannot and should not be solved by the script. So do not put a deadline on the run:

- start the script **in the background, without any timeout** (the shell tool's background mode,
  `nohup`, `setsid … &` — whatever the environment offers);
- tell the owner plainly: a browser window is open on the page, solve the checkbox / finish the
  login-free steps, and say when it is ready — or, if they prefer, `touch
  /tmp/opencode/fetch/go`;
- then **stop and wait for the owner's message**. Do not sleep, poll the output file, or re-check
  the window: a person needs minutes, and the notification will arrive anyway;
- when the owner says "ready", touch the sentinel if they did not (one file per page), let the
  script finish the dump and read the files.

The wait loop inside the script is unbounded on purpose: a 60-second cap turns a solved captcha
into a failed run, and repeating the run loses the profile's cookie.

## Judge the content, not the marker list

Every site invents its own interstitial, so no list of strings covers them; a marker list is a hint,
not the test. The test is **semantic**: does the extracted text look like the thing that was asked
for?

The script writes `preview.txt` (`title`, `chars`, first 500 characters of the body). After one look
at it, ask:

- a forum thread: the thread title, author/post blocks, page counter;
- a search or listing: item titles with prices/sizes, a results count, filters;
- an article: paragraphs, a heading, a date.

If the preview is a short page of boilerplate with one sentence about checking the browser — it is an
interstitial, whatever it is called. Then: tell the operator, keep the window open, wait. Do not
build a bigger marker list; the next site will have a new wording.

## One look, then the operator: a challenge is a stop sign

The script writes `/tmp/opencode/fetch/status` (`loading`, `challenge`, `ok`). That exists so the
agent can tell a challenge apart **without** touching the window:

1. start the run in the background;
2. wait about five seconds — one look at the status file, not a poll loop;
3. `challenge` means: tell the operator immediately what to click, say the window stays open, and
   then **stop and wait for their message**. Do not start another run, do not re-navigate, do not
   close the window: on a bot-protected site the clock is short and a second window can get the
   profile banned;
4. `ok` means the dump is there: read the files.

A challenge that clears by itself exists, but the agent cannot know that in advance, so the default
is always "ask the operator now", never "wait and see".

## One window, one run: the window belongs to the operator

- **Never start a second run while one is going.** The persistent profile directory is a lock: a
  second chromium on the same profile either fails or steals the window, and both runs then report
  nonsense.
- **Never put a deadline on a run the operator may have to touch.** A timed probe that closes the
  window after N seconds takes the browser away mid-click; the wait must be unbounded and end on
  the operator's signal (a message or the `go` file).
- **Do not diagnose by restarting while the operator is looking at the page.** If a run ends with a
  challenge page, the first move is to ask what is on screen, not to launch a debug copy.
- **The window stays open after a captcha until the operator says it may close.** A captcha means:
  announce it, wait, and do not let the script exit-and-close while the person is still working in
  it. The script above blocks on `/tmp/opencode/fetch/close` after the dump for exactly this reason;
  the agent touches that file only when the operator says "done".
- When the run is handed to the operator, say what is expected (click the checkbox, finish the
  login-free steps) and then **stop and wait**. The next action is the operator's message.

### A dismissal click can navigate, and then you blame the site

Measured: a consent dialog ("Before you continue…") has **Reject all / Accept all / More options**,
and only the first two close it; "More options" is a link to a policy page. A generic dismissal pass
that clicks "anything that looks like consent" landed on `policies.google.com/technologies/cookies`
and the next hour was spent diagnosing a redirect the script had caused itself.

- click **only** labels that close: `Reject all`, `Accept all`, `Close`, `Got it` (and their
  translations); never `More options`, `Settings`, `Learn more`, `Continue`;
- after each click compare `page.url` with the pre-click value and navigate back if it changed;
- treat "the page redirected on its own" as a claim that needs the same evidence as any other: if the
  operator's plain open of the same URL does not redirect, the redirect was yours.

## Overlays and banners: the page is full but covered

Cookie consent, a newsletter modal, a "download the app" sheet and a chat bubble can cover the part
you need while the dump looks complete. Clear them before extracting, and do it generically:

- `Escape` first, it closes most modals;
- click buttons whose text is a dismissal (`Принять`, `Согласен`, `Понятно`, `Закрыть`, `Accept`,
  `Got it`, `Continue`), short labels only, a handful of clicks;
- as a last resort hide elements whose computed `position` is `fixed`/`sticky` and whose box covers a
  quarter of the viewport -- that is a cover, not content;
- report how many were dismissed in the preview (`popups: (2, 1)`) so a later reader knows the page
  was modified.

Never accept a login wall or a subscription in the operator's name: a modal that wants credentials is
"ask the operator", not "click through".

## Hidden content: spoilers, tabs, "read more"

A forum or a wiki hides most of its text in collapsibles, and `innerText` skips it (it only returns
what is rendered). Measured on one 4pda thread page: **13 420 visible characters against 43 912 in
`textContent`** -- a dump from `innerText` alone loses two thirds of the page and there is no
symptom of that.

- take **both**: `innerText` (structure, line breaks) and `textContent` (everything, flat);
- try to open the collapsibles first: `details`, `[aria-expanded="false"]`, and the site's own
  classes (`[class*="spoil"]`, `[class*="spoiler"]`, `.collapsed`);
- report both sizes in the preview (`chars: N visible / M with hidden`) -- a big gap means hidden
  content you have not read;
- when searching a dump, search the `.full.txt` too, or the answer will be "not there" while the
  text is there, folded.

## Verify before trusting the result

- The printed title must be the real page title, not a challenge.
- A few hundred bytes is a challenge or an error page; a forum thread or an article is tens of
  kilobytes. Check the size before reading.
- Two different URLs of the same site must give different text; identical sizes usually mean a
  catch-all error page.

## A filter in the URL is a claim: check the count

A filter visible in the address bar has not necessarily been applied. Measured on a listing site:
`.../<city>?price_to=770` returned **792** results, the same URL with a guessed
`/pets-allowed/` path segment returned the same **792**, and only the URL produced by *clicking*
the filter control returned **103**. An hour went into guessing segment names while the list stayed
unfiltered.

- **Learn the filter URL by clicking, not by guessing.** Click the control once in the browser,
  then read `page.url` — the site itself tells you the path/query shape. Guessed `sorting=`/
  `filter=` parameters are usually ignored without an error.
- **Compare counts with and without the filter.** Take the number the page prints ("N results",
  "Prikaži N oglasa", "1 733 advertisements"). Unchanged number = filter did not apply. Never accept
  a filtered URL whose count you never compared.
- **Card badges are not the filter condition.** A card may lack the badge and still match, and a
  badge may be missing on the very listings the filter selected (the server filters on one field,
  the card renders another). Judge the filter by the count plus a few opened items, not by badges.
- **Promoted/sponsored cards bypass filters.** "Premium", "TOP" and ad rails appear in a filtered
  list by design; do not count them as evidence that filtering failed, and drop them from the
  result set if they violate the condition.

## Pagination: the first screen is not the result set

A search or listing page shows one slice of its results, and there are three mechanisms. Take
pagination into account or the answer is "there is no such product" when the product is on the
next screen.

1. **A page parameter in the URL** (`page=`, `st=`, `start=`, `offset=`, `p=`): fetch each page as
   its own URL, keep the page number in the dump's file name, stop after N pages or when a page
   brings no new item titles.
2. **Infinite scroll**: the list grows as you scroll. Scroll to the bottom in a loop until the
   document height stops changing, then dump. A dump taken without scrolling is the first screen
   only — this is the most common silent mistake on marketplaces.
3. **A button** ("Показать ещё", "Загрузить ещё", "Load more", "Следующая", a "›" chevron): click
   it while it exists and visible, waiting for the list to grow between clicks.

Ready-made loop that handles 1-3 (call it after the page has loaded):

```python
last = -1
for _ in range(15):
    grew = False
    for sel in ("text=Показать ещё", "text=Загрузить ещё", "text=Load more",
                "button:has-text('Показать ещё')", "a:has-text('Следующая')"):
        try:
            el = page.locator(sel).first
            if el.count() and el.is_visible():
                el.click(timeout=2000); time.sleep(1.5); grew = True
        except Exception:
            pass
    page.mouse.wheel(0, 20000); time.sleep(1.5)
    h = page.evaluate("document.body.scrollHeight")
    if h != last:
        last, grew = h, True
    if not grew:
        break
```

Rules that keep it honest:

- **Verify the next page is really another page**: extract the item titles of page 1 and page 2
  and compare the sets. Same byte count proves nothing (2 of 3 pages above were within 1% of each
  other in size); a non-zero overlap is normal (sponsored/recommended blocks repeat), a full
  overlap means the parameter was ignored and you fetched page 1 twice.
- **Dedupe by title**, not by position: sponsored blocks repeat across pages.
- A page parameter that answers "nothing found" usually means the site paginates by scroll or by a
  button, not that the result set is empty. Change the mechanism, do not change the conclusion.
- Say which pages were covered. "First screen only" is a legitimate answer if it is stated.

## Finding one specific product: relevance order is not a catalog

The failure mode that matters: a search returns pages of near-misses and the one item you want is
there, just ranked below them, so you conclude "it is not sold". Search results are ranked by the
site's own model, not by your requirement.

- **Generate query variants and merge the results**: synonyms and the way sellers spell it
  (`300х300`, `300x300`, `300*300`, "300 на 300"), the material name in each form the trade uses
  (`FR-4`, `FR4`, `СТЭФ`, "стеклотекстолит"), plus a qualifier the title usually carries
  ("лист", "плита", colour, grade). Fetch each variant (one page each is enough), then merge and
  dedupe by title.
- **Use the site's own controls, not guessed URL parameters.** Sort and filters have stable labels
  in the UI ("Сначала дешёвые", "Показать все", thickness/size facets) and clicking them works when
  a hand-written `sorting=`/`filter=` does not. After sorting, check that it took: the first price
  must be the lowest on the page. If it is not, the parameter was ignored.
- **The product page is a better catalog than search.** Its "similar"/"recommended"/"also viewed"
  rail contains the same item class from other sellers; harvest those links.
- **Filter numerically, not by position.** Extract sizes/thicknesses from the titles with a regex
  and drop the ones that do not satisfy the requirement; a list sorted by relevance is not a list
  sorted by fit.
- **Never quote a crossed-out price as the value of an item.** Marketplaces show "-73%" against an
  invented list price. Take the price band from several sellers of the same item (or the
  "cheaper/faster" hint inside the card) and say the band, not the discount.
- **Never conclude "not sold" from two or three pages of relevance order.** Say what was tried
  (queries, pages, controls) and what was not.

## When the front page is unreachable, look for a side door

A site can refuse its HTML page and still serve machine-readable endpoints. For a video id,
`https://www.youtube.com/oembed?url=<watch-url>&format=json` returns title, author and thumbnail
without any JavaScript -- it answered while the results page was being closed at the TLS layer.
Other common side doors: `?format=json`, `/api/`, RSS (`/rss`, `/feed`), OpenGraph tags on a cached
copy. Try one before declaring a host unusable.

## Say the failure plainly, in the operator's terms

Three different failures look alike from the outside and need three different sentences. Do not
report any of them as "the page did not load" or keep retrying quietly:

- **The host does not answer** (`net::ERR_CONNECTION_CLOSED`, timeouts, DNS failures, or a `curl`
  that returns `000`): the site is unreachable from this exit. Say that, with the host and the error,
  and stop. Measured example: a video site answered `000` after 10 s from one network while a
  classifieds site answered `200` in the same second -- nothing was wrong with the browser.
- **A block page** ("access denied / problem with IP"): the same sentence, plus "this needs a
  different exit, it is your call".
- **An interstitial with a puzzle**: "there is a captcha in the open window, please solve it, the
  window stays".

The script runs a TCP preflight before opening a browser and reports `unreachable` with the socket
error, so a dead host never produces a window or a retry loop.

## Reality check: the four ways a page refuses to be read

Measured on a spread of real sites (forum, marketplace, classifieds, video search, price
aggregator, developer forum) with the same script:

| what you see | what it means | what to do |
|---|---|---|
| title says "access denied / problem with IP" | IP-level block, no puzzle to solve | say so plainly; a different network is the operator's call, never a silent workaround. Verified: the same profile and the same script returned 1 488 listings (22 201 visible characters, 71 prices) once the operator changed the exit IP -- so do not go hunting for a browser-side cause |
| short page, title "404" or a generic site title | the URL is wrong, not the site | fix the URL; do not report "site unavailable" |
| short page, one sentence about verifying the browser | interstitial, wording varies | ask the operator, keep the window open |
| full page but the list is short | lazy loading / nav-first layout | scroll before dumping; read past the first screen |

Numbers from one run, as a sanity scale: a real listing gave **58 781** visible characters for
25 798 items; a real forum thread **13 420** visible / **43 851** with spoilers; a challenge page
**761-1 849** characters; a block page **761** with the reason in the title.

## A PDF snapshot is the fallback that survives everything

Alongside the text dumps, keep a PDF of the page: it does not care about spoilers, tabs, collapsed
"read more", hidden JSON or a layout that innerText flattens. `page.pdf()` alone is **headless-only**;
in a visible window it throws, so use the DevTools call instead:

```python
cdp = ctx.new_cdp_session(page)
res = cdp.send("Page.printToPDF", {"printBackground": True})
path.write_bytes(base64.b64decode(res["data"]))
cdp.detach()
```

It is a few hundred kilobytes per page, searches badly but reads well, and is the honest artefact to
keep when a source may change or disappear (a marketplace card, a legal text, a forum post).

## Popups want things: decide by meaning, never by position

An overlay can be a cookie choice, a phone-number binding, an app install, a newsletter, a payment
sheet or a login. Clicking "the first button that looks like consent" is how an agent binds someone's
phone number or accepts terms on their behalf. Decide what the dialog **is**, then:

| the dialog asks for | do |
|---|---|
| cookie choice, newsletter, "open in app" | reject/close it -- `Reject all`, `Close`, `Got it` only |
| phone, e-mail, password, payment, "sign in" | **nothing**; report it, keep the window, wait for the operator |
| an unknown purpose | leave it open, scroll the page behind it, extract what is visible |

Rules that hold for every popup:

- `Escape` and scrolling are free; a click is not;
- click only labels that close, and check `page.url` afterwards (a "More options" link navigates);
- never type into a field, never confirm a phone/e-mail/code;
- say in the preview what you dismissed (`popups: (2, 0)`), so the next reader knows the page was
  modified.

## Structured data is the cheapest extraction

Before writing regexes against `innerText`, look for machine-readable copies of the same facts:

- `script[type="application/ld+json"]` — on real listing pages this held `Offer` (`price`,
  `priceCurrency`), `Apartment`/`RealEstateListing` (`description` with the full ad text), `Person`
  (advertiser) and `Place` (coordinates). Collect **all** such scripts: they come as several
  separate objects plus one `@graph`, and different facts sit in different objects.
- The `<title>` often repeats the price and the area in one line
  (`Dvosoban stan za izdavanje, Stari Grad, 450€, 40m²`) — a one-call source for the numbers the
  card omits.
- Prefer a documented side door over DOM scraping when one exists (`?format=json`, `/api/`,
  `oembed`, RSS).

Bulk enrichment pattern that survived 175 detail pages in one session: one browser, one page object,
`goto` each URL (`wait_until="domcontentloaded"`, ~1.2 s wait — SSR data is already in the DOM),
extract, then **write the accumulated list to disk every 10 items**. A crash or a captcha on item
150 then costs one item, not the run.

## Then work on the dump, not on the browser

Write one `.txt` per URL and `grep -n` them for the terms you need (`rg -n -i "термин" dir/`).
Keeping the browser in the loop for reading is slow and fragile; the dumps are ordinary files.

## Pitfalls that cost time

- `headless=True` gets a challenge page on most protected sites; the visible window does not.
- Paginated forums are separate URLs, not one page: address a page by its own URL (for example a
  `st=`/`page=`/`start=` query parameter) and fetch each page you need. See "Pagination" above.
- The profile directory in `/tmp` disappears on reboot; cookies (and a solved captcha) go with it.
- One window serves the whole loop: closing it kills the run. The script closes the
  window itself when the run ends — that is the normal finish, not a crash.
- Chromium flags that hide automation can break the site's own scripts; start with the two above
  only.
- A page that needs a login is out of scope: never enter credentials on the owner's behalf.
- **Dedupe cards by the id in the URL, not by text.** One card usually links to the same ad twice
  (image and title), and promoted blocks repeat across pages; a count built from anchors alone is
  roughly double the real number.
- **Listing cards omit fields the answer needs** (area, room count, deposit, pets policy). They live
  in the detail page's `<title>` and JSON-LD; budget one detail fetch per shortlisted item instead
  of guessing from the card.
- Pagination is a URL parameter far more often than a widget: `?strana=2`, `?page=2`, `?offset=20`,
  typically 20-25 cards per page. Read the pagination anchors' `href`s once and then loop over them.
