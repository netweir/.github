<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="header-dark.svg">
    <img alt="Netweir: Rust does the work. You write Python." src="header-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://netweir.com">Website</a> ·
  <a href="https://docs.netweir.com">Docs</a> ·
  <a href="https://github.com/netweir/netweir">Repository</a> ·
  <a href="https://netweir.com/benchmarks/">Benchmarks</a> ·
  <a href="https://netweir.com/changelog/">Changelog</a> ·
  <a href="https://github.com/netweir/netweir/discussions">Discussions</a>
</p>

**The fastest web scraper for Python. It looks like a real browser, and fixes itself when sites change.**

Netweir is a web scraper you write in Python and run in Rust. Fetching, parsing, crawl scheduling and extraction all happen in Rust, off Python's GIL, so a spider that only says what it wants never touches Python per page. What you write is Python you already know: Scrapy's `::text` and `::attr()`, XPath, Beautiful Soup's `find_all`, spiders, pipelines and item loaders.

Most sites don't block a scraper by reading its code. They block it in the first few hundred bytes of the connection: the TLS handshake, the HTTP/2 settings, the order of the headers. Netweir sends what Chrome 159, Firefox 162 or Safari 27 sends, down to those bytes, over HTTP/1.1, HTTP/2 and HTTP/3. And when a page needs a real browser, it drives one.

```python
import netweir

page = netweir.get("https://books.toscrape.com/")

page.css("h1::text").get()                   # 'All products'
page.css(".price_color::text").getall()[:3]  # ['£51.77', '£53.74', '£50.10']
```

Add `profile="firefox"` and the same request goes out as Firefox. Past selectors, `page.extract(netweir.auto.Product)` reads products, articles, jobs and more from a page's structured data and the state its scripts keep, `page.markdown()` and `page.chunks()` hand a page to a language model, and `netweir crawl` takes a whole site.

## How it's checked

You don't have to take any of that on trust:

- **Each browser was recorded.** Real Chrome, Firefox and Safari were recorded against a local server, and the tests fail if any request Netweir sends differs from the browser's: the ClientHello, the HTTP/2 frames, the header order, and over HTTP/3 the first QUIC packets (for Safari the closest match, since its QUIC is Apple's own).
- **Real pages, every week.** Every Monday, CI fetches 300 production pages from a pinned list of 2,709 and parses each one, so the parser is tested on the web people actually crawl, not only on spec suites.
- **Speed you can run yourself.** Every speed claim is a benchmark in the repository, with the command that made it.
- **Security practice.** Netweir holds the OpenSSF Best Practices badge and is scored by the OpenSSF Scorecard.

## Built on Parsec

Netweir's HTML parser and XPath come from [Parsec](https://github.com/parsec-html), the parsing engine for HTML, CSS, JavaScript and XML I write alongside it. Since [0.12.0](https://github.com/netweir/netweir/releases/tag/v0.12.0), Netweir takes `parsec-web-core`, `parsec-xpath` and `parsec-js` from crates.io like any other project does, so a parser fix lands in Parsec first and reaches Netweir with the next release.

## Start here

- **[netweir](https://github.com/netweir/netweir)**: the scraper, its browser profiles, the crawler and the extractors.
- **Install it**: `pip install netweir`. 0.12.0 is the current release, with wheels for Linux, macOS and Windows on Python 3.11 and up, free-threaded 3.14 included.
- **[Getting started](https://docs.netweir.com)**: the docs take it from your first request to a whole crawl.
- **[What's next](https://github.com/netweir/netweir/blob/main/ROADMAP.md)**: what's done and what's coming.

## Get involved

Questions and ideas go to [Discussions](https://github.com/netweir/netweir/discussions). Issues labelled [good first issue](https://github.com/netweir/netweir/issues?q=is%3Aopen+label%3A%22good+first+issue%22) are a good place to start, and [CONTRIBUTING.md](https://github.com/netweir/netweir/blob/main/CONTRIBUTING.md) covers the rest, including the one-time [CLA](https://github.com/netweir/netweir/blob/main/CLA.md). Found a security problem? [SECURITY.md](https://github.com/netweir/netweir/blob/main/SECURITY.md) says how to report it privately.
