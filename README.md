# Old and new spelling in Aragonese

Aragonese has been written with several spelling systems, and the official one only dates from 2023. There's still text online in the older ones, so I wanted to see if translation models can read them.

I used 50 sentences from the Aragonese Wikipedia that were respelled at some point. For each one I have the version from before 2010 and the current one, for example:

- old: O cantón tien una superfizie de 243 km² y una poblazión de 53.200 abitans.
- new: O cantón tien una superficie de 243 km² y una población de 53.200 habitants.

I translated both into Spanish with TAN-IBE and SalamandraTA 7B and compared the scores.

## Results

Aragonese to Spanish, BLEU / chrF:

| Model | Old spelling | New spelling |
|---|---|---|
| TAN-IBE | 50.2 / 75.8 | 70.4 / 85.9 |
| SalamandraTA 7B | 80.8 / 91.0 | 81.8 / 91.7 |

TAN-IBE loses about 20 BLEU points with the old spelling and SalamandraTA loses one. I don't know why yet. Maybe it's the training data, maybe SalamandraTA is just a much bigger model.

I also went the other way, from Spanish into Aragonese, and scored the same translation against each spelling:

| Model | Against old spelling | Against new spelling |
|---|---|---|
| TAN-IBE | 31.7 / 70.8 | 52.4 / 81.2 |
| SalamandraTA 7B | 34.6 / 71.7 | 52.6 / 81.6 |

## Limits

- 50 sentences is very little.
- The Spanish comes from WikiMatrix, which matches sentences automatically. I kept the 50 pairs where the two languages look most alike, so they're probably easier than normal text.
- In a few pairs an accent or an ending changes too.
- No Aragonese speaker has checked them.
- Both models may have seen these sentences in training.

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
