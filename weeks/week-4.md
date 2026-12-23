# Week 4: MCP

**Branch:** `week-4-mcp` · **Learning outcomes:** LO3

**From the handout:** One-tool MCP server that connects the app to its own data.

## For this project

- One tool, `find_lesson`: give it a lesson id, a step id, or words to search for ("Charleston"); it returns the matching lessons or steps from `data/lessons/`.
- The script writer uses it to fetch a step (and its neighbours, for context) instead of being handed the text.
- Later, in Week 7, the spoken questions use the same tool to answer from the lessons.

## Done when

- [ ] The MCP server runs, and Claude can call `find_lesson`
- [ ] The app gets lesson text through the tool
