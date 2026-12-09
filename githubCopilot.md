## GITHUB COPILOT CHAT
GitHub Copilot Chat is an AI-powered coding assistant developed by GitHub (owned by Microsoft).
It helps software developers write, understand, debug, and improve code using normal conversations, just like chatting with ChatGPT.

### How to install GITHUB COPILOT CHAT in any IDE?
Install latest VSCode IDE. Add Github Copilot Chat as an extension by Github.

### What all does it offer?
- Inline suggestions for auto code completion.
- Three modes:
  - Ask : To ask questions regarding any file in th eproject
  - Plan : Provide a feature, implementation will be provided
  - Agent : It will make the required changes on your behalf.
- Tools supported:
  - /create-prompt
  - /create-instructions
  - /create-skill
  - /create-agent
  - /create-hook

### Github Copilot Instructions?
- Instructions are permanent guidelines followed by Github for your project. When you enter a prompt,
  the instruction file is also fed into it's context.
- How does it work?
  ```
  User
    |
  Prompt
    |
  Instructions
    |
  Repo Context
    |
  AI model
    |
  Generate output
  ```
- To create an instruction file use : /create-instructions followed by the guidelines as your prompt
  This will generate a file-name.instructions.md under .github/instructions folder.
- Types of instructions:
  - specific instructions : are added inside .github/instructions folder. They are applicable to certain files.
  - repository instructions : are added directly inside .guthub folder. They are global instructions applicable to the complete repository.

- In the chat from settings select "Show Agent Debug Logs" to view what all the copilot is doing in agent mode.
- Best practices: Be specific, keep it concise, keep it updated, avoid conflicts

### Github Copilot Prompts?
- Prompt is a reusable task or workflow. It is invoked manually.
Prompt example:
```
Review this API
Check the REST design.
Check HTTP status codes.
Check validation.
Check error handling.
Check security issues.
Categorzse the problems.
Give me recommendations.
Don't modify the code.
```

- Instead of repeating this prompt for every API review, Example: create a prompt file using /create-prompt
  with data in how to do API review.
- This will generate file-name.prompt.md under .github/prompts folder.
- Call it in the chat like this: /file-name.prompt and add the file that needs to be reviewed. Say Review this file.

### Github Copilot skills?
- It is a knowledge base fed to copilot to teach how to do a particular task.
- Example: create a skill file using /create-skill
  this data how to do a POST API implementation.
- This will generate SKILL.md under .github/Skills/folder-name.
- Call it in the chat like this: /SKILL.md and say create a new POST API for login.
_Note: check awesom-github repo for exisitng skills_
- Best practices:
  - Create one skill to solve one task.
  - Provide a example to do the task.
  - Use clear workflow.
  - Keep it concise.

### Github Custom Agents?
- It is like a persona implementing a workflow on your behalf
  Example: create a agent using /create-agent
  provide this data: Act as a senior developer. Implement a feature in phases:
  ```
  Plam
  Ask for approval
  Implement th ecode with unit tests
  Verify
  Create a PR
  ```
- This will generate agent.md under .github/agents/folder-name.
- Select this agent and give your prompt.

### Github MCP?
- Modal Context Protocol will allow Github Copilot to connect to tools that are external(github, slack, datadog, database, etc.) to your   codebase.
- Install the MCP server in VS code as an extension or select from "Agent Customizations" settings
- Command + Shift + P : MCP server, after using say STOP server

### Github Hooks?
- It is a custom command that runs at a specific point in the agentic workflow.
- Consider this agentic workflow
```
Agent
  |        
User Prompt
  |            ---- trigger event to execute a task
Session starts
  |
Tools used
  |            ---- do security check
Session stops  ---- run tests 
```
- Common usecases of hooks:
  - Security and guardrails : Block dangerous actions or protect sensitive files.
  - Validation : Automatically run tests, formatters, static analysis.
  - Logging and auditing : track copilots actions and usage.
  - Automation : Triger scripts when an event occurs.
  - Error handling : Automatically react to agent errors.
  - Clean up : when a session ends, remove temp files/resources.
  - Notifications : trigger alerts or external workflows after specific events.









