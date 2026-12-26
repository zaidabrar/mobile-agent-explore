---
name: mobile-exploration
description: Launch and manage autonomous AI-driven mobile application exploration using Appium-compatible Sauce Labs sessions. Use when discovering mobile defects, exploring application journeys, validating UI behaviour or generating new test scenarios.
---

# Mobile Exploration Skill

## Purpose

Enable the orchestrator to delegate exploratory mobile testing to independent AI agents.

## When to invoke

Invoke this skill when:
- A developer story introduces a new mobile feature.
- A new application build is available.
- Existing regression coverage is insufficient.
- Exploratory testing is requested.
- A defect requires independent reproduction.
- New test scenarios need to be discovered.

## Execution process

1. Receive the application build and exploration brief.
2. Identify the target platform.
3. Select appropriate device configurations.
4. Allocate an individual model session and device to each agent.
5. Apply execution and cost limits.
6. Launch agents concurrently within available capacity.
7. Monitor agent progress.
8. Detect loops and stalled sessions.
9. Stop agents exceeding their limits.
10. Collect screenshots, interaction traces and findings.
11. Deduplicate and validate findings.
12. Send confirmed discoveries to the existing test-generation workflow.
13. Terminate all device sessions.

## Device execution

Use the Sauce Labs adapter for supported virtual and physical devices.

Use Appium-compatible interfaces where available.

Do not assume every local ADB or simulator command works on Sauce Labs.

## Agent isolation

Each agent must have:
- Its own execution ID.
- Its own device session.
- Its own exploration instructions.
- Its own model conversation.
- Its own budget.
- Its own execution timeout.

## Cost management

Track:
- Input tokens.
- Output tokens.
- Model name.
- API cost.
- Number of reasoning turns.
- Screenshots processed.
- Execution duration.

Enforce both per-agent and global limits.

## Failure recovery

When an agent stops making progress:
1. Detect repeated screen states.
2. Attempt a limited recovery.
3. Preserve existing evidence.
4. Terminate if recovery fails.
5. Record the termination reason.

## Output

Produce structured findings containing reproduction steps, device information, screenshots, confidence, severity and cost metadata.

Never automatically convert unverified exploratory observations into production regression tests.