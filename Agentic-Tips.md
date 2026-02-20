## 10 Tips from the Claude Code Team

𝟭. 𝗗𝗼 𝗺𝗼𝗿𝗲 𝗶𝗻 𝗽𝗮𝗿𝗮𝗹𝗹𝗲𝗹

Spin up 3-5 git worktrees, each running its own Claude session. The single biggest productivity unlock from the team.

𝟮. 𝗦𝘁𝗮𝗿𝘁 𝗲𝘃𝗲𝗿𝘆 𝗰𝗼𝗺𝗽𝗹𝗲𝘅 𝘁𝗮𝘀𝗸 𝗶𝗻 𝗽𝗹𝗮𝗻 𝗺𝗼𝗱𝗲

Pour energy into the plan so Claude can one-shot the implementation. When something goes sideways, re-plan. Don't keep pushing.

𝟯. 𝗜𝗻𝘃𝗲𝘀𝘁 𝗶𝗻 𝘆𝗼𝘂𝗿 𝗖𝗟𝗔𝗨𝗗𝗘.𝗺𝗱

After every correction, say "Update your CLAUDE. md so you don't make that mistake again." Ruthlessly edit it over time until Claude's mistake rate drops.

𝟰. 𝗧𝘂𝗿𝗻 𝗿𝗲𝗽𝗲𝗮𝘁𝗲𝗱 𝘄𝗼𝗿𝗸𝗳𝗹𝗼𝘄𝘀 𝗶𝗻𝘁𝗼 𝘀𝗸𝗶𝗹𝗹𝘀

If you do something more than once a day, make it a skill or slash command. Commit them to git and reuse across projects.

𝟱. 𝗟𝗲𝘁 𝗖𝗹𝗮𝘂𝗱𝗲 𝗳𝗶𝘅 𝗯𝘂𝗴𝘀 𝗯𝘆 𝗶𝘁𝘀𝗲𝗹𝗳

Paste a bug thread and say "fix." Say "Go fix the failing CI tests." Point it at Docker logs. Don't micromanage how.

𝟲. 𝗟𝗲𝘃𝗲𝗹 𝘂𝗽 𝘆𝗼𝘂𝗿 𝗽𝗿𝗼𝗺𝗽𝘁𝗶𝗻𝗴

Say "Grill me on these changes." Say "Prove to me this works." After a mediocre fix, say "Scrap this and implement the elegant solution." Write detailed specs. Reduce ambiguity.

𝟳. 𝗢𝗽𝘁𝗶𝗺𝗶𝘇𝗲 𝘆𝗼𝘂𝗿 𝘁𝗲𝗿𝗺𝗶𝗻𝗮𝗹 𝘀𝗲𝘁𝘂𝗽

Try Ghostty. Use /statusline to show context usage and git branch. Use voice dictation. You speak 3x faster than you type.

𝟴. 𝗨𝘀𝗲 𝘀𝘂𝗯𝗮𝗴𝗲𝗻𝘁𝘀

Append "use subagents" to any request where you want more compute on a problem. Offload tasks to keep your main context window clean.

𝟵. 𝗨𝘀𝗲 𝗖𝗹𝗮𝘂𝗱𝗲 𝗳𝗼𝗿 𝗱𝗮𝘁𝗮 𝗮𝗻𝗱 𝗮𝗻𝗮𝗹𝘆𝘁𝗶𝗰𝘀

Use the bq CLI to pull and analyze metrics on the fly. The team has a BigQuery skill in the codebase. Boris hasn't written SQL in 6+ months.

𝟭𝟬. 𝗟𝗲𝗮𝗿𝗻 𝘄𝗶𝘁𝗵 𝗖𝗹𝗮𝘂𝗱𝗲

Enable "Learning" output style to understand the why behind changes. Ask Claude to generate HTML presentations or ASCII diagrams of unfamiliar code.

https://x.com/bcherny/status/2017742741636321619

https://www.linkedin.com/posts/alexbarady_the-claude-code-team-ships-faster-than-anyone-activity-7428045279842545664-3gu-/

### MLOps Community Lunch and Learn Notes
- https://claude.ai/public/artifacts/f8ff4f9c-addf-401e-ad06-90e07166f3b4
- https://claude.ai/public/artifacts/76b32a4a-e0cd-4a1c-9c33-f716643bbdde
- https://code.claude.com/docs/en/discover-plugins
- https://code.claude.com/docs/en/memory
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- https://developers.openai.com/api/docs/guides/prompt-optimizer/
- https://github.com/chopratejas/headroom
- https://github.com/obra/superpowers/tree/main/skills/brainstorming
- https://github.com/anthropics/skills/tree/main/skills/skill-creator
- https://x.com/trq212/status/2017024445244924382
    - /plugin marketplace update claude-plugins-official
    - /plugin install playground@claude-plugins-official
- https://arxiv.org/pdf/2602.11988
- https://medium.com/@bluudit/playwright-mcp-comprehensive-guide-to-ai-powered-browser-automation-in-2025-712c9fd6cffa
- https://blog.whiteprompt.com/the-claude-code-playbook-5-tips-worth-1000s-in-productivity-22489d67dd89
- https://www.reddit.com/r/ClaudeAI/comments/1qgccgs/25_claude_code_tips_from_11_months_of_intense_use/
- I kinda do something similar by asking, "what did you learn?" at the end of the session and have it update the AGENTS.md

## Anaconda Prompting 101 Tips by Bryan Tucker

### The CARE Framework for Effective Prompts
- Clear instruction: What do you want the AI to do?
- Additional context: What background information is needed?
- Response format: How should the information be presented?
- Examples or constraints: What examples or limitations are needed?

### Prompt Components Checklist
[ ] Instruction: Clear directive stating what you want

[ ] Context: Background information the AI needs

[ ] Audience: Who the response is intended for

[ ] Format: Structure/presentation of response

[ ] Tone: Voice and style (professional, friendly, etc.)

[ ] Length: Word/paragraph count constraints

[ ] Examples: Sample outputs for guidance (when needed)

### Common Formatting Techniques

#### Role Assignment

Act as a [role] who is [description].

#### Delimiters

Summarize the text between triple quotes:

#### Structured Template

  TASK: [Task description]

  CONTEXT: [Background information]

  FORMAT: [Desired output format]

  TONE: [Appropriate tone]

  AUDIENCE: [Target audience]

### Before/After Examples

"Write content about our product."

"Write a 300-word blog post about our inventory management software, highlighting its three main benefits for retail businesses. Use a conversational tone with short paragraphs."

"Summarize this document."

"Summarize this quarterly report in 5 bullet points, focusing on financial results and future projections. Include key statistics."

"Fix this email."

"Edit this customer service email for clarity, professionalism, and a supportive tone. Fix any grammatical errors while maintaining the original message."