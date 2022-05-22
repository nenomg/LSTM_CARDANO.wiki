# LSTM model to predict Cardano cryptocurrency values

## How does it work?

In this case, we are trying to predict what is going to be the high value for the next time frame. In order to do this, we take a dataset using the Binance API we scrap it and then train our model to make the predictions.

## Code

First, we read the dataset:

![image](https://user-images.githubusercontent.com/105873794/169710850-238eac04-bd3f-4a9c-8785-d294a4459182.png)

The dataset looks like this:

![image](https://user-images.githubusercontent.com/105873794/169710903-509cb469-491e-43e5-96cc-3f7eb6a284c7.png)

We drop the unnecessary columns and change the dataset to numeric:

![image](https://user-images.githubusercontent.com/105873794/169711241-4921274f-bcaf-43fc-ae31-69cf55d4ce47.png)

The dataset looks like this:

![image](https://user-images.githubusercontent.com/105873794/169711312-4972e78e-a4f0-48eb-98fa-b2bad40d7112.png)

Get the Y and scale the values:

![image](https://user-images.githubusercontent.com/105873794/169711390-57f93640-359c-41fc-b751-ed89c44f8e6b.png)

We build the train and test values for the model, in this case the latest 200 rows will be the test. We also prepare the X values for the LSTM model, we take groups of two.

![image](https://user-images.githubusercontent.com/105873794/169711475-b0bde350-96f0-4eec-9644-b185889a9e1c.png)

Define and train the model:

![image](https://user-images.githubusercontent.com/105873794/169711548-6ddab854-797f-418e-aa86-d36e08bf2e73.png)


## Results

Get predictions and plot them:

![image](https://user-images.githubusercontent.com/105873794/169711579-9c084e3b-616e-4ec4-9e8c-d5abeeaf7072.png)

Plot:

![Predicciones](https://user-images.githubusercontent.com/105873794/169711585-a3096689-81a7-47e6-a857-b94830b07ba5.png)


Get the loss of the model and plot the train and test loss:

![loss](https://user-images.githubusercontent.com/105873794/169711629-aa0f78c4-a6c4-43e5-b6ef-c433389a3681.png)


## Conclusions

As we can see, the model fits correctly as the train and test loss goes down. The problem becomes later because we can fit more or less the next high values, but predicting them is like predicting the lottery, it is almost impossible. So in conclusion, you can fit a model precisely to predict the next high value, but the results will almost never be precise enough to be useful in market predictions.