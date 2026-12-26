---
title: Publications
description: "Key publications on human episodic and working memory, hippocampal ripples, human single-neuron recordings, intracranial EEG and ultra-high field fMRI."
nav:
  order: 3
  tooltip: Key papers
---

# {% include icon.html icon="fa-solid fa-scroll" %}Key publications

{% include button.html link="https://scholar.google.com/citations?user=16LfNF0AAAAJ" text="Judith Peters on Google Scholar" icon="fa-brands fa-google" %}
{% include button.html link="https://pubmed.ncbi.nlm.nih.gov/?term=Reithler+J%5BAuthor%5D&sort=date" text="Joel Reithler on PubMed" icon="fa-solid fa-book-medical" %}

{% include section.html %}

{% assign papers = site.data.citations | sort: "date" | reverse %}
{% for paper in papers %}
  {% unless paper.key-paper == false %}
    {% include citation.html lookup=paper.id %}
  {% endunless %}
{% endfor %}
