# Pydoll Reference Guide

Async Python browser automation via Chrome DevTools Protocol (CDP). No WebDriver needed.

## Install
```bash
pip install pydoll-python
```
Requires Python 3.10+. Dependencies: websockets, aiohttp, aiofiles, bs4.

## Core Pattern
```python
import asyncio
from pydoll.browser.chromium import Chrome
from pydoll.browser.options import ChromiumOptions

async def main():
    async with Chrome() as browser:
        tab = await browser.start()
        await tab.go_to('https://example.com')
        # ... automation ...

asyncio.run(main())
```

## Browser Options
```python
options = ChromiumOptions()
options.add_argument('--headless=new')
options.add_argument('--start-maximized')
options.add_argument('--window-size=1920,1080')
options.add_argument('--no-sandbox')              # Docker
options.add_argument('--disable-dev-shm-usage')   # Docker
options.add_argument('--proxy-server=http://proxy:8080')
options.add_argument('--incognito')
options.add_argument('--disable-blink-features=AutomationControlled')  # Stealth

async with Chrome(options=options) as browser:
    tab = await browser.start()
```

## Element Finding

### find() — by HTML attributes
```python
el = await tab.find(id="username")
el = await tab.find(tag_name="button", class_name="btn-primary")
el = await tab.find(tag_name="a", text="Click me")
el = await tab.find(data_testid="submit-button")       # data-* attrs
els = await tab.find(class_name="item", find_all=True)  # all matches
el = await tab.find(class_name="popup", timeout=10)     # wait up to 10s
el = await tab.find(class_name="maybe", raise_exc=False) # returns None if not found
```

### query() — CSS selector or XPath
```python
el = await tab.query("nav.main-menu > ul > li:first-child")
el = await tab.query("button[type='submit']")
el = await tab.query("//button[contains(text(), 'Submit')]")  # XPath auto-detected
els = await tab.query("ul.products > li", find_all=True)
```

### Scoped search (within element)
```python
card = await tab.find(class_name="product-card")
title = await card.find(class_name="title")
btn = await card.query(".add-to-cart")
```

### DOM traversal
```python
children = await el.get_children_elements(max_depth=1)
siblings = await el.get_siblings_elements()
parent = await el.get_parent_element()
```

## Interactions

### Click
```python
await el.click()                              # realistic mouse click
await el.click(humanize=True)                 # Bezier curve mouse movement
await el.click_using_js()                     # JS click (hidden elements)
```

### Type
```python
await field.type_text("hello", humanize=True) # realistic keystroke timing
await field.type_text("hello", interval=0.05) # custom interval
await field.insert_text("instant-text")       # instant (no keystrokes)
await field.clear()
```

### Element state
```python
text = await el.text
html = await el.inner_html
visible = await el.is_visible()
interactable = await el.is_interactable()
await el.scroll_into_view()
await el.wait_until(is_visible=True, timeout=10)
```

## Keyboard
```python
from pydoll.constants import Key

await tab.keyboard.press(Key.ENTER)
await tab.keyboard.press(Key.TAB)
await tab.keyboard.hotkey(Key.CONTROL, Key.A)      # Select all
await tab.keyboard.hotkey(Key.CONTROL, Key.C)       # Copy
await tab.keyboard.down(Key.SHIFT)                  # Hold
await tab.keyboard.up(Key.SHIFT)                    # Release
```

## Mouse
```python
await tab.mouse.move(x, y, humanize=True)
await tab.mouse.click(x, y)
await tab.mouse.double_click(x, y)
await tab.mouse.drag(start_x, start_y, end_x, end_y, humanize=True)
```

## Scrolling
```python
from pydoll.constants import ScrollPosition

await tab.scroll.by(ScrollPosition.DOWN, 500, humanize=True)
await tab.scroll.to_bottom(humanize=True)
await tab.scroll.to_top()
await element.scroll_into_view()
```

## Page Info
```python
url = await tab.current_url
html = await tab.page_source
title = await tab.title
```

## JavaScript Execution
```python
result = await tab.execute_script('return document.title')
await tab.execute_script('argument.click()', element)  # "argument" = element ref
await element.execute_script('return this.textContent', return_by_value=True)
```

## Navigation
```python
await tab.go_to('https://example.com', timeout=300)
await tab.refresh()
```

## Tabs
```python
tab1 = await browser.start()
tab2 = await browser.new_tab('https://example.com')
tabs = await browser.get_opened_tabs()
await tab.close()
await tab.bring_to_front()

# Concurrent
results = await asyncio.gather(
    scrape(tab1, url1),
    scrape(tab2, url2),
)
```

## Network Monitoring
```python
await tab.enable_network_events()
# ... do stuff ...
logs = await tab.get_network_logs(filter='api.example.com')
body = await tab.get_network_response_body(request_id)
```

## Network Interception
```python
from pydoll.protocol.fetch.events import FetchEvent, RequestPausedEvent
from pydoll.protocol.network.types import ErrorReason

async def handler(event: RequestPausedEvent):
    rid = event['params']['requestId']
    rtype = event['params']['resourceType']
    if rtype in ['Image', 'Stylesheet']:
        await tab.fail_request(rid, ErrorReason.BLOCKED_BY_CLIENT)
    else:
        await tab.continue_request(rid)

await tab.enable_fetch_events()
await tab.on(FetchEvent.REQUEST_PAUSED, handler)
# IMPORTANT: every intercepted request MUST be continued or failed
```

## Browser-Context HTTP Requests (hybrid UI+API)
```python
# After authenticating via browser UI, make API calls with same session:
resp = await tab.request.get('https://site.com/api/data')
resp = await tab.request.post(url, json={'key': 'val'})
print(resp.status_code, resp.json())
```

## HAR Recording
```python
async with tab.request.record() as capture:
    await tab.go_to('https://example.com')
capture.save('flow.har')
responses = await tab.request.replay('flow.har')
```

## Cookies
```python
await tab.set_cookies([{'name': 'sid', 'value': 'abc', 'domain': 'example.com'}])
cookies = await tab.get_cookies()
await tab.delete_all_cookies()
```

## Browser Contexts (isolated sessions)
```python
ctx = await browser.create_browser_context()
tab = await browser.new_tab('https://example.com', browser_context_id=ctx)
await browser.delete_browser_context(ctx)
```

## Screenshots & PDF
```python
await tab.take_screenshot('page.png')
await tab.take_screenshot('full.png', beyond_viewport=True)
await tab.print_to_pdf(Path('doc.pdf'))
await element.take_screenshot('el.png')
```

## iFrames
```python
iframe = await tab.find(tag_name='iframe', id='content-frame')
btn = await iframe.find(id='submit')
await btn.click()
# CSS cross-iframe: await tab.query('iframe > .submit-btn')
```

## Shadow DOM
```python
host = await tab.find(id='my-component')
shadow = await host.get_shadow_root()
btn = await shadow.query('.internal-btn')  # Only query() works, not find()
```

## Cloudflare Bypass
```python
async with tab.expect_and_bypass_cloudflare_captcha(time_to_wait_captcha=5):
    await tab.go_to('https://protected-site.com')
```

## Retry Decorator
```python
from pydoll.decorators import retry
from pydoll.exceptions import WaitElementTimeout

@retry(max_retries=3, exceptions=[WaitElementTimeout], delay=1.0, exponential_backoff=True)
async def scrape(url):
    ...
```

## Event System
```python
from pydoll.protocol.page.events import PageEvent
from pydoll.protocol.network.events import NetworkEvent

await tab.enable_page_events()
cb_id = await tab.on(PageEvent.LOAD_EVENT_FIRED, my_callback)
await tab.remove_callback(cb_id)

# Wait for navigation
nav_done = asyncio.Event()
await tab.on(PageEvent.FRAME_NAVIGATED, lambda e: nav_done.set())
await nav_done.wait()
```

## Key Imports
```python
from pydoll.browser.chromium import Chrome
from pydoll.browser.options import ChromiumOptions
from pydoll.constants import Key, By, ScrollPosition
from pydoll.protocol.page.events import PageEvent
from pydoll.protocol.network.events import NetworkEvent
from pydoll.protocol.fetch.events import FetchEvent
from pydoll.protocol.network.types import ResourceType, ErrorReason
from pydoll.decorators import retry
from pydoll.exceptions import ElementNotFound, WaitElementTimeout, NetworkError
```

## File Operations
```python
# Direct file input
file_input = await tab.find(tag_name='input', type='file')
await file_input.set_input_files(Path('doc.pdf'))

# Hidden file input (custom button)
async with tab.expect_file_chooser(files=Path('doc.pdf')):
    await (await tab.find(class_name='upload-btn')).click()

# Downloads
async with tab.expect_download(keep_file_at='/tmp/file.pdf', timeout=60) as handle:
    await (await tab.find(id='download-btn')).click()
```

## Dialog Handling
```python
await tab.enable_page_events()
has = await tab.has_dialog()
msg = await tab.get_dialog_message()
await tab.handle_dialog(accept=True, prompt_text=None)
```

## Remote Connection
```bash
# Start Chrome with debugging
google-chrome --remote-debugging-port=9222 --headless=new --no-sandbox
```
```python
chrome = Chrome()
tab = await chrome.connect('ws://localhost:9222/devtools/browser/XXXX')
```
