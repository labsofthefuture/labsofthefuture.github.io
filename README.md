# labs-of-the-future

The website of Labs of the Future, a morning of talks and panels on 5 March 2019 about how cloud technology and automation are changing the lab, for big pharma, biotech start-ups and academic researchers. Live at https://labsofthefuture.github.io/. The event is over; the page is kept as a record of it, with a talk from the day.

Its old address, labsofthefuture.com, no longer works.

## How it's built

One page, `index.html`, on Bootstrap 3.3.7 and jQuery, with its pictures in `img/`. There's no build step: GitHub Pages publishes `main` as it is, a few minutes after each push.

## Previewing it

From this folder, start a local web server:

    python3 -m http.server 8000

then open http://localhost:8000/.
