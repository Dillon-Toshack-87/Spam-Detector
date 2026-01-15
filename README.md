# Assignment 1 - Spam Detection
CSCI 2020U: System Development and Integration

Group:  Dillon Toshack (StudentID: 100862159), | 
        Iqbal Khosti (StudentID: 100929408)

## Project Information
This project is able to take a training set of emails in text documents divided into ham(Good Emails) and spam(Bad emails) and extract all of the words used in both the ham and spam emails. It also counts the number of files that each word appeared in. Using the data from the training set, statistical calculations are made to determine how likley that a word is to be in a spam file. Then using this data and the words in each email, the algorithm can calculate the probability that a given email is spam for each email in a different testing set of emails. 

The project will display this information into a GUI. The calculations to find the accuracy and percision of the algorithm are also done and displayed at the bottom of the GUI. 

<div align="center">
  <img src="SDI_As1_Ex.png" alt="Assignment 1 Output">
</div>

## Improvements

### General
- **Training and Testing On All Sub Folders:** The program ensures that all of the sub folders in the train and test folders are included in training and testing. As long as the sub folder contains "ham" or "spam" somewhere in the name, it will be included in the training or testing.


### Algorithm
Initially several improvements to the algorithm were made and ultimately one was removed because it had a negative impact on the accuarcy and percision of the algorithm. 

**Removed:**
- **Excluding Words With Low Appearances:** filter was added so that after the words were put into a map with how many times they appeared in files, any word that appeared less than a pre defined number were excluded. However after testing it was found that the optimal number was 1 or less meaning it was excluding nothing. Any number higher than 1 began to remove some of the words which were unique to spam files and ended up lowering the accuracy of the algorithm. 

**Kept:**
- **Removing "cmd" From Training:** When looking through the sets of data files in ever folder named "cmd" were found. These files appear to be large sets of move commands to move files around. This was presumably done when the data was extracted to format the emails properly, however it is not needed to train on as "cmd" files are not emails. Removing these from the training set did improve the accuracy of the algorithm. 

- **Removing Words Based On Length:** This function was made to remove smaller words regularily used in speech or other noise included in the text documents. After each word is extracted from a file in the training phase, it is compared to an integer and if it is not more, then it is excluded. The ideal value for the integer was found through testing to be 2. Removing very small words and other noise not larger words was the objective and 2 was the optimal value for the accuracy of the algorithm. 

- **Regex Improvements:** The program uses a regular expression(regex) to extract words from the document so ensuring the regex is optimal was majority of the testing. Some changes to the regex that made accuracy improvements are listed below:
  - Not including numbers: There was lots of noise not part of the email body in the files and not using numbers made a large impact.
  - Not including contractions: Initially we thought ensuring contractions were split properly by the regex would be to the algorithm's benefit. This is becuase more informal language might be indicative of spam. However when put into practice, it turned out that it was worse than splitting contractions. 
  - Excluding everything but A-Z: Through testing, we actually found that only including a-z and A-Z in words and splitting at anything not a upper or lower case letter provided the best results. 

## How to Run
**Steps:**
- **Clone:** Access the repository and clone it to your local machine.
- **Maven:** Compile the Maven project and run it.
- **Select Training Data Folder:** When the window opens; you will be told to select the training folder. Press "OK" and a file selector will open where you will select the folder with the training ham and spam sub folders. If using data included in project; use the data from the target folder not resources. (Ensure you select the folder with the entire training set not any ham or spam sub folders. The sub folders must have "ham" or "spam" some where in the name to be used.)
- **Select Testing Data Folder:** Another window will open and tell you to select the testing folder. Press "OK" and a file selector will open where you will now select the folder with the testing ham and spam sub folders. If using data included in project; use the data from the target folder not resources. (Ensure you select the folder with the entire testing set not any ham or spam sub folders. The sub folders must have "ham" or "spam" some where in the name to be used.)
- **Wait For The Data To Dispaly:** Once the folders have been selected, the program will start processing the folders and files. Depending on the size of the data, this process may take more time. After the process is complete all data will be displayed on a new window and be available to view.

## Screenshot
<div align="center">
  <img src="SDI_As1_Ex.png" alt="Assignment 1 Output">
</div>