# CIC-IDS exploration and real-time flow extraction

The single-file submission is `main.ipynb`. It contains Tasks 1–5: dataset inspection, feature schemas, Scapy flow extraction, platform-specific preprocessing, and PyTorch training for six models. The source dataset is not modified.

## Files

- `main.ipynb` is the complete notebook submission, with explanations in Markdown cells and implementations in code cells.
- `main.py` is a legacy copy of the Task 1 and Task 2 code; it is not needed to run or submit the notebook.
- `requirement.txt` lists the notebook's Python dependencies, including PyTorch for Task 5.
- `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` is the expected extracted dataset filename. The loader can also read the CSV directly from its ZIP archive.

## Run in Jupyter by copy and paste

1. Put the extracted CSV in the notebook's working directory, or change `DATA_PATH` in the first code cell to the ZIP filename.
2. Install packages in a notebook cell:

   ```python
   %pip install -r requirement.txt
   ```

   If your notebook environment cannot access `requirement.txt`, use:

   ```python
   %pip install pandas ipython scapy
   ```

3. Open `main.ipynb` and run the cells from top to bottom. Task 3 packet capture is opt-in; Task 5 trains the six models and saves their checkpoints in `models/`.
4. Review the generated dataset tables, preprocessing summaries, tuning results, validation curves, and saved checkpoints. Verify field meanings and exporter-specific formulas against the CICFlowMeter documentation before using live data for inference.

## How to document your code in the README

Describe the goal, input data and source, environment/setup steps, how to run the notebook, and what each major cell produces. Record actual observations only after running the notebook: dataset dimensions, observed label counts, missing values, duplicate count, and any preprocessing decisions. Do not copy example or guessed results into your report. Include citations for dataset and field definitions required by your course, and state that the `Label` column is the target and is excluded from model input features.

## Notebook scope and limitations

The notebook loads the CSV into memory when you execute Cell 2; it does not inspect or process the dataset during setup. The data consists of flow-level statistics, so many fields require multiple packets and flow tracking. Column-based classification and generated field descriptions are an initial documentation aid; validate each field's precise definition and units against the dataset/exporter documentation before relying on it.


## Raspberry Pi scope

The Pi schema is a proposed lower-state feature subset. All experiments in this project are run on the laptop, so Raspberry Pi throughput, capture drops, resource use, and inference latency are not measured. Report this as an unvalidated design comparison.


## Task 2 implementation notes

The per-feature table is generated from the observed CSV columns. A `Yes` means the value can in principle be reconstructed from packets and flow state; it does not guarantee exact parity unless the same flow direction, timeout, units, and feature formulas are used. CICFlowMeter builds bidirectional flows, with the first packet setting the forward direction; flow duration, timing, and bulk features therefore require state across multiple packets. See the [CICFlowMeter README](https://github.com/ahlashkari/CICFlowMeter/blob/master/ReadMe.txt) and [feature definitions](https://github.com/ahlashkari/CICFlowMeter/blob/master/src/main/java/cic/cs/unb/ca/jnetpcap/FlowFeature.java).

The Linux schema uses every observed input column except `Label`. The proposed Raspberry Pi schema is a smaller subset intended to reduce flow state and computation. It is not benchmarked because no Raspberry Pi is available.

## Task 3: live Scapy flow extraction

The Task 3 implementation is in code cells in `main.ipynb` so the notebook remains self-contained. It detects the host platform, captures IPv4/IPv6 TCP and UDP packets, tracks bidirectional flows, calculates feature rows, and writes CSV. Capture is opt-in and generally requires root privileges or `CAP_NET_RAW`. CICFlowMeter active/idle and bulk fields remain documented placeholders until their exporter-specific formulas are matched. Only laptop execution is available; Raspberry Pi runtime and throughput remain unmeasured.
