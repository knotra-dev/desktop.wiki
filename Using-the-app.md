# Edit, run, and review

## First real run

1. [Set up and connect an engine](Engine-connection). With the default local setup, Docker and Ollama with `qwen3.5:9b` must be running; **Ready to run** templates still need these resources.
2. Open **Pipelines → New pipeline → Ready to run → Hello, model**.
3. Click **Run**. In **Engine profile**, choose the local profile (`local`; the source setup labels it **Local Ollama and Docker**).
4. Leave **Workflow values (JSON)** as `{"name":"Knotra"}`, or replace `Knotra` with your name. This template needs no uploaded files.
5. Click **Check with engine**. Expect **Engine admission checks passed**, then click **Start run**.
6. Wait for **Completed**. Open **Outputs** to see the greeting. In **Artifacts**, select `greeting.txt`, then **Export** to save it to your computer.

Profiles come from the engine, not Desktop. Quickstart creates `local` in its printed data folder; source development loads `engine/examples/local/profile.yaml`. If the profile list is empty, fix engine setup before continuing.

## Edit your draft

| View | What to do |
| --- | --- |
| **Canvas** | Add nodes, connect an output to an input, select a node to edit it |
| **Code** | Edit the YAML directly |
| **Files** | Add the scripts, prompts, and other files the pipeline needs |

Use **Workflow** for pipeline settings. Draft edits stay on this computer; **Export** makes a portable copy.

## Inputs for other workflows

- **Values:** enter a JSON object using the input names shown below the box. Defaults are already filled in.
- **One input file:** open **Artifacts → Upload input file**, choose a file from your computer, then reopen **Run** and select that filename in the artifact dropdown.
- **A collection of files:** upload them first. In a second terminal inside your `engine` checkout, run `bin/knotra artifacts list --endpoint http://127.0.0.1:8787`. It prints filenames and IDs; copy the matching **ID** values into the collection box as `["first-id","second-id"]`. Use the same engine address and [token](Engine-connection#where-do-i-get-a-token), if required. IDs are registered by that engine; filenames are not IDs.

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
| **Inbox** | Open a request, expand **Inputs** and **Response schema**, and enter JSON in **Response output ports** |
| **Artifacts** | Preview or export output files; upload a file to use as an input |

Use the output names and types from that request. For **Ready to run → From brief to reviewed publication**, after reading and approving the draft, a response is `{"approved":true,"feedback":"Keep it concise."}`. Other workflows have different fields. Click **Submit response**: the request leaves the open list and the run continues under **Runs**.

A workspace backup contains drafts, supporting files, settings, and demo history. Engine runs and their output files stay on the engine.
