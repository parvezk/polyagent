# PolyAgent: Vercel X application, draft v3

Form: https://vercel.com/x/apply. Closes Sun Nov 29, 2026, 11:59pm PT.
v3 changes: questions 1 to 3 are built from Parvez's Nov 28 evening edits. Question 4 is rebuilt as problem validation from the interface side, drawing on Katelyn Lesse's "Monitoring and halting". The queue feature is no longer the center of any answer.

---

## Contact information

- First name: Parvez
- Last name: Kose
- Email: koseparvez@gmail.com
- Company name: PolyAgent
- X profile: https://x.com/parvez__
- LinkedIn profile: https://www.linkedin.com/in/parvezkose
- GitHub profile (optional): https://github.com/parvezk
- Other profile (optional): https://designlogic.substack.com

## Location information

- City: New York
- Country: United States
- Willing to stay in San Francisco Jan 19 to Mar 2, 2027: Yes

## Project details

### What are you building?

PolyAgent is a vendor-neutral workspace for multi-agent orchestration. It lets engineers manage coding agents working on the same project across different coding tools. I built it for developers like me who split work on one codebase between harnesses such as Claude Code, Codex, Cursor and Antigravity, picking each for the work it handles best. Today I can dispatch tasks, track agent runs and send follow-ups across coding tools from a single screen. I want an engineer to be able to monitor and steer a team of agents without switching context between each platform's own agent panel.

### Company or project website (optional)

https://www.polyagent.pro

### What problem are you aiming to solve, and who is it for?

I'm at -1 on this, and I'd rather say so than claim more than I know.

Agents now run longer and on harder problems on their own. A person still has to know whether they are heading in a good direction, catch it early when one drifts, and approve what they produce. The hard part is knowing when the work is going in the wrong direction, and I think part of the answer is an interface. I want to work out what the human-in-the-loop step should look like for long-running background agents, including what is worth a person's attention while the agents run and how they step in only when needed. PolyAgent is my working prototype for exploring that question.

The problem started as my own. I pick the best agent for each job, and by the end of a week I had several sessions from three vendors stalled and waiting on me, each in a different dashboard. That coordination overhead slowed me down and fragmented my attention.

I'm starting with developers who already divide work on one codebase across two or more coding tools and are responsible for what ships. I want to learn which handoffs they'd trust agents to handle and what they need to see when a decision is theirs. I don't know yet how many developers work this way, or whether a developer on a single tool has the same need.

## Team information

- Working on this full-time: Yes
- Anyone besides you participating: No

### Why are you and your team uniquely positioned to solve this problem?

At New York University, I researched how people could use interactive visualizations to understand what a deep neural network had learned. That research became DeepViz, a startup I co-founded. At Amazon, I proposed Synapse and led the front-end architecture for an agent-driven interface that answered questions about facility operations with dynamic visualizations.

I want to build at the intersection of agent infrastructure and design engineering. With PolyAgent, that means working on how an agent reports its work and how a developer uses that information to make a call. I built the prototype myself, demoed it at Vercel Ship NYC in June 2026 and now work on it full time. I write about these design decisions at designlogic.substack.com.

### One-minute video (optional)

See the video notes in v1 (trim the SR008 video to about 60 seconds, or re-record from the short script).

## Funding details

- Stage: Prototype

### What do you plan to validate by Demo Day?

I want to validate the problem before I commit to a product shape. I have a working prototype and no users, so the six weeks are for evidence I can't get alone.

The question I'm testing is whether a developer supervising several long-running agents can tell early that one is going in the wrong direction, and what interface makes that possible.

First, I'll find out how developers handle this today. I'll sit with 20 developers who split work on one codebase across coding tools and watch how they check on running agents, when they step in and what they miss.

Second, I'll test what a person needs to see. Using PolyAgent, I'll show the same agent runs in different forms, such as the raw session, a progress summary, and the plan set against what the agent did. I'll measure which form lets a developer catch a wrong turn sooner and decide whether to stop, redirect or approve.

Third, I'll test whether a vendor-neutral view matters. If developers on a single tool have the same trouble, the problem is supervision and the cross-vendor view is a feature. If the trouble comes from work being split across tools, vendor neutrality is the product.

I want to leave with conviction about one user and one problem, backed by developers using what I built.

### Share a demo, prototype, GitHub repo, or previous project (optional)

https://www.polyagent.pro
https://github.com/parvezk/polyagent

- Raised venture or angel funding for this company: No
- Raised venture or angel funding for a previous company: No
- Participated in an accelerator that took equity: No

## Final questions

### Why do you want to join Vercel X? (optional)

Vercel X is built for the stage I'm in. I have a prototype and a problem I care about, and I'm still turning the many things PolyAgent could be into conviction about one. That goes better in a room of curious builders than alone in New York. The people in the cohort run coding agents every day, so they are the likeliest users and the likeliest to tell me where I'm wrong.

I'm also looking for a co-founder with agent infrastructure experience, and a six-week cohort in San Francisco is the best place I know to meet that person. PolyAgent already runs on Vercel, and I first showed it at Vercel Ship NYC.

- Built on Vercel: Yes
- How did you hear about Vercel X: X/social

### Is there anything else you'd like us to know? (optional)

I want PolyAgent to become the place where a developer directs a whole project across agents, from design exploration through release, while choosing the right agent for each task and budget. Generative interfaces and visualization are central to how I want to build it, so a developer can see whether the work matches their intent and catch a wrong turn before it ships.

I'm based in New York and can be in San Francisco for the full program.

---

## Notes (do not paste)

- Q1: "Today I can" covers what exists. "I want an engineer to be able to monitor and steer" is the aim. Named harnesses describe Parvez's own workflow, not a list of PolyAgent integrations.
- Q2: no named citation, per Parvez (Nov 28). The "hard part" sentence draws on Lesse's "Monitoring and halting" in his own words. The last sentence of Q2 ("I don't know yet...") was added to back up the -1 opener.
- Q2: "I want to solve for this" was cut because the next paragraph already says where the work starts.
- Q3 is Parvez's text unchanged. Optional: "At Amazon, as a Staff Front-End Engineer, I proposed Synapse...".
- Q4: the count of 20 developers is a placeholder. The second test commits to prototyping a progress summary and a plan-against-actual view during the program. Neither exists today.
