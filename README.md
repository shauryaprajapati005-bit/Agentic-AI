# Agentic AI

My learning journey into building AI agents with **LangChain**, **LangGraph** and **RAG**.
I add to this repo as I learn, so it grows over time.

## What's inside

| Folder | Contents |
|---|---|
| `updatedlangchain/1-langchainintro.ipynb` | Creating an agent with a custom tool |
| `updatedlangchain/2-modelintegration.ipynb` | Connecting OpenAI and Gemini models |

## Tech stack

Python 3.13 · LangChain · OpenAI · Google Gemini · uv · Jupyter

## Setup

```
git clone https://github.com/shauryaprajapati005-bit/Agentic-AI.git
cd Agentic-AI
uv sync
```

Create a `.env` file and add your own API keys:

```
OPENAI_API_KEY=your-key
GOOGLE_API_KEY=your-key
```

## Note

Model names change quickly. While learning, `gpt-5` and `gemini-2.5-flash`
were retired, so always check each provider's docs for current models.