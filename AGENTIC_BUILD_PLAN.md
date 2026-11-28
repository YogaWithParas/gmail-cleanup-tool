# Inbox Agent build plan

## Outcome

Build a durable, human-reviewed email workflow. The reviewer sees the exact messages and proposed actions, can restart while approval is pending, and can inspect Gmail verification afterward.

## Baseline

Read `gmail_debug_tool.py`. Its preview fetches up to ten subjects. Execution performs a fresh search, and its second list request omits the page token. The new flow must bind approval to the concrete action set shown in the review queue. Reuse the local OAuth approach and isolate credentials from the public fixture demo. New entry points must never dispatch through the legacy query-to-Trash path.

## Build order

1. **Week 5 — Gateway.** Add `inbox_agent/gmail_gateway.py` and a fixture adapter with equivalent typed interfaces for search, apply label, archive, and create reply draft. Follow Gmail page tokens up to a configured cap. Normalize message and thread IDs.
2. **Week 6 — Graph and review.** Add `inbox_agent/graph.py` for classify → propose → approve → execute → verify. Expose search as a model tool. The model returns typed proposals. Only the executor dispatches approved writes. Use a LangGraph interrupt and a Streamlit queue showing each message, proposed action, and reason. Approve or reject per proposal. Payload edits invalidate prior approvals.
3. **Week 7 — Persistence and API.** Add `inbox_agent/store.py` with SQLite checkpoints and an action ledger. Bind approval to account, message ID, action, and payload revision. Resume by run ID. Expose `POST /runs`, `GET /runs/{run_id}`, and `POST /runs/{run_id}/decision`. Repeated approval returns the recorded result and concurrent executors must claim an action once.
4. **Week 8 — Verification.** Verify label state or draft ID. Use bounded exponential backoff for transient failures. Reconcile an ambiguous draft-create result before retrying and surface unresolved actions for review. Exercise partial batch failure, replay, and restart during execution.
5. **Week 9 — Evaluation and demo.** Evaluate 50 labeled sanitized messages or realistic fixtures in dry-run mode. Report classification accuracy, false positives on keep messages, per-action results, and estimated cost per 100 messages. Deploy the Docker demo with fixtures. Use a private test inbox for live Gmail verification.

## First ticket

Create the gateway contract and fixture adapter. Prove paginated search with two mocked Gmail pages, a configurable cap, and deterministic fixture results. Demo mode starts without OAuth credentials.

## Release boundary

Every Gmail write needs approval. The first release includes label, archive, and draft creation. Sending and Trash are follow-up scope. Treat email content as untrusted input, and keep message bodies and credentials out of audit logs and public demo data.
