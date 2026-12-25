# legal.horys.app: the old address

The privacy policy and the terms of HORys are pages of the app since CR-680:

- https://horys.app/privacy
- https://horys.app/terms

This repository keeps the old address alive (GitHub Pages, `CNAME`):

- `index.html` sends every old link on to the same place in the app: `#terms`, `#t-8` and `#p-10` too. The sign-in
  screen of Google may still name this address.
- `1.6.1.html` is the page as it stood here before, word for word. `index.html` leads there when the app sends a visitor
  back (a release from before CR-680), when the browser keeps nothing for this page, or by a link for a browser without
  JavaScript. So the policy can be read whatever is live, and whatever goes live first.

Nothing is to be edited here. The words live in the repository of the app, in `core/legal/`; `core/legal_pages.py`
says how a new version is made. The words of the versions before 1.6.1 are in the history of this repository.
