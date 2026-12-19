---
layout: project
type: project
image: img/rma/landing.png
title: "Rate My Accessibility"
date: 2026
published: true
labels:
  - Next.js
  - React
  - PostgreSQL
  - TypeScript
summary: "A Next.js rating website for accessibility features on the UH Mānoa campus."
---

Rate My Accessibility (RMA) is a Next.js web app that enables anyone with a valid UH email to rate accessibility features on the UH Mānoa campus, including elevators and wheelchair ramps. RMA was built on [nextjs-application-template](https://github.com/ics-software-engineering/nextjs-application-template). The goal of the project is to spread awareness about the many accessibility features available to UH alumni, faculty, and staff, and provide a platform to rate various aspects of each feature. This brings attention to those features that are poorly built, unintuitive, unreliable, unclean, or out of service, as well as pointing out the most useful and well-rounded features. 

Anyone can view features and their ratings without an account on Rate My Accessibility, either by selecting them on the interactive map, or by searching for them in the feature list. Those with a valid UH email address can also register an account using a password and a confirmation code sent to their UH email. Registered and verified accounts gain the ability to leave one review per feature, including ratings for relevant, weighted aspects, images, and review text. If a user notices a feature is missing from our list, they can create a suggestion viewable by site administrators, who can then add the feature accordingly.

This project was developed by a team of five undergraduate Computer Science students as part of the final project assignment for ICS 314: Software Engineering. I was responsible for designing the database schema for feature entries, designing and building the list page along with the feature cards used in the list, the single feature detail page, the AccessScore rating system and the associated score pills, score-based colors, and info modals. I also wrote the seed data for the elevators and ramps made available for review at launch, and cleaned up the repository for any unused template components or code. The project introduced me to collaborative development, teaching me basic skills in Next.js, React, Prisma, and, most importantly to me, responsible AI-driven development. I also learned to use GitHub more reliably, gaining experience in multi-branch workflows, issue-driven project management, and conflict resolution. 

<figure style="margin: 2rem auto; text-align: center; max-width: 100%;">
  <p style="margin-bottom: 1rem; font-size: 0.95rem;">

  </p>

  <div style="display: flex; justify-content: center; align-items: flex-start; gap: 16px;">
    
  <figure style="flex: 1; margin: 0; text-align: center;">
      <img src="../img/rma/list.jpg" alt="Feature list page" style="width: 100%; height: auto; object-fit: contain; border-radius: 6px;">
      <figcaption style="margin-top: 0.5rem; font-size: 0.85rem;">
      </figcaption>
    </figure>

  <figure style="flex: 1; margin: 0; text-align: center;">
      <img src="../img/rma/card.png" alt="Feature list card" style="width: 100%; height: auto; object-fit: contain; border-radius: 6px;">
      <figcaption style="margin-top: 0.5rem; font-size: 0.85rem;">
      </figcaption>
    </figure>

  <figure style="flex: 1; margin: 0; text-align: center;">
      <img src="../img/rma/detail.png" alt="Single feature detail page" style="width: 100%; height: auto; object-fit: contain; border-radius: 6px;">
      <figcaption style="margin-top: 0.5rem; font-size: 0.85rem;">
      </figcaption>
    </figure>

  </div>
</figure>

You can find the project documentation and source code on the [Rate-My-Accessibility project homepage](https://rate-my-accessibility.github.io/) and the [application repository](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application).