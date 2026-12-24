![css521 · Agent Infra · Runtimes, Sandboxes, Evaluation](images/agent-infra.png)

I'm an **Agent Infrastructure Engineer**. I build the runtimes that coordinate tool calls for AI coding agents and copilots. I also orchestrate Linux sandboxes on Kubernetes so agents can start real services and run integration tests in isolation.

**How do you reproduce an agent's environment?** Checking out the same Git commit gets you the code. It won't bring back the compiler the agent replaced or the system packages it removed.

That's why I built [agentenv](https://github.com/css521/agentenv). In [one experiment](https://github.com/css521/agentenv/blob/main/docs/claude-rewind.gif), I asked Claude Code to delete its own executable. The running process could still call agentenv over MCP to **rewind the filesystem without losing the conversation**.

For **agent evaluation**, I give different models the same bug report and compare their tool calls. Do they stop at a passing unit test, or do they start the app and retrace the user's steps?

**Collaborator** · [Alibaba OpenCodeReview (OCR)](https://github.com/alibaba/open-code-review)

## Things I've built

### [agentenv](https://github.com/css521/agentenv) · Go

One fix changes a dependency. Another patches the code. With **agentenv** I can branch both experiments from the same snapshot, right down to the installed packages, and keep the environment that passes the test.

[![Two fixes start from the same snapshot. The test fails for A and passes for B, so agentenv keeps the environment for B.](images/agentenv.png)](https://github.com/css521/agentenv/blob/main/examples/branch_explore.py)

### [Aviary](https://github.com/css521/aviary) · Rust

Install one tool and the same hook can turn up in a dozen coding agents. **Aviary** tracks down who put it there and checks session history to see whether the hook's trigger ever matched. Here's the Fleet view with sample data.

[![Aviary's Fleet view with sample data. Two installers have written settings to 15 and 12 agents respectively.](images/aviary.png)](https://github.com/css521/aviary/blob/master/docs/screenshots.md)

### [MAA Droid](https://github.com/css521/MAA-Droid) · Kotlin

I wanted my phone to play a game and still be my phone. **MAA Droid** runs scheduled tasks on a virtual display while I use the main screen for something else.

[![MAA Droid's scheduling, live preview, and task controls on Android.](images/maa-droid.png)](https://github.com/css521/MAA-Droid/blob/main/README_EN.md)
