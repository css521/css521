# Hi, I'm css521

**AI Agent & AI Copilot Engineer** · **Collaborator** on [Alibaba Open Code Review (OCR)](https://github.com/alibaba/open-code-review)

I specialize in **AI agent infrastructure (Agent Infra)**. I build the systems that let coding agents take a repository from a fresh checkout to a running application and verify their changes end to end. I work primarily in **Go, Java, and Rust**.

## What I work on

- **Sandbox orchestration.** I build and manage isolated Linux environments on Kubernetes, bringing up the services and databases an agent needs to run a project.
- **Tool integration.** I connect agents to development tools and browsers through command-line interfaces and the Model Context Protocol (MCP), so they can run tests and inspect application behavior.
- **Reliability and recovery.** I use logs and tool-call traces to diagnose failed runs. I also build snapshot and rollback tools so agents can retry from a known working state.
- **Agent evaluation.** I compare coding models on real repository issues and use integration tests and browser workflows to check whether their changes solve the problem.

On **Open Code Review**, I've reviewed [**80+ pull requests**](https://github.com/alibaba/open-code-review/pulls?q=is%3Apr+reviewed-by%3Acss521+-author%3Acss521) across the AI review engine, CLI, and CI workflows.

## My projects

### [agentenv](https://github.com/css521/agentenv) · Rewindable Linux environments for AI agents

What happens if a coding agent deletes its own executable? In my demo, Claude Code calls `agentenv__checkout` over MCP to restore the missing binary. The same session then runs `claude --version` successfully.

I wrote agentenv in Go to capture filesystem changes automatically, including package installs, system configuration, and direct file edits. Its default backend runs without root on Linux hosts and Kubernetes nodes that allow unprivileged user namespaces. Unchanged files share storage across snapshots.

Those snapshots also let an agent try several fixes in parallel. Each attempt starts from the same filesystem in an isolated workspace. The `tournament` command runs a test against each candidate and can keep the first one that passes.

[Run the Docker demo](https://github.com/css521/agentenv#try-the-rollback) · [Explore the design](https://github.com/css521/agentenv/blob/main/DESIGN.md) · [See the branching example](https://github.com/css521/agentenv/blob/main/examples/branch_explore.py)

### [Aviary](https://github.com/css521/aviary) · Configuration and diagnostics for coding agents

I built Aviary to trace a hook across the coding agents on my machine. It shows which installer added the hook, where it appears, and whether the tool it watches for shows up in each agent's recorded activity.

The Rust CLI and macOS app share **46 agent profiles**, including **21 checked against real installations**. Each profile describes where an agent stores its settings and how to read them. You can add a profile by dropping a TOML file into the profiles directory.

Configuration files often have multiple writers. Aviary previews an edit, checks whether the file changed in the meantime, and backs up the original before writing. I also made exports use home-relative paths so teammates can compare setups without usernames cluttering the diff.

<details>
<summary>See how Aviary maps installers to agents</summary>

![Aviary's Fleet view showing which agents each installer configured, using sample data](https://raw.githubusercontent.com/css521/aviary/master/docs/images/fleet.png)

</details>

[Supported agents](https://github.com/css521/aviary/blob/master/docs/support.md) · [Add a profile](https://github.com/css521/aviary/blob/master/docs/adding-an-agent.md) · [Example policy](https://github.com/css521/aviary/blob/master/policy.example.toml)

### [MAA Droid](https://github.com/css521/MAA-Droid) · On-device automation for Android

I built MAA Droid in Kotlin to run scheduled game tasks on an Android virtual display while the phone's main screen stays available. I integrated MaaCore for Arknights and am porting the LixAssistantLimbusCompany engine to Android.

For the Limbus engine, I separated updates to task definitions, image templates, and ONNX models from app releases. The installer validates each new resource pack in a staging directory and can recover the last working pack if an update is interrupted.

[English documentation](https://github.com/css521/MAA-Droid/blob/main/README_EN.md) · [Android releases](https://github.com/css521/MAA-Droid/releases)

## How I evaluate coding agents

I use real issues from open source repositories. I give models the same task and starting commit in isolated workspaces, then examine the patches, tool calls, and test results. For UI changes, I run the affected workflows in a browser and check nearby features that share the same components.

In one evaluation, a bulk edit feature worked in isolation. Then I selected it and tried to delete a single item. The shared dialog asked me to confirm the bulk edit, and the item stayed put. I fixed the dialog so it follows the action that opened it and added a browser test that checks the item is gone after confirmation.
