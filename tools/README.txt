Rebuild the privacy page from the policy text (docs/privacy-policy.md in the app repo):

    python tools/build_page.py <path>/docs/privacy-policy.md privacy/index.html

Needs: pip install markdown. The front page (index.html) is hand-written.

Other pages: add the page title as a third argument, e.g.
    python tools/build_page.py <path>/docs/compatibility-list.md games/index.html "Tested Games" buy

The fourth argument, buy, adds the orange itch.io button (Tested Games only, not the privacy page).
