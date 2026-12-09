# Applied AI Solutions for Business and Technology<br>

### Sai Santosh Kumar Devarasetty<br>

This is my learning portfolio for the Applied AI for Business course. It has the seven projects I finished this semester, a short note on each one, my reflection, and how I used AI along the way.<br>

---

## Projects Completed

Projects completed in this course:<br>

* Project 1 Chapter 1: Machine Learning Review<br>
* Project 2 Chapter 3: Classification<br>
* Project 3 Chapter 5: Support Vector Machines<br>
* Project 4 Chapter 6: Decision Trees<br>
* Project 5 Chapter 8: Dimensionality Reduction<br>
* Project 6 Chapter 10: Artificial Neural Networks<br>
* Project 7 Chapter 16: Natural Language Processing<br>

---

## What I Did in Each Project

**Project 1 - Machine Learning Review**<br>
This was my first full machine learning project. I used the California housing data to predict house prices. I split the data by income group, filled in missing values, turned the text column into numbers, scaled the features and put everything in one pipeline. I tried Linear Regression, a Decision Tree and a Random Forest, then tuned the best one. The Random Forest worked best, and the final test error was about 41.6k. One thing that surprised me was that the Decision Tree had zero error on the training data but did badly on new data.<br>

**Project 2 - Classification**<br>
I used the MNIST handwritten digits to build a "is this a 5?" detector and then a "is this a 3?" detector. Both had accuracy around 95%, which sounded great, until I saw that a dummy model that always says "not 5" gets almost 90%. The confusion matrix showed the real story: the 5 detector got 3,530 right but missed 1,891 real 5s, so its recall was only 0.651 (precision 0.837, F1 0.733). The 3 detector had precision 0.911, recall 0.655 and F1 0.762. Both had a ROC-AUC of about 0.96. A Random Forest did much better on the 5s, with an F1 of 0.927.<br>

**Project 3 - Support Vector Machines**<br>
I used the wine dataset to guess which of three growers made a wine. My first LinearSVC would not converge, even with a million iterations. The problem was that I had not scaled the features. After scaling, accuracy went from 91.0% to 97.7%. I then tuned an RBF SVM with a randomized search and got 99.3% in cross-validation and 97.8% on the test set. At the end I plotted the actual and predicted classes for the first 20 test samples so I could see the mistakes myself.<br>

**Project 4 - Decision Trees**<br>
I made a "moons" dataset with 10,000 points and tuned a single decision tree with grid search (best settings were depth 6 and 17 leaves). It got 85.95% on the test set. Then I made a small forest by hand: 1,000 trees, each trained on only 100 samples. One of those trees was only about 80.6% accurate on average, but when they all voted together the result was 87.3%, which beat my tuned tree. I also wrote about two real uses for decision trees (bank loan approval and medical diagnosis) and explained overfitting in my own words.<br>

**Project 5 - Dimensionality Reduction**<br>
I tested PCA on MNIST to see if it really speeds things up. For the SGDClassifier it did: training time dropped from about 3 minutes 55 seconds to 45.7 seconds (around 5 times faster) and accuracy went from 87.4% to 89.59%. For the Random Forest it was the opposite. Training got slower (about 1 minute 10 seconds to 4 minutes) and accuracy dropped from 97.05% to 94.88%. I also compared PCA, t-SNE, LLE, MDS and LDA for visualizing the digits. t-SNE gave the clearest groups but took about 1 minute 7 seconds, while PCA took only 270 milliseconds. MDS took almost 15 minutes and did not look better.<br>

**Project 6 - Artificial Neural Networks**<br>
I built a neural network in Keras for MNIST with layers of 300 and 100 neurons. To pick a learning rate, I let it grow during one epoch and watched where the loss shot up (around 0.6), then used half of that, which was 0.3. I trained with early stopping, a checkpoint and TensorBoard. Training stopped around epoch 24, and the best saved model got 97.57% on the test set. I also wrote about what a perceptron is, the drawbacks of neural networks and where businesses use them.<br>

**Project 7 - Natural Language Processing**<br>
For the last project I built a spam detector for text messages using the SMS Spam dataset (5,574 messages). I made everything lowercase, kept only the letters, removed stopwords and lemmatized the words. Then I turned the messages into Bag-of-Words counts using the top 2,500 words. Since spam is much rarer than normal messages, I used class weights so the model would not ignore it. The network had two hidden layers (96 and 48 neurons) with dropout. It got 98.48% accuracy on the test set. For spam, precision was 0.965, recall was 0.919 and F1 was 0.942. It got all of the first 30 test messages right. I also made a Graphviz flow chart and a small box where you can type your own message and see if the model thinks it is spam.<br>

---

## Reflection

### What I learned across all modules<br>

The biggest thing I learned is not to trust one number. In Project 2, 95% accuracy looked great, but the confusion matrix showed the model was missing a lot of real 5s. After that I started looking at precision, recall and F1 in every classification project.<br>
I also learned that the small steps matter a lot. In Project 3 scaling the data fixed a model that would not train. In Project 4 lots of weak trees beat one tuned tree. In Project 5 PCA helped one model and hurt another, so I learned to test it instead of just assuming it will help.<br>
In the last two projects I learned how neural networks are trained, how to find a learning rate, why early stopping matters, and how text gets turned into numbers.<br>

### Skills I developed<br>

* **Data preprocessing:** filling missing values, encoding, scaling, stratified splitting, cleaning text, removing stopwords, lemmatizing and Bag-of-Words<br>
* **Model tuning:** grid search, randomized search, cross-validation, finding a learning rate, early stopping, dropout and class weights<br>
* **Model evaluation:** confusion matrix, precision, recall, F1, ROC-AUC and RMSE<br>
* **Visualization:** decision boundaries, ROC curves, t-SNE and PCA plots, training curves, TensorBoard, Graphviz diagrams and a small interactive spam checker<br>
* **Working with tools:** Python, scikit-learn, TensorFlow/Keras, NLTK, pandas, NumPy, Matplotlib and Google Colab<br>

### How these projects prepare me for real-world ML tasks<br>

These projects gave me practice with the whole process, not just training a model. I now know how to split data properly, build a pipeline, compare a few models, tune the best one and check it on data it has never seen.<br>
I also practiced thinking about which mistakes matter more. For a spam filter, blocking a real message is worse than letting one spam through, and for something like loan approval or fraud detection the costs are different again. Choosing the right metric is something I will use on real projects.<br>
Most of the examples I wrote about (loan approval, fraud detection, customer complaints, churn, demand forecasting) are real business problems, so I feel more ready to work on something like that.<br>

---

## AI Statement

I used **Google Gemini** as a helper while doing these projects. I mostly used it to get unstuck, not to do the work for me.<br>
In the classification project it helped me write the Python code for the digit 3 classifier and the evaluation, and then I studied the confusion matrix and metrics myself. In the SVM project it explained ideas I did not understand and helped me troubleshoot errors. In the decision tree project it helped generate code, and I had to work through a few small errors to get everything to run and plot.<br>
In the dimensionality reduction project I used it to debug pipeline errors, understand the plot_digits function and summarize the differences between the methods. In the neural network project it helped me fix errors and get the network visualization and TensorBoard working. In the NLP project I used it to cross-check a few things and for help with the class weight code and the Graphviz code, and it helped me learn the concepts faster.<br>
I ran and tested everything in my own notebooks and wrote my reflections in my own words.<br>

---

## Link to the Project Notebooks

All of my notebooks are in this public Google Drive folder:<br>

* [Link to Project on Google](https://drive.google.com/drive/folders/1Zeooj6HWDifzW6Y2MZEh2wDfAuptTVHV?usp=sharing)<br>

---

Sai Santosh Kumar Devarasetty<br>
