# Requirement Specifications

## Software Details

A GUI based application that takes two ASCII text files as input (one being input file and other keyword file) and allows users to view certain statistics and perform certain tasks with the sentences present in the file.

## User Queries And Requirements

* The application needs to take text files only as input. It does not need to handle other file formats.
* The application needs to have a select button to enable the user to select the text file. After the selection, the path of the file should be shown.
* The application needs to have a button that will display the desired statistics : 
  1. Most frequent word 
  2. Least frequent word
  3. Number of Sentences
  4. Number of words
* It should have a button to display the histogram with words on X-axis and corresponding frequency on Y-axis. This plot should not include stopwords.
* Users should be able to edit the selected file during the process and hence there should be a Refresh button to display the results for the edited file without selecting it again.
* It should have a button to select another text file for Keywords and then search for all the lines in the first text file if they contain any Keyword from the Keywords text file.
