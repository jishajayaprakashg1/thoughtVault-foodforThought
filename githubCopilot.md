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

### Github copilot Instructions?
- Instructions are permanent guidelines followed by Github for your project. When you enter a prompt,
  the instruction file is also fed into it's context.
- How does it work?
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
- To create an instruction file use : /create-instructions followed by the guidelines as your prompt
  This will generate a file-name.instructions.md under .github/instructions folder.
- Types of instructions:
  - specific instructions : are added inside .github/instructions folder. They are applicable to certain files.
  - repository instructions : are added directly inside .guthub folder. They are global instructions applicable to the complete repository.

- In the chat from settings select "Show Agent Debug Logs" to view what all the copilot is doing in agent mode.
- Best practices: Be specific, keep it concise, keep it updated, avoid conflicts

### Github copilot Prompts?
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

- Instead of repeating this prompt for every API review, create a prompt file using /create-prompt
  this will be called during API review only.
- This will generate file-name.prompt.md under  .github/prompt folder.
- Call it in the chat like this: /file-name.prompt and add the file that needs to be reviewed.



