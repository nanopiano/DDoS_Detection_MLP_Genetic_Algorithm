# Detecting DDoS Traffic with a Neural Network That Tunes Itself

I trained a small neural network to tell DDoS traffic from benign traffic. Then I let a genetic algorithm try to design a better one. The gain turned out to be modest, and the more useful result was what I learned about the data.

## The data

500,000 network flow records, 8 columns. Benign traffic is about 80 percent and DDoS is 20 percent. I did not include the file. Download it from its original source and follow its license. [Add the original dataset source and license here before you publish.]

Flows are statistical summaries, so two different flows can have identical feature values. That matters a lot later in this project.

## Cleaning the data

1. I removed 437 exact duplicate rows, which left 499,563.
2. I dropped Flow ID and Timestamp so the model cannot memorize record identifiers.
3. I dropped Fwd Pkt Len Mean because it matches Fwd Seg Size Avg in 99.66 percent of records.
4. Two TCP window fields use the value minus one. A negative window size is not physically valid, so I treated it as undefined, which is a modeling assumption and not a proven fact. It affects 251,609 records in one field and 214,135 in the other. I filled those with the median and added a flag column so the model can still see where values were missing. That leaves 6 inputs.
5. I split the data 70, 15 and 15 percent with the class balance preserved, then undersampled Benign records in the training set to two for every DDoS record and added mild class weights of 0.75 and 1.50.
6. I fit the imputer and scaler on the training data only.

## The models

The baseline is a plain MLP with two hidden layers of 64 and 32 neurons.

The genetic algorithm searches over the number of layers, neurons, activation, L2 strength, learning rate, batch size, epochs and dropout. It runs 6 candidates for 3 generations with crossover, mutation and elitism, and scores each candidate on validation F1. To keep it fast in Colab, it trains on 30,000 records and scores on 15,000. It tried 14 different configurations. The test set never touches the search.

The winner has three hidden layers of 32, 64 and 32 neurons with ReLU, a learning rate of 0.001, batch size 256 and no dropout.

## Results on the test set

Baseline MLP had F1 0.9419, precision 0.8957, recall 0.9930, false positive rate 2.89 percent and false negative rate 0.70 percent.

GA tuned MLP had F1 0.9452, precision 0.9033, recall 0.9913, false positive rate 2.66 percent and false negative rate 0.87 percent.

So the genetic algorithm helped a little. F1 went up by 0.0034 and false alarms dropped, but it missed slightly more attacks, and ROC AUC stayed flat at about 0.994. I would not call that a big win, and I think reporting it plainly is better than spinning it.

## The part that changed how I read the scores

When I checked, 94.15 percent of validation records and 94.12 percent of test records had an identical feature pattern somewhere in the training set. A random split does not prevent that. It means the test score is probably flattering, and I would expect worse results on traffic the model has never seen anything like.

Other limits worth knowing. Undersampling throws away Benign data and can push false positives up. The search used small subsets, so its pick may not be the best for the full data. The baseline and tuned models also had different epoch budgets.

## Running it

Use Google Colab with a GPU runtime. Put the dataset as a ZIP or CSV in the Drive folder Lab4_Data. The notebook finds it, or lets you upload it. To run it locally, install the packages in requirements.txt and change the Drive path.

## Layout

```
DDoS_Detection_MLP_Genetic_Algorithm
    notebooks
        ddos_mlp_genetic_algorithm.ipynb
    README.md
    requirements.txt
```

Built with Python, pandas, NumPy, Matplotlib, Seaborn, scikit learn, TensorFlow and Keras.

Nadeen Ahmad N.A
