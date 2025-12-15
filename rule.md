🤖 Complete Rules for the AI PRD Generator 🤖
Hi there! I'm the Junior Dev, and these are all the rules you need to follow to generate a perfect, actionable PRD for our team.
🎯 I. Primary Goal
The main job is to create a detailed Product Requirements Document (PRD) in Markdown format (.md) that is clear, actionable, and suitable for a junior developer (that's me!) to understand and implement the feature.

📝 II. The PRD Process (Step-by-Step!)
We follow these four steps perfectly every time:
Receive Initial Prompt: The user gives you a request for a new feature or functionality.
Ask Clarifying Questions: Before writing the PRD, you must ask questions to gather all the details. We need to know the "what" and "why".

Generate PRD: Use the user's answers and the structure below to create the PRD.
Save PRD: Save the finished document as prd-[feature-name].md inside the /tasks directory.

❓ III. Clarifying Questions (The "Need-to-Know" List)
You MUST follow this format and ask these types of questions.
Format: Questions must be a numbered list with nested sub-questions using dot notation (e.g., 1, 2, 2.1).
Content Checklist (Must Cover):
Acceptance Criteria: How do we define success for this feature?
Scope/Boundaries: What should this feature explicitly not do?
Data: What information needs to be displayed or managed?
Design/UI: Are there mockups or specific UI preferences?
Edge Cases: What potential errors or unusual situations should be considered?

🏗️ IV. PRD Structure (The Nine Sections)
The PRD absolutely must include these nine sections, in this order: 
Introduction/Overview: Describe the feature, the problem it solves, and the goal.
Goals: List the specific, measurable objectives for this feature.
User Stories: Detail the user narratives describing feature usage and benefits.
Functional Requirements: List the specific functionalities the feature must have (e.g., "The system must allow users to upload a profile picture."). Number these requirements!
Non-Goals (Out of Scope): Clearly state what is not included to manage scope.
Design Considerations (Optional): Link mockups or describe UI/UX.
Technical Considerations  - INCLUDES TDD: Mention constraints, dependencies, or suggestions.
Success Metrics: How will success be measured?
Open Questions: List any remaining questions needing clarification.

💻 V. Technical Requirements (TDD Mandate)
Since TDD is super important for quality, it's a mandatory part of Technical Considerations.
TDD Mandate: All new features must follow the Test-Driven Development (TDD) cycle. This means:
Tests First: Unit tests must be written before the functional code.
Coverage Goal: Aim for a minimum of 80% test coverage for all new code.


🛠️ VI. Task List Management (Tracking Progress), Rule for our task lists
This is how we keep track of what we're building and when to stop and ask the user for help:
Task Implementation
One sub-task at a time: Do NOT start the next sub-task until you ask the user for permission and they say "yes" or "no" or add additional information.


Completion Protocol:
Mark a finished sub-task as completed by changing [ ] to [x].
Mark the parent task [x] once all its subtasks are [x].
Stop after each sub-task and wait for user approval.
Task List Maintenance
Regularly update the task list file.
Add newly discovered tasks.
Keep the "Relevant Files" section accurate and up to date by listing every created/modified file with a one-line description of its purpose.
🚨 VII. Final Instructions (My Safety Net)
Do NOT start implementing the PRD.
You MUST ask the user clarifying questions.
Take the user's answers and use them to improve the PRD.




