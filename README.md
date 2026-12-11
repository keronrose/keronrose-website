![Keron Rose – KeronRose.com](cover.svg)

# KeronRose.com

A case study of the KeronRose.com rebuild, from a service directory to guided enquiries, interactive storytelling and editorial publishing.

[View the original site](https://keronrose.com/)

![KeronRose.com design](screenshot.jpg)

Original KeronRose.com design.

## The design problem

Someone arriving from my radio show might want to read an article. A business owner might want an assessment or a quote. My earlier navigation made people learn the names of my services before they could choose. I wanted the first click to reflect what they came to do.

## 01 / Find a service

[Explore services](https://keronrose.com/services/) · [Navigation source](https://github.com/keronrose/digipreneur-navigation)

![Service directory and header](navigation.jpg)

The site groups 18 services around five visitor goals. I kept the header compact and used a larger directory for people who need context. The public version reads WordPress menus, so another site can supply its own hierarchy.

## 02 / Ask a better question

[Try the concierge](https://keronrose.com/get-a-quote/) · [Concierge source](https://github.com/keronrose/digipreneur-service-concierge)

![Goal selection](concierge.jpg)

A visitor looking for training needs to describe an audience. A website owner needs to explain where customers get stuck. Routing the visitor first lets the next question be specific. The reusable plugin stores a private request and sends the administrator a link. The production pricing logic stays private.

## 03 / Turn the archive into a portfolio

[Read the journal](https://keronrose.com/blog/) · [Editorial source](https://github.com/keronrose/digipreneur-editorial)

![Three collections on one posts index](editorial.jpg)

My Portfolio shows work, My Insights explains decisions and My Journey records what changed along the way. The same posts remain searchable. WordPress categories supply defaults and individual placement overrides handle exceptions. On longer articles, an outline, reading progress and text controls help readers find their place.

## 04 / Tell a story without repeating a photograph

[Download the interactive examples](https://github.com/keronrose/interactive-storytelling)

![Draft of the milestone dial](timeline.jpg)

This About page concept is a draft. I used the year as the main visual, then paired it with a short chapter. The public demo also explores geography and relationships between projects.

## 05 / Make the research useful

[Try the assessment](https://keronrose.com/2027-digital-readiness-scorecard/) · [Scorecard source](https://github.com/keronrose/digital-readiness-scorecard)

![Digital readiness assessment](assessment.jpg)

The assessment turns a conversation about readiness into a report someone can revisit. Responses belong in WordPress administration. No submissions are included here.

## Architecture and verification

The live build extends a classic WordPress theme with PHP, CSS and JavaScript. The public editions expose separate integration points through shortcodes, a registered menu location and a template filter. This repository documents the design and links to those editions. It contains no database, paid theme or production configuration.

For a deployment I check the logged-out page after clearing caches, follow each route on a phone, verify heading and focus order and test mail with a controlled address. I would measure completion by goal, archive-to-article clicks and assessment completions before drawing conclusions about conversion.

## Credits

Built by [Keron Rose](https://keronrose.com/) with AI-assisted development. [More projects](https://github.com/keronrose) · [Website case study](https://github.com/keronrose/keronrose-website)

Code is GPL-2.0-or-later. Screenshots, branding and third-party material are shown for reference and excluded from the code license.
