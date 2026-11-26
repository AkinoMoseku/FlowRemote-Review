# FlowRemote | ENT207TC assessment

FlowRemote consolidates inconsistent order spreadsheets into one workbook. The demo covers file recognition and cleanup, AI-assisted human review, and export with an audit trail.

## Run on Windows

1. Open [the assessment release](https://github.com/AkinoMoseku/FlowRemote-Review/releases/tag/ent207tc-final) and download **FlowRemoteReview.exe**.
2. Run the executable. It starts the full application on your computer and opens the demo in your browser. Keep the launcher open while using the app. The executable is unsigned and some managed PCs may restrict it.
3. Select **Start the 6-minute demo** to sign in. For manual sign-in, use the seeded account below.

| Role | Email | Password |
| --- | --- | --- |
| Demo operator | `demo@flowremote.dev` | `DemoDay2026!` |

The launcher needs neither Python nor an AI key. Demo records are synthetic and stored on the assessor's computer.

## Three things to try

1. **Recognize and clean files.** Open **Demo Day data cleanup** and select **Start cleaning**. The prepared batch contains six Excel/CSV files with different headers, units and date formats. You can also download **FlowRemote-Sample-Orders.zip** from the release, extract it and upload all six files as a new batch.
2. **Review exceptions.** Use **AI suggestion**, then inspect the evidence and confirm, edit or skip each flagged item. The default Offline Demo AI uses local rules. The final decision stays with the reviewer.
3. **Export the result.** Select **Complete cleaning** and download the Excel workbook. It contains `normalized`, `changes` and `unresolved` sheets. The activity timeline records review decisions.

## Run from source

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), download or clone this repository, then run these commands from its root folder. uv can install Python 3.13 if needed.

```sh
uv sync --locked --no-dev
uv run --no-sync python -m flowremote.devtools.seed_demoday
uv run --no-sync python -m uvicorn flowremote.api.app:app --host 127.0.0.1 --port 8000
```

Open [http://127.0.0.1:8000/demo](http://127.0.0.1:8000/demo) on the same computer and use the same demo account. The source run generates the six sample files under `data/demoday/` and stores runtime data under `data/runtime/`.

## Demonstration scope

The FastAPI application performs the spreadsheet processing, review and Excel export locally. The approval and execution workflow uses simulated business-system connectors. The default demo works offline with synthetic data and rules-based suggestions.
