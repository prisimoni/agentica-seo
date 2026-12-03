# CrawlMasterAI — Crawl Budget Autopilot

**Category:** Technical SEO · Crawl analysis · Indexation  
**Status:** Public prototype  
**Demo:** https://crawl-budget-autopilot.lovable.app/

## Problem

Large websites need to understand whether important pages are being discovered, crawled and indexed efficiently. Raw exports are difficult to prioritize without a consistent analytical model.

## Product scope

- import of site and search-related data;
- crawl-analysis workflow;
- indexation-level signals;
- weekly analysis tracking;
- prioritization of important pages;
- local-data-first demonstration environment.

## Product metric

The intended outcome is to help important pages become discoverable and diagnosable earlier. The prototype measures completed analyses based on imported data; it does not claim that the tool alone causes Google to crawl or index pages.

## Technical direction

The prototype was created with Lovable. Future engineering work should add typed validation, reproducible datasets, explicit metric definitions, error handling and an auditable analysis pipeline.

## Next technical evidence

- CSV schema and validation;
- synthetic crawl dataset;
- deterministic checks before LLM interpretation;
- evaluation cases for false positives;
- documented data-retention policy.
