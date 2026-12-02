---
base_model: Qwen/Qwen2.5-1.5B-Instruct
library_name: peft
pipeline_tag: text-generation
tags:
  - lora
  - peft
  - transformers
  - investiq
  - financial-metrics
---

# InvestIQ Fine-Tuned Qwen 1.5B Adapter

## Model Summary

This model is a LoRA fine-tuned adapter based on Qwen2.5-1.5B-Instruct. It was developed as part of a university project at Metropolia University of Applied Sciences, Finland for the InvestIQ AI Investment Analytics Platform.

The fine-tuning process uses a custom dataset containing financial metric definitions to adapt the base language model for financial terminology and metric-related tasks within the InvestIQ project.

This repository contains the fine-tuned adapter rather than a complete standalone base model.

## Model Details

### Model Description

- **Developed by:** Dinal Maha Vidanelage, Olga Chitembo, Sandip Ranjit, Twe He Gam
- **Model type:** Causal language model with a LoRA adapter
- **Language:** English
- **Fine-tuning method:** Low-Rank Adaptation (LoRA)
- **Base model:** Qwen/Qwen2.5-1.5B-Instruct
- **PEFT version:** 0.21.0
- **Task:** Text generation

### Model Sources

- **Base model:** [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)
- **Adapter repository:** Not publicly published

## Uses

### Direct Use

The adapter is intended to be loaded together with its original Qwen2.5-1.5B-Instruct base model.

It is designed for experimentation with financial terminology and metric-related text generation.

### Downstream Use

The adapter was developed for integration into the InvestIQ AI Investment Analytics Platform.

Potential downstream applications include:

- Explaining financial metrics and terminology.
- Supporting financial-data interpretation workflows.
- Providing language-model functionality within an investment analytics application.

The model should be treated as an experimental component rather than a validated financial advisory system.

### Out-of-Scope Use

- Providing personalized investment recommendations.
- Making autonomous trading decisions.
- Predicting guaranteed stock-market returns.
- Replacing professional financial advice.
- Making decisions based on incomplete or unverified financial information.

## Bias, Risks, and Limitations

The model inherits limitations from its base model and fine-tuning dataset.

Its training dataset is relatively small, containing 158 records. Therefore, its ability to generalize to unfamiliar financial topics and complex financial questions may be limited.

Generated information can be incomplete, inaccurate, or misleading. The model may also produce plausible-sounding but incorrect explanations.

### Recommendations

- Verify generated financial information against reliable sources.
- Do not use the model as the sole basis for investment decisions.
- Evaluate outputs on questions that were not included in training.
- Use additional validation before deploying the model in production.

## How to Get Started with the Model

The adapter must be loaded together with its base model.

```python
from transformers import AutoTokenizer
from peft import AutoPeftModelForCausalLM

adapter_path = "projects/InvestIQ/models/fine_tuning/version01/Finetuned_version01/InvestIQ_finetuned_adapter_updated"

tokenizer = AutoTokenizer.from_pretrained(adapter_path)

model = AutoPeftModelForCausalLM.from_pretrained(
    adapter_path,
    device_map="auto"
)

prompt = "Explain the meaning of return on equity."

inputs = tokenizer(prompt, return_tensors="pt").to(model.device)

outputs = model.generate(
    **inputs,
    max_new_tokens=200
)

print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

The example is a basic inference illustration. Use the same prompt formatting and chat template as the base model for production evaluation.

## Training Details

### Training Data

The updated fine-tuning run used:

`new_InvestIQ_combined_158_metric_definitions.jsonl`

- **Total records:** 158
- **Training records:** 134
- **Validation records:** 24
- **Split:** 85% training and 15% validation
- **Random seed:** 42

The dataset contains financial metric definitions prepared for the InvestIQ project.

### Training Procedure

The base model was fine-tuned using Hugging Face Transformers Trainer and PEFT LoRA.

The dataset was split into training and validation subsets before training.

The training configuration used three epochs, with evaluation and checkpoint saving at the end of each epoch. The best model was loaded at the end of training.

### Preprocessing

The dataset was loaded from JSONL format and tokenized before training.

### Training Hyperparameters

| Parameter | Value |
|---|---|
| Epochs | 3 |
| Learning rate | 0.0002 |
| Training batch size | 2 |
| Evaluation batch size | 2 |
| Weight decay | 0.01 |
| Learning-rate scheduler | Cosine |
| Precision | FP16 |
| Evaluation strategy | Every epoch |
| Checkpoint saving | Every epoch |
| Random seed | 42 |

### LoRA Configuration

| Parameter | Value |
|---|---|
| Rank | 16 |
| Alpha | 32 |
| Dropout | 0.05 |
| Bias | none |
| Task type | CAUSAL_LM |
| Target modules | q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj |

## Evaluation

### Testing Data, Factors and Metrics

The training notebook used a 15% validation split from the updated dataset.

### Metrics

Validation loss was used to monitor model performance and select the best checkpoint.

### Results

| Checkpoint | Epoch | Validation loss |
|---|---:|---:|
| checkpoint-67 | 1 | 0.7861 |
| checkpoint-134 | 2 | 0.7311 |
| checkpoint-201 | 3 | 0.7771 |

The best validation loss was achieved at checkpoint 134.

### Summary

The validation loss decreased between the first and second epochs, then increased at the third epoch. The training process therefore selected checkpoint 134 as the best checkpoint.

These results describe validation loss only. They do not establish financial reasoning accuracy or real-world investment performance.

## Technical Specifications

### Model Architecture and Objective

The adapter uses the Qwen2.5-1.5B-Instruct base model with LoRA-based parameter-efficient fine-tuning.

The task type is causal language modeling (`CAUSAL_LM`).

### Software

- **PEFT:** 0.21.0
- **Transformers:** 5.22.1
- **PyTorch:** 2.14.1+cpu
- **Datasets:** 4.8.5

### Hardware

- **GPU:** NVIDIA Tesla T4

## Environmental Impact

The environmental impact has not been measured. Hardware usage and training duration should be recorded before estimating emissions.
