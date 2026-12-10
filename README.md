# Aragonese spelling and machine translation

Aragonese has had several spelling systems, and the official one is from 2023. I wanted to see if translation models still understand text written in an older spelling.

I took 50 sentences from the Aragonese Wikipedia, each in an older version (before 2010) and the current one. The words are the same and almost only the spelling changes:

- old: O cantón tien una superfizie de 243 km² y una poblazión de 53.200 abitans.
- new: O cantón tien una superficie de 243 km² y una población de 53.200 habitants.

Then I translated both versions into Spanish with TAN-IBE and SalamandraTA 7B.

## Results

Aragonese to Spanish, BLEU / chrF:

| Model | Old spelling | New spelling |
|---|---|---|
| TAN-IBE | 50.2 / 75.8 | 70.4 / 85.9 |
| SalamandraTA 7B | 80.8 / 91.0 | 81.8 / 91.7 |

TAN-IBE does much worse with the old spelling. SalamandraTA barely changes. I don't know why yet. It could be the training data or the size of the model.

I also translated the Spanish into Aragonese and compared it with each version:

| Model | Against old spelling | Against new spelling |
|---|---|---|
| TAN-IBE | 31.7 / 70.8 | 52.4 / 81.2 |
| SalamandraTA 7B | 34.6 / 71.7 | 52.6 / 81.6 |

## Problems

- It's only 50 sentences.
- The Spanish comes from WikiMatrix, which matches sentences automatically. I kept the 50 pairs that look most alike, so they are probably easier than normal text.
- A few pairs also have small differences in accents or endings.
- No Aragonese speaker has checked them.
- The models may have seen these sentences in training.

## Files

- `aragonese_spelling.ipynb`: the code and all the translations
- `pairs.csv`: the 50 sentences

I ran it on Kaggle. SalamandraTA needs a GPU.

## Sources

- [Aragonese Wikipedia, 2011 copy](https://archive.org/details/anwiki-20110905) and [current copy](https://dumps.wikimedia.org/anwiki/latest/)
- [WikiMatrix](https://aclanthology.org/2021.eacl-main.115/)
- [TAN-IBE, Aragonese to Spanish](https://huggingface.co/aoliverg/MTUOC-Marian-TAN-IBE-arg-spa) and [Spanish to Aragonese](https://huggingface.co/aoliverg/MTUOC-Marian-TAN-IBE-spa-arg)
- [SalamandraTA 7B](https://huggingface.co/BSC-LT/salamandraTA-7b-instruct)

The sentences are from Wikipedia (CC BY-SA).
