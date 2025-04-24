There's an impressive new agentic tool called [Codebase2Tutorial](https://github.com/the-pocket/Tutorial-Codebase-Knowledge) that can crawl a git repo and then generate a whole set of docs about that code.

I tried running C2T on the LLM Comressor repo and got the following output:
* Using Gemini with most of default exclusions (skipping docs/ and examples/)
    * python main.py  --repo https://github.com/vllm-project/llm-compressor  --include '*.yaml' '*.py' '*.md' '*.sh'