---
name: agent-connection
description: Choose, implement and verify how an agent operates a running VizualModel model. Use when connecting an agent application, exposing model operations, or changing session routing, permissions or connection lifecycle.
---

# Connect an agent to a running model

## Choose a connection

Identify the agent application, where its tool calls execute, and which model instance the user wants to operate. Check which connection mechanisms both ends support. An agent running locally can use the Bridge or connect directly to a compatible model service. A browser-based agent may execute its tool calls on a remote host.

| Situation | Connection |
| --- | --- |
| A browser model uses a local agent runtime supported by the VizualModel Bridge | Connect the model through the shared Bridge client. The Bridge manages access to the runtime. |
| An external agent, such as ChatGPT, operates a browser model already connected to the Bridge | Share the selected model tab through the Bridge's external MCP adapter. Reuse the existing model integration. |
| A local agent application supports an endpoint provided by the model | Connect directly using a transport both support. Verify which running instance the endpoint controls. This route requires qualification for the particular agent and model. |

## Implement the model operations

Route agent calls to the model's existing operations and authoritative state. Give each tool a clear purpose, input schema and bounded result. Include the units and other scientific conventions needed to interpret its inputs and outputs.

Distinguish reads from controls. Inspecting the active scenario is a read. Loading a scenario, starting a run or changing the displayed observation is a control. Validate inputs and check the session's grant before applying a control. Keep source modification in a separately authorized development workflow.

Report what actually happened. For a long-running calculation, return a job identifier or other supported way to obtain its status and result. If the connection drops before acknowledgement, report the outcome as uncertain. Inspect the model state or job status before a deliberate retry. Never automatically replay an uncertain control.

## Browser model with a local Bridge runtime

1. Pin a compatible version of `@vizualmodel/bridge-model-client`. Use its installed types for the exact API. Supply `descriptor`, `createAdapter` and `onEvent` to `createModelClient`.
2. Give the descriptor a stable model ID, a display label and an immutable build identifier. Declare each tool's name, description, `read` or `control` classification, and object input schema. In the adapter, validate domain-specific inputs and dispatch the request to the model operation within the session grant and deadline.
3. In a VizualLab application, supply the client factory to the shell's `AgentSession`. Keep one session per application instance. Hiding the Agent pane preserves the session. Release the session and adapter-owned resources when the application closes.
4. Pair the intended model tab through the Bridge and let the user choose its access level. Treat model pairing and conversation readiness as separate states. Use the installed client's supported send, new and resume operations.
5. Keep the model, Guide and direct controls usable offline when the Bridge is absent or disconnected.

## External agent through Bridge MCP

Connect the model tab to the Bridge first. The external agent receives a separate grant for one explicitly selected live tab. It uses the same model descriptor and dispatcher as the local route.

The following setup applies to the ChatGPT candidate implemented in Bridge `0.3.2-review.1`. Confirm the listener settings and host capabilities against the installed version.

1. In the Bridge's **Main LLM connection** settings, configure the canonical HTTPS origin. Route an owner-controlled HTTPS proxy to the dedicated external listener at `127.0.0.1:46318`. Keep the model/native listener on port `46317` private.
2. Configure the ChatGPT App to use the origin's `/mcp` endpoint and refresh its tool definitions. During OAuth authorization, generate the short-lived pairing code in the trusted Bridge UI and enter it on the authorization page. Select the live model tab and grant read or control access.
3. Use `list_model_sessions` to discover the shared session and `get_model_tools` to inspect its operations. Invoke them through `read_model` or `control_model`. Controls require confirmation in the originating agent host. For this ChatGPT integration, the host must support MCP form elicitation and the OpenAI form extension. An unsupported confirmation flow must fail before changing model state.
4. Revoke the grant using **Disconnect external LLMs** in the Bridge. A new connection requires explicit authorization.

The candidate's automated fixtures exercised pairing, dispatch, confirmation and revocation. Verify the deployed HTTPS route and an actual confirmation in ChatGPT before recording live support for a particular installation.

## Direct connection to a local agent application

Inspect the transports supported by the agent and the endpoint exposed by the model. If they are compatible, configure the endpoint in the agent and expose the model's existing operations through it.

Establish how the endpoint selects its model instance. For example, an agent that launches an MCP server over standard input/output may start a fresh model process. If the user intends to operate a model already open on screen, verify that the server attaches to that instance and that a change made through the agent appears there.

When documenting a verified direct connection, record the agent application, the command or endpoint it uses, how the user selects the model instance, and how access is granted and revoked. Add agent-specific instructions where they change those steps.

## Verify the selected connection

1. **Disconnected operation.** With the agent disconnected, run a representative investigation through the model's direct controls and inspect its observation.
2. **Instance selection.** Open two instances with distinguishable settings. Connect to one, read its setting, and verify that an authorized change affects only that instance.
3. **Permissions.** Under a read-only grant, attempt a control and verify that the model state is preserved. Where confirmation is required, decline a control and check the same outcome.
4. **Scientific equivalence.** Starting from the same initial conditions, run the investigation through the agent and through the UI. Compare the resulting observation using the model's acceptance criteria.
5. **Connection lifecycle.** Disconnect or revoke access. Verify that the previous session can no longer control the model, local work is preserved, and reconnecting does not repeat the last action.

Record the model build, agent application, connection route and checks performed in the project's validation record. Identify which checks exercised the live agent and which used fixtures.