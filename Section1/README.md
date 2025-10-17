# Section 1: General vs Domain-Specific LLM Comparison

This section demonstrates the differences between general-purpose and domain-specific Large Language Models (LLMs) through practical examples.

## Files

- `Domain_Specific_LLM.py` - Interactive script using TSLAM-4B (telecommunications domain)
- `General_Purpose_LLM.py` - Interactive script using Llama-2-7B (general purpose)

## Models Used

### Domain-Specific Model
- **Model**: NetoAISolutions/TSLAM-4B
- **Domain**: Telecommunications
- **Specialization**: Optimized for telecom-specific queries and tasks

### General-Purpose Model
- **Model**: meta-llama/Llama-2-7b-chat-hf
- **Domain**: General purpose
- **Capabilities**: Broad knowledge across many domains

## Usage

Run either script to start an interactive chat session:

```bash
# Domain-specific LLM
python Domain_Specific_LLM.py

# General-purpose LLM
python General_Purpose_LLM.py
```

## Key Differences

| Aspect | Domain-Specific | General-Purpose |
|--------|----------------|-----------------|
| **Training Data** | Specialized domain data | Broad, diverse datasets |
| **Performance** | Excellent in specific domain | Good across many domains |
| **Resource Usage** | Lower computational requirements | Higher resource requirements |
| **Use Case** | Specialized applications | General applications |

## Requirements

```bash
pip install torch transformers
```

## Hardware Requirements

- **GPU**: CUDA-compatible (recommended)
- **RAM**: 8GB+ (16GB+ recommended)
- **Storage**: 10GB+ for model downloads

## Example Queries

Try these queries to see the difference:

**Telecommunications Domain:**
- "Explain 5G network architecture"
- "What is network slicing?"
- "How does MIMO work in wireless communication?"

**General Purpose:**
- "Explain machine learning"
- "What is climate change?"
- "How do I cook pasta?"

## Notes

- Both models require internet connection for initial download
- Models are cached locally after first download
- Use 'quit' or 'exit' to stop the interactive session
