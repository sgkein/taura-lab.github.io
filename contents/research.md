---
layout: page
title: Research
nav_order: 3
---

{% include lang_switcher.html active_lang="ja" %}

# 研究紹介

最近の学位論文の題名一覧は[こちら](/contents/thesis_titles)を見てください. 

## 進行中のトピック

{% for topic in site.data.research_topics.ongoing %}
{% include research_topic_item.html topic=topic title=topic.title_ja %}
{% endfor %}
  
## 過去のトピック

{% for group in site.data.research_topics.past %}
### {{ group.section_ja }}

{% for topic in group.topics %}
{% include research_topic_item.html topic=topic title=topic.title_ja %}
{% endfor %}
{% endfor %}
