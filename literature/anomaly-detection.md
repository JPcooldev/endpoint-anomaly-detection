# Anomaly detection

## Papers

- [LogBERT: Log Anomaly Detection via BERT](https://doi.org/10.1109/IJCNN52387.2021.9534113) (2021, IJCNN). System logs. A small Transformer learns normal template sequences by filling masked templates, then flags a sequence when too many true templates fall outside its top predictions. Scoring a template from the rest of its session or time window transfers to endpoint streams. The closed template vocabulary, the known-normal training slice, and the sequence-level alarm do not.
- [DeepLog: Anomaly Detection and Diagnosis from System Logs through Deep Learning](https://doi.org/10.1145/3133956.3134015) (2017, CCS). System logs. An LSTM predicts the next parsed log key, and a second LSTM predicts parameter values, both trained on normal execution. Next-event scoring on a short history transfers to endpoint streams. The closed template vocabulary and the need for a known-benign training slice do not.

## Notes

### LogBERT: Log Anomaly Detection via BERT (2021)

#### Publication

- Title: LogBERT: Log Anomaly Detection via BERT. 2021. DOI: [10.1109/IJCNN52387.2021.9534113](https://doi.org/10.1109/IJCNN52387.2021.9534113). Version read: the IEEE conference paper, pages 1–8, from the NSF Public Access Repository copy of the Xplore PDF ([par.nsf.gov/biblio/10317798](https://par.nsf.gov/biblio/10317798)). That PDF carries the IJCNN 2021 copyright line. The arXiv preprint [2103.04475v1](https://arxiv.org/abs/2103.04475) is an earlier write-up. Its abstract does not name the two training tasks, and its sequence plot covers HDFS only.
- Peer review: 2021 International Joint Conference on Neural Networks (IJCNN), 18–22 July 2021, Shenzhen. Published by IEEE.
- Authors: Utah State University, Logan, UT, and the University of Arkansas, Fayetteville, AR. The method follows BERT's masked-token training (Devlin et al., 2018), DeepLog's top-candidate rule (Du et al., CCS 2017), and Deep SVDD's one-class sphere (Ruff et al., ICML 2018).


#### Problem

Decide whether a whole log sequence is abnormal, using a model trained on sequences treated as normal.

A log key is the fixed wording of a line after a parser replaces the changing parts with a placeholder. In their Blue Gene/L figure, `CE sym 0, at 0x0b8580c0, mask 0x10` becomes `CE sym <*>, at <*>, mask <*>`. A log sequence is an ordered list of those keys.

They position LogBERT against three families:

- Keyword and regular-expression checks. A line is flagged because it contains a word such as "fail", or because it matches a hand-written pattern. A sequence of ordinary-looking lines is missed. The rules also have to be written for each attack or fault they already know.
- Classical machine learning on a feature vector. A parser turns each line into a log key. A window of keys becomes a vector, for example with TF-IDF: a key scores high when it is common in the window and rare across windows. A decision tree or a support-vector machine needs anomalous examples. Those examples are scarce, so the usual substitute is a detector trained on normal windows only. Principal component analysis and one-class SVM are the ones they name. The vector does not keep the order of the keys. Hand-written rules sit in the same paragraph: they can be accurate on the scenarios they were written for, and a new scenario needs a new rule.
- Recurrent networks, especially the LSTM and the GRU. These read the keys in order and are trained to predict the next key. A sequence is flagged when the true next key is surprising. The hidden state is updated from one side. A bidirectional recurrent net reads both sides and still has trouble carrying a signal across a long sequence. Next-key training also does not pull different normal sequences toward one shared pattern.

Threat model: not stated. The paper does not say what an attacker can change, whether the log is intact, or which actions are in or out of scope. The harms it names are malicious attacks and malfunctions. The attack it describes in related work is one that shows up as the order of operations: each line can look ordinary, and the sequence is the wrong part. The experiments use fault and alert labels from the datasets below.

What they treat as an anomaly:

- During detection, a masked key is anomalous when the true key is outside the model's short list of likely keys.
- A sequence is anomalous when the number of such keys is greater than a tuned count.
- In the training story, a sequence is anomalous when the relationship among its keys differs from normal sequences, or when its sequence vector sits far from the normal sequences.

What receives a score:

- The decision in the tables is one sequence.
- On HDFS a sequence is one session.
- On BGL and Thunderbird a sequence is one time window.
- A single masked key is marked normal or not, and that mark is only a step toward the sequence decision. Keys that were not masked are not scored. The paper does not score a host, a user, or a graph.


#### Data

Domain: system logs from a distributed filesystem and two supercomputers. Endpoint process, file, registry, and network telemetry is absent.

HDFS. Hadoop map-reduce console logs, the Xu et al. collection, cited from their ICDM 2009 paper.

- Generated by Hadoop map-reduce jobs on Amazon EC2 nodes.
- 11,172,157 log messages, of which 284,818 are anomalous.
- Labels come from handcrafted rules.
- A sequence is one session, grouped by the session id in the line. In this collection that id is the block id. Average sequence length 19.
- 46 log keys in the dataset. The training slice contains 15 of them.
- Test set: 553,366 normal sequences and 10,647 anomalous sequences.

Blue Gene/L (BGL). Supercomputer console logs from Lawrence Livermore National Labs, the Oliner and Stearley collection.

- 4,747,963 log messages, of which 348,460 are anomalous.
- Alert and non-alert lines are marked by alert category tags. Alert lines are the anomalies.
- A sequence is a 5-minute time window. Average length 562.
- 334 log keys. The training slice contains 175 of them.
- Test set: 10,045 normal sequences and 2,630 anomalous sequences.
- The paper does not say when a window that mixes alert and non-alert lines is called anomalous.

Thunderbird-mini. A prefix of the Thunderbird supercomputer logs, also from Oliner and Stearley.

- The first 20,000,000 messages of the original log. The paper says 758,562 of those are anomalous.
- The paper does not restate the tag rule. Loghub, which this paper cites, uses the same first-column alert tag as BGL: a line whose first field is not `-` is an alert.
- A sequence is a 1-minute time window. Average length 326.
- 1,165 log keys. The training slice contains 866 of them.
- Test set: 71,155 normal sequences and 45,385 anomalous sequences.
- The paper does not say when a mixed window is called anomalous. The original collection is larger than this prefix. The paper's anomalous count is for the prefix.

For every dataset they train on about 5,000 normal sequences.

How a record looks. A raw line is parsed into a log key. The model sees the key id, not the words and not the replaced values.

- BGL, printed in the paper. A line carrying a timestamp, the node `R16-M1-N2-C:J17-U01`, and `RAS KERNEL INFO`, with message `CE sym 0, at 0x0b8580c0, mask 0x10`. The key is `CE sym <*>, at <*>, mask <*>`.
- BGL, the line the figure marks as the detailed event: `ddr: activating redundant bit steering: rank=0 symbol=0`. The key is `ddr: activating redundant bit steering: rank=<*> symbol=<*>`.
- HDFS and Thunderbird: no line is printed in the paper.


#### Approach

Training objective:

- The paper calls the training self-supervised. The targets are built from the normal sequences. Anomaly labels are not the training targets.
- Task 1, masked log key prediction (MLKP). The abstract calls the same task masked log message prediction. A fraction of the keys in a sequence are replaced by a MASK token. The model names the hidden key. The loss is cross-entropy: a penalty for putting low probability on the key that was hidden.
- Task 2, volume of hypersphere minimization (VHM). Take the vector that stands for each normal sequence and pull it toward the average of those vectors. The loss is the mean squared distance to that average. The weight on this loss is a scalar `α`.
- The training loss is the weighted sum of the two: cross-entropy plus `α` times the sphere loss.
- The optimizer, learning rate, batch size, and number of epochs are not stated. Whether the average that defines the sphere center is recomputed during training, and whether gradients flow into that average, is not stated.

Labels:

- Training uses only sequences treated as normal. Choosing that slice requires knowing which sequences are benign.
- The paper's reason is the scarcity of anomalous sequences. It does not train a classifier on attack labels.
- `g` and `r` are tuned on a validation set. The paper does not say how large that set is, whether it is a time slice, or whether it contains labeled anomalies. Figure 4 plots precision and recall against `g` on BGL, so that plot is computed with labels. The paper does not say that the plotted set is the validation set.

Normal data and the split:

- The normal training sequences are assumed clean. They are selected because they are normal.
- About 5,000 normal sequences are used for every dataset. The test counts above are listed separately.
- Whether those 5,000 are a random sample or a time prefix is not stated.
- The same mask ratio is used in training and in detection.

Representation:

- Drain, a streaming parser, turns each line into a log key. Drain walks a fixed-depth tree of tokens and groups lines that share a template. Changing tokens become `<*>`.
- The vocabulary is the set of keys the parser extracts. There is no frequency cutoff and no learned subword tokenizer.
- Training sees only the keys that occur in the training sequences: 15 on HDFS, 175 on BGL, 866 on Thunderbird. At test time a key that was absent from training is replaced by a special token. The paper does not say whether that token can appear in the candidate list.
- Each key is a row of an embedding matrix. The row size is 50. A fixed sinusoid vector is added so the model knows the position in the sequence. The sinusoid is not learned.
- Context inside the model is the other keys in the same sequence, on both sides of a masked key, plus the position. A DIST token is placed at the start. Its vector is the representation of the whole sequence.
- The session id is used only to cut HDFS into sequences. The clock is used only to cut BGL into 5-minute windows and Thunderbird into 1-minute windows. The step and the overlap of those windows are not stated.
- Node, user, and parent process are not separate features. The BGL node id is outside the extracted key, so the model does not see it. Parameter values are replaced by `<*>` and are not a second input.

Model:

- A Transformer encoder with two layers. Each layer lets a key look at every key in the sequence and build a new vector from that view. The encoder is trained from scratch on key ids. It is not the published English BERT model, and it does not start from BERT's weights. BERT is the source of the masked-token training and of the idea that one front token can stand for the sequence.
- Hidden size 256. The number of attention heads is not stated.
- MLKP reads the vector at each MASK position and produces a probability for every key.
- VHM reads the DIST vector. The center is the mean of the training sequences' DIST vectors. VHM is a training term. The main detector does not rank sequences by distance to that center.

Detection:

- Mask the same fraction of keys as in training. The draw is random.
- For each masked position, take the `g` keys with the highest probability. The true key is counted as normal when it is in that list. Otherwise that masked key is anomalous. This is the DeepLog candidate-list rule, applied to masked positions rather than to the next key.
- The sequence is anomalous when it has more than `r` anomalous masked keys.
- `g` and `r` are tuned on a validation set. The values used for the tables are not stated.
- Keys that were not masked do not contribute to `r`.
- When VHM is the only training task, in the ablation, a sequence is anomalous when its distance to the center exceeds a threshold. That threshold is not stated.


#### Evaluation

Metrics and labels:

- Precision, recall, and F1 score, on sequences.
- LogBERT's training loss does not use anomaly labels. The test metrics do. `g` and `r` are tuned on a validation set. The paper does not say whether that set is labeled.
- Anomaly classes are absent from the training sequences. The paper does not hold out attack types or fault types. A test anomaly is whatever the dataset marks as anomalous. The paper does not say whether those faults also occur in the part of the log that was discarded because it was anomalous.

Baselines, all scored in this paper's setup:

- PCA. Each sequence becomes a vector of key counts. PCA maps those vectors into a smaller space and flags sequences that do not fit. Run with Loglizer.
- One-class SVM. A boundary around normal feature vectors. Points outside are anomalies. The paper says the features come from normal data and does not say which features. Run with Loglizer.
- Isolation forest. Random trees split the feature space. A point that is isolated in few splits is an anomaly. Run with Loglizer.
- LogCluster. Sequences are compared with clusters of normal sequences. A sequence far from those clusters is an anomaly. Run with Loglizer.
- DeepLog. A recurrent network trained on normal key sequences, flagged from its key predictions. Run with LogDeep. This row is that reimplementation. It is not the F-measure reported in the CCS 2017 DeepLog paper.
- LogAnomaly. A deep model aimed at both the order of keys and how often keys occur. Run with LogDeep.

Scale:

- HDFS: 11,172,157 lines, average sequence length 19, 15 keys seen in training.
- BGL: 4,747,963 lines, average sequence length 562, 175 keys seen in training.
- Thunderbird: 20,000,000 lines in the prefix, average sequence length 326, 866 keys seen in training.
- Training uses about 5,000 normal sequences on each set. The test sets are the sequence counts in the data section.
- No throughput, latency, or memory figure is given.

Code and data:

- Author code: [HelenGuohx/logbert](https://github.com/HelenGuohx/logbert), linked from the paper.
- DeepLog and LogAnomaly baselines: [donglee-afar/logdeep](https://github.com/donglee-afar/logdeep), linked from the paper.
- The paper names the Loglizer package and does not give a URL. The public package is [logpai/loglizer](https://github.com/logpai/loglizer).
- The paper cites Loghub ([arXiv:2008.06448](https://arxiv.org/abs/2008.06448)). The datasets are on [logpai/loghub](https://github.com/logpai/loghub).
- BGL and Thunderbird are also in the [USENIX CFDR](https://www.usenix.org/cfdr-data) collection.
- HDFS is the Xu et al. collection.


#### Results

The paper's claim is that LogBERT has the highest F1 on all three datasets. The numbers below are sequence-level precision, recall, and F1 from Table II.

- LogBERT. HDFS 87.02 / 78.10 / 82.32. BGL 89.40 / 92.32 / 90.83. Thunderbird 96.75 / 96.52 / 96.64.
- DeepLog, LogDeep reimplementation. HDFS 88.44 / 69.49 / 77.34. BGL 89.74 / 82.78 / 86.12. Thunderbird 87.34 / 99.61 / 93.08.
- LogAnomaly. HDFS 94.15 / 40.47 / 56.19. BGL 73.12 / 76.09 / 74.08. Thunderbird 86.72 / 99.63 / 92.73.
- LogCluster. HDFS 99.26 / 37.08 / 53.99. BGL 95.46 / 64.01 / 76.63. Thunderbird 98.28 / 42.78 / 59.61.
- Isolation forest. HDFS 53.60 / 69.41 / 60.49. BGL 99.70 / 18.11 / 30.65. Thunderbird 34.45 / 1.68 / 3.20.
- PCA. HDFS 5.89 / 100.00 / 11.12. BGL 9.07 / 98.23 / 16.61. Thunderbird 37.35 / 100.00 / 54.39.
- One-class SVM. HDFS 2.54 / 100.00 / 4.95. BGL 1.06 / 12.24 / 1.96. Thunderbird 18.89 / 39.11 / 25.48.

On HDFS, DeepLog's precision is higher than LogBERT's and its recall is lower. On Thunderbird, DeepLog and LogAnomaly have higher recall than LogBERT and lower precision. The F1 gap over DeepLog, the next-best deep model in this table, is 4.98 on HDFS (82.32 versus 77.34), 4.71 on BGL (90.83 versus 86.12), and 3.56 on Thunderbird (96.64 versus 93.08).

Ablation, Table III. One training task at a time. The "both" row matches Table II.

- MLKP only. HDFS F1 78.09 (precision 77.54, recall 78.65). BGL F1 89.69 (precision 93.16, recall 86.46). Thunderbird F1 96.48 (precision 97.07, recall 95.90).
- VHM only, scored by distance to the center. HDFS F1 4.58 (precision 2.43, recall 39.17). BGL F1 54.22 (precision 71.04, recall 43.84). Thunderbird F1 49.42 (precision 56.58, recall 43.87).
- Both tasks. HDFS F1 82.32. BGL F1 90.83. Thunderbird F1 96.64.
- MLKP alone is already above the DeepLog F1 on every set. Adding VHM raises HDFS F1 from 78.09 to 82.32. On BGL the rise is 89.69 to 90.83. On Thunderbird it is 96.48 to 96.64.
- The paper ties that pattern to length. HDFS sequences average 19 keys, so a mask leaves little to predict from, and the sphere term helps. BGL averages 562 and Thunderbird averages 326, so the masked keys already carry most of the signal.

Visualization. Locally linear embedding projects the DIST vectors to two dimensions. The plot uses 1,000 normal and 1,000 anomalous sequences from each dataset.

- HDFS without VHM: the two classes are mixed. HDFS with both tasks: normal sequences group, and the classes separate.
- BGL and Thunderbird without VHM: the classes are already partly separated. With both tasks, the normal sequences sit in a tighter group.

Parameter plots, BGL only. The text does not give the setting used in the tables.

- Changing `α` leaves precision, recall, and F1 roughly stable. The paper's reason is that the mask loss dominates on long sequences.
- Raising the mask ratio from 0.1 to 0.5 raises F1 a little. Ratios above that lower it. Too many masks leave too little of the sequence.
- A larger candidate list `g` raises precision and lowers recall.

Where the gain comes from:

- Against PCA, isolation forest, and one-class SVM, the paper credits the sequence model. Those baselines use count-style vectors, so order is gone, and the detector changes at the same time. The paper does not separate those two changes.
- Against DeepLog, the paper credits the Transformer, because MLKP alone already has a higher F1. That comparison also changes the task, from next-key prediction to filling masked keys, and it uses this paper's 5,000-sequence slice and the LogDeep reimplementation. An LSTM trained on the same mask task is not reported.
- VHM is a small share of the F1 except on the short HDFS sequences. As a detector by itself, distance to the center is weak. The plots show that it does tighten the normal cloud.


#### Relevance here

- Filling a masked event type from the rest of a short window, then accepting it when it is among the `g` most likely types, transfers. The history can include events on both sides of the one being scored.
- The decision the paper actually reports is the sequence: more than `r` missed masks. An endpoint alert on one process start is a finer unit than that sequence rule.
- Training still needs a known-normal slice, here about 5,000 sequences. `g` and `r` are chosen on a validation set whose labels are not described. On an endpoint, knowing which hosts and which days are clean is the scarce label.
- The vocabulary is the parser's template list. Training sees 15 keys on HDFS, 175 on BGL, and 866 on Thunderbird. A key outside that list becomes one special token. Endpoint paths, command lines, and addresses are not a list of a few hundred templates.
- Drain drops the parameter values. A known template with a strange path or a strange address is invisible to this model. DeepLog's parameter check is the piece this detector does not have.
- The clock and the session id are used to cut sequences. They are not features. A 5-minute BGL window averages 562 keys. Attention over a window of that length is the cost the paper does not measure.
- The split is not described as a time split. Many keys appear only outside the 5,000 training sequences, and the paper does not test whether a later week looks different from the training slice.
- The sphere term is a one-class penalty on the sequence vector. In this paper it is not the alarm. Distance-only detection has F1 4.58 on HDFS.


#### Limits

Stated in the paper:

- The method is trained on a one-class set: normal sequences only. The conclusion names a harder setting, an unlabeled log that already mixes normal and anomalous sequences, as future work.
- The mask ratio and the candidate-list size move precision and recall. `α` matters less on the long BGL sequences.
- They suggest designing further self-supervised tasks, in the way BERT builds tasks around extra tokens.

Left open for this thesis:

- A known-normal training slice is required. `g` and `r` are tuned on a validation set. The size of that set, and whether it contains labeled anomalies, are not stated.
- The template vocabulary is closed. Parameter values are discarded. Unseen keys collapse to one special token, and the paper does not say how that token is scored.
- The train and test split is not stated to be by time, so the tables are not a drift result.
- Detection masks a random subset of keys and scores that draw once. The paper does not average several draws. Keys that stay visible are unchecked.
- How a BGL or Thunderbird window is labeled when it contains both alert and non-alert lines is not stated.
- No latency or throughput is reported.
- The F1 gain over DeepLog lines up with the masked Transformer. The ablation separates the sphere term from the mask task. It does not separate the Transformer from the mask task. On HDFS the sphere term is a real part of the gain. On Thunderbird it is about 0.16 F1.
- There is no population of hosts, no user, and no representation of an event that was never seen as a template.

---

### DeepLog: Anomaly Detection and Diagnosis from System Logs through Deep Learning (2017)

#### Publication

- Title: DeepLog: Anomaly Detection and Diagnosis from System Logs through Deep Learning. 2017. DOI: [10.1145/3133956.3134015](https://doi.org/10.1145/3133956.3134015). Version read: the authors' PDF of the conference paper, [cs.utah.edu/~lifeifei/papers/deeplog.pdf](http://www.cs.utah.edu/~lifeifei/papers/deeplog.pdf), which carries the CCS '17 copyright block. Pages 1285–1298.
- Peer review: ACM SIGSAC Conference on Computer and Communications Security (CCS), 30 October–3 November 2017, Dallas.
- Authors: School of Computing, University of Utah (Flux group and the TCloud project are acknowledged). Min Du and Feifei Li's Spell parser (ICDM 2016) is the streaming log parser this paper cites for turning free-text lines into log keys.



#### Problem

Detect an abnormal log line as it arrives, then show where it sits in the task so a person can see what went wrong.

A log key is the fixed wording of a line after the changing parts are replaced by `*`. `Took 0.61 seconds to deallocate network` and `Took 1.2 seconds to deallocate network` share the key `Took * seconds to deallocate network`. A session is one named unit of work. On HDFS that is one file block (`block_id`). On OpenStack it is one virtual machine (`instance_id`). Many lines belong to one session.

They argue that three older methods are not enough:

- Count vectors plus principal component analysis (PCA). Count how often each log key appears in a session. That list of counts is the session's vector. PCA finds the few directions in which normal count-vectors usually vary. A session is flagged when its counts do not lie along those directions. The order of the lines is ignored. The session has to finish before it can be scored.
- Invariant mining. Search the same count-vectors for simple rules that hold in most sessions, such as "key A appears exactly as often as key B." A session that breaks those rules is flagged. Order is ignored. A normal task that repeats a step a varying number of times breaks the rules too.
- Workflow automata. Build a small state machine for one task: each state is a log key, and each arrow is a legal next key. A line the machine cannot follow is an anomaly. Earlier systems learned that machine from a file that contains only repeats of a single task. A real log mixes tasks and threads, so the machine does not line up with the raw file.

They also set aside two other setups:

- Methods that read the whole log more than once. Those cannot alert while the system is still running.
- Classifiers trained on both normal lines and known attacks. A new attack type that was not in the training labels can be missed.

Threat model, as stated in the paper:

- The log is assumed intact. An attacker cannot edit the log, and cannot change the program so that it logs differently.
- In scope: attacks that make the running system misbehave, so the log pattern changes.
  - A denial-of-service slowdown, visible as unusual time gaps between lines.
  - Blind Return Oriented Programming (BROP). The attacker does not need the program's source or binary. A crash is the signal. Servers that restart after a crash leave many restart lines. The paper shows this as repeated `nginx` segfault lines.
  - An attack that aborts a task, so the sequence ends early or an exception line appears.
- In scope: attacks that a monitor writes down. The example is an intrusion-detection system logging a suspicious action.
- Out of scope, by the assumptions above: an attack whose only effect is to change or stop the log.

What is called an anomaly:

- The next log key is unlikely given the recent keys.
- A parameter value, or the time since the previous line, is far from the predicted value.
- Concrete cases they name: a key missing from a session, an extra key, an exception, a task that stops early, a slowdown, many restart lines, and a suspicious line from an intrusion-detection system.

What receives a score:

- One log line, given a short history of earlier lines.
- In the comparison tables, a session is abnormal if any line in it is flagged.
- After a flag, a per-task workflow shows where in the task the line sits. That workflow is for diagnosis. It is not the main detector.



#### Data

Domain: system logs. The sets are a distributed filesystem, a cloud control plane, a supercomputer, and a network-security challenge. Endpoint process, file, and registry telemetry is absent.

HDFS. Hadoop map-reduce console logs, previously used by Xu et al.

- Collected on more than 200 Amazon EC2 nodes.
- 11,197,954 log entries. About 2.9% are abnormal.
- Labels are from Hadoop domain experts. One example they give is a "write exception."
- A session is one block, grouped by `block_id`. There are 29 log keys.
- Training uses 4,855 normal sessions from the first 100,000 entries. That prefix also contains 1,638 abnormal sessions. DeepLog does not train on those.
- Test set: 553,366 normal sessions and 15,200 abnormal sessions.

OpenStack. Logs the authors collected.

- OpenStack Mitaka on CloudLab: one control node, one network node, eight compute nodes.
- 1,335,318 INFO lines from OpenStack's API, scheduler, and compute services (nova-api, nova-scheduler, nova-compute). About 7% are abnormal. Lines were forwarded with the Elastic Stack.
- A script drove virtual-machine lifecycles. A session is one machine, grouped by `instance_id`. There are 40 log keys.
- Table 3: 831 normal and 50 abnormal training sessions; 5,990 normal and 453 abnormal test sessions. DeepLog trains on the normal sessions. The abnormal training sessions are for the baseline that needs attack examples.
- Three faults were injected: a timeout in OpenStack's networking service (Neutron) during virtual-machine creation, an error from the virtualization library (libvirt) while destroying a machine, and a libvirt error during cleanup after destroy.
- OpenStack II is a separate run with a fixed `(Create Delete)+` pattern: 5,544 normal executions and 170 anomalous ones.

Blue Gene/L. Supercomputer logs from the USENIX CFDR collection.

- 4,747,963 entries, of which 348,460 are labeled anomalies.
- Many keys appear only in part of the trace. A time prefix does not contain every normal key.

VAST Challenge 2011, Mini Challenge 2 (Computer Networking Operations).

- Firewall and intrusion-detection logs.
- The challenge publishes a ground truth of suspicious activity.
- The size of the log is not stated.

BROP case study.

- Kernel lines from a server that restarts after a crash.
- The size of the log is not stated.

How a record looks. A free-text line is parsed into a log key plus a parameter vector. The vector holds the time since the previous line and the parameter values.

- OpenStack, from the paper, a virtual-machine deletion: `Took 0.61 seconds to deallocate network` becomes key `k2` with vector `[t2 − t1, 0.61]`.
- HDFS, a public line from the same Xu et al. collection, as redistributed by Loghub: `081110 214101 15116 INFO dfs.DataNode$PacketResponder: PacketResponder 0 for block blk_-703436021914343546 terminating`.
- BROP, as printed in the paper: `nginx[*]: segfault at * ip * sp * error * in nginx[*]`.



#### Approach

Training objective:

- The paper does not call this training unsupervised.
- Log-key model: predict which key comes next. That is multi-class classification. The loss is categorical cross-entropy, the usual penalty for putting low probability on the key that actually appeared.
- Parameter model: predict the next vector of numbers. The loss is mean squared error, the average squared gap between the prediction and the values that appeared.
- Weights are updated by gradient descent. The optimizer, learning rate, batch size, and number of epochs are not stated.

Labels:

- Training uses only executions treated as normal. Choosing that slice requires knowing which traffic is benign.
- On HDFS, the expert labels are what mark sessions as normal.
- On OpenStack, the authors generated the workload and kept the injected faults out of the normal sequences.
- DeepLog does not train on anomaly-class labels. The TF-IDF baseline does. TF-IDF here means: cut the log into time windows, score each key by how common it is in the window and how rare it is across windows, and train a yes/no classifier on those scores.

Normal data and the split:

- Normal training data is assumed clean.
- HDFS uses a time prefix: the first 100,000 entries.
- Blue Gene/L uses the first 1% of normal entries, or the first 10% of all entries. The rest is for detection.
- Whether the OpenStack split is random or by time is not stated.

Representation:

- Each log key becomes a one-hot vector: a 1 in that key's slot and 0 elsewhere. The model sees which template occurred, not the words.
- The closed set of keys is called `K`. HDFS has 29. OpenStack has 40.
- Context is a window of the `h` previous keys in the same sequence. Concurrent work is first separated with an identifier such as `block_id` or `instance_id`.
- There is no learned embedding of the raw text. There is no host, user, or parent-process field.
- Each key has its own parameter series: elapsed time and the numeric parameters. Each number is scaled by the training mean and standard deviation.
- Spell, their earlier streaming parser, is described as the way to extract keys. Which parser produced the keys in the reported runs is not stated.

Model:

- A stacked LSTM. An LSTM is a recurrent network: it keeps a memory of the keys it has just seen and uses that memory to predict the next one.
- Log-key defaults: `g = 9`, window `h = 10`, `L = 2` layers, `α = 64` memory units. `g` is how many of the most likely next keys still count as normal. `h` is how many previous keys the model sees.
- The last layer turns the memory into a probability for every key.
- A separate LSTM per key predicts that key's next parameter vector.
- Blue Gene/L settings: `L = 1`, `α = 256`, `g = 6`, `h = 3`.

Detection:

- A key is normal when it is one of the `g` most probable next keys. Otherwise the line is an execution-path anomaly.
- For parameters, compare the predicted vector with the observed one by mean squared error. Errors on a held-out slice of the training data are fit with a bell curve. An error far out in the tail is abnormal. The plots show the 98%, 99%, and 99.9% tails. Which tail is the decision threshold is not stated.
- The line is an anomaly if either check fails.
- The comparison tables then mark a whole session abnormal if any of its lines failed.
- They suggest setting `h` to the length of the shortest workflow, and `g` to the widest branch in the workflows.
- If a person says an alarm was a false positive, that example updates the weights. The model is not retrained from scratch.
- The per-task workflow is a state machine used after a detection, so a person can see the step that failed. They say it is a weaker detector: it misses dependencies between tasks, and it misses loops whose trip count varies.



#### Evaluation

Metrics and labels:

- False positives, false negatives, precision, recall, and F-measure. Precision is the share of alarms that are real anomalies. Recall is the share of real anomalies that were alarmed. F-measure balances the two.
- The log-key comparison is scored per session.
- DeepLog uses labels only at test time.
- HDFS anomalies are the benchmark's labeled sessions. The paper does not hold out attack types. Whether a test anomaly type also appears among the 1,638 unused abnormal sessions in the training prefix is not stated.
- OpenStack anomalies are the three injected faults. They are absent from the normal training sequences.
- Blue Gene/L uses that dataset's anomaly labels.
- VAST uses the challenge ground truth.

Baselines:

- PCA on session count-vectors. Offline. They report its best parameter setting.
- Invariant mining on the same count-vectors. Offline. Best parameter setting.
- N-gram on the same key sequence. This counts how often each key followed a given history in the training log. History length `N = 1` worked best, so the prediction uses only the previous key.
- TF-IDF plus an LSTM. This one is supervised: it trains on normal and abnormal windows.
- CloudSeer, a workflow detector for OpenStack, is discussed and not compared. The paper quotes CloudSeer's own OpenStack result: precision 83.08%, recall 90.00%.
- The parameter-value experiment has no baseline. It plots two injected slowdowns.
- The workflow experiment checks whether tasks can be separated. It does not report detection accuracy.

Scale:

- HDFS: 11,197,954 lines, 29 keys. They score more than 11,000,000 normal keys.
- OpenStack: 1,335,318 lines, 40 keys.
- Blue Gene/L: 4,747,963 lines.
- Prediction is about 1 ms per line on a workstation.
- With online updates on Blue Gene/L, the average cost per line, including an update when one is triggered, is 3.48 ms after the 1% slice and 2.46 ms after the 10% slice. Detection alone is 1.06 ms and 1.11 ms.
- The history window is 10 keys in the main setup and 3 keys on Blue Gene/L.

Code and data:

- The paper does not release code. Author code was not found.
- A third-party note points at `http://www.cs.utah.edu/~mind/papers/deeplog_misc.html`. That page is no longer available.
- Reimplementations by other people exist, including [logpai/deep-loglizer](https://github.com/logpai/deep-loglizer) and [wuyifan18/DeepLog](https://github.com/wuyifan18/DeepLog). They are not the authors' artifact.
- HDFS is the Xu et al. collection, originally at `http://people.iiis.tsinghua.edu.cn/~weixu/sospdata.html`, also on [Loghub](https://github.com/logpai/loghub).
- Blue Gene/L is [CFDR](https://www.usenix.org/cfdr-data).
- VAST Challenge 2011 Mini Challenge 2 is public.
- A download link for the authors' OpenStack logs is not stated.



#### Results

HDFS, session scoring, main comparison (`g = 9`):

- DeepLog: 833 false positives, 619 false negatives. Reported F-measure 96%, the best of the set.
- PCA: 277 false positives, 5,400 false negatives.
- Invariant mining: 2,122 false positives, 1,217 false negatives.
- N-gram: 1,360 false positives, 739 false negatives.
- TF-IDF: 95,833 false positives, 1,256 false negatives.
- On more than 11,000,000 normal keys: the top prediction matches 88.9%, the top 2 cover 96.1%, and `g = 5` covers 99.8%. At `g = 5` they miss one anomalous session, which they state as a 99.994% detection rate. That `g` is not the main comparison.

OpenStack, session scoring:

- OpenStack I: PCA precision 77%. Invariant mining has perfect recall and 2% precision. DeepLog F-measure 98%.
- OpenStack II, the regular `(Create Delete)+` run: PCA recall 2%. Invariant mining does well. DeepLog F-measure 97%.
- PCA and invariant mining score whole sessions, and only offline.

Parameter values, OpenStack virtual-machine creation:

- The network that copies the image is throttled at two moments, as a stand-in for a denial-of-service slowdown.
- Mean squared error spikes on key 53 (the time gap) and key 56 (`Took * seconds to build instance`).
- Keys 25 and 45 stay inside the plotted confidence intervals.

Blue Gene/L, online update. A person is assumed to mark every false positive:

- Recall stays 100% with or without the updates.
- First 1% of normal entries for training: precision goes from 0.16 to 0.82. F-measure goes from 0.27 to 0.90.
- First 10% of entries for training: precision goes from 0.16 to 0.88. F-measure goes from 0.28 to 0.93.
- They state that the updates cut the false-positive rate from 40.1% to 1.7% on the 1% slice, and from 38.2% to 1.1% on the 10% slice.

VAST 2011 Mini Challenge 2:

- Flagged: the day-1 denial of service, the day-1 port scan, both day-2 port scans, all as unexpected keys in the intrusion-detection log. The day-2 socially engineered attack is an unexpected key in the firewall log.
- Missed: the first appearance of an undocumented IP address.
- One false positive: a line that suddenly repeats many times. The challenge does not call that suspicious.

BROP:

- Shown as a repeated `nginx` segfault key. A model trained on normal restarts would treat that repetition as unexpected.
- No precision or recall is given.

Workflow construction on the OpenStack task log:

- Both separators recover every task. One walks the LSTM's next-key probabilities. The other clusters keys that often appear near each other.
- The clustering threshold `τ` works for values in `[0.85, 0.95]`. `τ = 1` fails when a background process inserts lines into a task.

Ablation, Figure 8. Layers, memory size, `g`, and window size are varied one at a time:

- They say F-measure stays stable.
- A larger `g` raises precision and lowers recall.
- The figure has no numeric table.

Where the gain comes from:

- Against the N-gram, they credit the LSTM with keeping longer and less regular patterns. The N-gram is strong at history length 1 and weakens as the window grows.
- Against PCA and invariant mining, two things change at once: the input is a key sequence instead of a session count-vector, and the detector is an LSTM. They do not separate those.
- On HDFS the N-gram's false-positive and false-negative counts are close to DeepLog's. The parsed key sequence does much of the work on that set.
- The OpenStack gap is larger. Count rules break when a normal lifecycle repeats stop, pause, and suspend a random number of times.



#### Relevance here

- Next-key prediction on a short history of event types transfers. Train it on traffic treated as benign. Call a line normal when the true next type is among the `g` most likely ones.
- Scoring one event, then optionally marking the whole session, matches looking at a process tree one event at a time.
- A separate check for odd arguments and odd time gaps also transfers. A known process name with a strange path is the parameter check. An unexpected next event type is the key check.
- The training set still has to be known-benign. HDFS uses expert labels to drop abnormal sessions. OpenStack uses a generated workload. On an endpoint, knowing which hosts and which days are clean is the scarce label.
- The vocabulary is a closed set of templates: 29 keys on HDFS, 40 on OpenStack. A template that never appeared in training is an anomaly by construction. That is why an unseen `ERROR` line is easy, and why Blue Gene/L precision is 0.16 until a person confirms the new normal keys. Endpoint paths, command lines, and addresses are not a set of size 40.
- Drift is a main result. Keys that show up only later look anomalous until the online update, and that update needs a person to mark false positives.
- The network costs about 1–3.5 ms per line on a workstation. The cost of the person who marks false positives is not measured.
- The threat model assumes the log is intact. An endpoint attacker who stops or edits telemetry is outside what this detector is designed to catch.



#### Limits

Stated in the paper:

- The training log can miss later normal paths. The model then needs user feedback.
- A workflow state machine misses dependencies between tasks, and it misses loops whose trip count varies. They use it for diagnosis.
- The log is assumed intact, and the program's logging code is assumed unchanged.
- `g` trades precision against recall. A long window costs more compute.
- Future work they name: try other recurrent networks, and join logs from several applications when a failure in one is caused by another.

Left open for this thesis:

- A known-benign training slice is still required.
- The template vocabulary is tiny and closed.
- Drift is handled by human labels.
- The paper does not separate the parser from the detector.
- On HDFS, the N-gram counts are close to the LSTM counts. The sequence of log keys, more than the depth of the network, carries that result.
- On OpenStack, the sequence model beats session counts.
- Neither experiment has an open set of entities, a population of hosts, or a representation trained to embed an event that was never seen as a template.

