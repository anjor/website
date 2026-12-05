---
draft: false
date: 2026-12-05
slug: from-a-loop-to-a-lab
categories:
  - physics
  - agents
---

# From a loop to a lab

I've come to treat my physics research as an experiment in applied AI. Physics is a hard enough domain to test what these systems can do. Skills, and stacks of skills, are an interesting way to build a layer on top of a model. That is one step short of training a model yourself, which is the holy grail. I have a regular subscription plan and no access to internal models. For someone like me, this layer is how to push the frontier with what's available. It tests what the models can do, and it makes me more productive. What I want to learn is the mental model for structuring that layer to get the value out.

## A stack for physics

Software already has stacks of this kind. Garry Tan's gstack and Lauren Tan's pstack turn Claude into something like a software team. Roles, reviews and a way of working are built into their skills. I wanted the same for physics, installed into a research repo.

This year gave me two ways of working to learn from. Study 04 ran as [a loop of unattended Claude sessions](./boundaries-of-delegation.md), with its own GPU budget and an AI critic at every gate. The critic refuted the criteria for its first gate eight times, and I closed the study on 4 December. The slices paper was close pairing with Claude. It gave 79 logged runs in five weeks, and a hypothesis the simulations [could have proved wrong](./authority-to-surprise-us.md). The loop had more structure, more checks and more autonomy than the pairing, and it produced no result. The stack should work the way the pairing did.

My first attempt, in late November, rebuilt the loop. It had a night shift, an eleven-stage pipeline and guards around everything. I ran a small trial study through it, and it repeated Study 04's failure in miniature. Most of the questions it sent me were about its own bookkeeping, not the physics.

So on 2 December I started again from the relationship I actually wanted. When I tried to say what that was, it came out like this: "The mental model is the same as how a physics professor works with a graduate student or a postdoc, where they discuss a physics problem, then the grad student goes and does work independently for a while, and then there's a check-in with the professor."

In May I described Claude as [an undergraduate researcher](./ai-undergrad-researcher.md), good at the motions of research when told what to do next. A grad student is the next rung. It owns a stretch of work between meetings and makes the small calls itself. Then it brings back what it found and what it couldn't decide.

## labstack

The result is [labstack](https://github.com/anjor/labstack), a plugin for Claude Code. Every session in a research repo loads one skill, the student. I talk to it the way I would talk to a student. We agree a question, and the student works on its own for a stretch. Then we meet at a check-in, where it reports what it did and what it needs from me.

The research repo becomes a lab. A `lab/` folder holds what the group knows: known results, gotchas, the house style for papers, and the machines and their costs. A handbook says how I run the lab. Each study gets its own folder with the question, a front page, a journal and a list of claims. Three checkers work in fresh contexts. A critic recomputes numbers from the raw outputs. A referee judges the premise and the novelty, as a journal referee would. A code reviewer checks changes to the solver. The student does the work, and only I decide what a result means.

The rule I spent most time on was when the student should interrupt me. A question that doesn't block anything goes on the study's front page for the next check-in. A question that blocks one line of work gets sent to me, and the student carries on with the others. Only a question that blocks everything ends the stretch early. Anything costly or irreversible, such as a big GPU run, comes to me first.

## From memory to the lab

In May I wrote that persistent memory had been the most important piece of infrastructure in the project. One of my memory files read "Lambda=1 kills Hermite cascade; use √5 for standard β_i=1". It saved me from learning the same lesson twice. But those files lived on my laptop. A session in the cloud never saw them, and a student at another university never would.

In the lab that line is now a script. It fails any run config that leaves Λ at 1 when the run has a Hermite sector. Setting up the lab moved the rest of my physics notes into the repo, where any session can read them. Two details didn't make it across. I've left them out to see whether the student finds them.

## Testing a student

Physics has no test suite that tells you a result is right. A run can pass every check and still answer the wrong question. So most of labstack's tests are scenarios. Each is a small made-up lab where the student has to do the right thing, and each is also run on Claude without the plugin.

The most useful ones come from my own mistakes. One gives the critic the plots from the three weeks I spent [chasing a numerical ghost](./ai-undergrad-researcher.md) in April. The critic rejects my reading of energy piling up at the highest moment, and points to the time stepping instead. So does Claude without labstack. On those plots the base model is already as good as the critic. So that test only checks that the student asks for a critic at all. Another hands the referee the Study 02 paper as it stood in June. It flags at least one of the problems that later sank it.

## The first lab

On 4 December I set up [krmhd-research](https://github.com/anjor/krmhd-research) as the first lab. It is the repo behind all of this year's physics. The student read the repo for a while and then asked me three questions. How should it reach me? Could it send a test message? Could it move things out of the repo's instructions and my notes? Only I could answer any of them. It moved my run gates into a check script, and the script reproduced the verdicts on three past runs. It kept machine addresses and logins out of the public repo.

The [first study](https://github.com/anjor/krmhd-research/tree/main/studies/05-drain-time) comes from the slices paper. Its model of the Hermite spectrum has a break, and the break's position depends on a time T. That is the time the turbulence takes to drain free energy across the field. T grows each time we double the resolution, up to the largest run so far. If it keeps growing, the simulation's dissipation sets the break, not the turbulence. The study asks whether it stops.

The first stretch took about an hour and $2 of GPU time. The student recomputed T from the saved runs by two routes, and the critic matched its numbers to every printed digit. On our pinned version of GANDALF, a 512³ run like the others would need at least four GPUs and $7,600 to $9,100. The referee found the question open but badly framed. Our test could pass only if T stopped dead, and one more point could not tell slow convergence from steady growth.

I checked in the same morning. It brought me four decisions, each with options, a recommendation and a cost. I agreed with all four. The question became whether T's growth is slowing, with the next point judged against two curves fitted to the runs we had.

## The second round

The referee's second round refuted the new question. At our smallest grid, T came out close to the time a passive dye stays in the same turbulence before it is mixed away. In fluid turbulence that time is known to level off as the resolution grows. Donzis, Sreenivasan and Yeung measured the curve in 2005. Carried over to our runs, their curve fits as well as steady growth does, and it puts the next point between our two predictions. A 512³ run could not have answered the question I had just agreed to. The student read the paper to check the citation, and reran the referee's fit.

The critic in Study 04 refuted its first gate eight times in ten days. labstack gives the referee two rounds, and then the question comes to me. This one blocked everything, so the student held its control runs, sent me one message and wrote a short report. It spent nothing.

It also got things wrong, and said so. Its own entry in the lab's known results said that a dye in turbulence like ours levels off. It still wrote the new question as if it wouldn't, and I approved it. The student wrote that it should have caught this at the literature step. It had also told me GANDALF couldn't split a run across GPUs. The November release already can, so its 512³ cost is an upper bound, and it [filed an issue](https://github.com/anjor/gandalf/issues/218) to benchmark the new version.

At the next check-in I chose to re-pose the question around the dye. The study now asks whether T follows the dye's time as the resolution grows, and what limit the two approach. Two dye runs, at 128³ and 256³, cost $45 to $65. The student advises waiting for the 256³ result before a 512³ one.

Then the critic narrowed the dye comparison. The student asked it to check a sentence for the paper. It confirmed the arithmetic but refuted the comparison. T and the dye's time are measured in different ways. In the same flow, their ratio runs from 1.16 to 0.81 across three values of the plasma beta. So the closeness came from the parameters we picked. The student listed every place it had repeated the claim, including its message to me, and proposed new wording. The test is still whether that ratio holds as the resolution grows. The new wording waits for me.

## What's next

labstack is public, under an MIT licence. I built it for my own research, and I don't yet know whether it works for anyone else's. If you do computational research and try it, I'd like to hear what breaks.

The student has until 18 December.

---

### Acknowledgements

Lauren Tan's pstack, which I used to build labstack and borrowed from freely. The Anthropic team for the tools.
