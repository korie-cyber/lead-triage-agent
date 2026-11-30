# Lead Triage Agent

An n8n agent that triages inbound leads into QUALIFY, NURTURE, REJECT or ESCALATE. Built for Single Grain's AI Automation Intern 012 challenge (brief version 2026-07), submitted for the AI Automation Engineer role.

**Start here:** [WRITEUP.md](WRITEUP.md)

## What's in this repo
| Path | What it is |
|---|---|
| `fixtures/inbound_leads.csv` | The challenge fixture, unchanged |
| `manual_pass.csv` | My manual triage of all 20 leads, committed before building |
| `runs/v1/`, `runs/v2/` | Each run's decisions, full log and the exact workflow that produced it |
| `runs/v2/workflow_v2_annotated.json` | The v2 workflow with explanatory sticky notes |
| `comparison.md` | Manual pass vs v1 vs v2, with every disagreement reviewed |
| `WRITEUP.md` | The submission write-up |

## Run it
1. Import `runs/v2/workflow_v2.json` into n8n.
2. Attach an OpenAI credential to the chat model node.
3. Allow the `crypto` built-in for Code nodes (`NODE_FUNCTION_ALLOW_BUILTIN=crypto`).
4. Click Execute. Outputs: `decisions.csv` and `run_log.json`.

To run a different fixture, change the URL in the "Fetch fixture" node.
