# Agents

| Agent       | Responsibility                                                                                                                        |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `@cto`      | Orchestrates work, gathers context, delegates implementation to `@dev`, sends validation to `@qa`, and performs the final gate review |
| `@dev`      | Implements features and fixes, updates tests when needed, and runs the build and test commands required to validate its changes       |
| `@qa`       | Validates the already-built implementation through user-visible flows and focused supporting checks                                   |
| `@improver` | Improves the agent system itself when instructions, prompts, docs, or routing need correction                                         |

## Default Flow

For code changes, use this sequence:

1. `@cto` gathers context and defines scope.
2. `@dev` implements the change, updates repository docs when the change affects behavior, setup, deployment, operations, configuration, or user or developer workflows, and runs the build and test commands needed for that change. When updating progress docs, `@dev` sets the status to **"Implemented — Pending Validation"**, never "Done".
3. `@qa` validates the changed workflows against the already-built implementation, ideally starting from shared browser pages or exact routes.
4. `@cto` performs the final gate, confirms the relevant repository docs are complete, and reports completion. Only `@cto`, after explicit user approval, changes a status from "Implemented — Pending Validation" to **"Done"**.

## Documentation And Tracking

- Documentation and tracking updates are part of completion for substantive changes, not optional follow-up.
- Developer-facing setup, runtime, deployment, and operator guidance belongs in developer documentation, not only in planning or architecture pages.
- Update only the artifacts affected by the change. Do not add rote status noise.
