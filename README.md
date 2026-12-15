# Pipeline B: Generative / RAG QA on DROP (Assignment 1)

`Pipeline_B_Generative_QA.ipynb` holds the RAG pipeline (Llama 3.1 8B via Ollama, with "Unanswerable" handling)
and its evaluation: Faithfulness (LLM-as-a-Judge) and Answer Relevance.

## Run it (BITS CSIS Virtual Lab or any machine with Ollama)
```bash
ollama pull llama3.1:8b
ollama pull qwen2.5:7b          # judge model (different family from the generator)
ollama pull nomic-embed-text    # embeddings
pip install requests numpy pandas matplotlib jupyter
jupyter notebook Pipeline_B_Generative_QA.ipynb   # then Run All
```
- The DROP dev set downloads automatically on the first run (about 8 MB).
- The default is 75 answerable and 25 unanswerable questions, which is about 500 LLM calls. Change `N_ANSWERABLE` and `N_UNANSWERABLE` in the config cell.
  On a CPU-only machine, start with 20 and 8.
- Every LLM call is cached in `outputs/llm_cache.jsonl`, so if a run stops, re-running continues where it left off.
- If only one chat model is installed, set `JUDGE_MODEL = GEN_MODEL` (the notebook discusses the bias this causes).

## Screenshots to take
1. The cell that lists your installed models and `ollama list` in a terminal on the Virtual Lab (proves the Virtual Lab was used).
2. §3.4 execution logs: context, answer, and the Unanswerable flag.
3. §4.3 sanity check, §4.4 final scores, and the judge transcripts.
4. The §4.5 plots (also saved in `outputs/`).

After the run, update the numbers in the §5 discussion to match your results.
