# Version 2

# 0. Install dependencies
First, make sure you've [Installed](https://github.com/kontopoulos/gsoc2018-GG-extraction/wiki/installation) all that's required.
# 1. Classify Greek Government Gazette PDF files
This version builds upon the previous one and classifies Greek Government Gazette PDF files. We have created a classifier which is quite easy to use. Below we demonstrate its usage:
```python
>> # First we create the classifier. The classifier initially reads the greek stopwords.
>> # Then, all the greek organisations.
>> # The next step is to provide a ratio. This indicates how many frequent stems will be selected
>> # when creating a trie index for the organisations. The value is already given, but feel free
>> # to play around, to correct your predictions.
>> # Finally, the last last parameter indicates the length of each organisation that will be taken
>> # into account when creating the trie index. All parameters and files are already provided.
>> mcl = MLClassifier("greek_stopwords.txt","organisations.csv",0.015,40)
>> # We have already created an organisation trie, so we read it.
>> # If you want the classifier to create its own simply ignore this line.
>> mcl.read_org_trie_from_file("pickle/0orgtrie.pkl")
>> # Now, we read a trie index for Responsibility Assignments. Already provided.
>> mcl.read_trie_index_from_file("pickle/1trie.pkl")
>> # Similarly, read the weights of the frequent stems of the Responsibility Assignments.
>> mcl.read_weights_from_file("pickle/1weights.pkl")
>> # Train the classifier with phrases that refer to organisations.
>> mcl.org_classifier_from_file("organisations_training.csv")
>> # Train the classifier from files that contain phrases with responsibility assignments or not.
>> # Directories contain files with responsibility assignments or not.
>> # First numerical parameter indicates the length of each responsibility assignment that will be taken into account.
>> # Second numerical parameter indicates the length of each non-responsibility assignment that will be taken into account.
>> # Last numerical parameter indicates the ratio, similar to the organisations.
>> # The last parameter tells the function whether to create its own trie index or not.
>> # If "False" is chosen then the function will use the trie index read from file.
>> mcl.respa_classifier_from_pdf_files("RespAs/",50,"Non-RespAs/",100,0.02,False)
>> # Finally, predict a pdf file and return a dataframe.
>> # First parameter is the name of the file. Second parameter is the length of RespAs, while third parameter is the length of organisations.
>> # The last two parameters are the input directory of the PDF file and the output directory of the produced txt file correspondingly.
>> # If an output directory does not exist, create it.
>> predictions = mcl.predict_pdf_file("1.pdf",50,40,"/input_pdf_directory/","/output_txt_directory/")
```
# 2. Retrain and Classify Greek Government Gazette PDF files
When predicting the PDF files an output can be produced. Feed this output to this tool: https://thodoris.github.io/fekextractor/
Correct the predictions and feed them back to the classifier. You can do that by simply writing the following code:
```python
>> # Replace: mcl.org_classifier_from_file("organisations_training.csv") with the line below
>> mcl.update_org_classifier("org_training_plus.csv","ExampleFile.csv",40)
>> # Replace: mcl.respa_classifier_from_pdf_files("RespAs/",50,"Non-RespAs/",100,0.02,False) with the line below.
>> mcl.classifier_from_enriched_train_samples("train_file.csv","ExampleFile.csv",50,100,0.02)
```
Now, you can use again the predict function to see the new results.

# 3. Extras
To output the predictions of the classifier to feed it to the online tool, simply write:
```python
>> # predictions is the dataframe produced from the predict function.
>> predictions[['ArticleNo','RawParagraph','Prediction']].to_csv('predictions.csv',sep='\t')
```

---

**For implementation and method details we highly recommend you check out  
[Implementation](https://github.com/kontopoulos/gsoc2018-GG-extraction/wiki/implementation).**

**Since these methods are not perfect, any contribution is more than welcome.**
