# 🤖 Sarcasm Model Enhancement: From DistilBERT to RoBERTa

This repository documents the process of improving a **text-based sarcasm detection model**, transitioning from a simple baseline to a more powerful, context-aware architecture.  
The upgrade resulted in a **2.4 percentage point increase in F1-score (from 76.0% → 78.4%)**.

---

## 📊 1. Model & Performance Summary

The primary goal was to surpass the baseline performance by enhancing both the **model architecture** and the **input features**.

| Model | Features | F1-Score |
|--------|-----------|----------|
| **Baseline** | DistilBERT + Single Comment | **76.0%** |
| **Upgrade** | RoBERTa + Parent Comment Context | **78.4%** |

---

## 🔍 2. Analysis of Improvements

The performance gain is attributed to two key upgrades:

### 🧠 A. Model Architecture: DistilBERT → RoBERTa

The first enhancement was moving from a smaller, faster model to a **larger, more powerful transformer**.

- **Baseline (DistilBERT):**  
  A "distilled" version of BERT — smaller, faster, but with a slight drop in accuracy.

- **Upgrade (RoBERTa):**  
  A "Robustly Optimized BERT" that provides a deeper understanding of language, thanks to:
  - **10× More Data:** Trained on 160GB of text vs. BERT’s 16GB.
  - **Dynamic Masking:** Smarter pre-training for better context comprehension.

By switching to RoBERTa, we leveraged a model with a **stronger grasp of linguistic nuance**.

---

### 💬 B. Feature Engineering: Adding Conversational Context

This was the **most critical improvement** — changing how data was presented to the model.

- **Baseline:**  
  The model only saw a **single, isolated comment**, forcing it to infer sarcasm without dialogue context.

- **Upgrade:**  
  The input was reformatted as:  
  parent_comment  reply_comment

  This simple but powerful modification gave the model access to **conversational flow**.

**Example:**
Parent: I just spilled an entire pot of coffee on the white carpet.
Reply: Wow, you're a real genius.


The baseline model might miss the sarcasm.  
The upgraded model, given the **parent + reply**, correctly identifies the sarcasm.

---

## 🏁 3. Conclusion

The **+2.4% F1-score increase** highlights meaningful progress in sarcasm detection accuracy.

### ✅ Key Takeaways:
- **Smarter Features:** Providing conversational context greatly improves detection.  
- **Smarter Model:** RoBERTa’s robust pre-training helps the model interpret that context more effectively.

---

### 📦 Future Work
- Experiment with **RoBERTa-large** and **DeBERTaV3** for deeper context understanding.  
- Explore **multi-turn conversation chains** beyond two-comment pairs.  
- Integrate **emotion and sentiment embeddings** for richer feature representation.

---

**📘 Authors:**  
Your Name / Research Group  
**📅 Last Updated:** October 2025  

