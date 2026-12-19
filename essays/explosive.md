---
layout: essay
type: essay
title: "Late to the Party, Fast on the Ramp: Adopting AI Under Pressure"
# All dates must be YYYY-MM-DD format!
date: 2026-12-17
published: true
labels:
  - Software Engineering
  - Artificial Intelligence
  - Agents
  - ICS 314
---

## I. Introduction

In August of 2026, before starting my Fall semester, my use of AI had extended to a brief bout of tinkering with diffusion-based image generators and occasional Google AI Mode conversations. Despite already having committed myself to the field and constantly learning more about the technology, I was late to the party in actually engaging and leveraging the cutting edge. Large language models (LLMs) had progressed to agents, then loops, then subagents before I ever integrated one into my workflow. But, as my workload mounted and left me violently burnt out by the time October rolled around, that was bound to change, and it would not be a smooth transition. At some point, I decided that I needed to use the most recent and advanced approaches to understand the tradeoffs and skills of my future career. In the two months that followed, I would go from a cautious skeptic to a heavy adopter, and ICS 314, among other courses, would steer that change.

You may be wondering what took me so long. To put it bluntly, I did not feel the need to use AI, and feared it would inevitably erode my critical thinking and creativity. In truth, I still refuse to believe it constitutes a necessary tool or skill to live or develop fully, but my preconceptions about its impact on cognition would weaken as I added it to my daily life. 

## II. Personal Experience with AI

### 1. Experience quizzes

In Experience Quizzes, I did not use agents or chat-based interfaces, but LLM-assisted help would come in the form of Fill-in-the-Middle (FIM) autocomplete and Next Edit Suggestions (NES) powered by [GitHub Copilot](https://github.com/features/copilot), right in my IDE. For the most part, these tools failed to grasp deeper meaning and intention, and thus would not *replace* any of my coding yet, but FIM autocomplete would save heaps of time by helping me sidestep menial repetition. The process of copying and pasting similar boilerplate before going back through it and making necessary changes was now fully automated—step one of integrating AI into my workflow. NES would then ingest the context of my open tabs and the code within them, allowing me to quickly adapt function calls and loops to new components or conditions, and remind me of where and how to propagate changes to types/interfaces, function signatures, or variable names. Still, I would do all of the typing instead of just hitting Tab, as a means to learn and remember anything new or unfamiliar in a suggestion. 

### 2. Practice quizzes

The story would be much the same for practice quizzes—FIM autocomplete and NES dominated my AI use in these tasks. As they became more involved, I began to trust suggestions more and use the Ctrl + Arrow hotkeys to skip through obvious code, but I would revert to typing whenever the autocomplete generated anything I felt needed closer attention.

### 3. Quizzes

In-class quizzes often involved creating and configuring a repository within the quiz time, so I found myself copying applicable TypeScript from prior quiz repos to save time and set a baseline context for Copilot FIM and NES, which would then infer my intentions using changes to filenames, variable names, code structure, or displayed text. It was here that I first began to understand the importance of well-resourced context windows. Keeping irrelevant tabs open or writing easily misinterpreted comments would yield inaccurate predictions, and this would inform my future expansion of AI use. 

### 4. Essays

This is the holdout category. Code follows strict syntax while simultaneously offering variety that acts as a double-edged sword, such that you can easily follow a sub-optimal path if uninformed by assistive technologies or just not taking a moment to think. Creative writing is much more free, yet, in my experience, AI treats it much like code. A natural language prompt of any kind can easily contain hidden nudges or minor sub-requests that you pay little attention to or consider unimportant, but end up ballooning into forced constraints in a language model's output. For programming, this is not as big of a deal—if an LLM chose to take your suggestion a little too literally, it will still rarely change how your code works in the end. In natural language, however, models seek to satisfy your creative ideas on a maximum-probability basis, which might not coincide with your desired angle, whether out of a lack of specificity or the model's poor understanding of truly unique ideas. LLMs are trained to infer on existing data, after all, so a wildcard approach will often confuse them unless provided an ultra-detailed description that is, let's face it, more inconvenient than just writing the sentence or paragraph yourself. My essays are therefore written in my own words, and ideas are sourced from a more creative place than some collection of averaged, existing texts.

### 5. Final project

This was the ramp with an exponential slope for my AI use in ICS 314. Before I get to the project itself, however, I should specify that, by this point, I was already hosting a local LLM for a different purpose: audiobook preprocessing. I found that, as my free time dwindled to literal, unpadded *zero* in the home stretch of my semester, I needed to find ways to study while performing unavoidable chores. For a while, I would throw textbook material into a basic text-to-speech (TTS) extension in my browser and bear with the monotone output of small models like Kokoro. As the material got longer and more complex, listening strain would begin to outweigh learning. With the help of long setup guides using Google's AI Search Mode, I would then install and optimize a fork of [alexandria-audiobook](https://github.com/Finrandojin/alexandria-audiobook), with textbook-to-JSON preprocessing and proof-reading done by [Qwen3.8 27B](https://huggingface.co/Qwen) (this model will become important), and TTS generation done by the much more capable Qwen3-TTS family of models. At first, I used default presets, but I then began to clone real voices I found soothing for textbook narration.

This is all to say, I already had an LLM running on my home PC, so all I needed to do in order to deploy a local agent was install a compatible extension in my IDE. I would go the usual route with [Cline](https://github.com/cline/cline), keeping Qwen3.8 as my main model as its textbook preprocessing performance had impressed me. What ensued was a rough, unplanned series of changes to my setup as I encountered various bottlenecks, errors, and frustrations with the status quo. Juggling between [unintuitive, modelfile-based Ollama presets](https://sleepingrobots.com/dreams/stop-using-ollama/) would tire me out at some point, and I noticed some inference speed was left on the table, so I migrated to [NInfer](https://github.com/Neroued/ninfer)/[Infernix](https://github.com/wallawalla47/infernix) in order to leverage my GPU's Blackwell Tensor Cores with native NVFP4 processing. I also found that default tool calls were limited in their ability to facilitate tasks using the providers and websites I was used to, so I expanded my agent's capabilities with various [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers, including search engines and GitHub integrations. Skills pertinent to my setup at any given time would help my agent understand its own system and/or workspace. By the end of [Rate My Accessibility (RMA)](https://rate-my-accessibility.github.io/) development, I had a fast, broadly applicable agent suitable for almost anything. 

### 6. Learning a concept / tutorial

In research and learning, I find that AI helps me aggregate sources and examples, or produce representative explanations and guides. Google Search AI is particularly powerful in this context, being able to scour the web for unusual references or hyper-specific sources. I prefer that the end material itself be human-written, though, so I did not learn any concepts or follow any tutorials directly from AI, per se. 

### 7. Answering a question in class or in Discord

In class as a whole, I did not see many places to apply AI for answering questions. If someone is asking in Discord, they probably do not want the answer AI would produce. They are asking a group chat of humans—if they want an LLM's opinion, chances are they could find it themselves. That said, I did not engage the class in person or on Discord much this semester outside of entirely human-prepared project update presentations, or the server dedicated to my final project, which would not fit under this section.

### 8. Asking or answering a smart-question

In regard to asking questions, using AI is somewhat nonsensical to me. Questions should be elicited by curiosities of our own, not the suggested queries of an LLM. As AI advances to replace our knowledge work and systems building, I expect that our role will be precisely to ask smart, unexpected questions which push models outside of the comfort of their training sets, and encourage them to devise new solutions to existing problems (take, for instance, the recent supposed mathematical proofs). Answering a smart question is a different story, and it depends on what was meant by the pre-authored section title. Using AI to fetch an answer for someone is rarely meaningful, as elaborated in the prior section. As a self-contained system, the core purpose of contemporary AI *is* to answer our smart questions. So, I take this to be meant in a public forum context, where we already see Q&A websites implementing AI responses in addition to human ones (see: [Quora](https://www.quora.com) and [Stack Overflow AI Assist](https://stackoverflow.com/ai-assist)). This is generally a step in the right direction for those questions that are easy to answer, so human effort need not be spent on analyzing them. AI-generated answers to more substantial questions, however, should see at least *some* human analysis before being accepted as fact. Personally, however, I did not use AI tools for these purposes during the semester.

### 9. Coding example

The following is an agentic session excerpt from November 29th, through Cline as it was used during RMA development, running Qwen3.8 27B at native NVFP4. 

`"I relayed that to my team. Let's get started on this detail issue. What are your proposed steps and structures for the detail page?"`

**Excerpt of outputted server-component draft (`src/app/feature/[id]/page.tsx`):**
```tsx
const FeatureDetailPage = async ({ params }: { params: Promise<Params> }) => {
  const { id: idParam } = await params;            // Next 16: params is a Promise
  const id = Number(idParam);
  if (!Number.isInteger(id)) notFound();

  const feature = await prisma.feature.findUnique({
    where: { id },
    select: {
      id: true, name: true, type: true, building: true, status: true,
      accessScore: true, scoreAverages: true,
      featuredPhotos: { orderBy: { priority: "asc" } },
      reviews: { orderBy: { createdAt: "desc" },
        select: { id: true, scores: true, text: true, photos: true,
          createdAt: true, userId: true, user: { select: { email: true } } } },
    },
  });
  if (!feature) notFound();
  // then compute per-aspect means, and render header / hero / aspect bars / review list
};
```

### 10. Explaining code

When I expect outputted code to be confusing or unfamiliar to me, I tend to prompt my agent to comment it thoroughly before the fact. I still, however, find instances when generated code is unexpectedly complex, and that usually leads me to have the model walk me through it in order to determine if said complexity is necessary or contrived. When it comes to reading human code, though, I tend to just work through it manually instead of getting an LLM's explanation to honor the effort put into it and gain a personal understanding of the author's style. In this course's context, that only extended to simple explanations of RMA code snippets, as the underlying languages and libraries are rather uncomplicated.

### 11. Writing code

Back before agents, in the days of predominantly chat-based LLMs, I would occasionally use Copilot's Web UI or ChatGPT to draft code that I would then rewrite in my own style. I figured copying and pasting the code, in addition to not making it mine or understanding it, would strip out the thrill of fixing elusive bugs that drove my early learning. What I did not consider until I began to use agents is that this thrill would actually be amplified. Solving tough problems, and even debugging, hardly disappear with agentic coding—instead, they take on a more verbose, abstract, or conceptual form. So, I now allow myself to have part of my codebase be AI-generated, though human-reviewed, for the same reason I would not shun boilerplate copied from documentation or IntelliSense suggest widgets: they might make the work easier, but not less creative or meaningful. A few of my RMA components are thus partially or fully AI-generated, though usually with manual refinement, restructuring, or re-prompting (for example, the last-minute photo lightbox I implemented on feature detail pages).

### 12. Documenting code

This inevitably overlaps with explaining code, though in a way intended for posterity. AI is already highly skilled at visually structuring websites and apps for human users, so it follows that AI-generated documentation tends to be highly readable as well. This is beneficial especially for new developers or small teams who may not have the knowledge or resources to write sophisticated, thorough documentation, but have all the know-how to masterfully write the code being documented. Personally, I have not written or generated any massive codebases, so my experience with this section's topic extends to the generated `README` section on [my alexandria-audiobook fork](https://github.com/maximovicente/alexandria-audiobook-cpp), or AI-written comments in some of my RMA CSS.

### 13. Quality assurance

For the most part, verifying the quality of AI-generated code entails reading it, at the very least. Rewriting a model's outputted code would probably not qualify as mere quality assurance, so for this section, all I can really say is that I read any and all generated code, comprehend its methods and programming constructs, and only then integrate it into my codebase. A narrow few of my RMA components used this method, so I once again point to the detail page's photo lightbox.

### 14. Other uses in ICS 314

I could not think of anything not covered by the prior sections, but if I were to retake ICS 314 in the flipped classroom format again, I would use my TTS pipeline to listen to all of the module texts throughout the semester. Preferably, though, the modules would be covered in an actual lecture, circumventing any need to invent ways to learn "class" material.

## III. Impact on Learning and Understanding

In general, I find that my use of AI has shifted my learning and understanding of coding from being granular at the syntax level to being more conceptual and overarching. Leaving the code to AI allows us to spend more time understanding how compilers, machine code, data structures, and design patterns work on a fundamental level, which helps us write prompts more accurate to our imagination. We can then derive new patterns or standards through our agentic coding experience, which takes additional load off of humans in the way of manual code verification, and thus the cycle repeats. That is to say, in the near future, we will probably discover or invent patterns and structures never widely practiced or considered before thanks to descriptive agentic coding.   

## IV. Practical Applications

I can no longer ignore the results from the most recent frontier LLMs. AI now allows non-developers to imagine and execute an idea whose implementation would have taken a large team thousands of hours just five years ago, in mere minutes. We are yet to see how this will change programming in practice long-term. After all, we did not even have a chance to see how pre-agentic AI would have affected developers long-term in time for the next paradigm to arrive. Either we wait for a plateau, or acceleration continues unhindered—either way, what AI will really look like in the Software Engineering world remains to be seen. The catch-up game so far has been eventful, though: AI lets me build and ship applications beyond my own coding ability while being confident in its quality, goal-based persistent sessions or Ralph-Wiggum loops allow me to get a fully working product with a single prompt instead of splitting its development into smaller prompts or subtasks, and subagents bring rigorous detail to every component in the same zero- or one-shot fashion. 

## V. Challenges and Opportunities

The greatest challenge was finding a comfortable middle ground between AI and human work in my development. It has become increasingly clear that this balance of effort exists on a wide, heavily debated spectrum, with hardliners on both ends and plenty of developers in between. Some believe they have it figured out, most are undecided. The bulk of programmers, however, appears to be moving toward the AI-driven side of the spectrum over time, and this will only progress as AI becomes more advanced. 

Another problem for me this semester was that learning about and setting up local AI tools takes time and research, which would cut into the time I dedicated to actually using them if left unchecked. This is why, instead of a one- or two-week AI integration marathon, I built my AI toolset over a couple of months. It was still rushed, and it sometimes subtracted from the effort I could have spent on coding RMA or taking care of non-coding tasks (e.g., setting up issues or helping with milestone presentations), but it certainly could have been worse. In the end, I still believe my local AI tools ended up saving more time than they took to configure this last semester.

Opportunities created by AI are difficult to quantify as they change constantly and often replace themselves by virtue of new AI capabilities, but the overall trend is hard to miss. LLMs have enabled and continue to enable small teams or new developers to pursue far more intricate and extensive projects than they could on their own, which is likely to reflect on courses like ICS 314. This term, I already saw small, undergraduate teams create websites that come off as professionally built, so in the future, I expect students of this course to be authoring monumental codebases and the kind of software that is only found commercially today.

The final difficulty I had to deal with was prompt bias. Agents will overwhelmingly take your side, even if it is questionable or downright incorrect, given you pose your prompt with presumptive phrases like "wouldn't it be better if I did X instead of Y?" or "I'm not sure about X". Try to avoid imposing an angle or opinion on LLMs, as their inference is a probabilistic chat log completion of your message, so it will easily take your word for granted if not given the room to refute the user.

## VI. Comparative Analysis

As fully non-AI development dwindles, the meaningfulness of a dichotomous comparison erodes as well. Traditional coding has obvious benefits: you wrote and understand every line of your codebase, you get to debug manually (which often ends up being educational about low-level computing), and there is an undeniable sense of pride in authoring something useful that is entirely yours. In that sense, I suppose I never really practiced *fully* traditional development. If you regularly use existing libraries and frameworks, to what extent is an application yours? I have no answer—the question became irrelevant before I could ever answer it for myself, which is why I fail to see a direct comparison that considers every factor. 

I can speak comparatively about my own experiences in this course, though. I found that creating the basis of an application or repo by writing it myself makes agents conform to my coding standards and styles once I begin prompting, which ultimately increases readability and means I can not only develop faster, but more easily make manual changes to my app. So, more than a matter of two incompatible worlds, traditional programming and agentic coding will, for the time being, go hand-in-hand. 

## VII. Future Considerations

As the term comes to an end and I regain my free time, I plan to expand my local AI toolset. I am already setting up Qwen3.8-Flash-Next as a wide context window orchestrator and zero-shot builder, and Qwen4 as a subagent model. I can only hope that, by the time I get this done, my current setup and models will still be relevant, but there is comfort in seeing the field outpace my own adoption. It leaves room for growth. As frustrating and stressful as my experience so far may have occasionally been, I cannot deny that it was a fun ride, or say that I learned any less because of it. I cannot confidently make a prediction as to how and where this will impact education, but I remain optimistic that this will only push Software Engineering forward. What I believe matters is keeping courses like ICS 314 up to date with AI development techniques—I would have liked to see a module or two on AI tools and techniques. Keeping the next generation of developers educated on how to use the technology properly (responsibly, that is) as it emerges will lead to a future where building secure, optimized, useful, and intuitive software is no longer prohibitively expensive or time-consuming for any one developer.

## VIII. Conclusion

It was a matter of time before I dove into the world of AI-driven development, and I am glad it happened in the term that I took ICS 314. As I mentioned in [my SE reflection essay](/essays/see-se.html), I initially planned to major in SE when applying to UH, before realizing the standalone SE degrees are not offered. While I have found great enjoyment in the conceptual side, Software Engineering remains a core part of my toolset and early introduction to programming. Forcing myself to explore the practical side made me *use* the very technology I plan to study and improve, which ultimately deepened my understanding of it.