---
layout: essay
type: essay
title: "Effort Estimation in ICS 314"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Software Engineering
  - Effort Estimation
  - AI
  - ICS 314
---

# Blind to the Measurable

Time is a fickle thing, so I tend to avoid relying on it to dictate when and how I work. But alas, it is what governs the business world, which means every programmer will have to deal with timeframes, estimates, and deadlines eventually. In that spirit, I chose to engage in ICS 314's Effort Estimation exercises this fall. Here, I go into detail about how I approached them, and what I found.

# Methodology and Depth

I did not estimate effort at the time of any issue's creation, meaning each figure had to be determined retrospectively. Hindsight is 20/20, so I am sure that the errors in my estimates would be greater had I guessed the scale of my work beforehand. Still, there were several tools to ground my choices in:
- Git history provided several metrics that informed me about the reality of my work, compared to what I thought I had done. Commit counts, diff size, PR scope, and time intervals were all factored into my assessment of effort. 
  
- Agentic sessions through Cline accelerated development substantially, and the session logs helped understand the time taken by prompting, inference, comprehension, and refinement. Only local models (primarily Qwen3.8 27B) were used for [Rate My Accessibility](https://rate-my-accessibility.github.io/), which may have bottlenecked both speed and precision, but spared me the need to pay for a subscription or extra AI usage credits, and it also meant that code was lower quality and thus required closer human inspection.

- The coding and non-coding split is a best guess based on my recollection of personal contemplation, research, reading of documentation, and web searches.
  
Because I did not estimate *concretely* in advance, I can only speak of verifiable benefits in retrospect. However, I created a mental map (and therefore a rough timeframe) of each issue before starting work on it, and based on that, I can provide a few examples where a quick estimate would have diverged from a more in-depth analysis of difficulty. Issue [#39](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/issues/39) had an unexpectedly large, multi-component scope that should have been sliced—I would have assumed ~2-3 hours of work, but the real effort was closer to 7. This is partly because I thought of additional, helpful features (such as the photo lightbox) near the end of my implementation and prompted my agent accordingly, but the code for those components ended up being a lot more involved than I had anticipated. Leaving those additions to new issues would have made the work split between all of my issues more consistent.

# Usefulness and Accuracy

Retrospective tracking either informed or helped confirm my understanding of effort in structured projects, depending on the task. Schema issues and decisions like [#11](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/issues/11), [#37](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/issues/37), and [#49](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/issues/49) took longer than UI components (like [#20](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/issues/20) and [#64](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/issues/64)) on a per-scope basis. Coding and non-coding effort were also a lot more balanced than expected, suggesting that AI-driven development eases typing effort, but requires more attention to direction and review. Spent effort estimates for coding were generally within 25% of my own (and my team member's) guesses, with non-coding effort deviating up to 40% from expectations, such as with issue [#39](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/issues/39).  

My use of AI in RMA development added up to roughly 200 unique prompts and nudges, which is more than I would have guessed when I started using it. In hindsight, this makes sense for a less powerful local agent, which requires more hand-holding and feedback than a frontier model, and thus more prompts. 

# Future Direction

While estimating in advance for every single issue in IDPM would likely have been tedious and may have slowed development in the long-run, taking a step back to assess clearly monumental tasks could have accelerated them. So, in future development, I plan to continue with going straight into execution for minor tasks, while planning the structure and time allotment of larger tasks in advance. This will also help split disproportionately large issues into several somewhat independent issues instead of devising rigid, ordered sub-issues as I go.

# AI Use

After guessing rough estimates, Cline (running a Qwen3.8 27B NVFP4 QAD checkpoint locally at 262K context) was prompted in my local RMA workspace, supplemented with a draft of this essay that included my estimates, to retrieve the issues I worked on across RMA's development using a GitHub MCP server along with local tool calls, determine the upper bound of time spent for each issue, and check the draft of my estimates to refine them. This also helped jog my memory about which issues I spent several days on and why, which aided in accuracy. 

**Prompt:**

```
Based on the git log and Cline session logs, what are the maximum time intervals I could have spent on each issue? Check my estimates in effort.md in this workspace accordingly. Don't update any files or make any public edits—dump the table in chat.
```

**Response:**

> I now have both data sources with real timestamps (git commits + Cline session `started_at`/`ended_at`, all in Hawaii local time). Here's the analysis.
> 
> ## Maximum work intervals per issue
> 
> **Methodology:** For multi-commit branches, the span is **last commit − first commit** (git, exact). For single-commit branches (work committed in one go), git gives only one point, so the window is bounded by the **Cline session(s) active on the commit day** (from each session JSON's `started_at`/`ended_at`). All times are **Hawaii local (UTC‑10)**. These are *upper bounds* on how long the work could have spanned — focused time was less.
> 
> | Issue(s) | PR / branch | Work window (Hawaii) | Max interval | Basis |
> |----------|-------------|----------------------|--------------|-------|
> | #11, #14, #15, #19 | #22 `elevator-schema` | Nov 12 20:17 → Nov 14 15:11 | **~42.9 h** (1.8 d) | 9 commits |
> | #20, #26 | #32 `list-page` | Nov 17 12:55 → Nov 19 12:01 | **~47.1 h** (2.0 d) | 2 commits |
> | #37 | #48 `feature-schema` | Nov 21 09:19 → Nov 21 16:08 | **~6.8 h** | 1 commit (14:43) + 4 Cline sessions that day |
> | #49, #50, #51, #52, #53, #56 | #62 `rewire-schema` | Nov 22 15:48 → Nov 24 15:41 | **~47.9 h** (2.0 d) | 6 commits |
> | #64 | #66 `list-redesign` | Nov 28 11:09 → Nov 28 14:48 | **~3.7 h** | 1 commit (14:48) + Cline sessions that day |
> | #39 | #94 `feature-page` | Dec 8 (session active) → Dec 8 21:03 | **up to ~21 h** (Dec 8) | 1 commit (21:03) + active Cline session |
> | #101 | #103 `issue-101` | Dec 10 a.m. → Dec 10 12:02 | **~Dec 10 a.m.** | 1 commit (12:02); preceding session ended 11:35 |
> | #57 | #105 `issue-57` | Dec 10 11:37 → Dec 10 12:30 | **~Dec 10 a.m.** | 1 commit (12:30); session opened 11:37 |
> 
> ## Notes on the single-commit rows
> - **#39 (feature-page):** the commit (Dec 8 21:03) landed inside a long-running Cline session (Dec 7 13:09 → Dec 10 11:35), so the feature-page work sits on Dec 8 within it. "Up to ~21 h" is the wall-clock ceiling to the commit; your focused 6.5 h (3.5 coding + 3 non-coding) sits comfortably inside it.
> - **#101 / #57:** both committed on Dec 10 within ~30 min of each other, right at a session boundary (11:35 / 12:02 / 12:30). Their windows are tight, which is consistent with their being relatively small pieces (ramps seed data; template cleanup).
> 
> ## Caveat worth citing honestly
> The Cline sessions **overlap** (one session often spanned multiple days/issues), so the single-commit windows are bounded by *session activity on the commit day*, not by a clean per-issue timer. The multi-commit rows (#22, #32, #62) are the cleanest to cite, since they're pure git spans.
> 
> **Citable takeaway:** every issue's estimate (a few hours each) falls **well within** its maximum work window — e.g., #37's ~2.6 h estimate vs. a ~6.8 h window, #39's ~6.5 h vs. a ~21 h ceiling — so the estimates are consistent with the actual time you had.

Prompt engineering took less than 30 seconds, and verification took roughly 2 minutes to read and confirm that my estimates were within the reported range.

Inference took 1 minute and 21 seconds:
`TTFT 1.3s | total 1m 21.2s | prefill 3.83k tok/s | decode 230.5 tok/s`

As the agent was used only to check that my estimates met real upper bounds, the response was accepted as-is and considered a green light for the addition of my estimates to GitHub.