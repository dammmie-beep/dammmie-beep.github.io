---
layout: page
title: Data Quality Debugger
description: Explainability-based audit of NLP data across 20 African languages
importance: 1
category: research
---

I used an explainability-based debugger to find where NLP models fail on **MasakhaPOS** and **MasakhaNER** across 20 African languages. The experiments ran on a GPU server and an HPC cluster (Alliance Canada / Narval).

**Key finding:** in 17 of 20 languages, **annotation inconsistency**, rather than model weakness, was the main source of errors.

I also built a data-audit pipeline that scores African-language text data along nine quality dimensions.

<!-- TODO: link a write-up or repo if public -->
