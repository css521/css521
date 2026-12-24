![css521 · AI Agents & Agent Infrastructure](images/ai-agents-and-infrastructure.png)

I build **AI agents and coding copilots**. I'm especially interested in how an agent finds its way around an unfamiliar codebase, chooses the right tools, and revises its plan when a test fails.

My work on **agent infrastructure** gives those agents a place to experiment. I build isolated Linux environments on Kubernetes where an agent can run an application, try different fixes in parallel, and check the result in a browser.

I'm also exploring **how AI models use context**. In code review, for example, when does seeing more of the repository help a model catch a bug, and when does it just add noise? I use real open source issues to compare what different agents read, what they try, and what they miss.

**Collaborator** · [Alibaba Open Code Review (OCR)](https://github.com/alibaba/open-code-review)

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
