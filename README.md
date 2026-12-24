![css521 · AI Agents & Agent Infrastructure](images/ai-agents-and-infrastructure.png)

I asked Claude Code to **delete its own executable**. [Watch it get the file back](https://github.com/css521/agentenv/blob/main/docs/claude-rewind.gif) without restarting the session.

Linux kept the process alive after the file was gone. That gave Claude Code a chance to call [agentenv](https://github.com/css521/agentenv) over MCP and roll back the filesystem. **The agent could undo a mistake and still remember what went wrong.**

I used to build cloud IDEs for developers. Today I build **AI coding agents and copilots**, along with the Kubernetes sandboxes where they run applications and test changes.

**Which test would an agent run if nobody gave it a hint?** I give different models the same bug report and compare their tool calls. I look for the point where one agent stops at a passing unit test and another starts the app to reproduce the bug.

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
