# Amazon ML Challenge: product categorisation

Our team finished **16th out of more than 3,300 teams** in the Amazon ML Challenge.

The task was to predict where a product belongs in Amazon's catalogue. We used the product title to predict its category, identified in the dataset by `BROWSE_NODE_ID`.

## Experiments

We explored two ways to represent product titles. With fastText, we trained word vectors on the titles themselves. With multilingual BERT, we fine-tuned a pretrained model to classify each title.

- [CleanData.ipynb](CleanData.ipynb) explores missing titles, stop word removal and fastText training.
- [Generate_Embeddings.ipynb](Generate_Embeddings.ipynb) shows how we generated sentence vectors with fastText.
- [Model_Training.ipynb](Model_Training.ipynb) defines the PyTorch classifier built on `bert-base-multilingual-cased` and tracks training and validation accuracy.

## Running the notebooks

These are the original Colab notebooks. They reference files in Google Drive, including intermediate CSVs that are not in this repository. To rerun individual experiments, supply the competition data and update the paths. The embedding notebook retains an error from the original run.
