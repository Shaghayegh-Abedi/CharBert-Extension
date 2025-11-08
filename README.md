# CharBert-Extension

An extension to CharBERT that implements advanced data augmentation techniques and training pipelines for Named Entity Recognition (NER) tasks. This repository provides tools for data enrichment through back translation, synonym replacement, and entity swapping, along with complete MLM (Masked Language Modeling) and NER training workflows.

## Overview

CharBert-Extension enhances the original CharBERT model by providing:
- **Data Augmentation Techniques**: Multiple methods to enrich training data
- **MLM Pre-training**: Masked Language Modeling pipeline for pre-training
- **NER Fine-tuning**: Complete Named Entity Recognition training workflow
- **CoNLL2003 Dataset Support**: Ready-to-use scripts for the CoNLL2003 NER dataset

## Features

### Data Augmentation Methods

1. **Back Translation**
   - Translates sentences to a target language and back to the source language
   - Preserves semantic meaning while introducing linguistic variations
   - Supports multiple target languages (e.g., Farsi, French)

2. **Synonym Replacement**
   - Uses NLTK WordNet to find and replace words with synonyms
   - Preserves named entities and maintains sentence structure
   - Configurable number of replacements per sentence

3. **Entity Swap**
   - Swaps named entities with other entities of the same type
   - Maintains entity type consistency (ORG, LOC, PER, etc.)
   - Uses extracted entity dictionaries from training data

## Repository Structure

```
CharBert-Extension/
├── README.md                    # This file
├── data_enrichment.ipynb        # Data augmentation notebook
├── mlm-ner.ipynb                # MLM and NER training notebook
└── CoNLL2003/                   # CoNLL2003 dataset files
    ├── train.txt                # Training data
    ├── valid.txt                # Validation data
    ├── test.txt                 # Test data
    └── test_file                # Additional test file
```

## Requirements

### Core Dependencies
- Python 3.7+
- PyTorch
- Transformers
- NLTK
- NumPy

### Additional Packages
- `google-cloud-translate` (for back translation)
- `seqeval` (for NER evaluation)
- `boto3` (for AWS integration)
- `tensorboardX` (for logging)
- `gdown` (for downloading files from Google Drive)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Shaghayegh-Abedi/CharBert-Extension.git
cd CharBert-Extension
```

2. Install required packages:
```bash
pip install transformers torch nltk seqeval tensorboardX gdown boto3
pip install --upgrade google-cloud-translate
```

3. Download NLTK data:
```python
import nltk
nltk.download('punkt')
nltk.download('wordnet')
nltk.download('omw-1.4')
nltk.download('averaged_perceptron_tagger')
```

## Usage

### Data Enrichment

The `data_enrichment.ipynb` notebook provides three data augmentation methods:

#### Back Translation
```python
# Set your Google Translate API key
translate_url = 'https://translation.googleapis.com/language/translate/v2'
api_key = 'YOUR_API_KEY'

# Augment dataset with back translation
augment_dataset('train')  # Options: 'train', 'valid', 'test'
```

#### Synonym Replacement
```python
# Replace words with synonyms (default: 4 replacements per sentence)
augmented_sentence = replace_random_words_with_synonyms(sentence, replace_count=4)
```

#### Entity Swap
```python
# Load entity dictionary and swap entities
loaded_entities = load_entities_from_file('extracted_entities_train.txt')
entity_swap('train.txt', 'entity_swapped_train.txt')
```

### MLM Pre-training

The `mlm-ner.ipynb` notebook includes the complete MLM pre-training pipeline:

1. Clone CharBERT repository
2. Download pre-trained BERT model
3. Configure training parameters
4. Run MLM pre-training

Key parameters:
- `learning_rate`: 3e-5
- `max_steps`: -1 (train on full dataset)
- `gradient_accumulation_steps`: 1
- `weight_decay`: 0.0
- `warmup_steps`: 0
- `max_grad_norm`: 1.0

### NER Fine-tuning

After MLM pre-training, fine-tune on NER task:

1. Copy MLM checkpoint to model directory
2. Configure NER training parameters
3. Run NER fine-tuning on CoNLL2003 dataset

## Dataset

This repository includes the CoNLL2003 dataset for Named Entity Recognition:
- **Training set**: `CoNLL2003/train.txt`
- **Validation set**: `CoNLL2003/valid.txt`
- **Test set**: `CoNLL2003/test.txt`

The dataset follows the CoNLL2003 format with BIO tagging scheme.

## Configuration

Training hyperparameters can be adjusted in the notebooks:

```python
# MLM Training Parameters
max_steps_ = -1
gradient_accumulation_steps_ = 1
learning_rate_ = 3e-5
weight_decay_ = 0.0
adam_epsilon_ = 1e-8
warmup_steps_ = 0
max_grad_norm_ = 1.0
```

## Examples

### Back Translation Example
```
Original: West Indian all-rounder Phil Simmons took four for 38 on Friday...
Back-translated: West Indies all-rounder Phil Simmons took four for 38 on Friday...
```

### Synonym Replacement Example
```
Original: Charlton managed Ireland for 93 matches...
Augmented: Charlton managed Ireland for 93 matches... (with "managed" potentially replaced)
```

### Entity Swap Example
```
Original: LEICESTERSHIRE NNP B-NP B-ORG
Swapped:   Uniceramic NNP B-NP B-ORG
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project extends the original CharBERT implementation. Please refer to the original CharBERT repository for licensing information.

## Citation

If you use this extension in your research, please cite the original CharBERT paper:

```bibtex
@inproceedings{wang2020charbert,
  title={CharBERT: Character-aware Pre-trained Language Model},
  author={Wang, Yuxuan and Li, Kaitong and Qu, Jianfeng and Yan, Xiaodong and Zhang, Yiran},
  booktitle={Proceedings of COLING},
  year={2020}
}
```

## Authors

- Shaghayegh Abedi
- Nastaran
- Mohammad
- Mehdi

## Acknowledgments

- Original CharBERT implementation: [mawentao277/CharBERT](https://github.com/mawentao277/CharBERT)
- CoNLL2003 dataset for NER evaluation

## Contact

For questions or issues, please open an issue on the GitHub repository.
