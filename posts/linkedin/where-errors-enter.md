Most agent failures are not detection problems. They are response problems.

The pattern I see in deployments: the team ships a multi-agent system. It fails on a task. Someone reads the trace, finds the moment it went wrong, and adds a verifier, a judge, one more check.

The next failure looks exactly the same. Because in the trace, something had already noticed.

A November 2026 study from Villanova University went through 95 failed runs of multi-agent systems, step by step, and asked where each fault entered, who saw it, and what happened next.

In 72% of the failed runs, contradicting evidence was already in the trace before the failure surfaced. In 88% of those, no agent acted on it. In 31% of runs, something flagged a deviation. Runs where a response then fully removed the bad state: zero.

On the main corpus, faults enter early (median onset at 0.18 of the run's length) and the symptom shows up a median of 5.5 steps later. By then the context is contaminated.

So the model noticed. The verifier noticed. Nothing had a mechanism to roll back.

The fix is not another detector. It is a path from "this looks wrong" to an actual state change: redo the step, drop the contaminated context, stop the run. The authors estimate that restoring the agent's own state would have sufficed in 35 of the 95 runs.

*Open your last failed agent trace. Find the first message that contradicts the final answer. Then ask: what in the system was allowed to act on that message?*

If the answer is "nothing", you have monitoring, not control.

What it doesn't prove: these are benchmark runs (mostly GAIA and AssistantBench questions), not production traffic. The annotation was done by an LLM, with no human inter-annotator agreement reported yet. And "would have sufficed" is a counterfactual read, not a measured intervention.

What does your agent actually do when a check fails?

Paper in the first comment.

#ForwardDeployedEngineering #AIAgents #AIEngineering #AIEvaluation #MLOps #LLM
