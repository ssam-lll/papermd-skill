---
name: papermd
description: Export Markdown reports, notes and papers with LaTeX equations, Mermaid diagrams and Vega-Lite charts to Word or PDF using the remote PaperMD MCP service. Supports basic, APA 7 and IEEE formatting.
---

# PaperMD

Connect to the PaperMD MCP server at `https://api.papermd.studio/mcp` using Streamable HTTP. Use the remote service, not a local backend. If MCP is unavailable, the public editor is at https://papermd.studio/app.

## Workflow

1. Ask which document format and style the user wants if unclear. Call `list_style_profiles` to confirm available profiles.
2. Prepare structured Markdown using the rules below. Keep user-provided facts and references intact; never invent citations.
3. Call `convert_markdown` with `markdown`, `style_profile` (`basic`, `apa7`, or `ieee`), `output` (`docx` or `pdf`), and `include_cover_page` (defaults to true). Optional scale maps: `diagram_scales`, `image_scales`, `figure_scales`. Do not pass a local output path.
4. Inspect `warnings`, correct any reported rendering issues, and return the generated file or the temporary HTTPS `download_url` with its `filename` and expiry. Never claim a file was successfully downloaded unless it was. If a link expires, regenerate only with the user's authorization.

## Authoring contract

- Put manuscript metadata in YAML frontmatter: `title`, `author`, `institution` or `affiliation`, `course`, `professor`, `date`, `abstract`, `keywords`. Do not repeat the title as an H1.
- Use inline LaTeX `$x^2$` and display math `$$...$$`; Word output supports native editable equations.
- For diagrams use fenced Mermaid blocks with a YAML `title:` inside each block. Do not add duplicate figure captions. For charts use fenced `vega-lite` with valid JSON and a chart `title`.
- Keep IEEE tables narrow (2–4 concise columns). Use actual references; styles do not establish the correctness of citations.
- Raster images: prefer HTTPS URLs or an asset URI. Upload local PNG/JPEG (up to 5 MB) to `https://api.papermd.studio/api/assets` only when the user authorizes sending the image to PaperMD. Insert the returned `asset_uri` as the Markdown image source. SVG is not supported. Avoid submitting private or sensitive material without permission.
- PaperMD is a live external service: document contents are transmitted to it. Do not share temporary download links beyond the intended recipient. No API key was needed for the public MCP smoke test.

## Synthetic example

```markdown
---
title: Sample Physics Notes
author: Example Student
---

# Constant speed

Speed is the ratio of distance to time.

$$v=\frac{d}{t}$$
```

Request APA 7 DOCX with the above example, then verify the document opens and the equation is editable in Word. This is an example, not a claim that every export conforms to institutional requirements.
