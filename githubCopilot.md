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

### Github copilot Instructions ?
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


  

