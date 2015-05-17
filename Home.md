Welcome to the WekaOnSpark wiki!

To run, launch `runSparkSubmit.sh` with the appropriate job and configuration.

Available jobs so far:
* Header creation from csv file.
* Train a classifier.
* Predict a data set using a previously trained classifier (.model file).
* Evaluate a classifier to obtain performance statistics. 
* Shuffle data (as part of evaluation job or standalone).

##### - Header job
Modify `JOB` in `runSparkSubmit.sh` to **HEADER**

_Parameters:_

1. -input-file [_input file path_] -> `-input-file ${INPUT_FILES_PATH}/datapolytest_reduced.csv`

_Output:_

* .header file i.e: `header_2015-05-03_20:19:01.header`

##### - Classifier job
Modify `JOB` in `runSparkSubmit.sh` to **CLASSIFY**

Modify `CLASSIFIER` in `runSparkSubmit.sh` to your desired classifier (i.e. `weka.classifiers.trees.RandomForest`)

_Parameters:_

1. -input-file [_input file path_] -> `-input-file ${INPUT_FILES_PATH}/datapolytest_reduced.csv`
2. -classifier-name [_full name of classifier_] -> `-classifier-name weka.classifiers.trees.RandomForest`

_Output:_

* .model file i.e: `classifier_weka.classifiers.bayes.NaiveBayes_2015-05-03_20:20:27.model`
  
  
  

##### - Prediction job
Modify `JOB` in `runSparkSubmit.sh` to **SCORE**
		
_Parameters:_

1. -input-file [_training data csv file_] -> `-input-file ${INPUT_FILES_PATH}/datapolytest_reduced.csv`
2. -score-file [_csv file to predict_] ->  `-score-file ${INPUT_FILES_PATH}/datapolytest_reduced.csv`
3. -classifier-model [_.model file path_] `-classifier-model classifier_weka.classifiers.functions.LinearRegression_2015-05-03_16:24:58.model`

_Output:_

* .score file i.e: `score_classifier_weka.classifiers.functions.LinearRegression_2015-05-03_16:24:58.model.txt`

##### - Evaluation job
Modify `JOB` in `runSparkSubmit.sh` to **EVALUATION**
		
_Parameters:_

1. -input-file [_training data csv file_] -> `-input-file ${INPUT_FILES_PATH}/datapolytest_reduced.csv`
2. -test-file [_evaluate classifier in this test set. If specified, folds is ignored, we run the classifier in the whole file_] -> `-test-file ${INPUT_FILES_PATH}/datapolytest_reduced.csv`
3. -folds [_number of folds for cross validation. Ignored if -test-file is present_] -> `-folds 10`
4. -classifier-name [_full name of classifier_] -> `-classifier-name weka.classifiers.trees.RandomForest`
5. -shuffle [__true__] -> If set (optional), random shuffle will be performed on data before training classifiers.

*See `runSparkSubmit.sh` for example on both cases (cross validation & single file pass).

_Output:_

* .evaluation file i.e: `evaluation_weka.classifiers.bayes.NaiveBayes.txt`

##### - Shuffle job
Modify `JOB` in `runSparkSubmit.sh` to **SHUFFLE**
		
_Parameters:_

1. -input-file [_data csv file_] -> `-input-file ${INPUT_FILES_PATH}/datapolytest_reduced.csv`
2. -output-file-name [_output name for directory containing shuffled data_] -> `-output-file-name ${INPUT_FILES_PATH}/diabetes_shuffled`

_Output:_

* new directory containing shuffled data