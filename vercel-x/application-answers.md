# Vercel X application answers

Stage: Prototype

## 1. What are you building?

PolyAgent is a vendor-neutral workspace for multi-agent orchestration. I built it for engineers like me who split work on one codebase across cloud coding agents from different vendors. In my own workflow, I choose between Claude Code, Codex, Cursor and Antigravity depending on the task. With PolyAgent, I can dispatch tasks, monitor parallel runs and steer individual agents without switching between vendors’ dashboards.

## 2. What problem are you aiming to solve, and who is it for?

As cloud coding agents work independently for longer stretches and take on harder problems, the engineer who approves the final work still needs to know whether it’s heading in the right direction. That gets harder with a team of agents. Each can make progress on its own task while their combined work drifts from the original goal. I’m exploring what a human-in-the-loop intervention should look like during a run. What does the engineer need to see to decide which agents to redirect and which can keep working?

I’m starting with engineers who use two or more cloud coding agents on the same codebase and are responsible for what ships. I’m at −1 on which decisions are worth interrupting them for. I want to learn what they’re comfortable delegating and what they need to see when a decision is theirs to make.

## 3. Why are you the right person to solve this problem?

At New York University, I explored how people could use interactive visualizations to inspect what a deep neural network had learned. That research became DeepViz, a startup I co-founded. At Amazon, I proposed Synapse and led the front-end architecture for an agent-driven interface that answered questions about facility operations with dynamic visualizations. On a separate project, Right Station, I worked with operations teams from A/B testing through rollout across 253 fulfillment centers and 110 sort centers.

I want to build at the intersection of agent infrastructure and design engineering. With PolyAgent, that means deciding what an agent should report about its work and how to show that information to the engineer who has to make the call. I built the initial prototype myself, demoed it at Vercel Ship NYC in June 2026 and now work on it full time.

## 4. What do you plan to validate by Demo Day?

By Demo Day, I want to know how often engineers discover too late that a team of agents has drifted from the original task, and whether seeing the evidence earlier would change when they step in. For example, one agent might change an API and another update the tests to match. Both can report success even though the engineer asked for a backward-compatible fix.

I’ll review recent multi-agent runs with ten engineers, including runs they were happy to approve. For each costly wrong turn, we’ll trace what the engineer could see at the time, when they noticed it, and what work had to be redone. If a pattern recurs, I’ll test ways of showing that evidence during a new run. I’ll look for whether engineers catch similar mistakes earlier and how often they interrupt work that was on track.

## 5. Why do you want to join Vercel X? (optional)

I want to sit next to builders who use coding agents differently than I do and watch what happens when I put PolyAgent on one of their projects. A developer who keeps everything in Claude Code could teach me as much as someone juggling four tools. Seeing where each person chooses to work would help me decide who to build for.

I’m also looking for a co-founder who knows agent infrastructure and has brought a developer tool to market. I’d like to get to know that person by building together.
