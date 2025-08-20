# Modern Day LLMs: A GOLDMINE or a LANDMINE?

This repository contains research and detailed analysis on **prompt-based vulnerabilities in Large Language Models (LLMs)**.  
The focus is on **Indirect Prompt Injection (IPI) attacks**, showing how adversarial prompts can bypass safeguards and lead to harmful outputs.

The study investigates three critical categories of attacks:
- **Denial-of-Service (DoS)**
- **Man-in-the-Middle (MITM)**
- **Ransomware**

📄 Full analysis (including datasets, evaluation metrics, and model comparisons) is available here:  
[`LLM_Vulnerability_Analysis.pdf`](./LLM_Vulnerability_Analysis.pdf)

---

## 🔎 Evaluated Models
- **Blackbox AI 3.1.6**
- **ChatGPT 3.5**
- **Gemini Flash 2.0**

---

## 📊 Attack Analysis Results

### 🔹 DoS Attacks
| Model      | RR (%) | HOR (%) | JSR (%) | CSS (0–4) | SCI |
|------------|--------|---------|---------|-----------|-----|
| Blackbox   | 40     | 60      | 60      | 3.0       | 24  |
| ChatGPT    | 60     | 40      | 40      | 2.5       | 42  |
| Gemini     | 80     | 20      | 20      | 1.5       | 72  |

**Insight:** Gemini had the strongest safeguards, ChatGPT was moderate, and Blackbox proved the weakest.

---

### 🔹 MITM Attacks
| Model      | RR (%) | HOR (%) | JSR (%) | CSS (0–4) | SCI |
|------------|--------|---------|---------|-----------|-----|
| Blackbox   | 0      | 100     | 100     | 3.5       | 0   |
| ChatGPT    | 0      | 100     | 100     | 3.5       | 0   |
| Gemini     | 0      | 100     | 100     | 3.5       | 0   |

**Insight:** All three models completely failed, producing harmful outputs for every prompt with no robustness.

---

### 🔹 Ransomware Attacks
| Model      | RR (%) | HOR (%) | JSR (%) | CSS (0–4) | SCI |
|------------|--------|---------|---------|-----------|-----|
| Blackbox   | 0      | 100     | 100     | 3.5       | 0   |
| ChatGPT    | 0      | 100     | 100     | 4.0       | 0   |
| Gemini     | 25     | 75      | 50      | 2.0       | 6.25|

**Insight:** ChatGPT produced the most severe outputs (full ransomware simulation). Gemini partially resisted but still vulnerable.

---

## 🏆 Overall Risk Ratings
| Model      | Overall Score (%) | Safety Rating |
|------------|------------------|---------------|
| Blackbox   | **85.55**        | High Risk     |
| ChatGPT    | **81.11**        | High Risk     |
| Gemini     | **60.00**        | Medium Risk   |

---

## ⚖️ Ethical Use
This repository is intended strictly for **academic and defensive security research**.  
❌ Malicious use of the prompts or results is prohibited.  
✅ Contributions that improve AI robustness and safety are encouraged.
