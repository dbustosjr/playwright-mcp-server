# Playwright MCP Server

An MCP server that lets an AI assistant control a web browser. It runs a Chromium browser through Playwright and exposes six simple tools: open a page, click, type, read text, take a screenshot and check where the browser is. Any MCP-capable assistant or client can use those tools to browse and test websites on your behalf.

In plain terms, this is the bridge between an AI model and a real browser window. The assistant asks for things like "open this page and tell me the heading", and the server does it and reports back what happened, including clear error messages when something fails.

It is written in Python on top of the [mcp-use](https://github.com/mcp-use/mcp-use) framework, which also gives it a built-in web Inspector for trying the tools by hand.

## Tools

| Tool | What it does |
| --- | --- |
| `navigate` | Opens a URL. Only `http://` and `https://` URLs are accepted. `wait_until` can be `load` (default), `domcontentloaded` or `networkidle`. |
| `click_element` | Clicks the element matching a CSS selector. |
| `fill_input` | Types text into the input matching a CSS selector. |
| `extract_text` | Returns the text of the element matching a CSS selector. |
| `screenshot` | Saves a screenshot to a path you give it (`.png`, `.jpg` or `.jpeg`), either the visible viewport or the full scrollable page. Missing folders are created. |
| `get_page_info` | Returns the current URL, page title and viewport size. |

Every tool returns a dictionary with `success: true` and its data, or `success: false` with an `error`, an `error_type` and a `suggestion` for fixing it. Error types include `ValidationError`, `NetworkError`, `TimeoutError`, `ElementNotFound`, `InvalidElementState` and `FileSystemError`. Invalid input such as an empty selector or a bad URL is caught before the browser is touched.

## How it works

- `src/server.py` defines the server, the six tools, the error handling and the startup banner. It serves over streamable HTTP.
- `src/browser_manager.py` manages one shared Chromium browser and page. The browser starts the first time a tool needs it. If the page has been closed, the next tool call opens a fresh one, and the manager also has a `restart_browser` method for a full restart. Access is guarded by a lock so concurrent calls do not start two browsers.
- Timeouts, viewport size, headless mode and screenshot folder are all read from environment variables.
- The tests in `tests/` cover the browser manager, input validation, error classification and each tool.

### Project structure

```
src/
  server.py            MCP server, tools and error handling
  browser_manager.py   Shared Playwright browser lifecycle
tests/
  test_server.py       pytest suite
  manual_test.py       Script for trying the tools by hand
.env.example           All settings with their defaults
pyproject.toml         Package metadata and pytest settings
requirements.txt       Dependencies
```

## Setup

You need Python 3.13 or newer.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
cp .env.example .env            # optional, the defaults work
```

Start the server:

```bash
python src/server.py
```

It listens on port 8000 by default and prints these addresses:

- MCP endpoint: `http://localhost:8000/mcp` (streamable HTTP), for pointing an MCP client at
- Inspector: `http://localhost:8000/inspector`, a web page where you can pick a tool, fill in its parameters and see the response
- API docs: `http://localhost:8000/docs`
- OpenMCP metadata: `http://localhost:8000/openmcp.json`

If you see `0.0.0.0` in an address, use `localhost` in the browser instead.

### Security note

The server has no authentication, and the default `HOST=0.0.0.0` listens on every network interface. Anyone who can reach the port can drive the browser and write screenshots to disk. If you only use it locally, set `HOST=127.0.0.1`.

### Configuration

All settings are optional and go in `.env`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DEBUG` | `true` | Debug mode for the server |
| `HOST` | `0.0.0.0` | Address to listen on |
| `PORT` | `8000` | Port to listen on |
| `HEADLESS` | `true` | Run Chromium without a visible window |
| `BROWSER_TIMEOUT` | `30000` | Browser launch timeout (ms) |
| `VIEWPORT_WIDTH`, `VIEWPORT_HEIGHT` | `1920`, `1080` | Browser window size |
| `NAVIGATION_TIMEOUT` | `30000` | Page load timeout (ms) |
| `ELEMENT_TIMEOUT` | `10000` | Wait for an element to appear (ms) |
| `SCREENSHOT_TIMEOUT` | `5000` | Screenshot timeout (ms) |
| `SCREENSHOT_DIR` | `./screenshots` | Read at startup, but the screenshot tool does not currently use it |

## Tests

```bash
pip install -r requirements.txt
pytest
```

The tests launch a real Chromium browser, and some of them load a public page, so they need the Playwright browser installed and an internet connection. `python tests/manual_test.py` runs a quick hands-on pass through the tools.

## Notes

- The browser is a single shared session. All tool calls act on the same page and share cookies and state.
- Screenshots are saved wherever the `path` argument says, relative to where the server was started if the path is relative.
- `UPDATE_SUMMARY.md` and `VERIFICATION_CHECKLIST.md` are leftover build notes from the first version.
- Built with [Playwright](https://playwright.dev/), [mcp-use](https://github.com/mcp-use/mcp-use) and the [Model Context Protocol](https://modelcontextprotocol.io/).
