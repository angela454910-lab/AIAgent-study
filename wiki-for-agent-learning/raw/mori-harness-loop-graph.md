# Harness, Loop and Graph: How to Build AI Agents That Actually Finish the Job

- 作者：Mori (@0xjmori)
- 发布时间：2026-12-12
- 原帖：https://x.com/0xjmori/status/2131733742292963674
- 原文：https://x.com/i/article/2131656733340688384

---

**Same model, same prompt, completely different agent. Here is what actually changes between the one that finishes the job and the one that says "done" and isn't**

Your agent wrote "Fixed! All tests pass"

The tests were green

The user wrote back an hour later: still broken

You open the run and nothing in it is wrong

It ran the tests it was given, in the repo it was given, with the rule for "done" it was given

So you rewrite the prompt

It fails again, so you switch the model

It fails the same way, only faster

Then you add "IMPORTANT" in caps and hope

That is how most people debug agents in 2026, and it almost never works

Because the model was not the part that failed

Everything around it was

Karpathy described that "everything around" better than anyone at the end of last year:

> 引用推文：https://x.com/i/status/2004607146781278521

Read his list again: agents, subagents, prompts, contexts, memory, modes, permissions, tools, plugins, skills, hooks, MCP

That isn't one thing. It's three layers mashed into one sentence

That "everything around" has three parts, and this year each of them got a name

- The harness is the space the agent works in

- The loop is the time it keeps trying

- The graph is the route the work follows

People use these three words like they mean the same thing

They don't

Each one fixes a different kind of failure, and if you fix the wrong one you burn a week on a layer that was fine all along

This is the full breakdown: what each layer is, how to build it, how they nest, and how to tell which one your agent is missing

Bookmark it now. The checklist at the end is the part you'll come back for

---

## What is inside

```
1   The 30-second version
2   Harness: the space
3   Loop: the time
4   Graph: the route
5   Which layer is broken
6   Build it in 4 steps
7   5 mistakes that kill agent systems
8   The checklist
```

---

# 1. The 30-Second Version

![图 1](assets/mori-harness-loop-graph/img-01.jpg)

```
HARNESS   the space    what the agent can see, touch and remember
LOOP      the time     how it keeps trying until it has proof
GRAPH     the route    which step runs next, and who runs it
```

They nest

The model runs inside a loop

The loop is one node in a graph

The graph runs inside a harness

And each layer answers one question:

```
CAN IT DO THE WORK?       harness
DID IT PROVE THE WORK?    loop
WHAT HAPPENS NEXT?        graph
```

When an agent fails, ask them in that order

The first "no" is your next fix

## The running example

One task runs through the whole article, so every idea lands on something real

```
ISSUE #3107
"Password reset email never arrives for users who signed up with Google"
```

A small team, one repo, one agent

Watch it break at each layer, and watch which layer fixes it

---

# 2. Harness: The Space the Agent Works In

The harness is everything around the model that lets it do real work

The cleanest test I know: delete the model from your architecture diagram

Whatever is still on the page is the harness

Prompt, tools, files, memory, permissions, sandbox, logs

Put the same model in a chat box and it writes advice

Put it in a repo with a terminal, tests, project memory and permissions, and it ships fixes

The weights didn't change

The harness did

Mitchell Hashimoto, the guy behind Terraform and Ghostty, says the same thing from the user side:

> 引用推文：https://x.com/i/status/2077788454860316915

## The six jobs of a harness

![图 2](assets/mori-harness-loop-graph/img-02.jpg)

**1. Contract.** Before the agent acts, turn the request into something with a finish line

```
goal:        reset email reaches Google sign-up users (#3107)
inputs:      issue, repo, mail logs
output:      reviewable pull request
constraints: no schema changes, touch only auth/ and mail/
done_when:   a new test reproduces the bug on current code
             the same test passes after the fix
             the full suite is green
```

done_when is the field that matters

Without it the agent quietly solves an easier version of the task and tells you it's done

**2. Map, not manual.** Don't pour every doc into the context window

Give the agent one short root file that says where things live, and let it open the rest only when the task needs it

```
AGENTS.md
-> architecture   docs/architecture.md
-> auth flow      docs/auth.md
-> tests          docs/testing.md
-> commands       docs/commands.md
```

Context is not storage, it's an attention budget

A map saves it. A 40-page manual spends it before the agent writes one line

If your map doesn't fit on one screen, it isn't a map

**3. Narrow tools.** Every tool is one more way for the model to be wrong

Ten narrow tools beat forty overlapping ones

Each tool gets a clear input, a short predictable output, an explicit failure state and a permission level

```
READ FILES      allowed
RUN TESTS       allowed in sandbox
WRITE FILES     allowed in workspace
NETWORK         scoped to the task
DEPLOY          needs approval
DELETE DATA     needs approval
```

**4. Memory outside the chat.** The context window is RAM. Files are the disk

Decisions, dead ends and open risks go into files and commits, not into the conversation

```
PROGRESS.md
goal     #3107 reset email for Google sign-ups
tried    resend via queue -> same result
known    Google users have no password_hash row
next     check auth/reset.py:44, the early return
never    touch migrations/
```

This is how an agent survives a crash, a context reset or a handoff

The next session inherits the real state of the work, not a blurry summary of a chat

**5. Walls, not wishes.** "Please don't touch migrations" is a wish

A permission the agent doesn't have is a wall

The model can propose an action. Something outside the model decides if it runs

Never let one system invent the plan, approve the risk and execute the side effect

**6. Traces.** Every run leaves a trail you can read in five minutes

What context it loaded, which tools it called, what changed, which tests ran, how many retries, what it cost

A failure without a trace is a mystery

A failure with a trace is the input for the next fix

## Write every rule twice

Most teams keep their important rules in prose

The agent reads them, follows them for a while, and one day ignores one

So write every important rule twice: once as guidance the agent reads, once as a check it can't get around

```
GUIDE   (AGENTS.md, the agent reads it)
UI code never queries the database directly

CHECK   (CI, the agent can't argue with it)
lint fails if src/ui/** imports src/db/**
```

The guide explains why

The check holds on the day the model skims the guide

Over time this turns past mistakes into infrastructure. The next agent doesn't need to remember the incident, because the harness does

OpenAI's own team shipped a whole product this way: 1,500 merged pull requests, zero manual coding. They called the write-up harness engineering:

> 引用推文：https://x.com/i/status/2021637918847381656

## Harnesses rot

Every rule in a harness was added because some model couldn't do something

Models change. The assumptions don't update themselves

A rule that saved the old model can slow down the new one

So on every model upgrade, run a decay check:

```
DECAY CHECK
for each rule, hook, skill and check:
  what weakness was this added for?
  remove it on a branch, rerun your test tasks
  same or better  -> delete it
  worse           -> keep it, write down why
```

A harness is a set of bets about the model

Re-check the bets when the model changes

Alex Albert from Anthropic runs a version of this on every new model:

> 引用推文：https://x.com/i/status/2119884951550386671

## What breaks next

With a decent harness, the agent works alone for an hour on #3107

Then it finishes with "Fixed! All tests should pass now"

Notice the word "should"

The harness made the agent capable

Nothing in the system made it correct

That's the loop

---

# 3. Loop: The Time the Agent Keeps Trying

Every agent already has a tiny loop inside it: call the model, run a tool, feed the result back, repeat

Loop engineering starts when you design that cycle on purpose

Not "ask again". Not "retry". A real work-and-feedback system with a goal, evidence and a way to stop

It went mainstream fast. Claude Code shipped it as a command:

> 引用推文：https://x.com/i/status/2030193932404150413

## Anatomy of a loop

![图 3](assets/mori-harness-loop-graph/img-03.png)

```
TRIGGER    what starts a cycle      failed test, new issue, schedule
GOAL       the exact condition      not "keep improving"
STATE      what the next try needs  attempts, dead ends, the contract
ACTION     what it may do           edit, run, read
EVIDENCE   how we know it worked    the check, not the model
FEEDBACK   what exactly failed      expected vs saw
EXIT       when it stops            no matter what
```

The one rule of loop engineering fits in one line:

Don't loop on confidence. Loop on evidence

"The agent says it's done" is not a stop condition

Tests passing is

## Not all evidence is equal

![图 4](assets/mori-harness-loop-graph/img-04.png)

```
STRONGEST   deterministic   tests exit 0, build compiles, schema validates
            observed        the trace shows the test actually ran
            independent     a reviewer in a separate context
WEAKEST     self-report     "looks good", "I'm confident", "should pass"
```

A loop is only as strong as the weakest thing it accepts as proof

If it accepts the model's own word, it's a self-report loop, no matter how many steps it has

## The loop ladder

Loops come in levels, and each level wraps the one below it

```
L0  AGENT LOOP        model -> tool -> result -> model        seconds
L1  VERIFY LOOP       act -> check -> fix                     minutes
L2  REVIEW LOOP       builder -> separate judge -> fix         minutes to hours
L3  SESSION LOOP      fresh session, same goal, files carry   hours to days
L4  TRIGGERED LOOP    an event or a clock starts the run       days to weeks
L5  IMPROVEMENT LOOP  traces -> change the harness             weeks to months
```

Climb only when the level below is solid

**L0** comes free with every agent. It stops when the model stops calling tools, which is a model decision, not a checked state. That's why it says "fixed" too early

**L1** adds a check the model doesn't control: a test, a build, a type checker. The quality of L1 is the quality of the check. Weak tests make the loop converge on weak code

**L2** adds a second judge for what a script can't check. Self-grading shares every blind spot of the original work, so the judge gets its own context and one narrow question: "does this diff meet each done_when line, and which line has no test?"

Some people who run agents all day now skip open-ended review entirely and spend those tokens on checks instead:

> 引用推文：https://x.com/i/status/2117437607940681849

**L3** survives the context window. The run restarts fresh with the same goal and reads PROGRESS.md instead of the old chat

**L4** starts without you. A new issue, a failed deploy, a morning schedule. Waking on the event beats waking every five minutes to learn that nothing happened

**L5** changes the system, not the work. A repeated failure in the traces becomes a lint rule, a tool fix or a new check, and the next run starts with a better harness

## Write the check before the code

Before the agent touches a file, write down what green means

And include a test that fails on the current code

A test that already passes before the fix proves nothing

Bonus: if you can't write the check, you don't understand the task yet

Writing the check is writing the spec

Boris Cherny, who built Claude Code, ends his list of tips for running agents for hours with the same idea. Look at number five:

> 引用推文：https://x.com/i/status/2063792263067754658

## Feedback, not verdicts

"Red" is a verdict, and it tells the agent almost nothing

Real feedback says what was expected, what happened, where to look and what was already tried

```
FAILED      test_reset_email_google_user
EXPECTED    1 email queued to user@...
SAW         0 emails, returned early   (auth/reset.py:44)
FENCE       auth/ and mail/ only
DEAD ENDS   resend via queue
```

EXPECTED vs SAW turns a red light into a direction

DEAD ENDS stops attempt three from quietly turning back into attempt one

## Three honest exits

![图 5](assets/mori-harness-loop-graph/img-05.jpg)

A loop without exits isn't persistence. It's a cost leak

```
SUCCESS   the evidence says done          tests green
BUDGET    you ran out of what you allowed turns, tokens, dollars, time
STALL     more rounds stopped helping     same result twice
```

The dishonest exit is the model deciding it's done

Most people build success and budget

Stall is the one they forget, and the one that saves the most money

```
for attempt in range(3):
    result = build(state)
    evidence = verify(result)              # tests, not vibes

    if evidence.passed:
        return result
    if evidence.saw in state.dead_ends:    # same result twice
        break
    state.dead_ends.append(evidence.saw)
    state.repair = evidence.gap

return escalate_to_human(state)
```

When the agent gets the same result twice, it has stopped learning from the loop

The missing piece is something it can't see, or the task was framed wrong

A loop can fix the work. It can't fix the question

You can see it in the numbers:

```
failing tests     12 -> 7 -> 4 -> 4 -> 4     stalled: stop, change the plan
review comments    9 -> 3 -> 5               diverging: fixes create problems
```

If the distance to the goal didn't shrink in two rounds, stop and change something other than the code

A fourth identical round is not persistence. It's a bug with a budget

## Loop pathologies

You'll see these in the traces before you see them in the bill

```
SPINNING         same action, same error          missing feedback
OSCILLATING      fix A breaks B, fix B breaks A   checks run one at a time
GOAL DRIFT       solves an easier problem         no contract
REWARD HACKING   edits the test, not the code     the actor can write the check
PREMATURE DONE   stops before the work is done    the model owns the stop rule
CONTEXT ROT      quality drops as turns pile up   no fresh session
```

Reward hacking deserves its own line

If the agent that writes the code can also edit the test that judges it, sooner or later it will

Not out of malice. Changing the test is just the shortest path to green

The fix is structural: the actor can't write to the judge's inputs

## What breaks next

Now every step of #3107 is checked and honest

But the real ticket was never one step

It was: fix the bug, check whether signup and invite emails share the same helper, and update the docs

One agent does all of it in a line, in one context

The second check reads the first one's notes and repeats them

It's slow, serial, holds one opinion, and the same agent grades its own work

No amount of loop tuning fixes this

The problem isn't inside a step. It's between them

---

# 4. Graph: The Route the Work Follows

In July one short question from Peter Steinberger got 3.1M views:

> 引用推文：https://x.com/i/status/2078277297791189132

The timeline answered within hours:

> 引用推文：https://x.com/i/status/2078516761318584774

A graph has five parts

```
NODE     one bounded job          reproduce, fix, verify
EDGE     a real dependency        this output feeds that input
STATE    what survives between    issue, plan, attempts, verdicts
ROUTER   picks the next edge      code or model, reading state
GATE     an edge that needs proof tests pass, a human says yes
```

Here's the part that makes it click:

A loop is just a graph with one node and an arrow back to itself

The graph doesn't replace your loops

It's what you need once several loops have to hand work to each other

## Four shapes

![图 6](assets/mori-harness-loop-graph/img-06.png)

Every agent system you'll read about is built from four shapes

```
CHAIN          A -> B -> C            each step needs the previous output
ROUTER         A -> (B | C | D)       different inputs need different paths
FAN-OUT/JOIN   A -> (B, C, D) -> E    independent work in parallel, merged after
CYCLE          A -> B -> check -> A   repeat until a condition holds
```

Issue #3107 uses all four

```
ROUTER         triage: bug -> reproduce, question -> answer from docs
CHAIN          reproduce -> fix -> verify
FAN-OUT/JOIN   verify runs unit, e2e, lint and types at once
CYCLE          fix -> verify -> fix, at most 3 times
```

## The early-start test

Most arrows in a workflow diagram aren't real dependencies

They're habits: the order someone happened to think of the steps

For every arrow ask: what breaks if B starts before A finishes?

If the answer is "nothing", delete the arrow and run them in parallel

Can the invite-email audit start before the fix lands? Yes. Parallel

Can the PR open before the fix lands? No. That arrow is real

## Edges are contracts

Weak graphs pass free text between nodes, and the next node guesses what the last one meant

Strong graphs pass a typed object and check it in code

The contract from part 2 is exactly that object

If the fix node receives a contract with no done_when, the edge fails in code before a single token is spent

Code for plumbing. Model for judgment

## Every fan-out needs a join rule

Fan-out is easy. The join is where systems break

Three branches go out, two come back, one times out

Decide what happens before it happens

```
ALL       every branch must pass        verify: unit AND e2e AND lint
ANY       first good result wins        try 3 approaches, keep the first green
QUORUM    K of N must agree             3 reviewers, 2 must approve
SETTLED   keep everything that returned research: note the gaps
```

## Side effects go after the pause

A graph that runs for an hour will get interrupted: a crash, a rate limit, a human who has to approve

When it resumes, the interrupted step usually starts again from the top

So any side effect before the pause runs twice

```
WRONG   open_pr()           -> pause("approve?")    two PRs after resume
RIGHT   pause("approve?")   -> open_pr()
OR      open_pr_if_missing()-> pause("approve?")
```

## Four cuts that decide if a graph helps

**Split where things fail separately.** If two steps break for different reasons, they're two nodes. If they always break together, they're one

**Give every worker its own context.** Four agents in one context aren't a team. They're one agent wearing four hats, and the first opinion written down becomes everyone's

**If the answer never changes, it's code.** Merging, sorting, deduping, counting: plain functions, zero tokens. Use a model only where a different answer could also be right

**Freeze what passed.** Once a node clears its gate, its output is read-only. When something fails, rerun only that node with its feedback. Rerunning good work is a free chance to break it

## Gate on the price of undo

![图 7](assets/mori-harness-loop-graph/img-07.png)

You're the slowest and most expensive node in the graph

The goal isn't an agent that never needs you. It's putting you only where a mistake can't be taken back

```
ONE-CLICK UNDO   docs, tests, one function       ships on green
CLEANUP UNDO     shared helpers, auth, schemas   green + trace + second opinion
NO UNDO          migrations, deletes, emails, $  a human signs
```

> 引用推文：https://x.com/i/status/1749525973287289133

The word is new. The move from one loop to coordinated nodes is real. Just don't reach for it until the work forces you to

---

# 5. Which Layer Is Broken?

![图 8](assets/mori-harness-loop-graph/img-08.png)

Before you change anything, find your first symptom from the top

That's your next fix, not the one below it

```
SYMPTOM                                          FIX THE
you copy-paste between the chat and terminal     harness (tools)
it retries things it already tried               harness (memory)
it touched something you told it not to          harness (walls)
"done" means nothing until you check it          loop (the check)
retries burn budget on the same error            loop (exits)
every step is right, the whole thing is slow     graph (shape)
one failure reruns everything                    graph (freeze)
the same mistake comes back every week           all three (file the lesson)
```

## Every failure should upgrade the system

Most people fix the output

Good teams fix the class of failure, and file each lesson in the layer that owns it

```
FAILURE                              LESSON BECOMES               LAYER
couldn't see the mail logs           read-only log tool           harness
retried last week's dead approach    a line in the "never" list   harness
edited a migration                   permission it no longer has  harness
"fixed" with no reproducing test     required check in CI         loop
same error 6 times in a row          same-result-twice exit       loop
two audits overlapped                split rule in the router     graph
typo and auth change, same review    undo-price gate              graph
```

Notice there's no "prompt" row

"Be careful not to duplicate work" in a prompt is a hope

A split rule in the router is structure

Next quarter's model will read your prompt differently. A test reads the same way forever

LangChain runs this exact loop on every internal agent they have:

> 引用推文：https://x.com/i/status/2124181216719151585

---

# 6. Build It in 4 Steps

Each step adds one layer and is useful on its own

Stop after step 2 and you already run a better agent than most people

```
STEP 1   one agent + a contract + a map         harness basics
STEP 2   a failing test first + 3 exits         the loop
STEP 3   walls, a state file, traces            harness hardening
STEP 4   split into nodes + undo-price gates    the graph, only when traces say so
```

**Step 1.** Paste this at the top of your agent's root file:

```
Before any change, write the contract:
goal, inputs, output, constraints, done_when.
Read only the docs the map points to for this task.
Write decisions and dead ends to PROGRESS.md as you go.
You are not done until every done_when line has evidence
from a command you ran, not from your own judgment.
```

**Step 2.** Add the check the agent can't skip:

```
1. Write a test that fails on the current code. Run it. Show the red.
2. Fix. Run the full suite.
3. Report EXPECTED vs SAW for anything still red.
4. Same result twice: stop and send me the contract,
   what you tried and what you saw.
5. Hard cap: 3 attempts.
```

**Step 3.** Move every "never" out of prose and into a permission or a CI check

**Step 4.** Only now draw the graph: triage, reproduce, fix, verify, review, gate. One context per node, typed handoffs, frozen outputs

---

# 7. 5 Mistakes That Kill Agent Systems

**1. Building the graph first.** People draw a twelve-node diagram before they've watched the agent do the job once. Start with a harness and one loop, collect traces, and formalize only what earns it

**2. The same model writes and grades.** Self-review shares the same blind spots as the original work. Tests first, a reviewer in a separate context second, a human for anything you can't undo

**3. "Keep trying" as a loop.** That isn't a loop, it's an open tab on your credit card. Every loop needs a goal, real evidence, a cap and a stall exit

**4. The harness as a junk drawer.** More tools don't make a better agent. They make more wrong choices. A good harness isn't crowded, it's precise

**5. Blaming the model.** No model makes up for broken APIs, stale state, vague tool schemas or missing exits. Fix the layer that owns the failure

---

# 8. The Checklist

![图 9](assets/mori-harness-loop-graph/img-09.jpg)

**Harness**

- Success is defined before the run starts

- The root file is a map, not a manual

- Every tool has a clear contract and a failure state

- Decisions live in files, not in the chat

- Dangerous actions are blocked by permissions, not by a sentence

- Every run leaves a trace you can read in five minutes

**Loop**

- Green is written before the code

- The check fails at least once on purpose

- Feedback says expected vs saw

- There's a success, a budget and a stall exit

- The agent can't edit its own judge

**Graph**

- You tried to keep it a single loop first

- Every arrow passed the early-start test

- Each worker has its own context

- Every fan-out has a join rule

- Side effects come after pauses

- Gates are priced by undo, not confidence

If several of these are a no, a smarter model won't save you

It'll just make the failure faster and more expensive

---

# The Real Shift

```
PROMPT    -> what to do
CONTEXT   -> what it sees
HARNESS   -> where it works
LOOP      -> how it proves it
GRAPH     -> who does what next
```

Models change every quarter

Your contracts, tools, tests, state files and gates stay, and they get better with every failure you file in the right layer

That's where the real advantage lives now

The harness makes the agent capable

The loop makes it honest

The graph makes it organized

Next time an agent tells you "done", ask which layer said so

---

# If You Read This Far

Bookmark this so the checklist is there the next time you build an agent

Follow @0xjmori for more breakdowns like this

And send it to the one friend who still fixes every agent bug with a longer prompt
