---
layout: essay
type: essay
title: "Monoliths, Modules, and Models: The Evolution of Design Patterns in My Code"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: true
labels:
  - Software Engineering
  - Design Patterns
  - React
  - ICS 314
---

## The Junk Drawer

There was a time when I treated programming much like I treated the "junk drawer" in my bedroom. Batteries, components, rarely used tools, and old devices would stack up as I went from project to project, stashing anything I thought I might use again. When the time came to find something specific, the lack of organization would often prompt me to dump out the contents and go digging. Likewise, in my days of building Discord bots and random utilities in Node.js, the apps I built would look innocent, but only from the outside. For every project, there'd be a folder, inside which lived a single file—normal for small projects, but the implied purpose and file size might raise some red flags. Then, once opened, the ways of my junior dev years would become horrifyingly apparent. A monolith: thousands of lines long, rife with repeated boilerplate, unused variables, reused names across scopes, and a complete lack of comments. Looking back, it was an insult to the entire field of SE, but I thought I had good reasons at the time. After all, those projects were only for *my eyes*, and surely would never end up being deployed or open-sourced (some of those projects are now being open-sourced).

## Modules from the Monolith

As I began to work collaboratively, from classroom activities to hosting apps and bots for online game groups, I knew I had to change my ways. No matter if I felt there was a method to my madness, other people would soon be reading my code. So, I bought the metaphorical drawer organizer. I learned to use `module.exports`, file-based hierarchies, folder naming schemes, and the basics of version control. Most importantly, however, I discovered my own preferences in application design. Knowing myself in the software design sense was the first step in making my code readable. I still rarely used comments, but code without them is still somewhat readable as long as it follows an important concept: familiarity. 

Similarly to how the highly consistent visual design of modern technology helps users navigate new sites and apps, software design patterns rely on familiarity and coding standards to help developers contribute to someone else's code. On top of that, there is inevitably some extent of personal flair, often in the approach to variable naming or in the preference between if/else and switch statements. Either way, as we move from simple scripts to full-stack web applications, modularity and common hierarchies end up being only half the story. There is still a missing ingredient before our code is ready for the masses.

## Patterns in Practice

Luckily for the lazy, the frameworks we encounter in full-stack development often enforce the last ingredient by default. Full-stack web development had particular potential for this—once there were stuffed _includes folders and PHP imports, it was a matter of time before a more robust and straightforward library would be developed for sectioning websites and integrating script- and state-based features. Libraries, frameworks, and platforms like React, Next.js, and Vercel have their very compilers and routers built on practices like component structure, explicit server and client side execution, and providers. This new paradigm approaches design patterns as a prerequisite for a well-functioning internet and software ecosystem, which leaves room for developers to focus on usefulness and functionality instead of eroding the totality of their work by carefully maintaining conformity to manually structured design patterns.

## Agents of Architecture

In that spirit, we again find ourselves in the midst of another methodological shift in software engineering. AI-driven development takes design patterns from a convenience in modern frameworks to an automatic constraint, far-removed from the developer. They end up being enforced in the background by models trained on heaps of well-written, structured code which, most importantly, passes on human design patterns. Does that mean we can forget them? A one-and-done impartation to our new and improved writers? Certainly not. An AI tool is only as good as your prompt, and that means the opposite outcome for those hoping to disregard the study of software development practices.

<figure style="margin: 2rem auto; text-align: center; max-width: 100%;">
  <p style="margin-bottom: 1rem; font-size: 0.95rem;">
    While I was helping develop <a href="https://rate-my-accessibility.github.io/">Rate My Accessibility</a> and beginning to integrate AI into my workflows for the first time (late to the party, I know), I derived three levels to which contemporary AI can be used for basic programming, depending on circumstances and goals: guides, snippets, and edits. Apart from the text, this row of images used the <em>edits</em> approach!
  </p>

  <div style="display: flex; justify-content: center; align-items: flex-start; gap: 16px;">
    
  <figure style="flex: 1; margin: 0; text-align: center;">
      <img src="../img/familiar/guides.png" alt="Guides" style="width: 100%; height: auto; object-fit: contain; border-radius: 6px;">
      <figcaption style="margin-top: 0.5rem; font-size: 0.85rem;">
        <strong>Guides</strong> only point out where to make edits and what edits to make, not <em>how</em> to make them.
      </figcaption>
    </figure>

  <figure style="flex: 1; margin: 0; text-align: center;">
      <img src="../img/familiar/snippets.png" alt="Snippets" style="width: 100%; height: auto; object-fit: contain; border-radius: 6px;">
      <figcaption style="margin-top: 0.5rem; font-size: 0.85rem;">
        <strong>Snippets</strong> provide the code, but are intended to be used as a reference that is then typed by hand in the author's style for greater comprehension.
      </figcaption>
    </figure>

  <figure style="flex: 1; margin: 0; text-align: center;">
      <img src="../img/familiar/edits.png" alt="Edits" style="width: 100%; height: auto; object-fit: contain; border-radius: 6px;">
      <figcaption style="margin-top: 0.5rem; font-size: 0.85rem;">
        <strong>Edits</strong> are the hands-off, agentic approach—the model writes the code, humans only check it.
      </figcaption>
    </figure>

  </div>
</figure>


In my own agentic coding, I found that models tend to derive an assumed *specificity* from the first prompt, or the first few. A broad description of a program leaves plenty of room for AI to weave design patterns into the fabric of its creation, but the trade-off is less control over detail. On the other end of the spectrum, you might specify the behavior of your program down to the class names and method structure, but that leaves the model waiting for your instructions on where and how to apply the appropriate conventions. This assumption, in my experience, then persists throughout the session, even when you change strategies or begin to elaborate in later prompts. The consequence is that the degree and granularity to which agents follow the best coding practices can differ from expectations. We are still on the hook to read all generated code and find places where it departs from design patterns, and that does not necessarily drive up the required effort. It just entails that we dedicate a different *kind* of effort—one that is more theoretical, which will take some getting used to. 

## The Parts Cabinet

In my 11-year programming journey, I have therefore gone from keeping an organized mess to a foreign-feeling order. Monolithic mazes of my design are now black boxes based on a loose description. It is hard to say whether this is a win or a lateral move. It could be both, but the solution is clear once given some thought. My current analogy is as follows: a parts cabinet is only useful if you know what goes in each drawer. If you laid them out yourself, you can rely on memorized positions, but what happens when a partner or team member of yours visits to build together? What if you want to pass your collection on?

Well, you use labels, and so does AI. I imagine if you are using someone else's parts cabinet or buying a full one second-hand, you would read the labels first to see if it contains the items you need. In the same manner, if you are looking to deploy AI code, making it *yours* requires that you first read and understand how it works. In large projects, you may not have the time, knowledge, or resources to scrutinize thousands of lines of code at a time, but you should still examine its overarching structure. In this regard, it is helpful that AI already has the tendency to write descriptive comments. Ironically, the very comments I refused to write in my junior dev days have become the labels that allow AI-assisted coding to constitute real engineering instead of borrowed code. The lesson? Whether organizing electrical components or refactoring a repository, good design is a matter of leaving the next builder a clear, easily digestible map of your creation.

<figure style="margin: 2rem auto; text-align: center;">
<img src="../img/familiar/parts-cabinet.jpg" alt="Organized parts cabinet" style="width: 100%; height: auto; border-radius: 6px;">
<figcaption style="margin-top: 0.5rem; font-size: 0.85rem; color: #666;">
Image by @tanyabarrow, on <a href="https://unsplash.com/">Unsplash</a>.
</figcaption>
</figure>
