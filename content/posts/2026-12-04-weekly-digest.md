---
title: "Digest: December 4, 2026"
date: 2026-12-04
description: "Coverage of Uber AutoClean, Chrome P-256 deprecation, Azure HorizonDB PostgreSQL GA, CSS scroll animation Baseline, POLTERGEIST test chaos, and AWS Greenlight AI verification."
tags:
  - digest
  - devtools
  - security
  - databases
---

This edition covers automated codebase maintenance, upcoming TLS cryptographic deprecations, cloud database expansions, and new testing and security frameworks for frontend and agentic systems.

## [Uber automates large-scale codebase cleanup with AutoClean](https://www.infoq.com/news/2026/12/uber-autoclean-flag-cleanup/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

Uber has deployed AutoClean, an automated system that successfully removed over one million lines of code and more than 16,000 stale feature flags across its monorepositories. The workflow uses AI agents alongside PolyglotPiranha for structural code transformations, relies on continuous integration repair mechanisms, and uses independent validation from CodeCourt before presenting modifications to engineering teams for final human code review. For software engineers managing large codebases, technical debt from dead code paths and abandoned feature flags impairs developer velocity, introduces latent bugs, and complicates structural refactoring. In practice, this demonstrates a viable architecture for automated repository maintenance by pairing automated code transformation tools with automated testing validation layers. Engineering teams can adopt similar multi-stage pipelines to automate stale code pruning without overwhelming developers with invalid or unverified pull requests.

*InfoQ*

## [Google Chrome will deprecate ECDSA P-256 certificates in March 2027](https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/)

Google announced that Chrome will stop trusting HTTPS Certificate Authority keys that use the ECDSA P-256 standard beginning March 15, 2027. Browsers encountering P-256 certificate chains after the deadline will display a full-page security warning to users, while sites using HTTP Strict Transport Security will become completely inaccessible. Software engineers and infrastructure operators need to act quickly because roughly 27.5 percent of newly issued TLS certificates currently rely on P-256 issuing keys. Google recommends that certificate authorities move to Commercial National Security Algorithm Suite 1.0 standards, while urging web developers to transition server keys away from P-256 and adopt hybrid ML-KEM key agreements to guard against post-quantum decryption threats. In practice, teams must audit their active TLS certificate chains, consult with their certificate providers, and plan key migrations well before the three-month deadline to avoid public-facing browser warnings.

*Ars Technica*

## [Microsoft launches Azure HorizonDB with disaggregated storage and in-database AI capabilities](https://www.infoq.com/news/2026/12/azure-horizondb-postgresql-ga/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

Microsoft has announced the general availability of Azure HorizonDB across 13 regions, bringing a PostgreSQL-compatible database architecture with disaggregated compute and storage to production workloads. The release adds integrated in-database AI functions, native vector search, and hybrid search capabilities, while introducing a serverless Fabric HorizonDB option into public preview. Developers working with cloud databases gain access to scalable storage decoupling without sacrificing PostgreSQL API compatibility or adding external vector database infrastructure for machine learning applications. However, several operational features remain missing from the current GA release. In practice, engineering teams building AI-enabled applications can leverage HorizonDB to query vector embeddings and execute AI functions directly within PostgreSQL queries, avoiding complex data pipeline synchronization between separate database clusters.

*InfoQ*

## [CSS scroll-driven animations reach full cross-browser Baseline support](https://www.infoq.com/news/2026/12/firefox-159-scroll-animations/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

With the release of Firefox 159 enabling CSS scroll-driven animations by default, the specification has now achieved Baseline status with full support across all major web browsers. This standard allows frontend developers to bind visual animations directly to page scroll position or element visibility using declarative CSS, eliminating the need for custom JavaScript scroll listeners or external animation libraries. Developers gain improved rendering performance and cleaner UI code because the browser engine offloads animation execution from the main JavaScript thread. In practice, engineers can refactor existing scroll-linked UI features into native CSS rules, though they must note that Firefox requires a non-zero animation duration and native CSS scroll animations currently do not handle complex interactions like element pinning.

*InfoQ*

*Selected and summarized automatically from the sources linked above.*
