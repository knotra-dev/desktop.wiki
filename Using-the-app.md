# Build, run, and review

A new workspace starts empty. **New pipeline** offers templates that create independent drafts; nothing runs until you start a run.

## Follow the first-launch tour

1. Choose **Create learning pipeline** to create **My first pipeline** with one model block.
2. Edit the answer block's **Instructions**, then click outside the field to apply the edit.
3. Choose **Add node → Human review**. Connect the answer block's `text` output to the human block's `draft` input by clicking the two ports or dragging between them.
4. At the optional model step, save a named source in **Settings → Model providers**, or choose **Skip model setup** to continue offline.
5. Select the answer block, choose its **Source**, and pick a **Model** from the source's catalog. Every Model and AI agent block has its own selection.
6. When ready, open **Settings → Local engine → Start local engine**. Return to the pipeline, choose **Run**, check the input question and engine profile, then choose **Start run**.
7. Answer the review in **Inbox**, then inspect the result in **Runs**.

Use **Settings → Learn to use Knotra → Restart tour** to return to the lesson. It preserves an existing learning pipeline and its edits; if its starting structure has changed too much, the tour offers a fresh lesson. The tour does not run a model on its own.

## Edit a draft

| View | What to do |
| --- | --- |
| **Canvas** | Add blocks, connect outputs to inputs, and select a block to set its task and connections |
| **Code** | Edit the same pipeline as YAML |
| **Files** | Add scripts, prompts, and other package files |
| **Workflow** | Edit pipeline inputs, exported outputs, and general settings |
| **Resources** | See each block's model, tool, and code environment; use its setup action to open the relevant controls |

Choose connections inside blocks. Names such as `writer` are internal links in the pipeline file; you do not need to declare them for normal setup. **Advanced resource bindings** exposes those links when editing a shared binding intentionally. See [Models and environments](Models-and-environments) and [MCP tools](MCP-tools).

Draft edits stay on this computer. **Export** makes a portable pipeline package. Editing a draft does not alter an already admitted run.

## Start a run

1. [Start or connect an engine](Engine-connection). Select the block connections your pipeline needs.
2. Choose **Run** and an **Engine profile** supplied by that engine.
3. Review **Workflow values (JSON)**. Use the displayed input names and types; defaults are filled in.
4. Choose **Check with engine**, resolve any admission errors, and choose **Start run**.
5. Open **Runs** to inspect the result and **Outputs** for exported values.

For file inputs, open **Artifacts → Upload input file**, choose a file, then return to **Run** and select it in the artifact dropdown. File collections require artifact IDs registered on the same engine. Its CLI `knotra artifacts list` prints those IDs; enter the matching IDs as a JSON array. See the [engine CLI](https://github.com/knotra-dev/engine/wiki/CLI).

## Answer a human request

1. Open the request in **Inbox**.
2. Read **What to do** and the materials under **From previous steps**.
3. Complete the response fields. Ordinary text, number, yes/no, and choice outputs appear as a form. Required fields and schema errors are shown before submission.
4. Choose **Submit response**. The response belongs to that specific saved request, and the pipeline continues with it.

For example, a review can ask for an approval checkbox and feedback text. You fill in those fields directly. **Advanced JSON** is available for complex schemas or an existing response that cannot be represented by the simple form. **Response schema** explains the required output names and types; use that request's schema rather than copying another pipeline's response.

## Inspect activity and files

**Pipeline activity** describes events using step names, status, and retry attempts. Open an entry's **Technical details** for IDs and raw details. The executed snapshot and **Replay** help inspect the saved execution history.

**Artifacts** previews and exports output files. Search using the run ID when narrowing files to a run. In native Desktop, choose **Export**, select a destination in the save dialog, and save the file.

Closing Desktop stops its app-owned local engine; saved runs remain for its next start. An independently hosted engine continues running when Desktop closes. If a command result is uncertain, use **Reconcile** on the original engine before submitting it again.

A workspace backup contains drafts, supporting files, settings, and archived local history. Engine runs and output files need a separate engine backup. Saved source credentials are not included in workspace exports.
