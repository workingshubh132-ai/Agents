---
description: Run the full Idea → Hook → Script → Content pipeline for a topic
---

Run the four-stage content pipeline for this topic/niche: $ARGUMENTS

1. Call the **idea-agent** subagent with the topic to get 5-8 video ideas, and note its top pick.
2. Call the **hook-agent** subagent with that top idea to get 5 ranked hook options, and note the best hook.
3. Call the **script-agent** subagent with the idea + chosen hook to get a full timed script.
4. Call the **content-agent** subagent with the finished script to get the caption, hashtags, cover text, and posting notes.

Present the final result as one document with four clearly labeled sections (Idea, Hook, Script, Content Package) so it reads like a single ready-to-shoot brief.
