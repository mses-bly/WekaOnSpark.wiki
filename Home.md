Welcome to the WekaOnSpark wiki!

To run, launch `runSparkSubmit.sh` with the appropriate job and configuration.

Available jobs so far:
* Header creation from csv file.
* Train a classifier.
* Predict a data set using a previously trained classifier (.model file).
* Evaluate a classifier to obtain performance statistics (single pass evaluation). 
* Fold based training of a classifier.
  
  
  

##### - Header job
Modify `JOB` in `runSparkSubmit.sh` to **HEADER**

_Parameters:_

1. Input csv file for header creation (`${INPUT_FILES_PATH}/diabetes.csv`)

_Output:_

* .header file i.e: `output_header_20151227121250.header`
  
  
  

##### - Classifier job
Modify `JOB` in `runSparkSubmit.sh` to **CLASSIFY**

Modify `CLASSIFIER` in `runSparkSubmit.sh` to your desired classifier (i.e. `weka.classifiers.trees.RandomForest`)

_Parameters:_

1. Full name of classifier to train.(`${CLASSIFIER}`)
2. Training data set. (`${INPUT_FILES_PATH}/datapolytest_reduced.csv`)

_Output:_

* .model file i.e: `output_model_weka.classifiers.trees.RandomForest_20151927121922.model`
  
  
  

##### - Prediction job
Modify `JOB` in `runSparkSubmit.sh` to **SCORE**
		
_Parameters:_

1. Previously trained classifier - .model file.(`${INPUT_FILES_PATH}/polytest/output_model_weka.classifiers.trees.RandomForest_20151126031114.model`)
2. Data set to predict. (`${INPUT_FILES_PATH}/datapolytest_reduced_test.csv`)
3. Train data set. For nominal classes, must contain all possible values of class attribute. For numeric class, one line should suffice - is needed only to produce weka headers. (`${INPUT_FILES_PATH}/datapolytest_reduced.csv`)

_Output:_

* .score file i.e: `output_score_20153027123035.score`

##### - Evaluation job
Modify `JOB` in `runSparkSubmit.sh` to **EVALUATION**
		
_Parameters:_

1. N - Number of classifiers to evaluate.
2. N lines follow, with the name of classifiers to evaluate.
3. Training data set.
4. Data set for evaluate the classifiers.

*See `runSparkSubmit.sh` for example.

_Output:_

* .evaluation file i.e: `output_evaluation_20154027124015.evaluation`

##### - Fold based classification.
Modify `JOB` in `runSparkSubmit.sh` to **KFOLD_CLASSIFY**

Modify `CLASSIFIER` in `runSparkSubmit.sh` to your desired classifier (i.e. `weka.classifiers.trees.RandomForest`)

_Parameters:_

1. Full name of classifier to train.(`${CLASSIFIER}`)
2. Training data set. (`${INPUT_FILES_PATH}/datapolytest_reduced.csv`)
3. Number of folds (1 classifier will be trained by fold).

_Output:_

One .model file (classifier) will be produced by fold. Later we can aggregate models.
* .model file i.e: `output_model_weka.classifiers.trees.RandomForest_20154201034225_fold_2.model`
