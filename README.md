![css521 · AI Agents & Agent Infrastructure](images/ai-agents-and-infrastructure.png)

I build **AI coding agents and copilots**. I work on how they navigate unfamiliar code, choose tools, and decide when a change is ready for review.

I used to build cloud IDEs for developers. Today I build **agent infrastructure** on Kubernetes, where agents can start a real application, reproduce a bug, and try competing fixes in isolated Linux environments.

**How does an agent know its fix worked?** I give different models the same open source issue and trace how they decide what to test. Take [bulk tag replacement in Linkding](https://github.com/sissbruecker/linkding/pull/1605). Will the agent also check that you can still remove a single bookmark? If I put that check in the prompt, I'm running a different experiment.

**Collaborator** · [Alibaba OpenCodeReview (OCR)](https://github.com/alibaba/open-code-review)

## Selected projects

### [agentenv](https://github.com/css521/agentenv) · Go

I wanted to undo a package upgrade as easily as a code edit. **agentenv** lets an agent rewind or branch a Linux filesystem, including installed tools and system configuration. In [this demo](https://github.com/css521/agentenv/blob/main/docs/claude-rewind.gif), Claude Code deletes its own binary and restores it over MCP without ending the session.

[![Two fixes start from the same snapshot. The test fails for A and passes for B, so agentenv keeps the environment for B.](images/agentenv.png)](https://github.com/css521/agentenv/blob/main/examples/branch_explore.py)

### [Aviary](https://github.com/css521/aviary) · Rust

When the same hook turns up in several coding agents, **Aviary** traces it back to the installer. It compares local configuration with session history and lets you undo edits. The Fleet view below uses sample data.

[![Aviary's Fleet view with sample data. Two installers have written settings to 15 and 12 agents respectively.](images/aviary.png)](https://github.com/css521/aviary/blob/master/docs/screenshots.md)

### [MAA Droid](https://github.com/css521/MAA-Droid) · Kotlin

I built **MAA Droid** to run scheduled game tasks on a virtual display. I can keep using my phone and check on a task through a live preview.

[![MAA Droid's scheduling, live preview, and task controls on Android.](images/maa-droid.png)](https://github.com/css521/MAA-Droid/blob/main/README_EN.md)
