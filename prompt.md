# IMPLEMENTATION PROMPT: Autonomous Mobile AI Testing Integration

You are working inside my existing multi-agent QA automation orchestrator.

Your task is to implement the first working version of autonomous mobile exploratory testing using the architecture documented in AGENTS.md and skills/mobile-exploration/SKILL.md.

## Reference project

https://github.com/pierridotite/mobile-agent-testers

Study its implementation and reuse suitable concepts, tools and agent interaction mechanisms. Do not blindly copy its GitHub Actions infrastructure.

## Primary objective

Build an integration that allows my orchestrator to launch multiple independent AI agents that explore mobile applications concurrently using Sauce Labs virtual and real devices.

My existing Java, Appium, TestNG, Jenkins and Sauce Labs automation must continue working without disruption.

## Step 1: Understand before coding

Inspect:
- Existing orchestrator architecture.
- Existing agent execution mechanisms.
- Existing model API integrations.
- Existing Appium implementation.
- Sauce Labs authentication and configuration.
- Existing logging and reporting.
- Existing test execution workflows.

Follow the existing coding conventions and reuse existing components.

Do not introduce unnecessary frameworks or duplicate functionality.

## Step 2: Build the Sauce Labs integration

Create a reusable Sauce Labs device adapter.

It must:
- Authenticate using environment variables.
- Create independent Appium sessions.
- Support Android virtual devices.
- Support available iOS virtual devices.
- Support real Android and iOS devices.
- Install and launch applications.
- Capture screenshots.
- Read accessibility information where supported.
- Execute taps, swipes, scrolling and text entry.
- Retrieve session information.
- Close sessions reliably.

Do not assume that Sauce Labs supports every ADB command or local simulator operation.

Check the actual capabilities available for each device type.

## Step 3: Implement the autonomous exploration agent

The agent should receive an instruction such as:

"Explore the card application journey. Identify broken navigation, inaccessible controls, unexpected application behaviour, visual defects and opportunities for missing test coverage."

It must:
1. Observe the current application screen.
2. Interpret screenshots and accessibility information.
3. Decide the next action.
4. Execute the action through the device adapter.
5. Observe the result.
6. Maintain exploration context.
7. Identify unexpected behaviour.
8. Capture supporting evidence.
9. Generate a structured report.

Use the existing model provider integration where possible.

Keep model configuration independent of device configuration.

## Step 4: Implement concurrent execution

Build an agent scheduler.

Initial configuration:
- Maximum concurrent agents: 2.
- One device session per agent.
- Independent model context per agent.
- Independent exploration instructions.
- Independent execution IDs.
- Independent cost budgets.

Both agents must be capable of exploring the same application simultaneously without sharing device state.

Implement concurrency using the existing orchestrator's execution mechanism.

## Step 5: Implement cost management

Create a cost manager that records:

- Input tokens.
- Output tokens.
- Model name.
- Model API cost.
- Number of model calls.
- Screenshots processed.
- Execution duration.
- Cost per discovered finding.

Initial limits:
- $0.50 per agent.
- $1.00 global budget per experiment.
- 15-minute execution timeout.
- Maximum one recovery attempt.

Use actual provider usage metadata where available.

Do not invent token consumption or assume GitHub Copilot subscriptions provide runtime API credits.

Enforce hard spending limits independently of agent instructions.

## Step 6: Implement watchdog and recovery

Detect:
- Repeated identical screenshots.
- Repeated actions.
- Navigation loops.
- Application crashes.
- Unresponsive screens.
- Device disconnections.
- API failures.
- Budget exhaustion.
- Execution timeouts.

When an agent gets stuck:
1. Detect lack of progress.
2. Attempt one recovery instruction.
3. If unsuccessful, terminate the agent.
4. Preserve screenshots and interaction history.
5. Terminate its Sauce Labs session.
6. Record why it stopped.

Never allow an agent to run indefinitely.

## Step 7: Implement findings collection

Each finding should contain:

{
  "finding_id": "unique-id",
  "execution_id": "execution-id",
  "application_version": "version",
  "platform": "android",
  "device": "device-name",
  "agent_persona": "standard-user",
  "title": "Unexpected navigation behaviour",
  "description": "Detailed observation",
  "severity": "medium",
  "confidence": 0.85,
  "reproduction_steps": [],
  "screenshots": [],
  "appium_session_id": "session-id",
  "model_usage": {
    "input_tokens": 0,
    "output_tokens": 0,
    "estimated_cost_usd": 0
  },
  "termination_reason": null
}

Use the existing project's serialization and reporting conventions.

## Step 8: Integrate with existing QA workflow

After exploration:

1. Send findings to the analysis agent.
2. Correlate findings with developer stories.
3. Deduplicate similar issues.
4. Validate evidence.
5. Identify missing BDD scenarios.
6. Generate candidate Java/Appium/TestNG tests.
7. Execute approved tests through the existing regression pipeline.

Do not automatically create Jira defects or merge code without the existing approval process.

## Step 9: Build the first working demonstration

Use a publicly available Android test application.

Demonstrate:
- Two concurrent agents.
- Two separate Sauce Labs sessions.
- Independent exploration.
- Screenshot capture.
- Structured findings.
- Cost tracking.
- Watchdog monitoring.
- Session cleanup.

If Sauce Labs credentials or device entitlements are unavailable, implement the adapter with mocked tests and clearly document what remains unverified. Never claim a live integration succeeded without actually running it.

## Step 10: Testing and documentation

Write:
- Unit tests.
- Adapter integration tests.
- Scheduler concurrency tests.
- Budget enforcement tests.
- Watchdog failure tests.
- Session cleanup tests.

Document:
- Environment variables.
- Sauce Labs configuration.
- Model provider configuration.
- How to launch exploration.
- How to inspect results.
- How to change budgets and concurrency.

## Execution instructions

Work incrementally.

First inspect the repository and report the implementation plan.

Then implement the smallest end-to-end working slice.

Do not rewrite the orchestrator.

Do not stop after generating documentation.

Do not implement placeholder functionality that appears operational.

Run tests after each major component.

At completion, provide:
1. Files created or modified.
2. Architecture changes.
3. Working features.
4. Test execution results.
5. Commands to launch the experiment.
6. Remaining limitations.
7. Actual model cost, if measured.

Start now.