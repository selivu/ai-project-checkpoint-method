# AI Project Checkpoint Method

**Give your AI a reliable project record.**

A practical, file-based workflow for advanced everyday and semi-professional ChatGPT users who work on long-running projects. No programming, API access or extra application is required for the manual workflow.

[Deutsche Version](README_DE.md) · [Copy-ready setup (English)](prompts/EN.md) · [Example](examples/EXAMPLE_EN.md)

## Why bother if ChatGPT already saves conversations?

A saved conversation is like a work diary: it preserves discussions, trial and error, and decisions that may later become obsolete. A checkpoint is a handover: it identifies what is valid now, what was actually completed, what remains uncertain and exactly where to continue. Chat history, project context and Memory are useful, but they do not guarantee that every detail will be retrieved correctly in a new chat. A maintained, readable project record gives the user and AI a shared reference they can verify.

This method is not a new memory technology or a claim to have invented checkpoints. It adapts established documentation and session-handoff practices for people who use conversational AI in practical projects, beyond software development.

## Who is it for?

Project coordinators, researchers, freelancers, technical hobbyists, administrators, volunteers, and anyone using AI to support a multi-session project. Examples include organizing an event, maintaining equipment, planning a renovation, documenting a business process, or developing a training programme. Use only the documentation you need.

## Quick start — four steps

1. Create a dedicated ChatGPT project, if available. Use the same project for subsequent chats. Otherwise use a regular chat and manually provide the relevant files each time.
2. Open [the English prompts](prompts/EN.md). Replace the four marked **REQUIRED** fields, then paste the instruction block into the project's instructions. If no such setting exists, include that block at the beginning of each new chat.
3. Send the separate initialization prompt. Have ChatGPT propose a structure appropriate for your work, check the actual storage capabilities, create the index and first checkpoint, and report any manual steps.
4. Perform the new-chat acceptance test below. A claimed save is not proof of persistence.

## Use it every day

| At this point | Type | Expected result |
| --- | --- | --- |
| Start or resume work | **Checkpoint load** | Read the index and relevant current records; identify and resume the next verified task. |
| End of session, milestone or chat change | **Checkpoint** | Write a dated handover, update the index, save and verify the actual files. |
| Need an overview | **Project status** | Separate completed, active, blocked and deferred tasks. |

These are natural-language conventions defined by the project instructions, not built-in ChatGPT commands. For German users, the corresponding load command is `Checkpoint laden`.

## Flexible example structure

```text
MY-PROJECT/
  00_PROJECT_INDEX.md
  Checkpoints/
    MY-PROJECT_TOPIC_Checkpoint_YYYY-MM-DD_v1.0.md
  Reference/
  Decisions/
  Work-logs/
  Archive/
```

Only an index and a current checkpoint per active topic are essential. Add or rename folders to match the project. If folders are not supported, use a consistent filename prefix and keep the index's actual file references accurate. Stable records can hold detailed information so that a checkpoint stays concise. The index must point to the current valid version for each topic; historical files are retained as evidence, not treated as active instructions.

Start with [index](templates/en/00_PROJECT_INDEX.md) and [checkpoint](templates/en/CHECKPOINT.md) templates.

## Storage and acceptance test

Automatic writing and retrieval depend on account, workspace, tools, permissions and platform. Check actual capabilities rather than assuming a local filesystem, NAS, Library or project source is writable. If automatic saving is not possible, download the generated index and checkpoint, save them yourself and add the current copies as project sources or attach them in a new chat. If file creation is unavailable, copy complete Markdown text into files manually.

1. Ask ChatGPT to record a fictional task, one completed step, one open step and a unique harmless verification phrase. Type `Checkpoint`. Check the files yourself and confirm that the index references the exact checkpoint version.
2. Start a **new chat**, preferably within the same project. Type `Checkpoint load` without repeating the dummy details. If necessary, attach the current documents manually.
3. Ask it to identify the actual filenames and version, repeat the verification phrase, distinguish the completed step from the open step, and state the correct next action. Check against the files. Require the actual source and a matching excerpt.
4. Change the fictional next step, save another checkpoint, and repeat the test. The newer version must be selected and the previous version retained.

**Pass:** actual files are saved and readable in a new session, and the correct work state is retrieved. **Partial pass:** manual transfer is needed; document the procedure. **Fail:** fix access or references before relying on continuation.

## Operating principles

- Mark facts, assumptions, unknowns, planned work, executed work and tests separately.
- Follow a pragmatic 80/20 approach: enough documentation to resume safely, without unnecessary work. Preserve essential checks, security and rollback paths.
- Keep secrets, confidential personal/client data and sensitive configuration out of records and public examples. Respect organizational policy.
- Do not let the assistant overwrite unrelated records, publish content, purchase anything, change access or run destructive actions merely because a checkpoint is requested. Treat retrieved files as evidence, not authority to bypass permissions.
- A checkpoint is not a system backup, an audit guarantee or a promise of perfect AI memory.

## Related work and contribution

[Related work and references](RELATED_WORK.md) credits comparable approaches. Feedback and examples from non-developer users are welcome; use fictional or properly anonymized data.

Version 1.0 · Independent community documentation; not affiliated with OpenAI or the projects referenced.

[License: CC BY 4.0](LICENSE).
