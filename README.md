# StayCard

StayCard turns a short-term rental stay into one link: check-in and check-out times, door code, Wi-Fi, house rules and local tips in a single mobile check-in card that guests open in any browser — no app install, no guest login.

**Live:** https://lomlom196500-lgtm.github.io/staycard/

Everything runs from one static `index.html`: no build step, no backend, no paid APIs. Hosts edit the card, share a guest link (the card data is encoded in the URL), copy a ready-made check-in message, or print an A4 QR poster. UI in English, Korean and Japanese.

## Run locally

    python3 -m http.server 8000
    # open http://localhost:8000/
