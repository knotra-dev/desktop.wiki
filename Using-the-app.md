# Edit, run, and review

## Edit a workflow

Open **Pipelines → New pipeline** and choose a template from **Ready to run**. You can edit without an engine.

| View | What to do |
| --- | --- |
| **Canvas** | Add nodes, connect an output to an input, select a node to edit it |
| **Code** | Edit the YAML directly |
| **Files** | Add the scripts, prompts, and other files the pipeline needs |

Use **Workflow** for pipeline settings. Draft edits stay on this computer; **Export** makes a portable copy.

## Run it

[Connect an engine](Engine-connection), then click **Run**. Choose its profile, enter input values and any artifact IDs, use **Check with engine**, then **Start run**.

```mermaid
flowchart TD
    Draft["Edit draft"] --> Run["Start run"]
    Run --> Results["Inspect results"]
    Run --> Request["Human request"]
    Request -->|"Submit response"| Run
```

Editing the draft afterward does not change a run already started. Closing Desktop leaves the engine running.

## Inspect and respond

| Section | What to do |
| --- | --- |
| **Runs** | Open a run, select graph nodes, read the Timeline or executed Snapshot |
| **Inbox** | Read a request and its files, enter the requested response, click **Submit response** |
| **Artifacts** | Preview or export output files; upload a file to use as an input |

Human requests define their own response fields. Follow the request rather than assuming every review is an approve/reject choice.

A workspace backup contains drafts, supporting files, settings, and demo history. Engine runs and their output files stay on the engine.
