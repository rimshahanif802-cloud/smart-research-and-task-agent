# Smart Research and Task Agent

A career research and task agent built with LangGraph. It searches the latest news, explains concepts, does calculations and manages notes in one conversation.

## Tools
- **Tavily Search:** latest information with source links
- **Wikipedia:** background knowledge
- **Calculator:** multi-step calculations without `eval()`
- **Date and Time:** current date, time and day for any time zone
- **Notes Manager:** save, list, search and delete notes
- **Skill Gap Analyzer (custom):** match score and weekly learning roadmap

## How it works
`START → llmchatbot → tools → llmchatbot → END`

The LLM (`openai/gpt-oss-20b` on Groq) chooses which tool to use. `MemorySaver` remembers the conversation.

## Setup
1. Get API keys from [Groq](https://console.groq.com) and [Tavily](https://app.tavily.com).
2. Upload `Langgraph_Career_Agent.ipynb` to [Google Colab](https://colab.research.google.com).
3. In Colab Secrets (key icon), add `GROQ_API_KEY` and `TAVILY_API_KEY`, then enable notebook access.
4. Click **Runtime → Run all**.

## Usage
Set your field in `MY_FIELD`, then ask questions like:
- "Search for the latest news in my field, explain the main concept using Wikipedia, calculate how many days are left until the end of this month, and save a summary to my notes."
- "I want to be an AI Engineer. I know Python and Git and can study 12 hours a week. Analyze my skill gap."
- "What is the current time in London and Tokyo?"
- "List my notes."

Type `exit` to close the chat.

## Limitations
- Notes are deleted when the Colab session ends.
- The skill analyzer supports AI Engineer, Data Analyst and Web Developer only.
- Free API plans have rate limits.
