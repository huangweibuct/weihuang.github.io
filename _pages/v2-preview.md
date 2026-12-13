---
permalink: /v2-preview/
title: ""
robots: noindex
excerpt: "About me"
author_profile: true
---

> **V2.0 review preview — not the official homepage.** [Return to current website](https://huangweibuct.github.io/weihuang.github.io/).

# Urban Spatial Intelligence & Human Mobility

*Bridging GIScience, artificial intelligence, and human–environment interactions to understand cities and enable intelligent mobility.*

I am a tenured Professor at the College of Surveying and Geo-Informatics and the Urban Mobility Institute at [Tongji University](https://celiang.tongji.edu.cn/info/1300/2388.htm) in Shanghai, China, and an Adjunct Professor at [Toronto Metropolitan University](https://www.torontomu.ca/) (formerly Ryerson University), Canada, and a Global Professor at Keio University, Japan. My research explores how humans and intelligent agents perceive, understand, and interact with complex urban environments.

## Research

### Urban Spatial Understanding
Multimodal geospatial data, spatial semantics, and GeoAI for understanding urban environments.

### Human Mobility and Urban Dynamics
Human activity patterns, urban transportation, and the interactions between people and their environments.

### Urban Embodied Intelligence
Spatial reasoning, vision-and-language navigation, and human–machine–environment interactions in urban spaces.

## Join Us

- {% include recruit-news.html %}

Prospective doctoral and master's students and undergraduate research interns interested in these topics are welcome to explore our research and consult the [official recruitment information](https://celiang.tongji.edu.cn/info/1300/2388.htm).

## Biography

From August 2018 to February 2021, I worked at the Ministry of Transportation of Ontario, Canada. From December 2016 to July 2018, I conducted postdoctoral research in the [GIScience Research Group](https://www.geog.uni-heidelberg.de/gis/index_en.html), Institute of Geography at Heidelberg University, Germany. Prior to Heidelberg, I received my PhD degree in Civil Engineering (Geomatics stream) from [Toronto Metropolitan University (formerly Ryerson University)](https://www.torontomu.ca/), Toronto, Canada in 2016. I received my master’s degree in Geographical Information Science (GIS) from Central South University in 2011 and my bachelor’s degree in Computer Science and Technology from Beijing University of Chemical Technology in 2008.

NEWS
======
- 2026: BuildingSense was published in [Earth System Science Data](https://essd.copernicus.org/articles/18/2609/2026/essd-18-2609-2026.html).
- 2025.11: [2nd International Workshop on Geo-spatial Computing for Understanding Human Behaviors](https://geohb2025.tongji.edu.cn/) was scheduled to take place at Tongji University, Shanghai, China.
- 2023.10: Special issue: [Imagery analytics for understanding human-urban infrastructure interactions](https://www.sciencedirect.com/journal/isprs-journal-of-photogrammetry-and-remote-sensing/about/call-for-papers#imagery-analytics-for-understanding-human-urban-infrastructure-interactions) on the ISPRS Journal of Photogrammetry and Remote Sensing.
- 2023.9: Pengxiang Su won the 2023 ISPRS Geospatial Week Best Presentation Award.
- 2023.9: Chenghu He and Shijun Lu joined the group as PhD students, and Haoran Fang, Yifan Xu and Zehan Lin joined the group as master's students. Welcome!
- 2022.9: Pengxiang and Weihua joined the group as PhD students, and Huanying and Zhaoyang joined the group as master's students. Welcome!
- 2022.6: Pengxiang Su and Huangying Chen successfully defended their bachelor's theses. Congratulations! Pengxiang and Huanying will join the team as a PhD student and a master's student in Fall, respectively!
- 2021.8: Dr. Huang received an NSFC Grant. 
- 2021.7: Dr. Huang started service as Associate Editor for [ISPRS IJGI](https://www.mdpi.com/journal/ijgi), handling manuscripts on Citizen Science, Crowd Sourcing and Volunteered Geographic Information.
{: .news-list}

RESEARCH HIGHLIGHTS
======

{% comment %}
  Renders the PROJECTS section from _data/projects.yml as a responsive card
  grid. Each card leads with a teaser image; hovering the image reveals the
  project title. Styling lives in _sass/_projects.scss.

  Fields: name, image (filename under /images/), tagline, description,
  code, paper, data, docs, tags.
{% endcomment %}
{% if site.data.projects %}
{% include base_path %}
<div class="projects-grid">
  {% for project in site.data.projects.projects %}
  <div class="project-card">
    {% if project.image %}
    <div class="project-card__media">
      <img src="{{ base_path }}/images/{{ project.image }}" alt="{{ project.name }}" loading="lazy">
      
    </div>
    {% endif %}
    <div class="project-card__head">
      <h3 class="project-card__name">{{ project.name }}</h3>
    </div>
    {% if project.tagline %}<p class="project-card__tagline">{{ project.tagline }}</p>{% endif %}
    {% if project.description %}<p class="project-card__desc">{{ project.description }}</p>{% endif %}
    {% if project.tags %}
    <div class="project-card__tags">
      {% for tag in project.tags %}<span class="project-card__tag">{{ tag }}</span>{% endfor %}
    </div>
    {% endif %}
    <div class="project-card__links">
      {% if project.code %}<a href="{{ project.code }}" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code</a>{% endif %}
      {% if project.paper %}<a href="{{ project.paper }}" target="_blank" rel="noopener"><i class="fas fa-file-alt" aria-hidden="true"></i> Paper</a>{% endif %}
      {% if project.data %}<a href="{{ project.data }}" target="_blank" rel="noopener"><i class="fas fa-database" aria-hidden="true"></i> Data</a>{% endif %}
      {% if project.docs %}<a href="{{ project.docs }}" target="_blank" rel="noopener"><i class="fas fa-book" aria-hidden="true"></i> Docs</a>{% endif %}
    </div>
  </div>
  {% endfor %}
</div>
{% endif %}


## Funded Projects

- Spatiotemporal cognition for embodied intelligence in complex urban environments — National Natural Science Foundation of China (NSFC), grant 42671609, January 2027–December 2030; Principal Investigator.
- Interaction mechanisms between urban human activity patterns and traffic congestion — NSFC, grant 42171452, January 2022–December 2025; Principal Investigator.

PEOPLE
======

{% include people-grid.html %}

<h2>Alumni</h2>

- [Yanjie Zhang](https://metayj.github.io/) (MS 2024), PhD student, National University of Singapore
- Huanyin Chen (MS 2024), PhD student, Wuhan University
- Zhaoyang Chen (MS 2024), Chinalco Shuwei (Chengdu) Technology Co., LTD
- Yifan Xu (MS 2026), Alibaba Group
- Haoran Fang (MS 2026), GenScript Biotech
- Weihua Huan (PhD 2026)

ACADEMIC SERVICE
======

- Chair, [ISPRS WG IV/7 — Human Behaviour, Mobility and Socio-Spatial Dynamics](https://www2.isprs.org/commissions/comm4/wg7/).
- Associate Editor, [ISPRS International Journal of Geo-Information](https://www.mdpi.com/journal/ijgi).

SELECTED HONOURS
======
- [The U. V. Helava Award](https://www.isprs.org/society/awards/helava/2016.aspx) (Best Paper Award), International Society of Photogrammetry and Remote Sensing, 2016.
- 1st Place PhD Best Paper Award, International Conference on Location-based Social Media Data. Athens, Georgia, USA. Mar. 13-14, 2015.

PUBLICATIONS
======

{% comment %}
  Renders the PUBLICATIONS list from _data/scholar_pubs.yml
  (auto-refreshed daily by scripts/sync_scholar.py).

  Display rule: only papers where `corresponding: true` AND published within
  the last 10 years (relative to build time). The corresponding-author flag is
  maintained via the `corresponding_titles` whitelist in the data file, because
  Google Scholar does not mark corresponding authorship.
{% endcomment %}
{% if site.data.scholar_pubs %}
{% assign current_year = site.time | date: "%Y" | plus: 0 %}
{% assign min_year = current_year | minus: 10 %}
{% assign pubs = site.data.scholar_pubs.publications | where: "corresponding", true %}
<ul class="scholar-pubs">
  {% for p in pubs %}
    {% if p.year >= min_year %}
    <li class="scholar-pub">
      <span class="scholar-pub__meta">
        {% if p.corresponding %}{{ p.authors | replace: "W Huang", "<strong>W Huang*</strong>" | replace: "Huang, W.", "<strong>Huang, W.*</strong>" }}{% else %}{{ p.authors }}{% endif %} ({{ p.year }}).
      </span>
      {% assign paper_url = p.url %}
      {% assign venue = p.venue %}
      {% assign normalized_title = p.title | downcase | strip %}
      {% case normalized_title %}
        {% when "buildingsense: a new multimodal building function classification dataset" %}
          {% assign paper_url = "https://essd.copernicus.org/articles/18/2609/2026/essd-18-2609-2026.html" %}
          {% assign venue = "Earth System Science Data, 18(4), 2609–2634" %}
        {% when "semob: semantic synthesis for dynamic urban mobility prediction" %}
          {% assign paper_url = "https://aclanthology.org/2025.emnlp-main.775/" %}
          {% assign venue = "Proceedings of EMNLP 2025, 15346–15366" %}
        {% when "a webgis-based digital twin platform for intelligent operation and maintenance of rail transit infrastructure" %}
          {% assign paper_url = "https://www.sciencedirect.com/science/article/pii/S0957417425027964" %}
        {% when "a spatiotemporal adaptive local search method for tracking congestion propagation in dynamic networks" %}
          {% assign paper_url = "https://doi.org/10.1080/15481603.2025.2602215" %}
        {% when "spatiotemporal dynamics of violence in social unrest events based on geo-social media data" %}
          {% assign paper_url = "https://doi.org/10.1177/23998083251344354" %}
        {% when "revealing dynamic spatial structures of urban mobility networks and the underlying evolutionary patterns" %}
          {% assign paper_url = "https://www.mdpi.com/2220-9964/11/4/237" %}
        {% when "a flexible framework for measuring accessibility with destination bundling" %}
          {% assign paper_url = "https://www.sciencedirect.com/science/article/abs/pii/S0966692321000028" %}
        {% when "images and deep learning in human and urban infrastructure interactions pertinent to sustainable urban studies: review and perspective" %}
          {% assign paper_url = "https://www.sciencedirect.com/science/article/pii/S1569843224007106" %}
      {% endcase %}
      {% if normalized_title contains "wheelchair accessibility to public facilities via transits" %}
        {% assign paper_url = "https://doi.org/10.1016/j.compenvurbsys.2025.102331" %}
      {% endif %}
      {% if paper_url contains "citation_for_view=_Xdi93IAAAAJ:q3oQSFYPqjQC" %}
        {% assign paper_url = nil %}
      {% endif %}
      {% if paper_url %}<a href="{{ paper_url }}" target="_blank" rel="noopener">{{ p.title }}</a>.{% else %}{{ p.title }}.{% endif %}
      <em class="scholar-pub__venue">{{ venue }}</em>
    </li>
    {% endif %}
  {% endfor %}
</ul>
{% endif %}


Selected earlier work: Huang, W. & Li, S. (2016). [Understanding human activity pattern based on space-time-semantics](https://www.sciencedirect.com/science/article/abs/pii/S0924271616303203). *ISPRS Journal of Photogrammetry and Remote Sensing*, 121, 1–10.

_Please refer to my [Google Scholar](https://scholar.google.ca/citations?user=_Xdi93IAAAAJ&hl=en) for complete publications._

TEACHING
=====
<h3>At Tongji, China</h3>
<ul>
  <li>Undergraduate courses: Internet GIS; Geospatial Big Data; Artificial Intelligence Science and Technology; Introduction to the Discipline</li>
</ul>
<h3>At Toronto Metropolitan University (formerly Ryerson University), Canada</h3>
<ul>
  <li>Fall 2019, 2020: CVL736-Geospatial Information Systems (undergrad)</li>
</ul>
<ul>
  <li>Winter 2020: CV8501-Advanced Geospatial Information Systems (grad)</li>
</ul>
<h3>At Heidelberg, Germany</h3>
<ul>
  <li>Fall 2017: Geospatial Analysis of Geosocial Media Data (undergrad & grad)</li>
</ul>

