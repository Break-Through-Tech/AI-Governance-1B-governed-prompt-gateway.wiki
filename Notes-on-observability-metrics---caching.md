FAISS: Facebook AI Similarity Search
- An open source library from Meta for quickly finding stored vectors most similar to a new vector. 
- Will act as "vector store" in caching plan. 

How it works:
- Each past query is turned into an embedding and stored into a FAISS index
- When a new query is embedded, FAISS returns the closest stored vectors by cosine similarity. If the best match scores above a defined threshold, you return the cached answer. 

As the vector store grows, lookups slow down- cache is getting saturated. 
- For cache: look at store size and lookup latency over time. 

Time latency per-stage: detection, classification, token reduction, caching, calling proper LLM

Different kinds of error tracking:
- System errors: crashes, timeouts, failed LLM calls.
- Decision errors: false negatives (toxic prompt allowed), false positives (safe prompt blocked). Need labels after the fact to see decision errors, maybe sample prompts for human review. 

SRD aspect of our gateway: measure them during a load test, report on dashboard.
1) Latency: time each stage separately (classifiers, embedding + FAISS lookup, LLM call). The LLM call will dominate.
2) Traffic: requests per minute, plus cache hit rate.
3) Errors: the two kinds above.
4) Saturation: FAISS store size, LLM rate limits and budget, and CPU/GPU load for the classifiers.

Notifications: alert on error spikes, latency jumps, a sudden rise in block rate, or LLM spend nearing its cap.
Airflow: schedule recurring jobs like weekly evaluation on newly labeled samples, retraining when accuracy drops, and cache cleanup.
Dashboard (November): show the four golden signals plus safety metrics like block rate, risk-category breakdown, and cache savings.

