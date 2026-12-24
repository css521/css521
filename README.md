[![css521 · Agent Infra · I build AI agents and their undo button.](images/rewind.png)](https://github.com/css521/agentenv)

I asked Claude Code to **delete its own executable**. Halfway through [the demo](https://github.com/css521/agentenv/blob/main/docs/claude-rewind.gif), `claude --version` fails with `command not found`.

Linux kept the process alive after the file was gone. Claude Code called [agentenv](https://github.com/css521/agentenv) over MCP and rolled back the filesystem. **It got the binary back and kept the conversation.**

I used to build cloud IDEs for developers. Today I build **AI coding agents and copilots**, along with the Kubernetes sandboxes where they run applications and test changes.

**What will an agent check on its own?** I give different models the same bug report and compare their tool calls. Do they stop at a passing unit test, or do they start the app and retrace the user's steps?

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
