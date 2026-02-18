---
name: conversation-summarizer
description: Automatically track conversation message count and summarize context every 5 messages to manage memory efficiently. Use when you need to maintain conversation context while preventing context window bloat in long conversations.
---

# Conversation Summarizer

This skill helps manage conversation context by automatically summarizing the conversation every 5 messages and replacing the old context with a concise summary.

## How It Works

1. **Track message count**: Keep a counter of how many messages have been exchanged in the current conversation session
2. **Summarize at threshold**: When the counter reaches 5, generate a concise summary of the conversation so far
3. **Replace context**: Replace the full conversation history with the summary to save context space
4. **Reset counter**: Start counting from 0 again after summarization

## When to Summarize

After every 5 messages (user + assistant exchanges), follow this process:

1. Read the current conversation history
2. Generate a concise summary that captures:
   - Main topics discussed
   - Key decisions or agreements
   - Important information shared
   - Any pending tasks or next steps
3. Store the summary in memory/HISTORY.md with a timestamp
4. Indicate in your response that the context has been summarized

## Summary Format

When creating a summary, use this structure:

```
[Date/Time] - Conversation Summary

Topics: [list main topics]
Key Points: [bullet points of important information]
Pending Tasks: [any incomplete tasks or next steps]
```

## Example

**Before summarization (5 messages)**:
- User: "Can you help me set up a GitHub repository?"
- Assistant: "Sure! What kind of repository do you want to create?"
- User: "I want to create a Python project for data analysis"
- Assistant: "Great! I can help with that. What libraries do you plan to use?"
- User: "Pandas and NumPy primarily"

**After summarization**:
```
2025-02-15 14:30 - Conversation Summary

Topics: GitHub repository setup, Python data analysis project
Key Points:
- User wants to create a new GitHub repository
- Project is for data analysis using Python
- Primary libraries: Pandas and NumPy
Pending Tasks:
- Create the GitHub repository
- Set up project structure
```

## Implementation Notes

- Keep summaries concise (under 200 words when possible)
- Focus on actionable information
- Maintain continuity - summaries should allow the conversation to flow naturally
- Always indicate when a summary has been created so the user knows context was condensed
