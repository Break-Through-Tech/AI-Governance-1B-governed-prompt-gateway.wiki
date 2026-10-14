Cache hit: the best match’s score is at or above the threshold, so you return the stored response.
Cache miss: no match is good enough, so the query continues on to routing and the LLM.

After token reduction, here's the high-level semantic similarity search:
1. The query has to become a vector, using an embedding model. TODO: look up embedding models. 
2. Run faiss.normalize_L2() on the query vector. Stored vectors get normalized the same way when they’re added. TODO: Look at FAISS and integrate it. 
3. Ask FAISS for the single closest vector (k=1). It returns a similarity score and an ID. 
4. Look up that ID in SQLite. If created_at is older than X days, treat it as a miss.
5. If the score is at or above the threshold, it’s a hit and you return the cached response. Start around 0.90, then tune it using pairs of queries you know should and shouldn’t match.