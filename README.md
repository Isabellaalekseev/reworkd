<h1 align="center">Reworkd - AI Web Data Extraction Agent for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Reworkd - web data extraction, schema generation, batch crawling, structured scraping</i></p>

<p align="center"><img src="./assets/cover.png" alt="Reworkd on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Open the Setup Guide</h2>
​
<p align="center">
  <a href="https://isabellaalekseev.github.io/reworkd/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A data operations lead at a mid-sized e-commerce analytics firm, three years on Reworkd, running recurring price and catalogue crawls across several hundred retail sites and handing clean structured output to internal dashboards.

## Opening question

> Q: What does a normal working day with Reworkd actually look like?
​
Most mornings start with a queue of sites that broke overnight. Reworkd flags the ones where the generated schema no longer matches the page, so the first hour is triage rather than rebuilding. After that it is mostly launching batch runs and spot-checking the extracted rows before they go downstream. The agent does the tedious part.

## On the workflow

> Q: How do you start a new extraction project in Reworkd?

I paste in a handful of sample URLs and let schema generation propose the fields. Nine times out of ten the draft is close, and I just rename a couple of columns and drop one it invented. Starting from raw selectors by hand feels archaic now. The schema is the contract, so I review it carefully before any crawl.

> Q: What does the middle of a session look like, once the crawl is running?

I am usually watching the batch pipeline view rather than sitting on one site. Reworkd groups failures by cause, which saves me from rechecking the same pagination bug fifty times. When a site changes layout I rerun schema generation on that single target, confirm the diff, and requeue just the failed items instead of the whole batch.

> Q: How do you finish and hand off the data?

I export to JSON or CSV straight from the run summary and push the clean set to our warehouse. Before that I run a quick row-count sanity check against the expected pagination depth. Anything with a suspiciously low yield gets held back. The export step is boring in the good way, which is what I want at the end of a run.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Schema generation | reliable enough to trust, not enough to skip review |
| Batch size | start small, scale after the first clean run |
| Retries | overrated, fix the target first |
| Proxy rotation | worth setting early, never at defaults |
| Selector overrides | worth learning early |

## Closing question

> Q: What would you tell someone starting with Reworkd today?
​
Set your retry ceiling low on day one. New users let failed requests churn and then wonder why a run takes hours. A ceiling of two retries with a clear failure report teaches you faster where the real problems are, and it keeps noisy sites from eating your whole queue.

## Notes

Reworkd is a product of its respective vendor. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by the vendor.

<!-- m:d57711465b -->
