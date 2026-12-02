## Use

Pixel Harbor will use this model to predict a game's success, as well as the number of positive reviews it will receive. The model's predictions are intended to assist in decision-making, but they are not the sole basis for those decisions.

## Data

The first thing we did was narrow down our data set and decide to use only data from 2020 to 2024, because people's tastes change very quickly. The first thing we did was narrow down our dataset and decide to use only data from 2020 to 2024, because people’s tastes change very quickly. The second step was to clean the data by removing missing values in the “category,” “genre,” and “language” columns. We identified a hit as a game that is in the top 25% of reviews of its release year.  The data was randomly split: 60% of the games were used for training, 20% for validation, and 20% for testing. In step 6, 23,298 games from the file were used.

## Results

| Model | Held-out test results |
| --- | --- |
| Logistic regression · hit | PROMISING at probability ≥ 0.514. Precision 0.681, recall 0.413, F1 0.514. |
| Random forest · positive reviews | R² 0.327 and MAE 1.502, both measured on the natural log of one plus the review count. |

**The model does not work well, but works**

The threshold was set so that the classifier would recommend no more than 15% of the games in the validation set. In the test set of 4,660 games, it recommended 700. Of those, 477 turned out to be hits. Another 678 hits were not recommended.

## Limitations and Ethics

As mentioned earlier, the model does not provide very accurate predictions and requires the identification of new potential features to improve it. We need more data constraints—such as country, market, and so on.

It’s very important to understand that no model can predict which games will definitely be hits; otherwise, talented game developers would be left without funding, and we wouldn’t see any more masterpieces.
