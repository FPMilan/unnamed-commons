# unnamed-commons

A public list of upcoming events and local headlines from a small, hand-picked set of
venues, communes and schools. It is being built for `unnamed`, a media app that filters
the list on the user's own device. The first sources are in and around Zurich.

**Status:** early development. The scanner and its data are not published yet.

## Bot

If you found this address in your server logs, our scanner read your public programme
or news page.
It identifies itself as:

    unnamed-commons-bot/0.1 (+https://github.com/FPMilan/unnamed-commons#bot)

**What it reads:** public programme and news pages, calendar files and the public data
behind them, only at venues, communes and schools a person has chosen. No logins, no
paywalls, no ticket shops.

**How often:** at most one scheduled scan a day, plus occasional manual runs during
development. It makes one request at a time per site, waits between requests, and
follows any longer `Crawl-delay` you set.

**What it keeps:** for events, facts only: title, category, date, times, place, status,
whether it is sold out, and a link back to your page. For news, the headline, the date
and a link. No descriptions, no article text and no images.

**What it respects:** `robots.txt`. Sites that refuse AI crawlers there are left out
too, unless they give permission.

### Leave us out, or fix a mistake

[Open an issue](https://github.com/FPMilan/unnamed-commons/issues/new) with your
organisation's name, and we will remove it. You can also block the bot yourself:

    User-agent: unnamed-commons-bot
    Disallow: /
