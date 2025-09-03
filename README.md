# MathAI
ai-math-tutor/
├─ README.md
├─ LICENSE
├─ requirements.txt
├─ .gitignore
├─ app/
│  ├─ server.py                 # Flask/Streamlit app (pick one)
│  ├─ router.py                 # Request → pipeline → response
│  ├─ ui/                       # Static assets (if Flask) or Streamlit pages
│  └─ prompts/                  # Prompt templates (if using LLMs later)
├─ tutor/
│  ├─ pipeline.py               # Main inference pipeline
│  ├─ nlp.py                    # Tokenization, intent detection
│  ├─ retrieval.py              # BM25/FAISS retriever over notes
│  ├─ solver.py                 # SymPy-based step solver
│  ├─ grading.py                # Self-checks / unit tests for correctness
│  ├─ safety.py                 # Guardrails (tone, deflection for off-topic)
│  └─ formatting.py             # Math → LaTeX/Markdown steps
├─ knowledge_base/
│  ├─ algebra.md
│  ├─ calculus.md
│  ├─ discrete.md
│  └─ cheatsheets/              # Small, curated notes you write
├─ data/
│  ├─ samples.jsonl             # Small eval set you curate
│  └─ fewshot_examples.jsonl    # Worked examples for prompting
├─ notebooks/
│  ├─ 01_data_exploration.ipynb
│  └─ 02_eval_baselines.ipynb
├─ models/
│  └─ vector_index/             # FAISS or saved embeddings
├─ tests/
│  ├─ test_pipeline.py
│  ├─ test_solver.py
│  └─ test_retrieval.py
└─ dev/
   └─ run_local.sh
