Metrics that matter for toxic prompt classification: 
- We want to minimize false negatives (classified safe, actually toxic)
- Look out most for Recall and Macro-F1
- Additional metrics: Accuracy, Precision

Variables: epochs, learning rate, model, dataset
Experiment 1, baseline:
- Seed: 42
- 10 epochs
- Dataset: JBB

New dataset: NVIDIA Aegis
Preprocessing plan:
1. Keep only unsafe records
2. Remove other/needs caution category
3. Extract the first category of every row and look @ distribution of categories
4. Predict the top 3 intent categories? Output label is a list. Or predict main intent category- that's more applicable to use case. 

| Experiment | Epochs | Learning Rate | Precisions | Recalls | Accuracy | Macro-F1 |
| ---------  | ------ | ------------- | ---------- | ------- | -------- | -------- | 
