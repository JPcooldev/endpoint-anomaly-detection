---
name: summary-anomaly-detection-paper
description: >
  Write a short, plain-language summary of an anomaly-detection paper in
  literature/summaries.md. Use when the user requests a few bullet points,
  a brief paper summary, or invokes summary-anomaly-detection-paper.
  Cover the task, input processing, training objective, anomaly decision,
  model architecture, and data with a dummy example. Use
  read-anomaly-detection-paper for a full structured literature note.
---

# Summarize an anomaly-detection paper

Explain the paper in four content bullets so a reader can understand what
goes into the method, what it learns, and how it flags an anomaly.

## Read the source

Accept a local PDF, URL, arXiv id, or paper title. Read the paper's data and
method sections, including the training objective and detection procedure;
the abstract alone is insufficient. For a title or id, locate the paper and
prefer the published version when available. Existing literature notes can
help locate it, but verify technical details against the paper.

Explain specialist terms in plain language. Use the paper's actual method:
do not assume it uses sequences, neural networks, or normal-only training.
Write "not stated" for missing details instead of guessing. Use TeX for any
mathematical notation.

## Write the summary

Read `literature/summaries.md` before editing it, if it exists. Create it on
first use. Append a new paper; if the same title or paper URL is already
present, update that entry in place. Preserve all other summaries.

Use this structure, with one link bullet and four content bullets. Replace
the placeholders with the paper's details. Keep each bullet to a few short
sentences, without nested lists or a full literature review.

```markdown
## Paper title (year)

- link: URL
- **What they did:** The high-level task and what counts as an anomaly, such as detecting unusual sequences of system logs.
- **How it works:** Trace the input through preprocessing and representation to training and the final anomaly decision. State what the model learns to predict or reconstruct, the training objective and loss if given, whether training uses only normal activity or needs labels, and how the score or prediction becomes a flag.
- **Model:** Name the architecture, such as an LSTM or Transformer encoder, and explain any paper-specific changes. If there is no learned model, name the detector used instead.
- **Data:** Name the datasets and the actual input type and fields, such as raw log strings, parsed log-template IDs, command lines, or process events. Include a short, clearly labeled synthetic dummy example consistent with that input.
```

For the method bullet, include the details needed to follow the data flow:
for example, how records are parsed or tokenized, grouped or ordered into
windows or sequences, and encoded. Mention delimiters or special tokens
only when the method uses them. Distinguish a training task such as
next-log prediction from the detection rule, such as flagging an observed
next log that falls outside the model's most likely predictions. State
what receives the final decision: an event, sequence, session, or another
unit. Keep this explanation concrete and concise.

The dummy example illustrates the schema; it is not a quoted dataset row
or evidence about the paper. When helpful, show its processed form too,
using the preprocessing described by the paper.

## Finish

Tell the user which paper was added or updated and link to
`literature/summaries.md`. Mention any missing detail that prevents a clear
explanation of training or detection. This skill writes the short summary;
it does not require adding a full note to `literature/anomaly-detection.md`.
