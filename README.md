![css521 · AI Agent Infrastructure Engineer](images/agent-infrastructure.png)

**I build the infrastructure that lets AI coding agents and copilots run, test, and debug software.**

**Collaborator** · [Alibaba Open Code Review (OCR)](https://github.com/alibaba/open-code-review)

My focus is **sandbox orchestration on Kubernetes**. A bug as simple as a setting that disappears after a page refresh can span the browser, API, and database. I bring those pieces together in an isolated Linux environment so an agent can trace the failure and verify the fix end to end.

The same infrastructure supports **agent evaluation**. Each model gets a fresh copy of the same environment and a real issue to solve. I compare the patches by replaying the steps that originally triggered the bug.

## Selected projects

### [agentenv](https://github.com/css521/agentenv) · Go

I wanted to make a package upgrade as easy to undo as a code edit. **agentenv** snapshots the Linux filesystem, including installed tools and system configuration. An agent can restore a snapshot over MCP or branch from it to test two fixes in parallel.

[![Two fixes start from the same snapshot. The test fails for A and passes for B, so agentenv keeps the environment for B.](images/agentenv.png)](https://github.com/css521/agentenv/blob/main/examples/branch_explore.py)

### [Aviary](https://github.com/css521/aviary) · Rust

One installer can add the same hook to several coding agents. **Aviary** shows where it came from and which agents picked it up. The Fleet view below uses sample data, with one row per installer and one color per agent.

[![Aviary's Fleet view with sample data. Two installers have written settings to 15 and 12 agents respectively.](images/aviary.png)](https://github.com/css521/aviary/blob/master/docs/screenshots.md)

### [MAA Droid](https://github.com/css521/MAA-Droid) · Kotlin

My Android side project runs scheduled game tasks on a virtual display. The phone's main screen stays free for other apps, and a live preview lets you check on a task while it's running.

[![MAA Droid's scheduling, live preview, and task controls on Android.](images/maa-droid.png)](https://github.com/css521/MAA-Droid/blob/main/README_EN.md)
