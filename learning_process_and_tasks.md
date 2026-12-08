# AI/ML & Research Engineering — Complete Learning Process & Tasks (2026–2027)

Extracted from [roadmapData.ts](file:///d:/aiml-roadmap/src/data/roadmapData.ts), [playbookData.ts](file:///d:/aiml-roadmap/src/data/playbookData.ts), and [instructorData.ts](file:///d:/aiml-roadmap/src/data/instructorData.ts).

---

## 1. Execution Playbook & Learning Process

### Active Study & Video Protocol
1. **Watch Actively at 1.25x–1.5x (First Pass)** — Never binge 4 hours of ML videos passively. Watch one focused concept block (15–30 min) purely to build the mental model and tensor shapes.
2. **Pause & Code Blind (No Side-by-Side Copying)** — Close or minimize the video and implement the function/layer yourself in your `ai-ml-foundations` repo. Getting stuck for 10 minutes on a matrix transpose error is where actual mastery forms.
3. **Write a 5-Line `notes.md` Takeaway** — After every session, record: (a) what the algorithm optimizes, (b) key math/shape invariant, and (c) what breaks it (e.g., data leakage, exploding gradients, unscaled dot products).
4. **Debug Like a Research Engineer** — For any neural net: verify tensor shapes first, run numerical gradient check on custom backward passes, and ALWAYS overfit 1 single batch to ~0 loss before training on the full dataset.

### Acceleration & Mastery Rules
- **Treat Dates as Deadlines, Not Speed Limits:** If you finish Week 1 in 4 days instead of 7, start Week 2 on Day 5. At a sustained 20–25 hrs/week outside exams, you can finish Phase 4 by late March and the entire roadmap by late April.
- **Compress Passive Consumption, Never Builds:** Skip redundant beginner syntax videos and duplicate framework tutorials—never skip from-scratch NumPy regressions, `micrograd`/backprop, or PyTorch debugging.
- **Enforce the 2-Part Mastery Gate:** Only advance early when you pass BOTH:
  1. **Code Gate** — your implementation runs cleanly and matches baselines.
  2. **Explanation Gate** — you can explain why it works and what breaks it without checking notes.
- **Protect Backpropagation & Sleep:** If Phase 2 Week 5 (Autograd & Backprop) feels shaky on Feb 7, give it 3 extra days. Everything in PyTorch, CNNs, and Transformers sits on top of it.

### Day-1 Workspace Setup (PowerShell)
```powershell
# 1. Create your dedicated learning workspace (separate from this website repo)
mkdir D:\ai-ml-foundations
cd D:\ai-ml-foundations
git init

# 2. Create & activate an isolated Python virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install core Phase 1 stack (zero bloat)
pip install numpy pandas matplotlib scikit-learn jupyterlab ipykernel

# 4. Lock dependencies for reproducibility
pip freeze > requirements.txt
```

### Learning Repository Structure (`ai-ml-foundations`)
```text
ai-ml-foundations/
├── README.md                    # Live progress table + links to daily notes
├── .gitignore                   # Blocks datasets, model weights, venv, caches
├── phase-01-python-linear/
│   ├── 01_numpy_vectorization.py
│   ├── 02_linear_regression_scratch.py
│   ├── 03_logistic_regression_scratch.py
│   └── notes.md                 # 5-line math & intuition takeaways
├── phase-02-classical-ml/
│   ├── 01_decision_tree_scratch.py
│   ├── 02_micrograd_autograd.py
│   ├── 03_mlp_numpy_backprop.py
│   └── notes.md
├── phase-03-pytorch-attention/
│   ├── 01_resnet_block.py
│   ├── 02_multihead_attention.py
│   ├── 03_transformer_decoder.py
│   └── notes.md
├── phase-04-papers-ablations/
│   ├── paper_notes_resnet.md
│   ├── paper_notes_attention.md
│   └── paper_notes_lora.md
└── phase-05-llm-evals/
    ├── 01_lora_layer_scratch.py
    └── 02_rag_eval_harness.py
```

<details>
<summary>Recommended ML <code>.gitignore</code> & <code>README.md</code> template</summary>

```gitignore
# Python & Virtual Environments
.venv/
venv/
__pycache__/
*.py[cod]
.ipynb_checkpoints/

# NEVER commit raw datasets or large model weights
data/raw/
data/processed/
*.csv
*.parquet
*.pt
*.pth
*.ckpt
*.safetensors
*.bin
*.onnx
*.h5

# Experiment logs & secrets
wandb/
mlruns/
.env
.env.local
```

```markdown
# AI/ML Engineering Foundations Log (2026–2027)

First-principles implementations, mathematical notes, and debugging logs.
Portfolio showcase projects live in their own dedicated repositories.

## Progress Snapshot
- [ ] Phase 1 — Python, NumPy/Pandas, Linear & Logistic Regression (Scratch)
- [ ] Phase 2 — Classical ML, FastAPI Serving, Autograd & NumPy MLP
- [ ] Phase 3 — PyTorch Core, ResNets, Multi-Head Attention & Transformer
- [ ] Phase 4 — GPT Reproduction & Controlled Ablations
- [ ] Phase 5 — LoRA, RAG & Automated Evaluation Harness

## Pinned Portfolio Repositories
1. **tabular-ml-api** — Cross-validated XGBoost + SHAP + FastAPI + Docker
2. **mini-gpt-ablations** — Pure-PyTorch Transformer reproduction + W&B ablations
3. **thanaweya-ai-system** — Evaluated RAG/LLM backend with Recall@k & latency metrics
```

</details>

### 3 Pinned Portfolio Repositories (Separate from Learning Repo)
| Repository | Target Milestone | Stack | Why It Wins |
| :--- | :--- | :--- | :--- |
| **`tabular-ml-api`** | Phase 2 · Ready Feb 2027 | XGBoost · scikit-learn Pipeline · SHAP · FastAPI · Docker | Most undergrads stop at messy notebooks. Shipping a containerized FastAPI inference endpoint with SHAP explainability and Kaggle-benchmarked CV immediately proves engineering maturity. |
| **`mini-gpt-ablations`** | Phase 4 · Ready Apr 2027 | Pure PyTorch · CUDA / AMP · Weights & Biases | Proves Research Engineering competence: zero HuggingFace Trainer magic, clean modular `.py` training scripts, reproducible seeds, loss curves, and a 2–3 variable ablation table. |
| **`thanaweya-ai-system`** | Phase 5 · Ready May 2027 | FastAPI · FAISS/Qdrant · LoRA/PEFT · Automated Eval Harness | Differentiates you from "prompt wrapper" applicants by leading with an automated evaluation suite (Recall@k, faithfulness, p95 latency) and clean backend architecture. |

### Recruiting, GPA & Free Compute Playbook
- **Start Applying in Late Feb – March 2027 (Not June):** Most structured Summer 2027 internships open and close between January and April. Enter the pipeline right after Phase 2 with C++ + Backend Internship + Project #1 (Deployed FastAPI ML API) + active PyTorch work.
- **Smart GPA Guardrail for a 2nd-Year Student:** Trading a 3.95 GPA for an above-average GPA + real shipped AI systems is a winning trade in industry. Stay safely above hard HR/scholarship cutoffs (~3.0/4.0 or "Very Good") so automated resume filters never drop you.
- **Coursera Financial Aid + Instant Free Audit Trick:** For Andrew Ng's Machine Learning Specialization on Coursera, apply for Financial Aid per course (mention student status + career goals) and click "Audit" immediately to watch every video free during the 15-day review window.
- **Free Compute & Zero-Cost Stack:** Kaggle Notebooks (30 hrs/week free T4/P100 GPU) and Google Colab for Phases 3–4, Weights & Biases free personal tier for tracking, and Google AI Studio / Groq free API tiers for Phase 5 RAG evaluations.

---

## 2. 5-Phase Learning Roadmap & Task Checklist

### Phase 1 — Python, Data Stack & Linear Models
- **Dates:** Dec 5 – Dec 26, 2026 (3 Weeks, Compressed · Deadline: Dec 26, 2026)
- **Objective:** Transition from C++ to idiomatic vectorized Python, build leakage-free data pipelines, and derive + code Linear and Logistic Regression from scratch.

#### Week 1 (Dec 5 – Dec 11): Python Fluency, Vectorized NumPy & Data Tooling
> Skip beginner loops/if-else. Focus on Python mutability, slicing, OOP, vectorized matrix operations without for-loops, and clean DataFrame manipulation.
- **Topics:** Python data model · Python list and dict comprehensions · Python virtual environments venv · Python OOP classes and dunder methods · NumPy broadcasting and vectorization · NumPy einsum · Pandas DataFrame groupby merge · Matplotlib subplots and histograms
- **Tasks:**
  - [ ] Initialize `D:\ai-ml-foundations` repo with `.venv` and ML `.gitignore`
  - [ ] Complete Corey Schafer Python OOP (6 videos) + CS231n Python/NumPy guide
  - [ ] Implement vectorized matrix ops & pairwise Euclidean distance in NumPy (zero for-loops)
  - [ ] Complete Keith Galli NumPy & Pandas 2025 walkthroughs on a real CSV dataset
  - [ ] Build 3 diagnostic Matplotlib plots (histogram, scatter, correlation heatmap) & push `notes.md`

#### Week 2 (Dec 12 – Dec 18): EDA, Data Leakage & Linear Regression
> Derive the Normal Equation and MSE gradient on paper. Fit scalers strictly on training data to eliminate leakage from day one.
- **Topics:** Exploratory Data Analysis EDA · train validation test split · data leakage in machine learning · feature scaling StandardScaler · Ordinary Least Squares Normal Equation · Gradient Descent from scratch · Mean Squared Error MSE
- **Tasks:**
  - [ ] Select 1 clean tabular regression dataset and run full EDA (missing values, outliers, distributions)
  - [ ] Derive Normal Equation $(X^T X)^{-1} X^T y$ and MSE gradient on paper
  - [ ] Code Linear Regression with Gradient Descent in pure NumPy (no sklearn)
  - [ ] Verify your NumPy weights & MSE match `sklearn.linear_model.LinearRegression`
  - [ ] Write leakage-free train/val/test split with `StandardScaler` fit strictly on train

#### Week 3 (Dec 19 – Dec 26): Logistic Regression, MLE & Regularization
> Connect Binary Cross-Entropy to Maximum Likelihood Estimation. Implement both Linear and Logistic Regression in pure NumPy and verify weights match scikit-learn.
- **Topics:** Logistic Regression · Sigmoid function · Binary Cross-Entropy loss · Maximum Likelihood Estimation MLE · Confusion Matrix Precision Recall F1 · ROC-AUC curve · Ridge Regression L2 regularization · Lasso Regression L1 regularization
- **Tasks:**
  - [ ] Watch StatQuest Logistic Regression, ROC-AUC, and Ridge/Lasso playlists
  - [ ] Derive Binary Cross-Entropy gradient from Maximum Likelihood Estimation
  - [ ] Implement Logistic Regression (Sigmoid + BCE + L2 penalty) from scratch in NumPy
  - [ ] Compute Confusion Matrix, Precision/Recall/F1, and plot ROC-AUC curve
  - [ ] Finalize Phase 1 GitHub repo README with error analysis & pass both Mastery Gates

- **Phase 1 Deliverable:** GitHub repo containing from-scratch NumPy Linear & Logistic Regression (verified against scikit-learn) plus a clean, leakage-free tabular EDA & baseline analysis.
- **Code Gate:** [ ] Pure-NumPy Gradient Descent converges to the same weights and loss as scikit-learn on a real tabular dataset with zero Python loops over samples.
- **Explanation Gate:** [ ] Explain why fitting `StandardScaler` before train/test split leaks data, when Normal Equation fails (singular/ill-conditioned $X^T X$), and why L1 induces sparsity while L2 shrinks weights.

---

### Phase 2 — Classical ML, Model Serving & Backprop Kickoff
- **Dates:** Dec 27, 2026 – Feb 7, 2027 (5 Weeks, Incl. Finals + 2-Wk Sprint · Deadline: Feb 7, 2027 · Milestone: **Term 2 Ready · Feb 8**)
- **Objective:** Master tabular ensembles, ship your first production FastAPI ML service (your backend superpower), and build automatic differentiation + backpropagation from scratch before Term 2 begins.

#### Week 1 (Dec 27 – Jan 3): Cross-Validation, Bias-Variance & Decision Trees
> Implement a minimal recursive Decision Tree split function once so tree mechanics are completely transparent.
- **Topics:** k-fold Cross-Validation · Stratified k-fold · Bias-Variance Tradeoff · Decision Tree Gini Impurity Entropy · Bagging and Random Forest
- **Tasks:**
  - [ ] Watch StatQuest Cross-Validation, Bias-Variance, CART Trees, and Random Forests
  - [ ] Derive Bias-Variance decomposition ($\text{MSE} = \text{Bias}^2 + \text{Variance} + \text{Noise}$) in `notes.md`
  - [ ] Code a minimal recursive Decision Tree split (Gini or MSE reduction) in NumPy
  - [ ] Compare Stratified k-fold CV scores of Ridge vs. Decision Tree vs. Random Forest

#### Weeks 2–3 (Jan 4 – Jan 18) — *Exam/Buffer*: University Finals — Light Applied Linear Algebra Only
> University exams take full priority. Watch short 3Blue1Brown / targeted MIT 18.06 clips only during breaks to cement geometric intuition.
- **Topics:** Four Fundamental Subspaces Gilbert Strang · Vector Projections linear algebra · Eigenvalues and Eigenvectors geometric intuition · Singular Value Decomposition SVD · Principal Component Analysis PCA
- **Tasks:**
  - [ ] Prioritize university finals — zero coding pressure during exam weeks
  - [ ] Watch 3Blue1Brown Essence of Linear Algebra during study breaks
  - [ ] Watch targeted MIT 18.06 lectures: Projections, Eigenvalues, and SVD
  - [ ] Write 1 short note connecting SVD directly to PCA dimensionality reduction

#### Week 4 / Sprint 1 (Jan 19 – Jan 26): Gradient Boosting, Explainability & FastAPI Serving
> Benchmark a cross-validated XGBoost/LightGBM pipeline on a live Kaggle Playground competition, then wrap it in a Dockerized FastAPI `/predict` endpoint with SHAP explanations.
- **Topics:** Gradient Boosting Trees · XGBoost and LightGBM · Hyperparameter tuning Optuna · Scikit-learn Pipeline ColumnTransformer · SHAP values model explainability · FastAPI model serving Pydantic Docker
- **Tasks:**
  - [ ] Watch StatQuest Gradient Boost & XGBoost series
  - [ ] Enter 1 Kaggle Playground tabular competition & build leakage-free sklearn Pipeline
  - [ ] Tune XGBoost/LightGBM with Optuna using Stratified CV and log CV vs. LB score
  - [ ] Generate SHAP summary + single-prediction waterfall plots for error analysis
  - [ ] Wrap trained pipeline in FastAPI (`/predict` + Pydantic schema) and Dockerize repo

#### Week 5 / Sprint 2 (Jan 27 – Feb 7): Autograd & Backpropagation From Scratch
> Do not rush past this week. Build Karpathy `micrograd` and a vectorized 2-layer NumPy MLP before letting PyTorch autograd handle gradients for you.
- **Topics:** Computational graphs reverse-mode autodiff · Backpropagation from scratch micrograd · Numerical gradient checking finite differences · Multi-Layer Perceptron MLP NumPy · Xavier and Kaiming weight initialization · SGD with Momentum and Adam optimizer
- **Tasks:**
  - [ ] Watch 3Blue1Brown Neural Networks (4-video playlist) for visual intuition
  - [ ] Build Karpathy `micrograd` scalar autograd engine from scratch (code blind after pausing)
  - [ ] Implement a vectorized 2-layer MLP (forward + backward pass) in pure NumPy
  - [ ] Verify NumPy gradients against finite-difference numerical gradient check (< 1e-6 error)
  - [ ] Implement Adam optimizer & Kaiming init in NumPy and pass both Phase 2 Mastery Gates

- **Phase 2 Deliverable:** **Portfolio Project #1 (`tabular-ml-api`)** — Kaggle-benchmarked XGBoost/LightGBM pipeline deployed as a FastAPI + Docker service with SHAP explainability, PLUS a working scalar autograd engine + NumPy MLP.
- **Code Gate:** [ ] FastAPI `/predict` endpoint serves validated predictions + SHAP top features cleanly, and NumPy MLP backward pass passes numerical gradient checking (< 1e-6 error).
- **Explanation Gate:** [ ] Explain how Gradient Boosting fits residuals sequentially vs. Random Forest bagging, and trace every partial derivative through a 2-layer MLP backward pass on paper.

---

### Phase 3 — PyTorch Engineering, CNNs & Attention
- **Dates:** Feb 8 – Mar 8, 2027 (4 Weeks · Deadline: Mar 8, 2027 · Milestone: **Recruiting Launch**)
- **Objective:** Become fluent in modular PyTorch training loops, launch Summer 2027 internship applications early, master ResNets, and implement Multi-Head Attention & a Transformer Decoder block from scratch.

#### Week 1 (Feb 8 – Feb 14): PyTorch Core, Training Loops & Diagnostics
> Move out of notebooks into modular `.py` scripts (`data.py`, `model.py`, `train.py`, `eval.py`). Always verify a new training loop by overfitting 1 single batch to near-zero loss first.
- **Topics:** PyTorch Tensor and autograd · torch nn Module custom models · PyTorch Dataset and DataLoader · CUDA GPU training loop PyTorch · Batch Normalization vs Layer Normalization · Dropout and Weight Decay · Overfitting a single batch deep learning debugging
- **Tasks:**
  - [ ] Watch Karpathy `makemore` Part 1–3 (MLP, Activations, Gradients, BatchNorm)
  - [ ] Watch Aladdin Persson PyTorch basics: Tensors, `nn.Module`, Custom Dataset/DataLoader
  - [ ] Refactor a PyTorch classifier into clean `.py` files (`data.py`, `model.py`, `train.py`, `eval.py`)
  - [ ] Verify training pipeline by overfitting 1 single batch to ~0 loss & logging gradient norms
  - [ ] Test GPU training on Kaggle/Colab T4 with model checkpoint saving & resuming

#### Week 2 (Feb 15 – Feb 21): CNNs, ResNets & Summer 2027 Recruiting Launch
> Implement ResNet blocks in PyTorch. Update your CV with C++ / Backend + Project #1 (FastAPI ML API) + PyTorch work and begin submitting Summer 2027 internship applications now.
- **Topics:** 2D Convolution padding stride receptive field · Pooling layers CNN · Residual Networks ResNet skip connections · Vanishing and exploding gradients
- **Tasks:**
  - [ ] Watch Aladdin Persson CNN & ResNet from scratch videos
  - [ ] Implement a clean ResNet block with skip connections in PyTorch & train on CIFAR-10
  - [ ] Update CV highlighting C++/Backend Internship + deployed `tabular-ml-api` + PyTorch
  - [ ] Submit first batch of Summer 2027 AI/ML internship applications

#### Week 3 (Feb 22 – Feb 28): NLP Foundations, Tokenization & Self-Attention
> Understand conceptually why RNNs struggle with long-range parallelization—do not spend weeks tuning LSTMs. Focus deeply on QKV matrix shapes and scaling by $\sqrt{d_k}$.
- **Topics:** Word embeddings lookup table · Byte Pair Encoding BPE tokenization · RNN LSTM sequence modeling bottlenecks · Query Key Value QKV attention · Scaled Dot-Product Attention · Positional Encoding Sinusoidal and RoPE
- **Tasks:**
  - [ ] Watch 3Blue1Brown Deep Learning Ch. 5–7 (Attention & Transformers)
  - [ ] Implement a toy Byte Pair Encoding (BPE) tokenizer script to understand subwords
  - [ ] Code Scaled Dot-Product Attention (Q, K, V) in PyTorch & verify softmax scaling by $\sqrt{d_k}$
  - [ ] Implement Sinusoidal Positional Encoding & verify shape broadcasting `(B, T, C)`

#### Week 4 (Mar 1 – Mar 8): Multi-Head Attention & Transformer Decoder Block
> Code Multi-Head Attention and a full Decoder-Only Transformer block in pure PyTorch with zero HuggingFace wrappers. Track every tensor shape `(B, T, C) -> (B, nh, T, hs)`.
- **Topics:** Multi-Head Self-Attention PyTorch from scratch · Causal attention masking · Pre-Norm vs Post-Norm Transformer · Transformer Decoder Block Feed-Forward Network
- **Tasks:**
  - [ ] Watch Karpathy "Let’s build GPT: from scratch" (and Umar Jamil Transformer if needed)
  - [ ] Implement Multi-Head Causal Self-Attention in pure PyTorch (zero `nn.MultiheadAttention`)
  - [ ] Write a unit test proving future tokens produce strictly zero gradient on past positions
  - [ ] Assemble full Pre-Norm Transformer Decoder Block & pass both Phase 3 Mastery Gates

- **Phase 3 Deliverable:** Modular PyTorch codebase containing a clean ResNet implementation and a complete Multi-Head Attention + Decoder Transformer block written from scratch, plus live Summer 2027 internship applications.
- **Code Gate:** [ ] PyTorch Transformer block runs forward and backward cleanly on GPU/CPU with causal masking verified (future tokens have strictly zero gradient effect on earlier positions).
- **Explanation Gate:** [ ] Explain why attention divides by $\sqrt{d_k}$, why residual skip connections prevent gradient degradation, and the difference between BatchNorm and LayerNorm for sequences.

---

### Phase 4 — Research Reproduction & Controlled Experiments
- **Dates:** Mar 9 – Apr 8, 2027 (4 Weeks · Deadline: Apr 8, 2027)
- **Objective:** Develop genuine Research Engineering literacy: read 3 foundational papers, reproduce a small GPT-style architecture in pure PyTorch, and execute controlled ablation studies with Weights & Biases.

#### Week 1 (Mar 9 – Mar 15): Autoregressive Language Modeling & Paper Reading
> Read ResNet (He et al.), Attention Is All You Need (Vaswani et al.), and LoRA (Hu et al.) using the 3-pass method before watching paper walkthrough videos.
- **Topics:** Autoregressive language modeling next-token prediction · Temperature Top-k Top-p Nucleus sampling · Three-pass research paper reading method · Attention Is All You Need paper breakdown
- **Tasks:**
  - [ ] Do 3-pass read of "Deep Residual Learning" (He et al.) & write structured paper notes
  - [ ] Do 3-pass read of "Attention Is All You Need" (Vaswani et al.) & compare to your code
  - [ ] Implement Temperature, Top-k, and Top-p (Nucleus) sampling in pure PyTorch
  - [ ] Do 3-pass read of "LoRA: Low-Rank Adaptation" (Hu et al.)

#### Week 2 (Mar 16 – Mar 22): Full Architecture Reproduction (Small GPT)
> Train a compact GPT-style language model from scratch on Kaggle free T4/P100 GPU or Colab using clean training engineering (warmup, cosine decay, AMP, checkpointing).
- **Topics:** nanoGPT GPT-2 architecture PyTorch · Learning rate warmup and cosine decay · Gradient clipping and gradient accumulation · Mixed precision training PyTorch AMP
- **Tasks:**
  - [ ] Watch Karpathy "Let’s reproduce GPT-2 (124M)" for real training engineering craft
  - [ ] Create standalone `mini-gpt-ablations` repo with config-driven modular training scripts
  - [ ] Add linear LR warmup + cosine decay, gradient clipping, and PyTorch AMP mixed precision
  - [ ] Train baseline small GPT on Kaggle/Colab GPU and save reproducible checkpoints

#### Week 3 (Mar 23 – Mar 29): Controlled Ablation Studies & Experiment Tracking
> Run 2–3 controlled single-variable ablations (e.g., Pre-Norm vs Post-Norm, head count, context length, or LR schedule) holding seed and compute budget constant.
- **Topics:** Ablation study machine learning methodology · Weights and Biases experiment tracking · Reproducibility random seeds PyTorch · Validation perplexity evaluation
- **Tasks:**
  - [ ] Connect Weights & Biases (W&B) to log train/val loss, perplexity, and grad norms
  - [ ] Fix random seeds across Python/NumPy/PyTorch for deterministic baseline runs
  - [ ] Run Ablation #1 (e.g., Pre-Norm vs Post-Norm) & Ablation #2 (head count or context length)
  - [ ] Compile quantitative comparison table of validation perplexity & tokens/sec

#### Week 4 (Mar 30 – Apr 8) — *Exam/Buffer*: Profiling, Technical Write-up & Midterm Buffer
> Polish your reproduction repo with loss curves, an ablation comparison table, and concise engineering conclusions. Buffer built in for Term 2 midterms.
- **Topics:** PyTorch Profiler GPU memory bottlenecks · Model checkpointing best practices · ML technical report README writing
- **Tasks:**
  - [ ] Run PyTorch Profiler once to identify top GPU/data-loading bottleneck
  - [ ] Write clean technical report README with W&B loss plots & sample generations
  - [ ] Pin `mini-gpt-ablations` to GitHub profile & pass both Phase 4 Mastery Gates

- **Phase 4 Deliverable:** **Portfolio Project #2 (`mini-gpt-ablations`)** — Pure-PyTorch GPT-style Transformer reproduction repo featuring reproducible training scripts, W&B loss curves, a 2–3 variable ablation table, and a clear technical write-up.
- **Code Gate:** [ ] Any engineer can clone your repo, run one command, reproduce your training curves and ablation table, and sample coherent generated text from saved checkpoints.
- **Explanation Gate:** [ ] Explain your ablation results quantitatively (not just "loss went down"), justify your LR schedule + gradient clipping, and explain mixed precision (fp16/bf16) memory/speed trade-offs.

---

### Phase 5 — Applied AI Systems, LoRA, RAG & Interviews
- **Dates:** Apr 9 – May 15, 2027 (5 Weeks, Pre-Finals Finish · Deadline: May 15, 2027 · Milestone: **Internship Ready**)
- **Objective:** Fuse your backend engineering background with deep ML/DL mastery: build an evaluation-driven Fine-Tuning / RAG system (e.g., Thanaweya Amma) and nail Summer 2027 technical interviews.

#### Week 1 (Apr 9 – Apr 15): Parameter-Efficient Fine-Tuning (SFT & LoRA)
> Implement a toy LoRA linear layer from scratch in PyTorch first (following Umar Jamil) so rank $r$ and scaling $\alpha/r$ are crystal clear, then apply Hugging Face PEFT.
- **Topics:** Supervised Fine-Tuning SFT LLMs · LoRA Low-Rank Adaptation math and PyTorch · Hugging Face PEFT library · Quantization QLoRA concepts
- **Tasks:**
  - [ ] Watch Umar Jamil LoRA video & implement a custom `LoRALinear` PyTorch module from scratch
  - [ ] Verify frozen base weights + trainable low-rank A/B parameter count reduction
  - [ ] Run 1 small Supervised Fine-Tuning (SFT) experiment using Hugging Face PEFT on Colab/Kaggle

#### Week 2 (Apr 16 – Apr 22): Retrieval-Augmented Generation & Vector Search
> Build your RAG pipeline cleanly with raw embeddings + FAISS/Qdrant + FastAPI rather than hiding logic inside heavy LangChain abstractions.
- **Topics:** Retrieval-Augmented Generation RAG architecture · Dense text embeddings cosine similarity · Document chunking strategies · FAISS and Qdrant vector database · Hybrid search BM25 plus dense retrieval
- **Tasks:**
  - [ ] Complete DeepLearning.AI free short course on Building & Evaluating Advanced RAG
  - [ ] Build a clean document chunking + embedding ingestion script into FAISS or Qdrant
  - [ ] Implement hybrid retrieval (BM25 + dense vector similarity) without LangChain bloat
  - [ ] Expose retrieval + generation behind an async FastAPI backend with Pydantic schemas

#### Week 3 (Apr 23 – Apr 29): Automated Evaluation Harnesses & Reliability
> Build a golden evaluation dataset FIRST before tweaking prompts or chunk sizes. Measuring Recall@k and faithfulness separates top 1% AI engineers from prompt tinkerers.
- **Topics:** RAG evaluation Recall at k MRR · Faithfulness and groundedness metrics · LLM-as-a-Judge evaluation harness · Structured JSON outputs Pydantic · Async streaming latency optimization
- **Tasks:**
  - [ ] Create a 30–50 question golden evaluation dataset (e.g., Thanaweya Amma Q&A pairs)
  - [ ] Write automated eval script computing Recall@k, MRR, and p95 latency
  - [ ] Add LLM-as-a-Judge faithfulness scoring using Google AI Studio / Groq free tier
  - [ ] Log before/after eval table proving your chunking/retrieval improvements worked

#### Weeks 4–5 (Apr 30 – May 15): Capstone Deployment & Technical Interview Execution
> Ship Portfolio Project #3 (e.g., Thanaweya Amma educational AI system with eval suite + FastAPI backend) and sharpen Python DSA + ML fundamentals for Summer 2027 interviews.
- **Topics:** End-to-end AI system architecture · ML System Design interviews · Python DSA NeetCode 150 · Technical portfolio deep-dive walkthrough
- **Tasks:**
  - [ ] Deploy Portfolio Project #3 (`thanaweya-ai-system`) with architecture diagram & eval report
  - [ ] Solve 30+ core NeetCode 150 problems in idiomatic Python to refresh interview speed
  - [ ] Prepare 5-minute deep-dive walkthroughs for all 3 pinned GitHub repos
  - [ ] Practice ML fundamentals Q&A (Bias-Variance, Backprop, Attention math, Eval design)

- **Phase 5 Deliverable:** **Portfolio Project #3 (`thanaweya-ai-system`)** — Production-style AI system (e.g., Thanaweya Amma app) with an automated retrieval/answer evaluation harness, FastAPI backend, latency instrumentation, and clean architecture docs.
- **Code Gate:** [ ] Every change to chunking, retrieval, or prompts is backed by an automated eval script reporting Recall@k, accuracy/faithfulness, and p95 latency.
- **Explanation Gate:** [ ] Walk an interviewer through all 3 portfolio projects end-to-end—defending every trade-off across data, math, architecture, failure cases, and latency/cost.

---

## 3. Dependency Layers & Topic Priorities

### Learning Dependency Layers
| Layer | Title | Prerequisites | Unlocks |
| :--- | :--- | :--- | :--- |
| **00** | Numerical Python & Data Tooling | Python data model, NumPy broadcasting/vectorization, Pandas indexing/groupby, Matplotlib | Implementing algorithms from scratch without loops; clean, leakage-free EDA |
| **01** | Core Classical ML Mechanics | Train/val/test splits, data leakage prevention, MSE/Cross-Entropy, Gradient Descent, Bias-Variance, L1/L2, CV | Linear/Logistic Regression, Trees, XGBoost/LightGBM, Scikit-learn Pipelines |
| **02** | Just-in-Time Math Reinforcement | Projections, Eigenvalues/SVD (LA), Matrix chain rule (Calc), Expectation/Variance/MLE (Prob/Stats) | PCA, Ridge/Lasso Bayesian intuition, Softmax/CE derivation, Backpropagation |
| **03** | Deep Learning Internals & PyTorch | Scalar autograd (`micrograd`) + vectorized 2-layer NumPy MLP → PyTorch Tensors, `nn.Module`, DataLoader, debugging | CNNs/ResNets, Transformers, GPU training loops, diagnosing loss instabilities |
| **04** | Modern Architectures & Research Literacy | PyTorch fluency + 3-pass paper reading + controlled ablation discipline | From-scratch GPT-style Transformer reproduction + verifiable technical reports |
| **05** | End-to-End AI Engineering | Backend SWE background + trained models + automated evaluation harnesses | FastAPI inference services, LoRA fine-tuning, evaluated RAG systems (e.g., Thanaweya Amma) |

### Topic Priority Buckets
- **Essential (Must master before Summer 2027 internships):**
  - Python idioms, NumPy vectorization, Pandas, Matplotlib
  - Train/val/test splits, data leakage prevention, k-fold Cross-Validation
  - Linear & Logistic Regression, L1/L2 Regularization, Gradient Descent
  - Decision Trees, Random Forests, Gradient Boosting (XGBoost / LightGBM)
  - Evaluation metrics (RMSE, MAE, Precision/Recall/F1, ROC-AUC, PR-AUC)
  - Applied Math: Projections, Eigenvalues/SVD, chain rule/gradients, MLE
  - Backpropagation from scratch (NumPy/`micrograd`), Adam, Norm, Dropout
  - PyTorch core (Tensor, autograd, `nn.Module`, Dataset/DataLoader, GPU loops)
  - Attention & Transformer Decoder architecture in depth
  - Modular ML code structure + FastAPI model serving + automated evals
- **Recommended (High ROI — include directly in portfolio projects):**
  - PCA & K-Means clustering intuition
  - Optuna hyperparameter tuning with leakage-free CV
  - Weights & Biases experiment tracking
  - 1 controlled research reproduction (small GPT or ResNet-18 ablation)
  - SHAP model explainability + bootstrap confidence intervals
- **Optional (Understand conceptually; do not spend weeks tuning):**
  - SVMs & Kernel trick (conceptual intuition only)
  - Naive Bayes & KNN
  - RNNs / LSTMs (know WHY Attention replaced them; skip deep tuning)
  - Bayesian MCMC inference (keep to MAP = L1/L2 regularization intuition)
- **Deferred (Intentionally postponed until after Summer 2027):**
  - Keras & TensorFlow (redundant alongside PyTorch)
  - Heavy LangChain / LlamaIndex wrappers (build raw RAG first)
  - Multi-GPU distributed training (DDP/FSDP), custom CUDA kernels
  - Diffusion models, RLHF/PPO/DPO from scratch, Graph Neural Networks
  - Heavy MLOps infrastructure (Kubernetes, Kubeflow, Airflow, Feature Stores)

---

## 4. Verified Zero-Cost Resource Library

| Resource | Creator | Tier | Phases | Link / Search | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Python OOP Tutorials & Matplotlib Playlists | Corey Schafer | Primary | 1 | https://www.youtube.com/@coreyms/playlists | Focus on Comprehensions, Modules, venv, 6-video OOP series, and Matplotlib. |
| Complete Python NumPy Tutorial | Keith Galli | Primary | 1 | Search: `Complete Python NumPy Tutorial Keith Galli` | Dense walkthrough of arrays, indexing, broadcasting, linear algebra, vectorization. |
| Complete Python Pandas Data Science Tutorial (2025) | Keith Galli | Primary | 1 | Search: `Complete Python Pandas Data Science Tutorial 2025 Keith Galli` | Modern DataFrame filtering, cleaning, groupby, merging, Parquet/CSV. |
| CS231n Python / NumPy Tutorial | Stanford CS231n | Primary | 1 | https://cs231n.github.io/python-numpy-tutorial/ | Fastest 3-hour reference for C++/CS students transitioning to Python & NumPy. |
| StatQuest Machine Learning & Statistics Playlists | Josh Starmer | Primary | 1, 2 | https://statquest.org/ | Best visual breakdowns for Regressions, ROC-AUC, Ridge/Lasso, CV, Trees, Boosting. |
| Clean, Typed Python Software Design | ArjanCodes | Alternative | 1 | Search: `ArjanCodes Python software design typing classes` | Production-grade, well-typed Python modules instead of messy scripts. |
| Stanford CS229 — Machine Learning | Andrew Ng | Alternative | 1, 2 | https://www.youtube.com/@stanfordonline | Heavy board-level mathematical derivations. |
| Machine Learning Specialization (Free Audit / FinAid) | Andrew Ng | Alternative | 1, 2 | https://www.coursera.org/specializations/machine-learning-introduction | Click "Audit" immediately while Financial Aid reviews (15 days). |
| An Introduction to Statistical Learning (Python Ed.) | James, Witten, Hastie, Tibshirani | Alternative | 1, 2 | https://www.statlearning.com/ | Official free PDF; read Chapters 2–6 & 8 selectively. |
| Essence of Linear Algebra + Neural Networks & Transformers | 3Blue1Brown | Primary | 2, 3, 4 | https://www.youtube.com/@3blue1brown/playlists | LA during finals breaks, Neural Nets before `micrograd`, Ch. 5–7 for Attention. |
| MIT 18.06 Linear Algebra (Targeted Lectures) | Prof. Gilbert Strang | Primary | 2 | Search: `MIT 18.06 Gilbert Strang SVD Projections Eigenvalues` | Watch only Four Fundamental Subspaces, Projections, Eigenvalues, and SVD. |
| Cornell CS4780 — ML for Intelligent Systems | Prof. Kilian Weinberger | Alternative | 2 | https://www.youtube.com/playlist?list=PLl8OlHZGYOQ7bkVbuRthEsaLr7bONzbXS | Rigorous university lectures on Bias-Variance, Trees, Bagging, Boosting. |
| FastAPI Official Tutorial & freeCodeCamp Video | FastAPI / freeCodeCamp | Primary | 2, 5 | https://fastapi.tiangolo.com/tutorial/ | Routes, Pydantic schemas, async endpoints, Dockerizing ML inference (~2–3 hrs). |
| Kaggle Playground Competitions & Free GPU | Kaggle | Primary | 2, 3, 4 | https://www.kaggle.com/competitions | Tabular benchmarking + 30 hrs/week free T4/P100 GPU compute. |
| Neural Networks: Zero to Hero | Andrej Karpathy | Primary | 2, 3, 4 | https://www.youtube.com/@AndrejKarpathy | `micrograd` (P2), `makemore` 1–3 & Build GPT (P3), Reproduce GPT-2 124M (P4). |
| PyTorch Tutorials Playlist | Aladdin Persson | Primary | 3 | https://www.youtube.com/@AladdinPersson | Tensors, Custom Datasets/DataLoaders, ResNet from scratch, checkpoints, bugs. |
| PyTorch for Deep Learning & Paper Replicating | Daniel Bourke | Alternative | 3, 4 | https://www.learnpytorch.io/ | Includes Section 8 Paper Replicating (Vision Transformer from scratch). |
| MIT 6.S191 — Intro to Deep Learning | MIT DeepLearning | Alternative | 3, 4 | https://www.youtube.com/@MITDeepLearning | Crisp 45-min lectures on DL fundamentals, Vision, Sequences, GenAI. |
| Dive into Deep Learning (Interactive PyTorch Book) | Zhang, Lipton, Li, Smola | Alternative | 3, 4 | https://d2l.ai/ | Math derivations + PyTorch code; use selectively for MLP, Opt, ResNet, Attention. |
| Attention Is All You Need + LoRA Visual + PyTorch | Umar Jamil | Primary | 3, 4, 5 | Search: `Umar Jamil Attention is all you need Transformer PyTorch` | Line-by-line PyTorch walkthroughs for full Transformer and LoRA from scratch. |
| Stanford CS224N — NLP with Deep Learning | Prof. Christopher Manning | Alternative | 4, 5 | https://web.stanford.edu/class/cs224n/ | Embeddings, Attention, Transformers, Pre-training, Alignment. |
| ML Research Paper Walkthroughs & Critiques | Yannic Kilcher | Alternative | 4, 5 | Search: `Yannic Kilcher Attention Is All You Need paper explained` | Watch AFTER doing your own 3-pass read. |
| DeepLearning.AI Short Courses | DeepLearning.AI | Primary | 5 | https://www.deeplearning.ai/short-courses/ | 100% free 1-hour hands-on courses on Advanced RAG, Evals, Fine-Tuning. |
| Building LLM Applications for Production | Chip Huyen | Primary | 5 | https://huyenchip.com/2023/04/11/llm-engineering.html | Engineering-first blueprint for LLM evals, latency, structured outputs. |
| Colab, Weights & Biases & Free LLM APIs | Google / W&B / Groq | Primary | 3, 4, 5 | https://colab.research.google.com/ | Free T4 GPUs, W&B tracking, Google AI Studio / Groq free API tiers. |
| NeetCode 150 (Python DSA Interview Refresh) | NeetCode | Primary | 5 | https://neetcode.io/ | Leverage C++ DSA strength to get fast solving problems idiomatically in Python. |

---

## 5. Instructor 13-Course Alignment

| # | Course Title | Status | When Covered | Rationale |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Machine Learning with Python: Build Real-World ML Models | Covered & Surpassed | Phases 1–2 | NumPy from scratch + sklearn Pipelines + XGBoost/LightGBM + SHAP + FastAPI serving. |
| 2 | Intro to Deep Learning & Neural Networks with Keras | Skipped | — | Redundant framework; learn DL internals directly in NumPy and PyTorch. |
| 3 | Deep Learning with Keras and Tensorflow | Skipped | — | PyTorch is the industry/research standard; splitting across 2 frameworks wastes 30–40 hrs. |
| 4 | Intro to Neural Networks and PyTorch | Covered & Surpassed | Phases 2–3 | Autograd from scratch (`micrograd`) + vectorized NumPy MLP + PyTorch core. |
| 5 | Deep Learning with PyTorch | Covered & Surpassed | Phase 3 | Modular PyTorch training loops, GPU debugging, CNNs/ResNets, and Attention. |
| 6 | AI Capstone Project with Deep Learning | Upgraded | Phase 4 | Replaced by from-scratch GPT/Transformer reproduction + controlled W&B ablation study. |
| 7 | Generative AI and LLMs: Architecture and Data Preparation | Covered | Phases 3–4 | BPE tokenization, embeddings, causal masking, autoregressive language modeling. |
| 8 | Gen AI Foundational Models for NLP & Language Understanding | Covered | Phase 3 | NLP representation learning, sequence bottlenecks, and Self-Attention. |
| 9 | Generative AI Language Modeling with Transformers | Covered & Surpassed | Phases 3–4 | Build Multi-Head Attention and a full GPT-style Transformer from scratch in pure PyTorch. |
| 10 | Generative AI Engineering and Fine-Tuning Transformers | Covered | Phase 5 | Supervised Fine-Tuning (SFT) + LoRA from scratch and via Hugging Face PEFT. |
| 11 | Generative AI Advanced Fine-Tuning for LLMs | Covered | Phase 5 (Core) | Core PEFT/QLoRA in Phase 5; deep RLHF/PPO/DPO deferred post-Summer 2027. |
| 12 | Fundamentals of AI Agents Using RAG and LangChain | Covered | Phase 5 | Tool-agnostic RAG + embeddings + FAISS/Qdrant without brittle LangChain wrappers. |
| 13 | Project: Generative AI Applications with RAG and LangChain | Upgraded | Phase 5 | Upgraded to a production-grade AI system (e.g., Thanaweya Amma) backed by an automated eval suite. |
