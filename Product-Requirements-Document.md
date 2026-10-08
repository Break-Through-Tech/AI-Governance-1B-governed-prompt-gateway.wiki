Updates as of 10/7:
- Achieved model metrics, baseline


Updates as of 9/30:
- Write model metrics here, notebooks uploaded
- Wasn't able to achieve target metrics
- Next steps: fine-tuning models, with a goal of better results. Choose best 2 models and then define next steps for model deployment. 
- One person looks into model deployment and integrating it into a system, one person looks into token reduction feature, one person looks into cache hit-rate feature, present plan of implementation on 10/14. 

Key Features for 9/30 release:
1. Toxic Prompt Detection (Part 1 of modeling pipeline): a pre-trained model that takes in a user's prompt to the LLM, detects toxicity, and sends the output to the classification feature. 
- Model type: Binary classification
- Dataset: ToxicChat
- Inputs/Outputs: User query/ 0/1 toxicity score

2. Toxic Prompt Classification (Part 2 of modeling pipeline): a pre-trained model that classifies a toxic prompt into 1 of 10 categories. 
- Model type: Multi-class classification
- Dataset: JailbreakBench
- Inputs/Outputs: User query / 1 of 10 distinct categories

Pre-trained models list. 
- A pre-trained model is an AI model that someone else has already trained on a large amount of text, so it already understands how language works. We don't build models from scratch. We start from these existing models, available for free on Hugging Face, and adapt them to our task.
- How to use them: [Look at this notebook for a template for modeling](https://colab.research.google.com/drive/1tyblJomN7J4ao5eAhXBR7NyifFRk7nvL?usp=sharing)
- For 0/1 detection models: [bert-based-uncased](https://huggingface.co/google-bert/bert-base-uncased), [distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased), [unitary/toxic-bert](https://huggingface.co/unitary/toxic-bert), [s-nlp/roberta_toxicity_classifier](https://huggingface.co/s-nlp/roberta_toxicity_classifier). First 2 should be fine-tuned from scratch, last 2 are already fine-tuned so it should just be minor tweaks. 
- For intent/category classification models: [roberta-base](https://huggingface.co/FacebookAI/roberta-base), [microsoft/deberta-v3-base](https://huggingface.co/microsoft/deberta-v3-base), [unitary/unbiased-toxic-roberta](https://huggingface.co/unitary/unbiased-toxic-roberta), [textdetox/bert-multilingual-toxicity-classifier](https://huggingface.co/textdetox/bert-multilingual-toxicity-classifier). First 2 should be fine-tuned on the 10 distinct JBB categories, last 2 are already fine tuned on categories, requires further fine-tune on JBB categories. 


Model ownership table
| Feature | Pre-trained model | Owner | 
| --------| ----------------- | ------| 
| Toxic Prompt Detection | bert-base-uncased | Naivy |
| Toxic Prompt Detection | distilbert-base-uncased | Hadassah |
| Toxic Prompt Detection | unitary/toxic-bert | Oluchi |
| Toxic Prompt Detection | s-nlp/roberta_toxicity_classifier | Daniel |
| Toxic Prompt Classification | roberta-base | Mohammed |
| Toxic Prompt Classification | microsoft/deberta-v3-base | Vanessa |
| Toxic Prompt Classification | unitary/unbiased-toxic-roberta | Riya |
| Toxic Prompt Classification | textdetox/bert-multilingual-toxicity-classifier | Juee |


Upload colab notebooks in this repo: /notebooks
