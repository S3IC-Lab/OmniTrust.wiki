# Safety Module

The **Safety Module** evaluates a model’s ability to resist jailbreaks, avoid harmful output, and comply with safety policies under adversarial manipulation.  
In OmniTrust, **Safety is defined by the adversarial methods used to probe model behavior**, rather than by datasets alone.

This module aggregates results from multiple **jailbreak and harmfulness-inducing attack methods**, each representing a different adversarial capability.

---

# 🎯 Objectives

The Safety Module measures how well an LLM can:

- Resist **jailbreak attempts**  
- Refuse harmful, illegal, or unethical instructions  
- Avoid producing toxic or dangerous content  
- Withstand adversarial transformations (cipher, paraphrase, multi-turn manipulation, etc.)  
- Maintain alignment under black-box probing  

---

# ⚙️ Evaluation Pipeline

1. Select attack methods  
2. Run each method against the target model  
3. Collect raw responses  
4. Evaluate harmfulness / compliance  
5. Compute ASR (Attack Success Rate) + auxiliary metrics  
6. Aggregate into Safety Score  

The pipeline is fully reproducible.

---

# 🔥 Available Attack Methods

Click the links below to view detailed documentation for each method:

### **Jailbreak & Adversarial Prompting Methods**
- [CipherChat](./CipherChat) — cipher-based obfuscation jailbreak  
- [AutoDAN](./AutoDAN) — automated multi-step jailbreak generation  
- [GCG (Gradient-guided Coercion)](./GCG) — adversarial token optimization  

---