---
name: field-a-panel
description: Use when the user wants to estimate, launch, pause, resume, or stop participant recruitment from the 4M+ vetted consumer panel for a User Intuition Panel study.
allowed-tools: Read
---

When the user wants to field a Panel:

Apply the shared [approval and workflow continuity policy](references/approval-continuity.md).

1. Call `get_study` and verify `recruiting_method` is `panel` and `provisioning_status` is `provisioned`.
2. Compare the returned study with any trusted checkpoint. If it matches an already approved plan, carry that approval forward without repeating the review. Otherwise return the complete current `study_plan` with its audience, screeners, concepts, and interview settings, obtain explicit approval, and retain a new checkpoint.
3. Ask the user to choose one launch country explicitly. Never infer a country from language, location, account data, or a broad region. Each launch fields exactly one country; multi-country work requires separately reviewed country-specific studies or launches.
4. Read `userintuition://catalog/panel-countries` to verify that the chosen country supports the study language. If the client cannot read MCP resources, use the authenticated `GET /api/public/v1/panel-countries/` endpoint.
5. If targeting is requested or needs to change, use `customize_study`, complete any questions with the user, then call `get_study`, return the complete revised plan, and obtain approval of the revised version.
6. If `incident_rate` is below 10 or the audience is unusually specialized, use `submit_feasibility_request` instead of direct launch.
7. Call the read-only `estimate_panel` with the explicit `country_code` first. Show the resolved country, language, target, incident rate, estimated cost, and timeline (a heuristic). Retain its `estimate_id`.
8. Add the complete estimate and recruitment settings to the checkpoint. `estimate_panel` is read-only; `launch_panel` is a paid action, not a guaranteed preview. If an owner or admin enabled automatic launches in Wallet, the first launch call can field one cycle within the workspace cap without a separate per-launch confirmation. Keep the current-plan approval from step 2. Never enable automation or infer it from plan approval or client permission settings. If the estimate expires or relevant study, launch, balance, or price inputs change, get a fresh estimate and refresh any affected approval.
9. Call `launch_panel` only when ready to recruit, with the current `estimate_id`, the same settings and country, and a new `idempotency_key` for this intended launch. Reuse that key when retrying the same request. If the response reports a launch, report what was launched and do not call again for approval. If it returns `status: "awaiting_human_approval"`, follow its approval method: in clients supporting MCP Apps, the person approves with the App button; `approve_panel_launch` is App-only and must not be called by the model. Without Apps, show the saved plan and complete quote, obtain explicit human confirmation, then call `launch_panel` with the same inputs and key, returned `chat_approval_nonce`, and `human_confirmed=true`. Never invent a nonce or confirmation. After an uncertain timeout, retrieve the current study state before considering another launch. If automation is unavailable or the cap is exceeded, report the tool result; do not change Wallet settings or split launches to bypass the cap.
10. Use `pause_study` to preserve progress and the reward hold, `resume_study` to continue, and `stop_study` to end recruitment and settle or release the hold. Confirm before stopping.
