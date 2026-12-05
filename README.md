# CS4 Challenge --- Winter Sprint 2026
> From Silicon to Intelligence

** 4 December 2026 - 3 January 2027 | 30 Days | 3 Learning Tracks | 90 Hours **

## 1. Motivation
It is the time to pick up my CS4 Challenge again. And now is the best time - no deadline pressure from work and no family chores in my life.

Let's be really honest - I want to be a system engineer. A guy who knows how to build up a system from scratch, profile and identify the performance bottleneck in software, and squeeze every drop of the juice from the hardware. I know I'm still 10000 km away from that goal, no matter what title I have at Arm.

So I have to act. Having a good plan is a good start, but it goes nowhere if no execution is done. This 30-day winter sprint is a test for myself - I don't have any excuses to not work on the plan any more. I won't have such perfect time window to focus on learning something that matters for the foreseeable future.

I have to seize it. I hope it can lay the solid foundation for me to excel in the next year.

## 2. Objectives
The challenge covers three tracks: CS336 LLM from scratch, mini-ccl and ETH Zurich DDCA.

In the end, I can build a clear picture of the AI system stack:

```
        AI Applications
               │
    LLM Training and Inference
               │
       PyTorch / Distributed
               │
    Collective Communication
               │
       RDMA / Network NIC
               │
   Processor and Memory System
               │
         Digital Logic
```

## 3. Learning Methodology
Learning is not watching a video or reading a blog and then calling it a day, pretending I've known it all.

It is about asking the right questions, learning the fundamentals, implementing the details and debugging the bugs you write or troubleshooting the issues you create.

No metrics can evaluate the learning process perfectly. But if I'm in a flow state, I know I'm on the right track. If we have the unstoppable desire to write something down or talk to someone, I know I'm getting close to it.

## 4. Progress Tracking

Progress is recorded in structured JSON files and visualised through a GitHub Pages dashboard.

The dashboard tracks:
* Challenge timeline and active learning days
* Cumulative study hours across learning tracks
* Milestone completion
* Daily learning activities and outcomes

The tracking system is intentionally lightweight. I'm a lazy guy so I can spend five minutes per day at most on maintaining it.

## 5. Repository Structure

```
cs4-winter-sprint-2026/
├── README.md
├── index.html
├── data/
│   ├── plan.json
│   ├── progress.json
│   └── milestones.json
├── projects/
│   ├── mini-ccl-rdma/
│   ├── cs336/
│   └── ddca/
└── retrospective/
    └── final-report.md
```

* `data/plan.json` : Challenge configuration, learning tracks and time budgets
* `data/progress.json` : Learning activities, time spent, outcomes and artifact references
* `data/milestones.json` : Engineering milestones and completion status
* `projects/` : Technical notes, implementation and experiments
* `retrospective/` : Final assessment
* `index.html` : Github Pages progress dashboard

-------
*Part of the ongoing CS4 Challenge, 2018-2026*
