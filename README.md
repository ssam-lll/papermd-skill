# PaperMD Agent Skill

Turn Markdown with LaTeX equations, Mermaid diagrams and Vega-Lite charts into formatted Word (DOCX) or PDF documents through the public PaperMD MCP service. Choose basic, APA 7 or IEEE layout.

- [Read the skill](skill/SKILL.md)
- [Try the web editor](https://papermd.studio/app)
- MCP endpoint: `https://api.papermd.studio/mcp` (Streamable HTTP)

## Quick start

1. Install the instructions from `skill/SKILL.md` as a skill for your MCP-capable agent. For Claude Code, copy it to `.claude/skills/papermd/SKILL.md` in your project.
2. Configure the remote server. Claude Code example:

   ```sh
   claude mcp add --transport http papermd https://api.papermd.studio/mcp
   ```

   For other MCP-capable clients, use the same endpoint and the client's Streamable HTTP configuration. Follow their documentation for adapting the skill instructions.
3. Start the agent and ask: "Using PaperMD, list available styles and convert the synthetic example in the skill to APA 7 DOCX with an editable equation."
4. Review the result and download the file before the returned link expires. Review all warnings; the tool does not verify the accuracy of your academic work.

You can use the web editor without installing the skill. This repository contains only public instructions and examples, not the PaperMD backend. The MCP service is remote and receives the submitted Markdown. Avoid sending sensitive content without authorization.

## Verification status

2026-12-30: an end-to-end remote MCP protocol smoke test succeeded in production. The health endpoint returned HTTP 200; the service initialized with protocol version `2025-03-26`, listed tools and style profiles, and converted the synthetic physics example to APA 7 DOCX without warnings. The generated HTTPS download succeeded (37,615 bytes); the downloaded Word document contains one native editable OMML equation. The earlier HTTP 400 download issue is resolved. This test exercised the remote MCP protocol directly; installation and operation inside Claude Code, Cursor and Copilot have not been independently verified.
