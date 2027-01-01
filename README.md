# Adwait Bapat

I’m a graduate student at CU Boulder focused on machine learning systems and backend engineering. I’m looking for software engineering and ML engineering roles.

I work on model serving, reliable event processing and applied machine learning. My projects measure how design choices affect throughput, latency and model accuracy.

**Interactive demos** · [Check a product recall](https://adwait-ctrl.github.io/recall-lens/) · [Plan a Dublin bike transfer](https://adwait-ctrl.github.io/dockshift/) · [Explore Great Britain’s peak electricity demand](https://adwait-ctrl.github.io/gridpeak/)

## Selected projects

### [GPT-2 XL inference](https://github.com/AdwaiT-ctrl/ai-lab-6)

Continuous batching raised throughput from **763 to 1,061 tokens/s** on a 400-request benchmark with a 4 GB KV cache. The 90th percentile completion time fell from 31.1 to 23.3 seconds.

[Scheduler](https://github.com/AdwaiT-ctrl/ai-lab-6/blob/main/engine.py) · [Paged cache](https://github.com/AdwaiT-ctrl/ai-lab-6/blob/main/paged.py) · [Benchmark output](https://github.com/AdwaiT-ctrl/ai-lab-6/blob/main/results/serve-4gb.txt)

### [FireWatch](https://github.com/AdwaiT-ctrl/firewatch)

I built a local service that matches replayed wildfire detections to saved locations. A persistent SQLite queue handles duplicate events, delayed retries and worker restarts. The dashboard shows why each event produced an alert or was rejected.

[Watch the demo](https://youtu.be/eTjVr8YoKZw) · [Validation results](https://github.com/AdwaiT-ctrl/firewatch/blob/main/FireWatch-validation.json) · [Explore the service](https://github.com/AdwaiT-ctrl/firewatch/blob/main/firewatch/server.py)

### [Air quality classification across 24 Indian cities](https://github.com/AdwaiT-ctrl/aqi-project-portfolio)

I compared seven classifiers using same-day pollutant readings. The RBF SVM classified **90.71% of 3,702 city-days** correctly in the 2020 holdout. Accuracy was 88.54% in the two cities absent from training.

[Results by model and city](https://github.com/AdwaiT-ctrl/aqi-project-portfolio#results-on-later-dates) · [Evaluation code](https://github.com/AdwaiT-ctrl/aqi-project-portfolio/blob/main/module3_models.py)

## More work

| Project | Engineering focus |
| --- | --- |
| [RecallLens](https://github.com/AdwaiT-ctrl/recall-lens) | Combined keyword and vector search across 1,878 U.S. recall notices. In a [replay of 496 caption searches](https://adwait-ctrl.github.io/recall-lens/#report), the model flagged **26 of 33 ranking errors** in 50 reviews. [Watch the 30-second demo](https://adwait-ctrl.github.io/recall-lens/demo.mp4) |
| [CloudPulse](https://github.com/AdwaiT-ctrl/cloudpulse) | Traced cloud cost anomalies to Kubernetes resources and generated patches for review. [Replaying 12,360 simulated billing messages](https://github.com/AdwaiT-ctrl/cloudpulse#measured-results) produced **zero duplicate charges**. |
| [DockShift](https://github.com/AdwaiT-ctrl/dockshift) | Used demand forecasts and mixed-integer optimization to plan transfers across 115 Dublin bike stations. The planner beat a reactive policy on **[57 of 84 simulated shifts](https://github.com/AdwaiT-ctrl/dockshift#dispatch-quality)**. |
| [GridPeak](https://github.com/AdwaiT-ctrl/gridpeak) | Predicted next-day electricity demand peaks in Great Britain. Gradient boosting reduced mean absolute error by **23.2%** against a weekly baseline in the [90-day reference backtest ending December 2025](https://github.com/AdwaiT-ctrl/gridpeak#backtest-and-interpretation). |
| [LoRA and full fine-tuning](https://github.com/AdwaiT-ctrl/ai-assignment-5) | Compared four adapter ranks on 630 held-out restaurant records. Rank 64 scored 63.01 BLEU against 63.21 for full fine-tuning. |
| [Distributed transformer training](https://github.com/AdwaiT-ctrl/ai-assignment-4) | Implemented data, tensor and pipeline parallelism in PyTorch, with tests for gradient synchronization, layer partitioning and pipeline schedules. |
| [Character-level transformers](https://github.com/AdwaiT-ctrl/A2-FInal) | Connected a PyTorch decoder-only transformer to causal masking tests, corpus evaluation and pairwise judgments. |
| [ClinsightAI](https://github.com/AdwaiT-ctrl/Hackverse-2026) | Our Hackverse team built a Streamlit dashboard for exploring patient feedback through review themes, rating distributions and text embeddings. |
| [REST and gRPC](https://github.com/AdwaiT-ctrl/lab6-rest-vs-grpc) | Compared the same operations on one host, across a cloud zone and across regions. |
