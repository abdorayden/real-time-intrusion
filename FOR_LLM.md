# Project Handoff Prompt for the Next LLM

You are helping continue an academic engineering assignment titled **Real-Time Intrusion Detection with Scapy and PyTorch**. Read this handoff and inspect `main.ipynb` before making changes. The notebook is the source of truth for implementation and results.

## Instructions for working with the user

- The user has one available machine: a **Linux server/laptop**. There is **no Raspberry Pi** available.
- The assignment asks for Linux-server and Raspberry-Pi configurations. The notebook therefore includes a proposed, smaller Raspberry-Pi feature schema and trains/evaluates that schema as a comparison. Those Pi-schema results were produced on the Linux machine. Do not call them Raspberry Pi hardware measurements, imply a Pi exists, or recommend a Pi as the user's available test device.
- The actual environment tested is Linux on the user's laptop/server. Live packet capture also needs suitable privileges and a working Scapy/libpcap environment.
- The final submission is a **single Jupyter Notebook**, `main.ipynb`. Put implementation code in its code cells and explanations/design/results in Markdown cells. Do not move implementation into `main.py`, another Python module, or an argparse-based script. `main.py` is a legacy file and is not the notebook submission.
- The user has emphasized that changes should stay focused and careful. Do not edit `PROMPT.md` unless asked. Do not overwrite or alter the source dataset.
- The user has a `.venv` and installed the requested dependencies themselves. The dependency list is in `requirement.txt`; avoid installing packages without being asked.
- The assignment asks for a notebook that runs from top to bottom. Keep live capture opt-in so ordinary notebook execution does not sniff the user's network.
- Do not invent measurements, claim hardware tests that were not done, or hide limitations. When a tool/environment restriction prevents a real test, state exactly which path was tested instead.

## Assignment objective

Build and document a flow-based intrusion-detection pipeline using the Kaggle Network Intrusion Dataset, Scapy, and PyTorch:

1. Inspect and document the real dataset and features.
2. Identify which features can be computed from live packets/flows and propose schemas for the assignment's two platform configurations.
3. Extract bidirectional TCP/UDP flows with Scapy and log feature vectors.
4. Clean, split, encode, and scale Linux and proposed Pi-schema datasets.
5. Train and tune an MLP, 1D CNN, and self-attention model on each schema.
6. Evaluate all six models on a held-out test set with classification and runtime/resource measures.
7. Compare with at least two recent studies using CICIDS2017 or a close dataset.
8. Select models, export deployable artifacts, connect flow extraction to prediction/alerts, test the integration, and document error trade-offs and production limitations.

The assignment's required deliverable format is one `.ipynb`, with code in code cells and explanations/results in Markdown cells.

## Current project contents and data

- `main.ipynb`: the complete notebook for Tasks 1–8. Continue implementation and documentation here.
- `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`: the supplied/extracted CSV currently used by the notebook.
- `requirement.txt`: dependencies for the notebook, including Pandas, Scapy, scikit-learn, matplotlib, IPython, and PyTorch.
- `models/`: generated training checkpoints and deployment artifacts. The notebook creates/updates these when run. They are outputs, not a replacement for the single-notebook source submission.
- `PROMPT.md`: original project brief; read-only unless the user explicitly asks to edit it.
- `README.md`: project notes. The user's requested submission remains `main.ipynb`.
- `main.py`: legacy copy, not the source of truth and not part of the requested notebook implementation.

The currently inspected CSV had **225,745 rows**, **78 input feature columns plus `Label`** (79 columns total), with `BENIGN` and `DDoS` labels. The observed class counts were 97,718 BENIGN and 128,027 DDoS. Recheck these values if the input file changes; do not treat them as universal Kaggle-dataset statistics.

## Existing implementation by task

### Task 1 — Dataset exploration and feature understanding

The notebook loads the CSV (and supports a ZIP containing one CSV), strips whitespace from headings, checks dimensions, data types, missing values, duplicates, numeric/categorical fields, sample rows, and target distribution. It groups observed fields and generates a feature documentation table with type, group, description, security relevance, and review notes. The data is flow-level/aggregated rather than packet-by-packet ground truth. `Label` is the target and must never be used as a live model input.

### Task 2 — Scapy feature feasibility and schemas

The notebook creates a feasibility table for the observed fields, with Linux/Pi computability decisions, rationale, and validation ideas. It defines:

- `LINUX_FEATURE_SCHEMA`: the observed feature set excluding `Label` (78 features in the current CSV).
- `RASPBERRY_PI_FEATURE_SCHEMA`: a proposed smaller, lower-state feature subset (23 features in the current notebook).

This second schema exists because the assignment asks for it. It does **not** mean the user owns a Raspberry Pi or that Pi runtime, memory, throughput, capture loss, or latency has been tested. Do not remove the comparison casually, but describe it accurately as a proposed schema evaluated on Linux.

### Task 3 — Scapy flow extractor

The collector is implemented directly in notebook cells. It:

- detects Linux and checks device-tree/CPU identification before calling a host a Raspberry Pi (ARM alone is not enough);
- supports IPv4/IPv6 TCP and UDP packet parsing;
- groups packets into bidirectional flows and tracks packet lengths, timestamps, flags, header lengths, and initial TCP windows;
- calculates the available flow-vector fields and writes completed flows to CSV;
- supports interface/filter/timeout/state-limit settings and graceful flushing on stop;
- keeps capture opt-in.

Important feature-parity limitation: active/idle and bulk features are placeholders (zero); subflow values are whole-flow approximations. The collector's output columns match the schema, but exact CICFlowMeter formula, direction, timeout, and unit parity has not been established for every field. Do not call it exporter-equivalent or use its generated data as validated production training data without reconciling these definitions. Packet capture may require root/CAP_NET_RAW and filter support.

In the restricted development environment used for one verification run, Scapy import attempted interface enumeration and was denied by the sandbox. The notebook now catches that `OSError`. Its integration check then exercised a constructed flow through preprocessing/model inference/logging, **not packet parsing**. On an unrestricted Linux machine with Scapy interface access, the same cell uses synthetic Scapy packets. Do not claim packet capture was tested in the restricted environment.

### Task 4 — Dataset preparation

The notebook creates `PLATFORM_DATASETS['linux']` and `PLATFORM_DATASETS['raspberry_pi']`. It:

- removes rows with missing/blank labels;
- uses the schemas above and excludes `Label` from features;
- coerces feature fields to numeric and treats infinities/malformed values as missing;
- makes reproducible stratified 70/15/15 train/validation/test partitions (`random_state=42`);
- fits median imputation and `StandardScaler` using training rows only, then applies them unchanged to validation/test rows;
- retains all rows and uses class weights for training instead of resampling;
- stores feature order, medians, scaler, labels, arrays, and class weights with each schema.

A duplicated source heading is represented by Pandas as `Fwd Header Length.1`; preserve this correspondence when mapping features.

### Task 5 — PyTorch models and training

Three compact models are trained per schema:

- MLP for tabular input;
- 1D CNN over the ordered feature vector;
- one-layer self-attention encoder over grouped neighboring features.

A small stratified tuning subset tries two configurations per model, then the chosen configuration is retrained on all training rows with early stopping against validation loss. Training uses weighted cross-entropy and saves model state plus feature order, class names, medians, and scaler parameters under `models/`. The test split is held out for Task 6. `RUN_TASK5_TRAINING=True` means a complete top-to-bottom run retrains all six models and takes several minutes on the available CPU; preserve the runnable default unless the user asks to change it.

The last full training run selected these best epochs (validation-loss criterion): Linux MLP 8, CNN 8, self-attention 5; proposed Pi-schema MLP 8, CNN 8, self-attention 7. These are training checkpoint-selection results, not test metrics.

### Task 6 — Evaluation already implemented

The notebook evaluates all six checkpoints against 33,862 test rows per schema, reporting accuracy, macro precision/recall/F1, DDoS precision/recall/F1, ROC-AUC, confusion matrices, false-positive/false-negative counts, single-flow CPU latency, checkpoint size, and process RSS measurements. Process RSS includes the notebook, dataset, and loaded models; it is not isolated per-model memory. Latency/RSS are laptop values, including for the proposed Pi schema.

Latest verification results (small timing variation between runs is expected):

| Schema evaluated on Linux | Model | Accuracy | Macro F1 | DDoS F1 | False positives | False negatives | Approx. single-flow latency |
|---|---|---:|---:|---:|---:|---:|---:|
| Linux feature schema | MLP | 0.9986 | 0.9986 | 0.9988 | 26 | 20 | 0.068 ms |
| Linux feature schema | 1D CNN | 0.9605 | 0.9593 | 0.9662 | 1,295 | 44 | 0.161 ms |
| Linux feature schema | Self-attention | 0.9985 | 0.9985 | 0.9987 | 23 | 27 | 0.373 ms |
| Proposed smaller schema (assignment's Pi configuration) | MLP | 0.9977 | 0.9977 | 0.9980 | 57 | 21 | 0.083 ms |
| Proposed smaller schema (assignment's Pi configuration) | 1D CNN | 0.9504 | 0.9495 | 0.9563 | 846 | 832 | 0.155 ms |
| Proposed smaller schema (assignment's Pi configuration) | Self-attention | 0.9962 | 0.9961 | 0.9966 | 98 | 31 | 0.371 ms |

The notebook chooses MLP for both feature schemas based on macro-F1 (with latency as tie-breaker). These are held-out results for a binary DDoS slice from the supplied CSV, not proof of performance on other attack types or on live traffic. Do not generalize beyond this split.

### Task 7 — Literature already documented

Two linked studies and published CICIDS2017 metrics are documented in notebook Markdown:

1. Wang et al. (2023), Fourier Neural Network with a Hadamard/Fourier block and high-energy frequency filtering. Published binary FNN2: accuracy 0.994, precision 0.985, recall 0.984, F1 0.984. DOI: <https://doi.org/10.1155/2023/8825587>.
2. Mohammadpour et al. (2022), an empirical CNN comparison within a survey; their two-layer 1D-CNN has 156,609 trainable parameters and reports accuracy 98.08%, precision 92.48%, recall 96.51%, F1 94.45%, false-alarm rate 1.60%. DOI: <https://doi.org/10.3390/app12168162>.

The notebook warns that features, label aggregation, split, preprocessing, and class balancing are not controlled head-to-head matches. Preserve that qualification; compare as context rather than rank claims.

### Task 8 — Deployment and integration already implemented

Task 8 chooses the MLP for each schema from Task 6, exports TorchScript files, and writes JSON metadata containing feature order and fitted training preprocessing. Dynamic int8 quantization is attempted for linear layers and retained only if the traced model has finite logits and is smaller than FP32.

- Linux export: dynamic int8 TorchScript retained, with only a small size reduction (about 0.02616 MiB FP32 to 0.02571 MiB int8); this is not a meaningful Pi or production benchmark.
- Proposed smaller-schema export: FP32 TorchScript retained (about 0.02033 MiB). Dynamic int8 was larger and not selected.
- `LiveFlowPredictor` applies the stored medians/scaler and invokes the exported TorchScript model.
- `AlertingFlowCollector` extends Task 3 output to write predicted flow labels/probabilities and log predicted attacks to a separate alert CSV.
- Actual capture remains opt-in. The available Linux machine is the only real target to evaluate. No Pi hardware validation exists.

The synthetic smoke check produced one flow prediction (BENIGN, attack probability near zero) and no alert in the sandbox fallback path. This is a plumbing check, not a labeled security finding. Held-out confusion matrices quantify dataset false positives/negatives; they are not live alert rates.

## Verification history and limits

The full notebook's code cells were executed sequentially in `.venv`, including the Task 5 training cell (about 4.4 minutes), all six Task 6 evaluations, export, and the fallback flow-to-model/logging smoke check. An additional run loaded the saved checkpoints and verified the final metrics and export changes. `nbformat` validation and Python syntax parsing passed. Normal `nbconvert --execute` could not start a Jupyter kernel in the restricted tool environment because kernel startup requires local sockets, which that sandbox denies; this is why verification used sequential in-process cell execution. The notebook code itself completed without exceptions in that runner.

## If continuing work

1. Inspect `main.ipynb` and this handoff before editing.
2. Keep the notebook self-contained. Do not create or move code to a Python module.
3. Keep the user's actual deployment/test narrative Linux-only. When assignment language requires the second platform, call it the proposed smaller schema evaluated on Linux; never report a Raspberry Pi measurement.
4. Preserve reproducibility, no test leakage, the distinction between validation and held-out test results, and all caveats about Scapy/CICFlowMeter feature mismatch.
5. If asked to change something, make the change in `main.ipynb`, update Markdown explanation, and verify notebook structure/code. Do not start a real network capture unless the user explicitly requests it.
