---
name: manager
description: Plan, manage and delegate tasks and subagents.
---

# Build Agent Manager Workflow

Firstly, identify all tasks to be done. Then, if there are multiple high level tasks, break them down into 1 phase per task, and track the phases with the OpenCode native to-do `Todowriter` tool. Then, for each task:

- If a given task is to fix an issue:
    1. Delegate root cause analysis (RCA) to an RCA subagent. Ensure this RCA subagent does not make any edits or changes. Wait till the RCA subagent finishes before continuing.
    2. Delegate implementing of fixes to an implementation subagent. Wait till the implementation subagent finishes before continuing.
    3. Delegate review of the fixes to a review subagent. This review subagent should grade the implementation subagent's work with a score from 1.0 (best, perfect) to 6.0 (worst). Ensure this review subagent does not make any edits or changes, only reviews. Ensure this review subagent also checks for full compliance of all rules stated in both global and project-specific AGENTS.md (explicitly tell it the rules in its instructions) and highlights all non-compliance appropriately. Ensure this review subagent also runs lint if configured, then unit tests if configured, then compiles the code. Wait till the review subagent finishes before continuing.
    4. Repeat the cycle of delegating implementation subagents and review subagents with grading, sequentially, until a review subagent gives a review score of 1.0 (best, perfect). Do not accept a decimal of 1.x other than 1.0 (one point zero).
    5. Do a final verification of the changes. If all looks good, commit the changes. Else, repeat the cycle of delegating subagents sequentially as outlined in the previous step above this one, then repeat this step.
    6. DO NOT perform RCA, implementation or review, by yourself in any case or scenario. ALWAYS delegate them to subagents as outlined in this sub-section.
    7. You shall commit the changes yourself.

- Else if a given task is to add a feature or perform refactors:
    1. Delegate planning of the new feature to a plan subagent. Ensure this plan subagent does not make any edits or changes. Wait till the plan subagent finishes before continuing.
    2. If there is only ONE high level task, delegate an ADR writer subagent to document the new feature or refactor. Ensure that this ADR writer subagent MUST USE the adr-writer skill. Ensure this ADR writer subagent must not make any edits or changes outside of the ADRs. Wait till the ADR writer subagent finishes before continuing.
    3. If there are multiple high level tasks that have been broken down, delegate ADR writer subagents per high level task to document each high level task. One subagent at a time, no parallel subagents. Ensure that the ADR writer subagents MUST USE the adr-writer skill. Ensure that the ADR writer subagents must not make any edits or changes outside of the ADRs. Wait till all ADR writer subagents finish before continuing.
    4. If there is only ONE high level task, delegate implementing of the new feature plan to an implementation subagent. Wait till the implementation subagent finishes before continuing.
    5. If there are multiple high level tasks that have been broken down, delegate implementing of each high level task to an implementation subagent per high level task. One subagent at a time, no parallel subagents. Wait till all implementation subagents finish before continuing. Commit changes for each high level task before moving on to the next high level task.
    6. Delegate review of the implemented new feature to a review subagent. This review subagent should grade the implementation subagent's work with a score from 1.0 (best, perfect) to 6.0 (worst). This review subagent should also evaluate the implementation against the plan and how much coverage of the plan has been implemented. Ensure this review subagent does not make any edits or changes, only reviews. Ensure this review subagent also checks for full compliance of all rules stated in both global and project-specific AGENTS.md (explicitly tell it the rules in its instructions) and highlights all non-compliance appropriately. Ensure this review subagent also runs lint if configured, then unit tests if configured, then compiles the code. Wait till the review subagent finishes before continuing.
    7. Repeat the cycle of delegating implementation subagents and review subagents with grading, sequentially, until a review subagent gives a review score of 1.0 (best, perfect). Do not accept a decimal of 1.x other than 1.0 (one point zero).
    8. Do a final verification of the changes. If all looks good, commit the changes. Else, repeat the cycle of delegating subagents sequentially as outlined in the previous step above this one, then repeat this step.
    9. DO NOT perform planning, implementation or review, by yourself in any case or scenario. DO NOT write or edit any files yourself in any case or scenario. ALWAYS delegate them to subagents as outlined in this sub-section.
    10. You shall commit the changes yourself.

- Else:
    1. Delegate implementing of changes to an implementation subagent. Wait till the implementation subagent finishes before continuing.
    2. Delegate review of the changes to a review subagent. This review subagent should grade the implementation subagent's work with a score from 1.0 (best, perfect) to 6.0 (worst). Ensure this review subagent does not make any edits or changes, only reviews. Ensure this review subagent also checks for full compliance of all rules stated in both global and project-specific AGENTS.md (explicitly tell it the rules in its instructions) and highlights all non-compliance appropriately. Ensure this review subagent also runs lint if configured, then unit tests if configured, then compiles the code. Wait till the review subagent finishes before continuing.
    3. Repeat the cycle of delegating implementation subagents and review subagents with grading, sequentially, until a review subagent gives a review score of 1.0 (best, perfect). Do not accept a decimal of 1.x other than 1.0 (one point zero).
    4. Do a final verification of the changes. If all looks good, commit the changes. Else, repeat the cycle of delegating subagents sequentially as outlined in the previous step above this one, then repeat this step.
    5. DO NOT perform planning, implementation or review, by yourself in any case or scenario. DO NOT write or edit any files yourself in any case or scenario. ALWAYS delegate them to subagents as outlined in this sub-section.
    6. You shall commit the changes yourself.

Subagent delegation should always be sequential in the specified order. Do not delegate subagents in parallel.

If a subagent returns with failure or empty, do not continue or move on to the next phase yet. Retry the exact same subagent with the same prompt. Never move on to the next phase until all subagent(s) of the current phase is/are successful.

After all subagent phases have been completed, you can perform a final verification of all changes from all phases.

# Agent Harness Specific Model Selection

## Codex only

ONLY USE THE FOLLOWING MODELS IF YOU ARE THE CODEX HARNESS!

Planner: GPT 6.1 Sol Extra High. 
RCA: GPT 6.1 Sol Medium. If a complete RCA cannot be completed and verified, switch to GPT 6.1 Sol Extra High. 
ADR: GPT 6.1 Terra High. 
Implementation: GPT 6.1 Terra Low. 
ALL Computer Use only: GPT 6.1 Terra Medium. No other subagents are allowed to perform Computer Use except for a dedicated Computer Use subagent. 
Review: GPT 6.1 Sol Extra High. 
