---
title: Home
layout: home
nav_order: 1
---

<picture>
	<source media="(max-width: 40rem)" srcset="HomeHeader_Mobile.png">
	<img src="HomeHeader.png" alt="SciVisAI Header">
</picture>

**Scientific and medical visualization professionals are navigating a rapidly evolving AI landscape. This resource hub provides field-specific guidance to help practitioners, educators, and students navigate AI responsibly in their practice.**

## Who Is This For

#### Professionals
For practicing medical illustrators and science visualization professionals, this resource offers workflow guidance grounded in real production contexts, case studies, and information to help navigate copyright, attribution, accuracy, and responsible use.

#### Students
If you’re entering the field, this resource provides a grounded, critical understanding of how AI intersects with scientific and medical visualization, exploring both its possibilities and its limitations.

#### Educators
This resource provides information and materials to support the integration of AI topics into your teaching, including discussions around responsible use, professional practice, case studies, and pedagogical resources developed specifically for biomedical communications and scientific illustration programs.

## Why This Matters Now
AI tools are already reshaping scientific and medical visualization workflows. Practitioners are experimenting with generative tools. Publishers are establishing new disclosure requirements. Institutions are developing policies around AI attribution and use. And many of the software tools we use every day now have AI features built into them.

Whether you’re skeptical about AI or enthusiastically experimenting, these developments raise questions that are difficult to navigate in isolation. We need space to openly discuss, critically reflect, and collaborate across our community. SciVisAI is one such space.

## How Should We Be Thinking About AI in Our Field?

More specifically, what should shape our decisions about whether, when, and how to use AI?

There isn’t one answer. The decisions we make about AI are shaped by many interconnected considerations: the scientific integrity of our work, our responsibilities to audiences and clients, the creative judgment we bring to our practice, the rights and contributions of others, and the broader professional, social, and environmental consequences of these technologies.

### Explore the Landscape

The interactive landscape below maps some of the key considerations shaping AI in scientific and medical visualization. Explore the different areas, follow the connections between them, and consider how these questions might influence your own practice. There are no simple answers or universal rules. The aim is to make the landscape easier to navigate, surface important tensions, and encourage more informed conversations about the choices we make.

{% include landscape.html %}

*Visualized by [Emily Huang](https://www.emilyhuang.ca/), in collaboration with SciVisAI.*

<details style="border: 1px solid #d5e5e0; border-radius: 8px; padding: 1rem; margin: 1.5rem 0;">
<summary><strong style="font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;">Explore six areas shaping AI in our field</strong></summary>
<p>Each topic below raises questions about using AI in scientific and medical visualization.</p>
{% assign landscape_stops = site.data.landscape.stops | sort: "number" %}
<div class="ls-list">
{%- for stop in landscape_stops %}
<div class="ls-row">
<img class="ls-row-img" src="{{ stop.image | relative_url }}" alt="">
<div class="ls-row-body">
<div class="ls-title" role="heading" aria-level="4">{{ stop.title | escape }}</div>
<p class="ls-sub">{{ stop.subtitle | escape }}</p>
<p class="ls-text">{{ stop.text | escape }}</p>
</div>
</div>
{%- endfor %}
</div>
</details>

<div style="display: flex; align-items: center; gap: 1.5rem; border: 1px solid #d5e5e0; border-radius: 12px; padding: 1.25rem; margin: 1.5rem 0; width: 100%; box-sizing: border-box; background-color: #E6F4EE;">
<!-- <img src="{{ '/Assets/postericon.png' | relative_url }}" alt="" aria-hidden="true" style="flex: 0 0 7rem; width: 7rem; height: 7rem; border-radius: 50%; object-fit: cover;"> -->
<img src="{{ '/assets/postericon.png' | relative_url }}" alt="" aria-hidden="true" style="flex: 0 0 7rem; width: 7rem; height: 7rem; border-radius: 50%; object-fit: cover;">
<!-- <div><strong style="font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;">Downloadable Poster</strong><br>Download a high-resolution version of the landscape map.<br><a class="btn text-delta landscape-download" href="{{ '/Assets/hotspots_map/AI_landscape.png' | relative_url }}" download>Download</a></div>
</div>
 -->
 <div><strong style="font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;">Downloadable Poster</strong><br>Download a high-resolution version of the landscape map.<br><a class="btn text-delta landscape-download" href="{{ '/assets/hotspots_map/AI_landscape.png' | relative_url }}" download>Download</a></div>
</div>

## Beyond Individual Considerations

Thinking about AI requires multidimensionality. Decisions that support one goal can introduce new challenges elsewhere, revealing tensions between efficiency, accuracy, creative control, professional responsibility, and other values.

For example, does making image production faster necessarily make it better? What might be gained in efficiency, and what might be lost in scientific integrity or creative control? A system might expand access to visualization tools while relying on training data created without artists’ consent. Using AI to support student work might introduce new possibilities for experimentation, but what happens to the visual and scientific expertise students need to develop for themselves? These are not simply technical questions. They touch on the values, responsibilities, and professional knowledge that shape scientific and medical visualization.

It is also important to recognize that AI is not a single, uniform technology. Different systems are developed using different datasets, methods, and infrastructures, and have different implications for copyright, labour, privacy, and the environment. The consequences of using AI depend not only on what we do with these tools, but also on how they are built and who benefits from them.

AI technology is developing rapidly, and its longer-term implications remain uncertain. Some questions will evolve as the technology does; others, concerning scientific accuracy, human judgment, authorship, and responsibility, will remain central to our work. We believe that human scientific communicators will continue to have an important role. How that role evolves, however, is something we have an opportunity to shape together.

SciVisAI is an evolving resource and an ongoing community effort. We invite practitioners, educators, students, and researchers to explore, question, contribute, and help shape the conversation.

## Contributing

This resource hub grows stronger with community participation. We welcome technical experiments and case studies, tool reviews and workflow documentation, teaching materials and pedagogical insights, and feedback on existing content. [Learn how to contribute]({{ '/how-to-contribute/' | relative_url }}).

## About This Project

This resource hub is led by [Shehryar (Shay) Saharan](mailto:s.saharan@utoronto.ca), [Derek Ng](mailto:d.ng@utoronto.ca), and [Nick Woolridge](mailto:n.woolridge@utoronto.ca) at [Biomedical Communications, University of Toronto](https://bmc.med.utoronto.ca/).

Collaborators: Grace Gibson, Joseph Henein, Emily Huang, Sania Khurshid, Winter Kraemer, Tristy Liu, Sandy Marshall, and Kelsey Zhao.

<img src="Logo_BMC.png" alt="Biomedical Communications, University of Toronto logo" style="width: 100%; max-width: 250px; height: auto;">

## How to Use This Resource

This site is organized to support different entry points into AI for scientific and medical visualization. You don't need to read it in order. Some visitors arrive with a specific question about copyright or a tool they're testing, while others want a broader grounding before deciding whether AI belongs in their practice at all. Sections build on one another, but each page is written to stand on its own, with links to related topics where the issues overlap.

Some sections are still under construction (marked 🚧) and will be added over time.

### Sharing and Reusing Content From This Site

We want these materials to be used in classrooms, studios, and community conversations. Different parts of the site carry different permissions, so please check which one applies before you share or adapt something. (For guidance on copyright and AI in your own practice, see the [Copyright page under Responsible Use]({{ '/responsible-use/copyright/' | relative_url }}).)

**Written content.** Text on this site is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes, including teaching, with credit to SciVisAI and a link to the original page.

**The landscape map and poster.** The illustrated landscape is © 2026 Emily Huang, created in collaboration with SciVisAI. You may download, print, and display the poster, and include it unaltered in teaching materials, presentations, and non-commercial publications, with credit. Please don't modify, crop, or recolour it, use it commercially, or use it to train AI models without written permission.

Suggested credit: “Navigating AI in Scientific and Medical Visualization,” illustrated by Emily Huang in collaboration with SciVisAI (Biomedical Communications, University of Toronto).

**Other images and case studies.** Images in case studies and contributed articles belong to their creators unless noted otherwise. Each is credited where it appears. Please contact the creator directly about reuse.

Questions or permission requests: [s.saharan@utoronto.ca](mailto:s.saharan@utoronto.ca)
