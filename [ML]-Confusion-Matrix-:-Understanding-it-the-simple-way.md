Machine learning basic concepts explained as notes from various courses, books and blogs to my understanding.

# Confusion Matrix

Confusion matrix as a evaluation metric has been discussed a lot. Indeed, the reason being it's wide usability and f1-score being a important metric in order to evaluate those classification models. Here we take a look at understanding the confusion matrix in a rather simple way.

Let us assume a dataset with around 40 rows of customer chrun according to a survey from a leading company. The confusion matrix herein will include the matrix of corrected and wrong predictions done on actual labels i.e the outcomes of the preditions on actual labels.

The matrix is represented as :

    rows :  Contain actual or true labels in the test set i.e here the labels given by the survey.

    columns : Contain predicted labels by the classifier trained on the customer survey dataset.

It is imperative to understand this relation so as to identify how accurate was the prediction done from the classifier.

We are going to see a binary classifcation example.

We know that such evalutaion metrics shows the models ability to correctly predict or seperate the classes.
We will be also discussing f1-score here which is also important to learn along with confusion matrix.

![Matrix](https://github.com/ashwin-phadke/implementations-and-guides/blob/master/wiki_contents/confmatrix.jpg "Matrix Image")

