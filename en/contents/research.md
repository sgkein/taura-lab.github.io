---
layout: page
title: Research
nav_order: 3
---

{% include lang_switcher.html active_lang="en" %}

# Research

You can see recent thesis titles [here](/en/contents/thesis_titles).

## On-going topics

{% for topic in site.data.research_topics.ongoing %}
{% include research_topic_item.html topic=topic title=topic.title %}
{% endfor %}

## Past topics

{% for group in site.data.research_topics.past %}
### {{ group.section }}

{% for topic in group.topics %}
{% include research_topic_item.html topic=topic title=topic.title url=topic.url_en %}
{% endfor %}
{% endfor %}
