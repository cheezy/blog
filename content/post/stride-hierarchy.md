---
date: '2026-12-01T09:00:00-05:00'
draft: false
title: 'From Tasks to Programs: How Stride Organizes Work'
tags: ["AI", "Agile", "Continuous Delivery"]
author: cheezy
slug: 'stride-hierarchy'
description: "Tasks, Goals, Boards, Workspaces, Targets and Programs: how Stride organizes work from a single unit of work up to a launch that spans many teams, and how its estimates come from the work you have actually finished."
---

When I started building [Stride](https://stridelikeaboss.com) it was a kanban board, and the only thing on the board was a Task. That was enough while I was one developer working with a couple of AI agents. It stopped being enough the moment the questions changed from "what is the agent working on?" to "will the web release be ready by the middle of January?" and then "will the whole launch land on time?"

Answering those questions took a few more levels. This post walks through every level, from the bottom to the top, and explains what each one is for.

![The Stride hierarchy: Tasks inside Goals, Goals on team Boards, Boards in a Workspace, Goals grouped into Targets, and Targets grouped into a Program](/img/stride-hierarchy.png)

There are really two stacks in that picture. The first is about _where work lives_: Tasks belong to Goals, Goals sit on Boards, and Boards live in a Workspace. The second is about _when work needs to be done_: Targets gather Goals toward a date, and Programs gather Targets. The two stacks meet at the Goal.

## Tasks

A Task is one unit of work. It is the thing an agent claims, implements and hands back for review. I have written about [what goes into a Task](https://cheezyworld.ca/post/what-is-a-task/) before, so I won't repeat it all here. The short version is that a Stride Task carries much more than a title: the key files to change, the patterns to follow, the pitfalls to avoid, acceptance criteria, and a testing strategy. That detail is what lets an agent start working with context instead of spending hours rediscovering it.

A Task is either _work_ (something new) or a _defect_ (something broken). Either way, it should be small enough to finish in one sitting.

## Goals

A single Task rarely delivers anything a customer would notice. That is the job of a Goal.

**A Goal is a deliverable made up of Tasks.** It describes an outcome, something you could demo or ship, and its Tasks are the steps it takes to get there. "Ship web onboarding" is a Goal. "Add the welcome screen", "Send the confirmation email" and "Track the first sign-in" are its Tasks.

Goals are how most work arrives in Stride. When I finish a brainstorming session with my agent using the [Stride Ideation Plugin](https://github.com/cheezy/stride-ideation), I ask it to break the plan into Goals and Tasks and upload them in one batch. The agent can set dependencies between the Tasks at the same time, so Stride knows the order they have to happen in.

A Goal's progress is simply how many of its Tasks are done. Open a Goal and you see each of its Tasks, grouped by the column it is in, along with who is working on it.

![A Goal page showing six of eight Tasks complete](/img/hierarchy-goal.png)

## Boards

A Board is where a team does its work, and **I think of each Board as one team**. It holds that team's Goals and Tasks and moves them through Backlog, Ready, Doing, Review and Done. The people on the team and the agents they control all work from the same Board.

Across the top of the Board, Stride shows every active Goal with a progress bar, so the team can see at a glance which deliverables are nearly done and which have barely started.

![A team Board with its active Goals across the top and Tasks moving through the columns](/img/hierarchy-board.png)

A Board answers the team's questions well: what is ready, what is in progress, and what is waiting for review. It does not answer questions about anything bigger than the team.

## Workspaces

Most software isn't built by one team. A product might have a web team, an iOS team and an Android team, each with its own Board.

**A Workspace is a group of Boards whose teams are working on the same software.** It gives those teams a shared home: the people who manage the Workspace decide who belongs to it, and metrics can be viewed across all of its Boards rather than one at a time.

Workspaces are part of the Organization plan. An Organization can have as many Workspaces as it needs, usually one per product or product area, and everyone in the Organization switches between the Workspaces they belong to from the side navigation.

## Targets

Now we get to the question that started all this: _will it be done on time?_

**A Target is a group of Goals that you want to complete by a specific date.** You give it a name and a date, then add the Goals that have to be finished by then. The Goals don't have to come from the same Board. "Web Release" might need Goals from the web team's Board and from the team that owns the shared sign-in service, and the Target follows them all.

Every Target has one of four statuses:

- **Complete**: every Goal is done.
- **Missed**: the date has passed and it isn't complete.
- **At-risk**: the work is falling behind, or the estimate lands after the date.
- **On-track**: anything else.

![The Web Release Target: due January 15, estimated to finish December 7, and on track](/img/hierarchy-target.png)

### Estimates that come from real work

The part of Targets I'm most pleased with is the estimate, because nobody has to guess it.

Stride already knows how long Tasks take. Every completed Task has a time it was created and a time it was finished. For a Target, Stride takes the completed Tasks on the Boards behind its Goals and finds the **median time from creation to completion**. Then it multiplies that by the **number of Tasks still left to do** across the Target's Goals, and adds the result to today. That is the estimated completion date.

Here is how that works with the numbers in the screenshots. On these Boards the median Task takes two days.

- **Web Release** has 3 Tasks left. 3 × 2 days is 6 days, so from December 1 the estimate is **December 7**, well before its January 15 date. It is on track.
- **Partner API v2** has 12 Tasks left. 12 × 2 days is 24 days, so the estimate is **December 25**. Its date is December 20, so Stride marks the estimate **Slipped** and the Target **At-risk**.

Nobody typed in an estimate, a velocity or a story point. The estimate moves every time a Task is finished. If the team speeds up, it gets earlier. If new Tasks are added to a Goal, it gets later. And if the Boards have no finished Tasks yet, Stride shows no estimate at all rather than inventing one.

A Target can also be **At-risk** before the estimate slips. Stride compares the share of work that is done with the share of time that has passed since the Target was created. If the work trails the calendar by more than 15 percentage points, the Target is at risk even when the estimate still looks fine.

## Programs

The last level is for the biggest efforts. A launch often needs several Targets to land together: the web release, the iPhone release and the Android release all have their own dates, but what the business really cares about is whether _the launch_ happens.

**A Program is a group of Targets.** It has its own name and date, and it shows one status, one progress bar and one estimate for everything inside it.

![The Mobile Launch Program with its three Targets and a pooled estimate of January 2](/img/hierarchy-program.png)

A Program doesn't hold Goals or Tasks of its own. Its numbers come from every Goal of every Target in it, pooled together as if they were one large Target. That pooling matters. Look at the Mobile Launch Program above: Web Release, iOS Release and Android Release each estimate to finish in December, yet the Program estimates **January 2**. That isn't a bug. Each Target on its own looks fine, but the same teams have 16 Tasks left across all three, and 16 Tasks at two days each is 32 days. A Program shows you the total you would otherwise have to add up in your head.

A Target can be in only one Program at a time, so its work is never counted twice. And Programs don't nest: a Program holds Targets and nothing else, which keeps the hierarchy easy to reason about.

## Seeing it all in one place

All of this comes together on the Boards page. Programs are at the top, Targets are below them, and the team Boards are underneath. Each Program and Target shows its date, its estimate, its status and its progress.

![The Boards page with Programs, Targets and team Boards](/img/hierarchy-boards-page.png)

On the Organization plan, Stride also emails the owner of a Target or Program when it becomes at risk or misses its date, so nobody has to keep checking this page to find out.

## Why it is built this way

Each level answers a different question for a different person:

| Level | Question it answers | Who usually asks |
| --- | --- | --- |
| Task | What exactly needs to be done? | The agent doing the work |
| Goal | Is this deliverable finished? | The team |
| Board | What is the team working on right now? | The team |
| Workspace | How are all the teams on this product doing? | Engineering leadership |
| Target | Will these Goals be done by the date? | Product owners |
| Program | Will the whole launch land on time? | Everyone |

The important thing is that only the bottom level takes any effort to maintain. Teams and agents create Tasks and finish them, exactly as they would anyway. Everything above that, the progress, the statuses and the estimates, is calculated from that work. Nobody has to fill in a status report, because the work _is_ the status report.

If you want to try this yourself, the [Planning With Targets](https://stridelikeaboss.com/resources/planning-with-targets) and [Planning With Programs](https://stridelikeaboss.com/resources/planning-with-programs) guides walk through setting up each level step by step.
