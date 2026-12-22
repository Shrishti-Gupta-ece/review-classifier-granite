# Review Classifier using IBM Granite

Classifies product reviews as Positive, Negative or Neutral,
with a simple Gradio app.

**Tools:** Python, Google Colab, Hugging Face Transformers,
IBM Granite 3.3 2B Instruct, pandas, Gradio

**Data:** Amazon Alexa Reviews (Kaggle). Labels from star ratings:
1-2 Negative, 3 Neutral, 4-5 Positive.

## Results (3,070 reviews, prompt with examples)
| Class | Reviews | Correct |
|---|---|---|
| Negative | 237 | 93.7% |
| Neutral | 140 | 29.3% |
| Positive | 2,693 | 86.3% |

Overall accuracy: 84.3%. Always predicting Positive would score
87.7% on this data, so per-class results matter more.

## Limitations
Neutral reviews are hard for the model. Only about half of the
reviews predicted Negative are rated 1-2 stars.

Built with AI assistance.
