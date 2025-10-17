# Section 3: Model Fine-tuning with SuperAdapters

This section demonstrates fine-tuning domain-specific LLMs using the SuperAdapters framework. It includes the complete fine-tuning pipeline from data preparation to model deployment.

## Files

- `fine_tune_mistral_7b.py` - Main fine-tuning script for Mistral-7B
- `test_model.py` - Test script for the fine-tuned model
- `test_model2.py` - Additional testing script
- `test_model3.py` - Extended testing capabilities
- `SuperAdapters/` - Complete SuperAdapters framework

## SuperAdapters Framework

The SuperAdapters framework provides a comprehensive solution for fine-tuning various LLMs with different adapter methods:

### Supported Models
- LLaMA, LLaMA2, LLaMA3/3.1/3.2
- ChatGLM, ChatGLM2
- Qwen, Baichuan, Mixtral
- Phi, Phi3, Gemma, Bloom

### Supported Adapters
- **LoRA**: Low-Rank Adaptation
- **QLoRA**: Quantized LoRA
- **AdaLoRA**: Adaptive LoRA
- **Prefix Tuning**: Prefix-based adaptation
- **P-Tuning**: Parameter-efficient tuning
- **Prompt Tuning**: Soft prompt learning

## Fine-tuning Process

### 1. Data Preparation
```bash
# Prepare your training data in the required format
python data_prep.py
```

### 2. Model Fine-tuning
```bash
# Fine-tune Mistral-7B with LoRA
python fine_tune_mistral_7b.py
```

### 3. Model Testing
```bash
# Test the fine-tuned model
python test_model.py
```

## Configuration

### LoRA Configuration
```python
lora_config = LoraConfig(
    r=8,                    # Rank of LoRA decomposition
    lora_alpha=16,          # LoRA scaling parameter
    lora_dropout=0.05,      # Dropout rate
    bias="none",            # Bias handling
    task_type="CAUSAL_LM"    # Task type
)
```

### Training Arguments
```python
training_args = TrainingArguments(
    output_dir="./mistral7b_fitness_llm_finetuned",
    per_device_train_batch_size=1,
    num_train_epochs=2,
    save_strategy="epoch",
    evaluation_strategy="epoch",
    logging_steps=100,
    fp16=True,  # Use mixed precision
    report_to="none"  # Disable wandb logging
)
```

## SuperAdapters Usage

### Fine-tuning with LoRA
```bash
cd SuperAdapters
python finetune.py --model_type mistral --data "data/train/" --model_path "path/to/model" --adapter "lora" --output_dir "output/mistral"
```

### Inference
```bash
python inference.py --model_type mistral --instruction "Your question" --model_path "path/to/model" --adapter_weights "output/mistral" --max_new_tokens 100
```

## Database Integration

For database-based training:

1. Set environment variables:
```bash
export LLM_DB_HOST='your_host'
export LLM_DB_PORT=3306
export LLM_DB_USERNAME='your_username'
export LLM_DB_PASSWORD='your_password'
export LLM_DB_NAME='your_database'
```

2. Create database tables:
```bash
mysql -u username -p database_name < sql/playbooks.sql
```

3. Run fine-tuning:
```bash
python finetune.py --model_type mistral --fromdb --db_iteration "your_iteration" --model_path "path/to/model" --adapter "lora" --output_dir "output/mistral"
```

## Web Interface

### Inference Web UI
```bash
python inference.py --model_type mistral --model_path "path/to/model" --web
```

### API Server
```bash
python inference.py --model_type mistral --model_path "path/to/model" --api
```

## Requirements

```bash
cd SuperAdapters
pip install -r requirements.txt
```

## Hardware Requirements

- **GPU**: CUDA-compatible with 16GB+ VRAM
- **RAM**: 32GB+ system RAM
- **Storage**: 100GB+ free space
- **CPU**: Multi-core processor recommended

## Model Performance

The fine-tuned model shows improved performance in:
- Domain-specific knowledge
- Task-specific responses
- Reduced hallucination
- Better context understanding

## Troubleshooting

### Common Issues
1. **CUDA Out of Memory**: Reduce batch size or use gradient accumulation
2. **Model Loading Errors**: Check model path and permissions
3. **Training Convergence**: Adjust learning rate and epochs

### Performance Optimization
- Use mixed precision training (fp16)
- Enable gradient checkpointing
- Use data parallelism for multi-GPU setups

## Output

- **Fine-tuned Model**: Saved in `./mistral7b_fitness_llm_finetuned/`
- **Training Logs**: Available in `./logs/`
- **Checkpoints**: Saved at each epoch
- **Evaluation Metrics**: Training and validation loss

## Notes

- Training time varies based on hardware and dataset size
- Monitor GPU memory usage during training
- Save checkpoints regularly to avoid losing progress
- Use validation data to prevent overfitting
