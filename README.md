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

## Steps in the notebook
1. Small test on a few hand-written reviews
2. Test on 120 reviews (40 per class): 70% accuracy
3. Improved the prompt with examples and compared on 120 new
   reviews: 70.8% to 72.5%
4. Final test on all 3,070 reviews: 84.3% accuracy
