---
layout:** document
title:** "Basic framework and strategies for developing an EPUB documentation"
date:** 2026-10-15
---

![W3C Logo](https://www.w3.org/Icons/w3c_home)

# Basic framework and strategies for developing an EPUB documentation 

*Minutes 10 DECEMBER 2026 - 2:00 AM JST | 6:00 PM CET | 5:00 PM GMT | 12:00 PM EST*


## Attendees

* Chair:** Wolfgang Schindler
* Scribe:** Gautier Chomel
* Attendance:** George, Brady, Gautier, Wolfgang, Dale, Bill, Dan, Will.

## Agenda

*EPUB Documentation is a complex issue due to the diversity of its audience which takes on various roles in the EPUB ecosystem. Reading-system developers, publishers, independent authors and accessibility practitioners largely differ in terms of their respective technical knowledge, professional focus and needs. In addition, the available information is currently spread across many specifications, notes, blog posts and legacy sites, so that it is often a challenge to get an overview and to quickly find the needed information. Non-technical readers also need a presentation that aligns with their own experiences and helps them with specific tasks.* 

## Notes
**Wolfgang:** We have a very diverse audience with diverse needs in terms of kind of info and level of technicality. The other aspect is, if I am a newbie, where to find the documentation, which is good for me. How should we go forward?

**Dan:** I work at Google, not on EPUB stuff, but I am a tech writer. 5 years ago I started documentation for EPUB and never finished. Now we have strong LLM models. That allowed me to go further, so I have something strong now. A discussion started 5 years ago with MDN; we need to revisit that discussion. I think that’s a really good starting point. I need a reviewer; I am only a middle expert on EPUB. I am not an AI guy, but in this case I am very happy with the result. As a tech writer i clean it. 

**George:** What audience is this meant for?

**Dan:** Meant for authors of EPUB. I imagine a person working for a major publisher. It is written in the same style and language as MDN, so for dev and tech teams. 

**Gautier:** I listed 10 personas needing documentation in an issue so it can be commented further; MDN style is definitely adressing important ones, and along with the daisy kb it covers a good part. We can later think about how to address other needs; maybe not all have to be handled by us.

**Will:** I am a tech writer working for web docs including MDN; I used to be part of that team. Co-chair of doc cg. We hope to be a group helping documentation stay great. I am here to understand what you are doing and how we can help. To MDN, stepping back, it's worth remembering it is a framework for documentation through the path of a user journey. It is very useful, based on [https\://diataxis.fr/](https://diataxis.fr/), which has tutorials and how-to guides. A tool to think through what we need for documentation; we don't necessarily need to do everything, but it is good to know what to do. 80% of content in MDN is created following Diátaxis. Plus, there is a part dedicated to learning. One level is understanding the concept; then you can use references; those are not for learning, but usable when you know. It’s a productivity tool: *I want to do a thing, and it tells me how to do*. Learning is deferred to other sources

**Will:** We all do with the time we have; it is good to acknowledge what we can and cannot do. Different pages on MDN have different purposes and methods. MDN defines types for this.

**Dan:** 5 years ago our plan was two sides; I restarted from there and have two guides which I think are the basic guidelines. Let me present a demo. The landing page explains all the bits; I agree it is intuitive when you already understand EPUB. I tried to break things down into structure, package, navigation, and content. That’s a baseline, and we can complete it over time. It is a fork of MDN, so easy to run locally. I can provide guidance. It’s available publicly on my GitHub.

**Dan:** Additionally, I have 10 questions I will open as discussions in the epub-specs repo

**Brady:** one question, how do we maintain this going forward? I am a software engineer, not a tech writer; it’s difficult for me to maintain this over time. How can we make sure it remains up to date?

**Dan:** I guess Publishing Community Group is the answer; it should make sure this work lives and isn't a one-off. I guess one problem is that when the spec changes, the doc is not supposed to reflect the spec but reality; one new feature is added, and the doc is updated. 

**Will:** how we maintain is a big consideration; that is a real concern; a credible maintenance plan is important, and also a plan for if maintenance stops or breaks. 

**Brady:** In our history, we had difficulties with features not being implemented; this is not the case anymore, so maintenance should be easier. Another question, as a reading system dev, should I go on MDN? 

**Brady:** Also, this is for humans; I wonder how authors writing EPUB will get info from here, or whether they'll go to an LLM and ask, "How do I get an EPUB from that file?" I wonder whether it is still a thing? Or should we focus on documenting for LLMs?

**Dan:** my sense is both needs will exist; there are always people willing to verify how real something is; it provides grounding. AI previews give links; we want to be the source of this link. 

**Will:** In MDN, we say *we read the spec so you wouldn’t have to*.

**Dale:** there is always a need for a source that makes sense. The MDN source would be very valid; I already need it for HTML and CSS that I use in my EPUB. Even if I recognise that probably many people aren't coding EPUB but using an authoring program.

**Dan:** I need two things: someone to look over my stack of commits and make sure the discussion reaches MDN people. Reviewing could be pretty fast. 

**Brady:** I am happy to review; I don’t know exactly how much time I have, but I'll do my best. 

**George:** Charles puts together a quarterly bulletin for GCA folks; Matt reviews it, and we make sure the tech bulletin and the Daisy KB are aligned. It would be terrific if it is aligned with this doc too, so I will see how much time both of them have to review.

**Dan:** What we have today is nothing; we will have more, and if a review comes in 6 months, it is welcome too.

**Will:** I will bring the topic to the next doc-cg meeting so we make sure everyone is informed. You probably want an MDN people review too. I will think about how much time I have and try to take a look. It is welcome if you crosspost the minutes in the doc-cg.

**Gautier:** I am happy to back up Brady’s review on EPUB expertise too. We probably need to follow up on those discussions over time.

**Wolfgang:** We still need a strategy to address other needs and for maintenance. Identify the gaps, priorities, timeframes and stay on track with what happens in the WG to be as much as possible up to date. Strategy and workflow to organise that community effort more regularly. 

**Will:** MDN has a separate browser compat data project that shows how they solve problems; there is similar accessibility compat data if it is a feature where it is supported. Maybe to consider in the long term. MDN  consumes compat data. 

**Dan:** I would like to do the compat data for EPUB, but I think we need to start with something we have nothing today. The epub-test for implementation shows which features are supported; it is a start, and we can probably build on this. 

**Gautier:** I wonder if those discussions belong to this cg or doc cg.

**Will:** not sure; doc cg is probably more involved in helping projects start; then we can disappear; it is good that you build your own process and report to us from time to time, but maybe it’s too early to say for now. 

**Wolfgang:** thank everyone for that great discussion.

## Action items

* Dan to open 10 discussion topics in the epub-specs repository.
* Brady and Gautier to review the MDN EPUB documentation stack/commits.
* George to check review availability with Charles and Matt to ensure alignment with the Daisy Knowledge Base and GCA bulletin.
* Will to bring the topic to the next Documentation Community Group (doc-cg) meeting and request review from MDN contributors.
* Gautier to send those minutes to the doc-cg.
* Wolfgang and Gautier to plan a follow up meeting in three months.


## Resume

Dan introduced a revised EPUB documentation structure built around MDN guidelines and the Diátaxis framework, utilising modern LLM tools for initial drafting. Designed primarily for EPUB authors and publishing developers, this initiative serves as an authoritative grounding reference alongside AI lookup workflows. The group highlighted the need for a sustainable long-term maintenance workflow within the Community Group to ensure the documentation evolves seamlessly with spec updates and real-world implementations. Key immediate next steps include technical reviews led by Brady and Gautier. Charles and Matt are also welcome to give it an eye and ensure it aligns content with the Daisy Knowledge Base, cross-group engagement with the Documentation CG by Will, and the opening of community discussion topics in the epub-specs repository by Dan.

## Links and ressources

* Documentation personas issue:** [W3C Publishing CG Issue \#127](https://github.com/w3c-cg/publishingcg/issues/127)
* Entry point for the W3C EPUB Recommendation:** [W3C EPUB Repository](https://github.com/w3c/EPUB)
* Previous discussions:** [Issue \#88](https://github.com/w3c/publ-cg/issues/88), [Issue \#10](https://github.com/w3c-cg/publishingcg/issues/10)
* MDN Browser Compatibility Data:** [mdn/browser-compat-data on GitHub](https://github.com/mdn/browser-compat-data)
* Diátaxis Documentation Framework:** [Diátaxis Framework Guide](https://diataxis.fr/)
* MDN Contributing Guide:** [Contributing to MDN](https://github.com/mdn/content/blob/main/CONTRIBUTING.md#contributing-to-mdn)