# Example Walkthrough

This document walks through a basic example of using the Sleuthbots team to investigate a small Python CLI bug.
Feel free to follow along with a similar problem in your own environment after you've installed sleuthbots.

## 1. Open a project and select Skinner

Suppose you have a greeting CLI, `greet.py`, and some captured output in an existing project.
Open that project's directory, using your own absolute path:

```bash
cd "${HOME}/projects/greet-demo"
pwd
```

In a Copilot session with Sleuthbots loaded, run this command to view the agents you have available:

```text
/agent
```

Select **`[Sleuthbots::Coordinator] Skinner`**.
You'll only need to talk directly to [Skinner](../agents/coordinator.agent.md), who clarifies the problem, coordinates Mulder and Scully, and brings their findings back to you.

## 2. Describe the problem to Skinner

Provide an initial description, such as this:

```markdown
Hey Skinner, my Python greeting CLI sometimes prints `Hello, !`.
It should print `Hello, world!` when no name is supplied or the name is blank after trimming whitespace.
Otherwise, it should greet the trimmed name.

Can you take a look and figure out what the problem is?
```

Skinner should initialize a local `.sleuthbots/` workspace, create a case, and ask any questions needed before delegating investigation.

### Clarify intent

Give descriptive answers and explain anything the agents needs to understand the problem, and the root cause you are looking for.
For example, Skinner might ask which inputs fail and whether the captures match the current code.
You could answer:

```markdown
The captures are from the current version.
No name prints `Hello, world!`, and `--name Billy` prints `Hello, Billy!`.
The unexpected output comes from `--name "    "`.
```

## 3. Check the plan

Skinner should come up with a small plan of attack and may ask for your approval.
An appropriate plan for our example might be:

1. **Mulder**, the [Theorist](../agents/theorist.agent.md), reads the code and captures, records possible causes, and identifies observations that distinguish them.
2. **Scully**, the [Skeptic](../agents/skeptic.agent.md), independently checks those claims against the evidence and challenges unsupported explanations.
3. **Skinner** reviews Scully's current assessment, records justified verdicts, and updates the status of the case.
    1. If more evidence is needed, repeat.

## 4. Follow investigation and inspect progress

The agents record case summaries, theories, evidence, and discussions under the shared `.sleuthbots/` workspace.
Skinner should provide short progress updates and a brief, plain-language report (called the **Layman's Report**) with sources after each teammate responds.
At any point, you can ask:

```text
Hey Skinner, can you give me a status update?
What theories do we have?
Has any theory been accepted?
```

You can also interject to refine the investigation:

```text
Please compare the whitespace-only input with the no-name input.
Check whether the default name is chosen before or after trimming whitespace.
```

### (Optional) run the CLI tools yourself

Asking Skinner about cases and theories is usually the easiest.
However, you can inspect the records yourself on a separate command-line.
Set `WORKSPACE` to the same absolute path you gave Skinner.
The `SKILLS` value below is for a standalone install; for a plugin install, replace it with the absolute path to that plugin's `skills/` directory.

```bash
WORKSPACE="${HOME}/projects/greet-demo/.sleuthbots"
SKILLS="$HOME/.copilot/skills"

python3 "$SKILLS/sleuthbots-workspace-cli/sleuthbots-workspace-cli.py" --workspace-path "$WORKSPACE" show
python3 "$SKILLS/sleuthbots-case-cli/sleuthbots-case-cli.py" --workspace-path "$WORKSPACE" --json list
```

Copy a full case ID from that list before running:

```bash
CASE_ID="replace-with-a-case-id"

python3 "$SKILLS/sleuthbots-case-cli/sleuthbots-case-cli.py" --workspace-path "$WORKSPACE" get --id "$CASE_ID"
python3 "$SKILLS/sleuthbots-theory-cli/sleuthbots-theory-cli.py" --workspace-path "$WORKSPACE" --json list --case-id "$CASE_ID"
```

Copy a full theory ID from that case's theory list before running:

```bash
THEORY_ID="replace-with-a-theory-id"

python3 "$SKILLS/sleuthbots-theory-cli/sleuthbots-theory-cli.py" --workspace-path "$WORKSPACE" get --case-id "$CASE_ID" --id "$THEORY_ID"
```

Use the discussions to review evidence and reasoning, then give Skinner feedback in conversation.

## 5. Review, revise, and finalize

Suppose you realize one capture was actually from an older version.
Tell Skinner what changed:

```text
Hey Skinner, correction: the no-name capture was from an older version.
Please exclude it from the current-version comparison.
The whitespace-only capture is current; what else do we need before deciding?
```

Skinner should have Mulder revisit the evidence and Scully reassess the current claim before making a final decision.
If a final theory needs revision, Skinner must reopen it with justification before reconsidering it.

For example, if the current code and reliable captures establish that fallback happens before trimming, Scully might agree that whitespace-only names miss the default and then become empty.
Acceptance needs positive causal evidence and explicit agreement from Scully; "cannot disprove" is not enough.

Skinner records an `accepted` theory only after checking that assessment, then reports the supported cause and stops.
A `resolved` case means a cause is supported, not that anyone fixed the code.

At some point, the investigation loop may stop due to the configured limit of investigation rounds that are allowed.
If that happens, Skinner should summarize the current status and leave the case as unresolved.

## 6. Need to pick things up later?

If you need to close your copilot session, you can do so without worrying about losing context.
Thanks to the work documented in `.sleuthbots/`, the sleuthbots agents will query the files within and quickly get back up to speed on the current state of the investigation, even in a fresh copilot session.

When starting a new session, you can say something like this:

```text
Skinner, please resume the greet-demo investigation.
Check the nearby working directory for the state of things.
Let me know if you have any questions.
```

