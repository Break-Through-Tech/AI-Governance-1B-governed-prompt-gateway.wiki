# Model Optimization

Current observations:
- Detection model learned from ToxicChat: mostly toxic language like slurs, insults, inappropriate content
- Classification learned from JailbreakBench: mostly harmful requests, like malware, fraud, privacy- often worded politely
- Current gate blocks RUDE prompts but lets polite yet harmful prompts run through 

What we need:
- We need the detection part to catch INTENT along with outright rude language
- Proposal: Train a binary is_harmful detector on JBB's 160 training rows. Pipeline: If ToxicChat detector OR JBB's detector flags a prompt as unsafe, it's marked as unsafe and categorized. Evaluate the full pipeline on the 40 held-out prompts, report recall and precision. 