### TITANIC SURVIVAL PREDICTION
### This is my first project in Machine learning . Here i used Linearregression Model as my task was to predict " THE PASSENGER SURVIVED OR NOT " by the help of given features like age , sex,fare,Cabin , etc.
#### STEP 1: Data Inspection 
  ##### PassengerId and Ticket column are unique valued column so we can drop it later.
  ##### we can encode sex column to numeric value
  ##### The max age of passenger is 80 year while min age of passenger is 0.42 year. Sibsp denotes number of siblings or spouse here: max is 8 and min is 0 , where as Parch denotes number of parents or childern where max is 6 and min is 0.
  ##### The test data do not have "survived" column . So, we have to predict which passenger survived or not.
#### STEP 2: Inspection by Visualization
  ##### Used Barplot,mnso.matrix,dendrogram
#### STEP 3: Handling missing values
  ##### Used median an mode imputation
#### STEP 4: Check the distribution of data.
  ##### Here Fare, Parch and Sibsp is highly skewed , so we will normalize it using log transformation.
#### STEP 5: Drop the columns which are not necessary
#### STEP 6: Load the model and train 
  ### After submitting the output file to the kaggle competition the score was "0.76076".
