---
title: Publications
description: "Key publications on human episodic and working memory, hippocampal ripples, human single-neuron recordings, intracranial EEG and ultra-high field fMRI."
nav:
  order: 2
  tooltip: Key papers
---

# {% include icon.html icon="fa-solid fa-scroll" %}Key publications

{% include button.html link="https://scholar.google.com/citations?user=16LfNF0AAAAJ" text="Full list on Google Scholar" icon="fa-brands fa-google" %}

{% include section.html %}

{% assign papers = site.data.citations | sort: "date" | reverse %}
{% for paper in papers %}
  {% include citation.html lookup=paper.id %}
{% endfor %}
