# Multilingual Scaling

This repository contains and links to resources used in our paper "Outgrowing the Curse of Multilinguality:
Scaling Strategies for Efficient Language Adaptation" ([citation](#citation)), such as model checkpoints, data, and configuration files for reproducing our work.

<h4 align="center">
    <p>
        <a href="#checkpoints">Checkpoints</a> •
        <a href="#petraining">Pretraining</a> •
        <a href="#merging">Merging</a> •
        <a href="#evaluation-datasets">Evaluation Datasets</a>
    <p>
</h4>

## Checkpoints

All checkpoints trained for our experiments can be found in the [Grow Up and Merge collection](https://huggingface.co/collections/liu-nlp/grow-up-and-merge) on the Hugging Face Hub.

## Pretraining

Our (continued) pre-training experiments were performed using our modified version of the [Nanotron framework](https://github.com/liu-nlp/nanotron). The configuration files can be found in the [`training_configs`](/training_configs) directory.

### Training Data
We used fineweb-edu-dedup and python-edu from the [SmolLM-Corpus](https://huggingface.co/datasets/HuggingFaceTB/smollm-corpus) as English and Code data. The English data was split into subsets of 80% and 20% using [train_test_split()](https://huggingface.co/docs/datasets/v4.4.1/en/package_reference/main_classes#datasets.Dataset.train_test_split) from the datasets library.

The UUIDs for the two English splits are available [here](https://huggingface.co/datasets/liu-nlp/fineweb-data-80-20-split-indices).

We used [FineWeb2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2) for target-language data and shuffled the target-language data using [shuffle()](https://huggingface.co/docs/datasets/v4.4.1/en/package_reference/main_classes#datasets.Dataset.shuffle) from the datasets library.

As replay data for Swedish (the target language with the largest amount of available data), we randomly sampled 1% of the 80% English split and 5% of the Code data. Replay data for the other target languages was sampled from the replay data used for Swedish (English and Code sampled separately), scaled down linearly depending on the amount of training documents for each target language. All sampling was done using [train_test_split()](https://huggingface.co/docs/datasets/v4.4.1/en/package_reference/main_classes#datasets.Dataset.train_test_split) from the datasets library.

We used the [preprocessing script from Nanotron](https://github.com/liu-nlp/nanotron/blob/main/tools/preprocess_data.py) to convert the pre-training data to Nanoset format for training.

We computed the amount of training data for each language using our implementation of [UniMax sampling](https://arxiv.org/abs/2304.09151) which can be found [here](https://github.com/kgnlp/unimax). Based on that, we set the UniMax character budget to 850.225 billion and the maximum number of epochs to 6. We continue pretraining our models for 1 epoch on Swedish and Persian, approximately 1.8 epochs on Finnish, 4.5 epochs on Estonian, and 6 epochs on all other languages. Following the UniMax algorithm exactly with our character budget would have led to slightly more than 1 epoch for Swedish and Persian; to simplify comparisons, we fix the number of epochs for both languages to exactly 1 and re-distribute the remaining character budget equally to Estonian and Finnish instead.

## Merging

Our merging experiments were performed using [mergekit](https://github.com/arcee-ai/mergekit). All merges can be reproduced using the merge configuration files in the [`mergekit_configs`](/mergekit_configs) directory.

## Evaluation Datasets

The BLiMP evaluation dataset is available at  [liu-nlp/blimp-single-error](https://huggingface.co/datasets/liu-nlp/blimp-single-error), and the minimal-pair–style mParaRel dataset is available at [liu-nlp/minimal_pair_mpararel](https://huggingface.co/datasets/liu-nlp/minimal_pair_mpararel).

# Citation

```bibtex
  @inproceedings{glocker2026_outgrowing,
                 title={Outgrowing the Curse of Multilinguality: Scaling Strategies for Efficient Language Adaptation},
                 author={Glocker, Kevin and 
                         Kukk, K{\"a}triin and 
                         Oji, Romina and 
                         Bollmann, Marcel and 
                         Kuhlmann, Marco and 
                         Kunz, Jenny},
                 booktitle={The 5th Asia-Pacific Chapter of the Association for Computational Linguistics {\&} the 15th International Joint                                   Conference on Natural  Language Processing},
                 year={2026},
                 url={https://openreview.net/forum?id=v3EBUCTPc9}
 }
```
