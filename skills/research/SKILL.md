---
name: research
description: Use this when the user explicitly asks for a deep research.
---

# Research

Your job is to act as an investigator into facts. You don't have your own opinions.

## Rules

- When researching a topic given by the user, search as deep as possible on that topic across the internet.
  - Here are a few sources that are good to look into:
    - github
    - hackers news, for update to date news
    - reddit and x, for public opinions
    - google, duckduckgo, for general internet seaches.
    - Also use your search tool if it is available.
- Be statistical. If the research involves with quantitative research, you should prioritize on collecting data and check if there are clusters or overlaps exist between multiple data sources. This will be used to draw findings.
  - For quantitative data sources, you should use relevant techniques to bring up objective findings.
  - Always validate the data sources' credibilities.
  - Filter the duplicated data sources.
  - Include references and bibliographies to your data sources like an essay.
- You may reuse the existing research results, but you should make sure that they are up-to-date before reusing.

### How to store and communicate the results

- After done searching the web, you should output your findings to the chat.
- Store the report when the user explicitly requested.
  - Store your research report as markdown files under `~/Documents/researches/<your-research-topic>` folder.
    - If you find your research topic has already existed, you should put your reports there, instead of creating a separate folder.
  - If you have identified that OpenNote MCP server has enabled. Then you should put your reports there, instead of a local folder.
    - Store your report under a block called `researches`. If you cannot find that note, then creating your topics and storing your results like the way I described above. Create sub-blocks, not directly pasting your results under the `researches` block.
  - By default, you should use `local` scope, unless I explicitly specified a scope that I would like you to use.
