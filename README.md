# Domain-Specific LLM Agents

This repository contains the code and resources for the Pluralsight course "Domain-Specific LLM Agents". The project demonstrates how to build, fine-tune, and deploy domain-specific Large Language Models (LLMs) for specialized applications.

## Course Overview

This course covers the complete pipeline for creating domain-specific LLM agents, from data preparation to model deployment. The project is organized into four main sections, each focusing on different aspects of the LLM development lifecycle.

## Project Structure

```
├── Section1/          # General vs Domain-Specific LLM Comparison
├── Section2/          # Data Preparation and Preprocessing
├── Section3/          # Model Fine-tuning with SuperAdapters
├── Section4/          # Feedback Loop and Model Updates
└── README.md         # This file
```

## Prerequisites

- Python 3.8+
- CUDA-compatible GPU (recommended)
- 16GB+ RAM
- 50GB+ free disk space

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd domain-specific-llm-agents
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
# For Section 1 & 2
pip install torch transformers datasets

# For Section 3 (SuperAdapters)
cd Section3/SuperAdapters
pip install -r requirements.txt

# For Section 4
cd ../../Section4
pip install -r requirements.txt
```

## Quick Start

### Section 1: LLM Comparison
Compare general-purpose and domain-specific LLMs:
```bash
cd Section1
python Domain_Specific_LLM.py
python General_Purpose_LLM.py
```

### Section 2: Data Preparation
Prepare and preprocess your training data:
```bash
cd Section2
python data_prep.py
```

### Section 3: Model Fine-tuning
Fine-tune models using SuperAdapters framework:
```bash
cd Section3
python fine_tune_mistral_7b.py
```

### Section 4: Feedback Loop
Implement continuous learning with user feedback:
```bash
cd Section4
python fine_tune_model.py
```

## Environment Variables

For database connections in Section 3, set the following environment variables:

```bash
export LLM_DB_HOST='your_host'
export LLM_DB_PORT=3306
export LLM_DB_USERNAME='your_username'
export LLM_DB_PASSWORD='your_password'
export LLM_DB_NAME='your_database'
```

## Model Requirements

- **Base Model**: Mistral-7B-Instruct-v0.3
- **Fine-tuning Method**: LoRA (Low-Rank Adaptation)
- **Hardware**: CUDA GPU with 16GB+ VRAM recommended

## Data Format

Training data should be in JSON format:
```json
{
  "instruction": "Your instruction here",
  "output": "Expected output here"
}
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Course Information

This repository is part of the Pluralsight course "Domain-Specific LLM Agents". For the complete learning experience, enroll in the course at [Pluralsight](https://app.pluralsight.com/library/courses/domain-specific-llm-agents/table-of-contents).

## Support

For questions and support:
- Course: [Pluralsight](https://app.pluralsight.com/library/courses/domain-specific-llm-agents/table-of-contents)
- Issues: Use GitHub Issues
- Documentation: Check individual section README files

## Acknowledgments

- [Hugging Face](https://huggingface.co/) for model hosting
- [SuperAdapters](https://github.com/AGI-Edgerunners/LLM-Adapters) for fine-tuning framework
- [Mistral AI](https://mistral.ai/) for the base model
