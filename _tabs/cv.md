---
layout: page
title: Curriculum Vitae
icon: fas fa-file-alt
order: 1
---

{% assign raw_host = "raw." | append: "githubusercontent.com" %}
{% assign raw_cv = "https://" | append: raw_host | append: "/josephtemple/CV/main/Joseph_Temple_CV.pdf" %}

{% assign docs_host = "docs." | append: "google.com" %}
{% assign viewer = "https://" | append: docs_host | append: "/gview?embedded=true&url=" | append: raw_cv %}


<iframe
  src="{{ viewer }}"
  style="width: 100%; height: 850px; border: none;"
  title="Joseph Temple CV">
</iframe>


[Download PDF directly]({{ raw_cv }})

