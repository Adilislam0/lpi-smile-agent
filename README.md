# LPI SMILE Agent

AI agent that queries the Life Programmable Interface (LPI) 
and returns grounded, source-cited answers using the SMILE methodology.

## Requirements
- Node.js 18+ (for LPI MCP server)
- Python 3.10+
- Ollama running locally

## Setup
```bash
pip install requests
ollama pull qwen2.5:0.5b    #version 1.5 was nt supported to device 
ollama serve        # keep running in background
npm run build       # from lpi-developer-kit root
```

## Run
```bash
python agent.py "What is the SMILE methodology?"
```

## Tools Used
- `smile_overview` — full SMILE methodology context
- `query_knowledge` — semantic search across 63 knowledge entries  
- `get_case_studies` — 10 industry case studies

## How it works
1. User question → passed to 3 LPI tools via MCP (stdio subprocess)
2. Tool outputs combined into a grounded prompt
3. Ollama (qwen2.5:1.5b) generates answer, citing each tool
4. Provenance printed separately so every claim is traceable