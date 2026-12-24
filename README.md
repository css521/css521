# Hi, I'm css521

I'm a software engineer working on AI coding agents and copilots. My focus is **agent infrastructure**, from Linux sandboxes on Kubernetes to the tools that let an agent start an application and test it in a browser.

When a test passes on the second try, I want to know what changed. Was it the patch, or a dependency the agent installed on its first attempt? When I compare coding models, I give each one the same starting environment and replay the steps from a real bug report before and after the fix.

I'm also a **Collaborator** on [Alibaba Open Code Review (OCR)](https://github.com/alibaba/open-code-review).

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
