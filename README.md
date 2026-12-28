# Awesome Patent Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools, libraries, datasets, and resources for working with patent data across USPTO, EPO, and international patent offices.

Over the past decade of building software and hardware startups, I’ve developed a deep, hands-on expertise in IP strategy. While leading [CareBand](https://carebandremembers.com), an IoT wearable for dementia care, I was mentored by elite patent attorneys and technical advisors in the nuances of IP prosecution and enforcement. This journey led me to become the primary inventor on 20+ granted patents. Most notably, a 2018 filing of mine has accumulated over 500 forward citations, serving as foundational prior art that hundreds of subsequent inventors have had to navigate.

I’ve since advised and taught IP strategy to hundreds of founders and transitioning academics, while helping fellow attorneys adopt more efficient methods and modern tools.

**Building What’s Missing**
I am a builder at heart. Throughout my career, I’ve developed internal software to make the patent workflow less painful: first as custom legacy tools and more recently by integrating AI. While some remain internal, others have evolved into public resources like [Patent Signals](https://patentsignals.com).

I am constantly surprised by the lack of innovation in patent tooling outside of the industry’s "big players." Before I could build what was missing, I needed to catalog what already existed, and I was shocked to find that no one had organized it.

This list is the result: a curated index of the best open-source patent tools across the USPTO, EPO, and international offices. The "Gaps" section at the bottom is just as important as the tools. It’s an honest look at where the industry is still falling short and where the next generation of builders needs to focus.

---

## Contents

- [Patent Search and APIs](#patent-search-and-apis)
- [EPO and International](#epo-and-international)
- [Bulk Data and ETL](#bulk-data-and-etl)
- [AI, ML, and NLP](#ai-ml-and-nlp)
- [MCP and Agent-Ready Tools](#mcp-and-agent-ready-tools)
- [Visualization](#visualization)
- [Trademark](#trademark)
- [Datasets](#datasets)
- [Legal and Prosecution](#legal-and-prosecution)
- [What Doesn't Exist Yet](#what-doesnt-exist-yet)
- [Contributing](#contributing)

---

## Patent Search and APIs

Tools for querying and retrieving patent data from public APIs.

- [patent_client](https://github.com/parkerhancock/patent_client) - ORM-style Python clients for USPTO, EPO, and PatentsView. Built by a registered patent attorney at Baker Botts. The most polished library in the dataset.
- [uspto-opendata-python](https://github.com/ip-tools/uspto-opendata-python) - Python client for USPTO Open Data APIs, covering PEDS, bulk data, and patent examination data.
- [pypatent](https://github.com/daneads/pypatent) - Simple Python wrapper for searching and retrieving USPTO patent data.
- [patentsview (R)](https://github.com/ropensci/patentsview) - R client for the PatentsView API. Part of rOpenSci. Well-maintained and documented.
- [uspto-cli](https://github.com/smcronin/uspto-cli) - Agent-ready Go CLI for the USPTO Open Data Portal API. Search patents, pull file wrappers, extract grant XML, browse PTAB, download bulk data. Single static binary.
- [patzilla](https://github.com/ip-tools/patzilla) - Modular patent research platform integrating multiple patent office data sources. The most complete open-source research interface in this space.
- [UPET](https://github.com/liuqiyuan/UPET-USPTO-Patent-Exploring-Tool) - USPTO Patent Exploring Tool. Python code for downloading, parsing, and storing patent data.
- [sewardlee337/patentr](https://github.com/sewardlee337/patentr) - R client for USPTO APIs.
- [ndcolling/uspto-odp-wrapper](https://github.com/ndcolling/uspto-odp-wrapper) - Flask wrapper around the USPTO Open Data Portal API.
- [preshetin/uspto-workaround](https://github.com/preshetin/uspto-workaround) - Workaround API for the USPTO IBD API.

## EPO and International

Tools for the European Patent Office, WIPO, and other international patent offices.

- [python-epo-ops-client](https://github.com/ip-tools/python-epo-ops-client) - Python client for EPO OPS (Open Patent Services API). The most-starred patent tool on GitHub. Actively maintained by ip-tools.
- [epo-cli](https://github.com/smcronin/epo-cli) - Go CLI for EPO Open Patent Services and European Publication Server APIs. Agent-ready, same pattern as uspto-cli.
- [epo-ops (Go)](https://github.com/patent-dev/epo-ops) - Go client library for the EPO OPS API.
- [epo-tip-svelte-patstat-explorer](https://github.com/mtcberlin/epo-tip-svelte-patstat-explorer) - PATSTAT Explorer built with Svelte for patent analysis and visualization on EPO TIP.
- [ElliWhite/Patent-Website-Scraper](https://github.com/ElliWhite/Patent-Website-Scraper) - Scraper for EPO patent information.
- [lancer1911/epo-patent-status-scraper](https://github.com/lancer1911/epo-patent-status-scraper) - EPO patent status scraper.

## Bulk Data and ETL

Tools for downloading, parsing, and processing USPTO and EPO bulk data files.

- [fastpat](https://github.com/iamlemec/fastpat) - Parse and cluster USPTO patent data at scale. Covers applications, grants, assignments, citations. Built by an economics researcher. Fast, serious, maintained.
- [uspto-patent-data-parser](https://github.com/TamerKhraisha/uspto-patent-data-parser) - Python tool for reading, parsing, and finding patents from USPTO bulk XML files.
- [hopped/uspto-patents-parsing-tools](https://github.com/hopped/uspto-patents-parsing-tools) - Parsing tools for USPTO patents sourced from Google Books.
- [USPTO-Bulk-Data-Tool](https://github.com/diverged/USPTO-Bulk-Data-Tool) - Configurable and concurrent processing tool for USPTO bulk patent zip files.
- [bulk-file-loader](https://github.com/patent-dev/bulk-file-loader) - Unified tool for downloading and managing USPTO patent bulk files.
- [mattwang44/USPTO-PatFT-Web-Crawler](https://github.com/mattwang44/USPTO-PatFT-Web-Crawler) - Crawler for fetching US patent information and bulk PDF downloads.
- [PatentsView-DB](https://github.com/PatentsView/PatentsView-DB) - PatentsView database build scripts and ETL pipeline.
- [Innovation-Data-Processing-Scripts](https://github.com/Innovation-Information-Initiative/Innovation-Data-Processing-Scripts) - Data cleaning scripts for innovation datasets including USPTO data.
- [OlivierBinette/USPTO-Patents-XML-Resources](https://github.com/OlivierBinette/USPTO-Patents-XML-Resources) - USPTO XML resources and data examples for patent text. Useful reference for format documentation.
- [fortiema/uspto-dataproc](https://github.com/fortiema/uspto-dataproc) - ETL toolbox for USPTO bulk data.
- [jcathalina/uspto-downloader](https://github.com/jcathalina/uspto-downloader) - Async utility for automatically downloading USPTO bulk data files.

## AI, ML, and NLP

Machine learning, NLP, and LLM tools built on patent data.

- [PatentChem](https://github.com/learningmatter-mit/PatentChem) - Downloads USPTO patents and finds molecules related to keyword queries. MIT Chemistry. Domain-specific AI on patent text done right.
- [HUPD (Harvard USPTO Patent Dataset)](https://github.com/suzgunmirac/hupd) - 4.5 million USPTO patent applications with full text and rich metadata. Stanford NLP. The primary academic dataset for patent NLP research.
- [Claude-Patent-Creator](https://github.com/RobThePCGuy/Claude-Patent-Creator) - Patent creation system using MCP server and Claude Code with hybrid RAG. First tool in this space that uses an LLM to help write patents, not just search them.
- [USPTO_LLM](https://github.com/GONGSHUKAI/USPTO_LLM) - LLM-assisted information extraction from USPTO patents. From WWW 2025.
- [PatentCL](https://github.com/J0nasW/patentCL) - Fine-tuned patent classification model.
- [PatentData-TopicModelling](https://github.com/Sparks-MG/PatentData_TopicModelling) - Topic modeling on USPTO patent data.
- [patent_classification_project](https://github.com/Fresearch99/patent_classification_project) - Python programs for classifying and identifying patents using ML.

## MCP and Agent-Ready Tools

A new category emerging in 2025-2026. Model Context Protocol (MCP) servers make patent data accessible to AI agents without custom integration code.

- [patent_mcp_server](https://github.com/riemannzeta/patent_mcp_server) - FastMCP Server for USPTO data. Search patents, retrieve full text, access PTAB proceedings. The fastest-growing patent repo in 2026.
- [Claude-Patent-Creator](https://github.com/RobThePCGuy/Claude-Patent-Creator) - USPTO patent creation with MCP server and Claude Code. Hybrid RAG pipeline for drafting patent applications.
- [uspto-cli](https://github.com/smcronin/uspto-cli) - Agent-ready CLI for USPTO. Designed to be called by AI agents as a tool.
- [epo-cli](https://github.com/smcronin/epo-cli) - Agent-ready CLI for EPO. Same pattern as uspto-cli.
- [uspto-crawler-mcp](https://github.com/YobieBen/uspto-crawler-mcp) - USPTO Patent and Trademark Web Crawler with Crawl4AI and MCP integration.
- [IPtorch](https://iptorch.com/free-patent-search-connector) - Free public remote MCP server (`https://iptorch.com/mcp/open`, Streamable HTTP, no auth required) for mechanical patent prior-art search across 6.2M US utility grants (1976+) and EP publications (Dec 1978+, A1/A2/B1/B2) with verbatim quoted passages and claim-chart links. Also published on [npm](https://www.npmjs.com/package/iptorch-mcp) and [PyPI](https://pypi.org/project/iptorch-mcp/).

## Visualization

Tools for visualizing patent data, citation networks, and technology landscapes.

- [uspto-patent-citation-graph](https://github.com/volfpeter/uspto-patent-citation-graph) - Citation graph built from USPTO PatentsView data. Downloads and renders patent citation networks.
- [PatentsView-Code-Examples](https://github.com/PatentsView/PatentsView-Code-Examples) - Official Jupyter Notebook examples for PatentsView API, including visualization workflows.
- [reliance_on_science](https://github.com/mattmarx/reliance_on_science) - Linkages from non-patent literature (NPL) references in USPTO patent data. Academic citation analysis.
- [emerging-sectors-forecast](https://github.com/parthmaheshwari/emerging-sectors-forecast) - Forecasting private capital markets using research and patent data.

## Trademark

Tools for USPTO trademark search, filing, and monitoring.

- [tidwall/uspto-trademark](https://github.com/tidwall/uspto-trademark) - A guide for filing a USPTO trademark without an attorney for $225. Not a tool, a walkthrough. 68 stars because the demand is real.
- [trademark-sqlite](https://github.com/xenotropic/trademark-sqlite) - Parses USPTO trademark XML files into a SQLite database.
- [TSDR2JSON](https://github.com/codingatty/TSDR2JSON) - Command-line program to pull trademark information from the USPTO TSDR system.
- [uspto-trademark-parser](https://github.com/ChazCV/upsto-trademark-parser) - Parse USPTO trademark XML files into SQLite.
- [prashant42b/trademarks-elastic-search-engine](https://github.com/prashant42b/trademarks-elastic-search-engine) - Elasticsearch engine for USPTO trademark data.
- [AI-Customer-Support-Chatbot (TradeM)](https://github.com/anshkumar2311/AI-Customer-Support-Chatbot) - AI chatbot for checking trademark availability via USPTO API.

## Datasets

Processed or curated datasets derived from USPTO and EPO data.

- [HUPD](https://github.com/suzgunmirac/hupd) - Harvard USPTO Patent Dataset. 4.5M patent applications, full text, metadata. The benchmark dataset for patent NLP research.
- [PatentsView-Code-Examples](https://github.com/PatentsView/PatentsView-Code-Examples) - Official PatentsView examples and data access patterns.
- [Innovation-Data-Processing-Scripts](https://github.com/Innovation-Information-Initiative/Innovation-Data-Processing-Scripts) - Shared data cleaning scripts for innovation and patent data.
- [bigquery_patentsview](https://github.com/Innovation-Information-Initiative/bigquery_patentsview) - PatentsView data on BigQuery. Useful for large-scale analysis without standing up your own database.
- [arbitr-uspto-ev-patent-dataset](https://github.com/arbitrdataset/arbitr-uspto-ev-patent-dataset) - Curated USPTO patent dataset for electric vehicle innovation analysis.

## Legal and Prosecution

Tools touching patent prosecution, examination, and legal workflow.

- [patent_mcp_server](https://github.com/riemannzeta/patent_mcp_server) - Includes PTAB proceedings access. The only open-source tool with any PTAB functionality.
- [patent_client](https://github.com/parkerhancock/patent_client) - Includes PEDS (Patent Examination Data System) access for prosecution status tracking. Built by an attorney.
- [ifw (via patzilla)](https://github.com/ip-tools/patzilla) - IFW (Image File Wrapper) access for prosecution history documents.
- [darkoffaway-create/findextract](https://github.com/darkoffaway-create/findextract) - Office Action response drafting and examiner pattern reports.
- [BigBelt/REI](https://github.com/BigBelt/REI) - Risk Evaluation Index for patent application risk assessment.

---

## What Doesn't Exist Yet

I surveyed 873 repositories to build this list. These are the gaps I found: categories with clear demand and essentially no open-source coverage.

**Real-time patent monitoring and alerting.** No open-source tool watches for new filings, publications, or grants in a technology area and sends notifications. Commercial tools charge $200-$2,000/month for this. The USPTO publishes new grants every Tuesday and new publications every Thursday. The data is there. The tool is not.

**PTAB tooling.** Inter partes review petitions, trial outcomes, institution decisions: all public via the PTAB API. One repo (patent_mcp_server) touches it. Nothing dedicated exists. Juristat built a commercial product here. Open-source has nothing.

**Design patent tools.** Design patents are the fastest-growing USPTO category. Apple v. Samsung made them famous. Locarno classification, design patent search, design prosecution tracking: zero open-source tools address any of it.

**No-code interfaces.** Every tool in this list requires Python, R, Go, or a terminal. There is no open-source web application that a patent attorney, startup founder, or product manager can use without a developer. This is the largest distribution gap in the space.

**Multi-office unified search.** USPTO + EPO + JPO + CNIPA in a single query. Researchers doing PCT landscape analysis do this manually today. No open tool handles it end-to-end.

**Patent-to-product linkage.** Connecting patents to the products that practice them. Used in litigation, licensing, and investment analysis. Significant academic research on the problem. No usable open-source tool.

If you are building any of these, open a PR.

---

## Related

- [awesome-patents](https://github.com/parkerhancock/awesome-patents) by Parker Hancock (Baker Botts) -- official USPTO/EPO portals, court resources, and reference links. Complements this list; where his covers official resources, this one covers open-source tools.

---

## Contributing

Contributions welcome. Open a pull request with:

- A link to the repository
- A one-sentence description
- The category it belongs in

Tools must be open-source and patent-related. Quality over quantity. If a repo is abandoned and has a maintained alternative, the maintained one takes priority.

---

## About

Built by [Adam Russek-Sobol](https://adamrusseksobol.com).

I spent years as a founder and inventor before I ever looked at this space from the tooling side. My hardware company, CareBand, developed a wearable for seniors with dementia that used LoRa radio to track location without the need for cellular or WiFi. What started as prototypes in a dorm room eventually secured multiple NIH grants totaling over $2 million and resulted in 20+ granted patents across IoT, edge computing, LPWAN, and health monitoring.

That work pulled me deep into IP strategy, first for my own ventures, then for others. Helping people navigate the patent process is what made me love this space, and it's what I do now as a startup advisor and commercialization partner for founders, universities, and investors.

But throughout that journey, one thing kept bothering me: patent tooling is genuinely broken. Search is fragmented across global offices, prosecution tracking often requires expensive legacy software, and while the underlying data is public, the open-source infrastructure to use it is scattered across hundreds of unorganized repositories.

After surveying 873 of those repositories, I built this list to provide the clarity I wish I'd had.

I am the founder of [Lobos Innovation](https://lobosinnovation.com) and the creator of [Patent Signals](https://patentsignals.com). I speak frequently on IoT and connected devices (TEDxDayton, The Things Conference, LoRa Alliance World Expo) and run [Founders Therapy](https://founderstherapy.io) in Chicago.

---

*Data collected April 2026. 873 repositories surveyed across 7 search queries.*
