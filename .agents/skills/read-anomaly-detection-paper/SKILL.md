---
name: read-anomaly-detection-paper
description: >
  Read an anomaly-detection paper and add a structured note to
  literature/anomaly-detection.md, with a short entry in the paper list at
  the top. Cover publication standing, problem and threat model, data,
  training objective and the benign-data assumption, representation, model,
  detection, evaluation, results, relevance to unsupervised endpoint
  telemetry, and limitations.
  Use when the user asks to read, scan, summarize, or take notes on an
  anomaly-detection paper, or runs /read-anomaly-detection-paper.
---

# Read an anomaly-detection paper

This repo is a master's thesis on unsupervised anomaly detection in endpoint telemetry using learned representations. Events include process starts, file and registry access, network connections, and related logs. Labels are scarce. The question is which representations separate rare behavior from normal activity at scale.

Read the paper the user names, then add it to `literature/anomaly-detection.md`. That file is the only literature note for this skill. Put a list of papers with a short description at the top, and the full note for each paper under that list.

## Read the paper

The user may pass a local PDF, a URL, an arXiv id, or a title, including as the slash-command argument.

- A local PDF: read it with the file reader, page by page, through the method, experiments, and limitations. The abstract is not enough.
- A URL: fetch the page or the PDF, then read the same sections.
- A title or id only: find the paper, prefer the published version when one exists, and record which version was read.

Write "not stated" for anything the paper does not say. For venue status, the authors' prior work, and a dataset example, search once before using "not found". Do not invent authors' reputations, dataset rows, losses, or metrics.

## Update the literature file

Read `literature/anomaly-detection.md` before editing it. Preserve every other paper.

If the file is empty or missing the structure below, create it. If this paper is already there (same title or same URL), replace its list entry and its note.

Keep `## Papers` in year-descending order, then title. Each entry is one or two sentences: domain, method, and what does or does not transfer to endpoint telemetry.

Separate each paper note under `## Notes` with a line that contains only `---`.

```markdown
# Anomaly detection

## Papers

- [Title](url) (Year, venue or preprint). Domain, method, and what transfers to endpoint telemetry.

## Notes

### Title (Year)

---

### Title (Year)
```

## Note

Use these sections, in this order.

Write for a reader who knows anomaly detection but not this paper's methods. The first time a specialist term appears, say what it does in plain words. A short example from the paper is better than the name alone.

Prefer short bullets. Give each dataset, each baseline, and each result setting its own bullet. Keep each number on the same bullet as its dataset and split.

### Publication

- Title, year, and link (DOI or arXiv). Name the version read.
- Peer review: journal or conference name and year, including "accepted, to appear". Otherwise name the preprint archive. If a search does not settle it, write "not found".
- Authors: do not copy the full author line. Name a person only when they are well known in anomaly detection, representation learning, or security telemetry, or when a specific earlier paper of theirs is the direct predecessor. For each named person, one clause on that related work. Always give the author group's affiliations (lab or company), even when no individual is named.

### Problem

- The problem they solve, and the current approaches they position against. Explain each approach in plain words.
- Threat model: who the attacker is, what they can and cannot do, and which attacks are in scope. If the paper states none, write "not stated".
- What they treat as an anomaly.
- Whether that anomaly is a single event, a sequence or window, or a host, user, or graph.

### Data

- Domain: endpoint, logs, network, or name the other domain.
- Each dataset as its own bullets: what it contains, the scale if given, and where labels come from (rules, simulated attacks, an existing benchmark, or none).
- How a record looks. Take a short real example from the paper or the dataset source. If no example is public, describe the fields and write "no example found".

### Approach

- Training objective, as the paper classifies it: supervised, self-supervised, or unsupervised. State the objective in words and name the loss. If no loss is given, write "not stated".
- If the paper says labels are unnecessary, answer this directly: does training use only data treated as benign, and does that require knowing which traffic is benign?
- Whether "normal" training data is assumed clean, and whether the split is random or by time.
- Representation: hand-crafted features, embeddings, sequences, or graphs, and what context is included (time, host, user, parent process, neighborhood, or other). Say how those features are chosen, or, for text, how the token vocabulary is built: a fixed field list, a parser, a frequency cutoff, or a learned tokenizer. If the paper does not say, write "not stated".
- Model: the architecture, and what that model is trained to do when that differs from the loss above.
- Detection: reconstruction error, distance, likelihood, one-class score, classifier probability, or another score; the threshold rule; the unit that receives a score (event, window, host, or graph).

### Evaluation

- Metrics, baselines, and which labels are used at test time. Say whether test anomalies are held-out attack types or classes also seen in training.
- Any result about rare events or scale (events, hosts, sequence length, throughput).
- Whether code and data are released, with links. If the paper is silent and a short search finds nothing, write "not found".

### Results

- The findings the paper emphasizes, with the headline numbers and their setting.
- Ablations, when present.
- What the gain is attributed to: representation, detector, features, or data. If the paper does not separate these, say so.

### Relevance here

What transfers to unsupervised detection on endpoint telemetry, and what does not. Cover labels, data volume, concept drift, and operational cost.

### Limits

Limitations the paper states. Then what it leaves out that matters for this thesis: labels, volume, drift, operational cost, and whether the representation, rather than the detector, did the work.

## Finish

Tell the user the new `## Papers` line and that the full note is in `literature/anomaly-detection.md`. Name any "not stated" or "not found" item that changes how the paper can be used.
