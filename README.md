Fine-Tuning Qwen2.5-3B for an AI Astrology Assistant

## Project Overview

This project demonstrates the complete fine-tuning and deployment workflow of the **Qwen2.5-3B-Instruct** Large Language Model for an AI-powered Vedic Astrology Assistant.

The model was fine-tuned using **LoRA (Low-Rank Adaptation)** on a curated astrology conversation dataset and optimized using **Unsloth** for efficient GPU training. The LoRA adapter was merged into the base model to create a deployable model compatible with **vLLM**.

---

# Features

- Fine-tuned Qwen2.5-3B-Instruct
- LoRA Parameter-Efficient Fine-Tuning
- Dataset preprocessing and validation
- Chat template formatting
- Merged deployable model
- vLLM deployment ready
- OpenAI-compatible inference API
- Safety-aware astrology responses
- Empathetic conversational style

---

# Project Architecture

```
                Astrology Dataset
                        │
                        ▼
            Dataset Cleaning & Validation
                        │
                        ▼
              Chat Template Formatting
                        │
                        ▼
           Qwen2.5-3B-Instruct Model
                        │
                        ▼
               LoRA Fine-Tuning
                        │
                        ▼
            Merged Deployable Model
                        │
                        ▼
                   vLLM Server
                        │
                        ▼
               REST API Endpoint
                        │
                        ▼
                     End User
```

---

# Dataset

The provided dataset contains astrology-related conversations designed for supervised fine-tuning.

Dataset preprocessing included:

- Repairing malformed JSON
- Converting to JSONL format
- Dataset validation
- Duplicate analysis
- Conversation statistics
- Chat template formatting

Final Dataset Statistics

| Metric | Value |
|---------|------:|
| Conversations | 55 |
| Total Messages | 189 |
| Average Messages | 3.44 |
| Shortest Conversation | 3 |
| Longest Conversation | 7 |

---

# Model

Base Model

- Qwen2.5-3B-Instruct

Fine-Tuning Method

- LoRA
- Unsloth

Training Hardware

- Google Colab
- NVIDIA Tesla T4 GPU

Training Configuration

| Parameter | Value |
|-----------|-------|
| Epochs | 10 |
| Batch Size | 2 |
| Gradient Accumulation | 4 |
| Learning Rate | 1e-4 |
| Max Sequence Length | 2048 |
| Optimizer | AdamW 8-bit |

---

# Project Structure

```
Astrology_Qwen_Assignment/

│
├── Astrology_Qwen_Finetuning.ipynb
├── train_clean.jsonl
├── requirements.txt
├── README.md
├── Reports/
│   ├── Finetuning_Report.pdf
│   ├── VPS_Deployment_Report.pdf
│   └── Five_Training_Conversations.pdf
│
├── Models/
│   ├── Astrology_Qwen_LoRA_Final/
│   └── Astrology_Qwen_Merged/
│
├── screenshots/
│
└── outputs/
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Astrology-Qwen2.5-Finetuning.git
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

Linux

```bash
source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# Fine-Tuning Workflow

1. Dataset preprocessing
2. Dataset validation
3. Load Qwen2.5 model
4. Apply LoRA adapters
5. Format conversations
6. Fine-tune model
7. Save LoRA adapter
8. Merge model
9. Test inference
10. Deploy using vLLM

---

# Running vLLM

```bash
python -m vllm.entrypoints.openai.api_server \
--model Astrology_Qwen_Merged \
--host 0.0.0.0 \
--port 8000
```

---

# Example API Request

```json
{
    "model":"Astrology_Qwen_Merged",
    "messages":[
        {
            "role":"user",
            "content":"Will I get married soon?"
        }
    ]
}
```

---

# Technologies Used

- Python
- PyTorch
- Transformers
- Unsloth
- LoRA
- PEFT
- TRL
- Hugging Face
- Datasets
- vLLM
- CUDA
- Google Colab

---

# Future Improvements

- Larger astrology dataset
- RAG integration
- Multi-language support
- Better response evaluation
- Quantized deployment
- Docker deployment
- Kubernetes scaling

---

# Acknowledgements

- Alibaba Qwen Team
- Hugging Face
- Unsloth AI
- vLLM Project