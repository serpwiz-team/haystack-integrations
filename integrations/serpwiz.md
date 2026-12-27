---
layout: integration
name: SerpWiz
description: Google Search and Google Maps results for web-RAG pipelines and agents
authors:
    - name: SerpWiz
      socials:
        github: serpwiz
pypi: https://pypi.org/project/serpwiz-haystack/
repo: https://github.com/serpwiz/serpwiz-haystack
type: Search & Extraction
report_issue: https://github.com/serpwiz/serpwiz-haystack/issues
logo: /logos/serpwiz.png
version: Haystack 2.0
toc: true
---

### **Table of Contents**
- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

[SerpWiz](https://serpwiz.com) is a Google Search and Google Maps API. The `serpwiz-haystack` package provides two components:

- `SerpWizWebSearch`: searches Google and returns result snippets as Documents plus the result links. It has the same interface as `SerperDevWebSearch`, so it works in web-RAG pipelines and as an Agent tool.
- `SerpWizMapsSearch`: searches Google Maps and returns places (name, category, address, rating, phone, website, coordinates) as Documents.

SerpWiz costs $0.1125 per 1,000 queries, and every account gets 1,000 free queries a month.

## Installation

```bash
pip install serpwiz-haystack
```

Get an API key at [serpwiz.com](https://serpwiz.com/dashboard/keys) and set it as an environment variable:

```bash
export SERPWIZ_API_KEY="your-api-key"
```

## Usage

### Web search

```python
from haystack_integrations.components.websearch.serpwiz import SerpWizWebSearch

web_search = SerpWizWebSearch(top_k=5)  # reads SERPWIZ_API_KEY
results = web_search.run(query="What is Haystack by deepset?")

for doc in results["documents"]:
    print(doc.meta["title"], doc.meta["link"])
    print(doc.content)
```

`top_k` above 10 fetches more result pages. `allowed_domains` limits results to some domains, and `search_params` passes `gl` (country), `hl` (language) and `tbs` (time filter, e.g. `qdr:w`).

### Usage within a Pipeline

```python
from haystack import Pipeline
from haystack.components.builders import ChatPromptBuilder
from haystack.components.converters import HTMLToDocument
from haystack.components.fetchers import LinkContentFetcher
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage

from haystack_integrations.components.websearch.serpwiz import SerpWizWebSearch

template = [
    ChatMessage.from_user(
        "Answer the question using these web pages.\n"
        "{% for doc in documents %}{{ doc.content[:2000] }}\n---\n{% endfor %}\n"
        "Question: {{ query }}"
    )
]

pipe = Pipeline()
pipe.add_component("search", SerpWizWebSearch(top_k=3))
pipe.add_component("fetcher", LinkContentFetcher())
pipe.add_component("converter", HTMLToDocument())
pipe.add_component("prompt", ChatPromptBuilder(template=template, required_variables=["documents", "query"]))
pipe.add_component("llm", OpenAIChatGenerator())

pipe.connect("search.links", "fetcher.urls")
pipe.connect("fetcher.streams", "converter.sources")
pipe.connect("converter.documents", "prompt.documents")
pipe.connect("prompt.prompt", "llm.messages")

query = "What changed in the latest Haystack release?"
result = pipe.run({"search": {"query": query}, "prompt": {"query": query}})
print(result["llm"]["replies"][0].text)
```

### Google Maps

```python
from haystack_integrations.components.websearch.serpwiz import SerpWizMapsSearch

maps = SerpWizMapsSearch(top_k=5, search_params={"location": "Seattle, WA"})
for doc in maps.run(query="coffee shops")["documents"]:
    print(doc.meta["title"], doc.meta.get("rating"), doc.meta.get("address"))
```

See the [package README](https://github.com/serpwiz/serpwiz-haystack#readme) for all parameters.

## License

`serpwiz-haystack` is distributed under the terms of the [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) license.
