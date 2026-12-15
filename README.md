# d0nge website

This repository contains the static landing page for d0nge. Visitors can browse services, approach and outcomes, then open an email draft to request a call. There is no build step or application server.

## Preview locally

From the repository root with Python 3 installed, run

    python -m http.server 8000 --bind 127.0.0.1

On Windows, use `py` in place of `python` if needed. Open http://127.0.0.1:8000/ and stop the server with Ctrl+C.

## Editing guide

| File | Purpose |
| --- | --- |
| index.html | Page content, section IDs and inline responsive CSS |
| 404.html | Chinese missing-page message and a link back to the site root |
| _headers | Response header rules for compatible static hosts |

Keep navigation targets in sync with section IDs. When changing contact information, check all email links, including the prefilled subject. The home link on the error page assumes deployment at the domain root.

## Before proposing a change

1. Check the layout at 375, 768 and 1024 CSS pixels. Look for horizontal scrolling and overlapping navigation around the 760 and 980 pixel breakpoints.
2. Use Tab and Enter to navigate the links. Check that each section is reachable and the return link takes you to the top.
3. Inspect the email draft recipient and subject without sending. Open /404.html directly and follow the home link.
4. On a deployed preview, request a nonexistent URL and check for HTTP 404 and the custom page. Inspect the home page response headers against _headers. Python's local server does not apply these rules or serve the custom error page automatically.

For a pull request, describe the issue, the change and the checks performed. Include before-and-after screenshots for layout changes. Remove private information from screenshots and logs.
