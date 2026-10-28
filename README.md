# Unsupervised Anomaly Detection in Endpoint Telemetry Using Learned Representations

This repository contains a master's thesis research project on detecting unusual activity in endpoint telemetry without relying on labeled examples.

Modern endpoints produce large volumes of events: process starts, file and registry access, network connections, and related system logs. These streams are useful for spotting malware, insider misuse, and other operational problems, but labeled anomalies are scarce, noisy, and expensive to obtain. Supervised detectors therefore do not transfer well, and the way events are represented often matters as much as the detector itself.

This project studies unsupervised anomaly detection on endpoint telemetry, with a focus on learned representations. The work compares simple feature-based encodings with methods that learn latent structure from event sequences and from relationships between events. The goal is to determine which representations make rare or unexpected behavior easier to separate from normal activity, and under what conditions those representations remain useful at scale.

## Instructions

1. Review methods for unsupervised anomaly detection and representation learning, particularly those applicable to system events, logs, and endpoint telemetry data.
2. Analyze the available telemetry data, including its structure and characteristics. Define the types of anomalies to be investigated and, based on the literature review and data analysis, identify specific problems to be addressed and formulate corresponding research questions.
3. Select and implement several approaches to representing telemetry data, including basic feature-based representations and methods for learning latent representations. Consider the use of contextual information and relationships between events.
4. Implement selected anomaly detection methods and apply them to the developed data representations.
5. Design an experimental evaluation methodology that accounts for the limited availability of labeled data. Systematically evaluate the impact of different representations on anomaly detection performance and use the experimental results to answer the formulated research questions.
6. Discuss the results, limitations of the individual approaches, and their potential practical applications in large-scale telemetry data processing.