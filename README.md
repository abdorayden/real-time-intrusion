# Task 1: CIC-IDS dataset exploration

This project notebook code inspects the supplied Friday afternoon DDoS CSV and produces the Task 1 dataset inventory and the Task 2 feature feasibility comparison and platform schemas. The source dataset is not modified.

## Files

- `main.ipynb` is the runnable notebook, with separate cells for Tasks 1 and 2.
- `main.py` contains the same code split into numbered Jupyter cells using `# %%` markers.
- `requirement.txt` lists the Python packages required for these Task 1 cells.
- `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` is the expected extracted dataset filename. The loader can also read the CSV directly from its ZIP archive.

## Run in Jupyter by copy and paste

1. Put `main.py` and the extracted CSV in the same folder as your notebook, or keep the ZIP there and change `DATA_PATH` in Cell 1 to the ZIP filename.
2. Install packages in a notebook cell:

   ```python
   %pip install -r requirement.txt
   ```

   If your notebook environment cannot access `requirement.txt`, use:

   ```python
   %pip install pandas ipython scapy
   ```

3. Open `main.py` in a text editor and copy each section marked `# %% [Cell N]` into a separate Jupyter code cell, in order. The `# %%` lines are explanatory markers; they can stay in the cell as comments.
4. Run the cells sequentially. Cell 1 sets the path, Cell 2 loads the data, and subsequent cells inspect and document it.
5. Review the generated feature table. The script reports the observed column names and types; its semantic descriptions should be checked against the CICFlowMeter documentation, especially the exporter-specific formulas and units marked for review.

## How to document your code in the README

Describe the goal, input data and source, environment/setup steps, how to run the notebook, and what each major cell produces. Record actual observations only after running the notebook: dataset dimensions, observed label counts, missing values, duplicate count, and any preprocessing decisions. Do not copy example or guessed results into your report. Include citations for dataset and field definitions required by your course, and state that the `Label` column is the target and is excluded from model input features.

## Scope and limitations

This implementation covers Tasks 1 and 2 only. It loads the CSV into memory when you execute Cell 2; it does not inspect or process the dataset during setup. The data consists of flow-level statistics, so many fields require multiple packets and flow tracking. Column-based classification and generated field descriptions are an initial documentation aid; validate each field's precise definition and units against the dataset/exporter documentation before relying on it.


## Raspberry Pi scope

The Pi schema is a proposed lower-state feature subset. All experiments in this project are run on the laptop, so Raspberry Pi throughput, capture drops, resource use, and inference latency are not measured. Report this as an unvalidated design comparison.


## Task 2 implementation notes

The per-feature table is generated from the observed CSV columns. A `Yes` means the value can in principle be reconstructed from packets and flow state; it does not guarantee exact parity unless the same flow direction, timeout, units, and feature formulas are used. CICFlowMeter builds bidirectional flows, with the first packet setting the forward direction; flow duration, timing, and bulk features therefore require state across multiple packets. See the [CICFlowMeter README](https://github.com/ahlashkari/CICFlowMeter/blob/master/ReadMe.txt) and [feature definitions](https://github.com/ahlashkari/CICFlowMeter/blob/master/src/main/java/cic/cs/unb/ca/jnetpcap/FlowFeature.java).

The Linux schema uses every observed input column except `Label`. The proposed Raspberry Pi schema is a smaller subset intended to reduce flow state and computation. It is not benchmarked because no Raspberry Pi is available.
