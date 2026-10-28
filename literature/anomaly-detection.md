# Anomaly detection

## Papers

- [DeepLog: Anomaly Detection and Diagnosis from System Logs through Deep Learning](https://doi.org/10.1145/3133956.3134015) (2017, CCS). System logs. An LSTM predicts the next parsed log key, and a second LSTM predicts parameter values, both trained on normal execution. Next-event scoring on a short history transfers to endpoint streams. The closed template vocabulary and the need for a known-benign training slice do not.

## Notes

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

