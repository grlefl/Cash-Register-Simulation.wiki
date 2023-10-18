## Problem Statement 
This program simulates a cash register with the capability to process USD in a foreign country that uses Euros. The program receives the amount of USD to purchase an item and then calculates the correct amount of change to return in Euros. 

## User Documentation
The user must enter the amount of each USD currency paid to the cash register. If the user does not pay enough money, they must again enter the amount of each additional USD currency paid to the cash register. Upon paying enough money, the amount of each Euro currency in change will be dispensed. 

## Developer Documentation 
This main part of the simulation takes place in the constructor of ChangeComputation. The user will be prompted to enter the price of the desired item in Euros and the amount of each USD currency they will be paying with. If the user does not pay enough money the first time, the simulation will keep looping until they do. Otherwise, user error is not accounted for. The program ends by calculating the change in Euros and displaying each Euro currency to be returned to the user. The executable file is ChangeComputationTest. Supplemental JUnit tests are provided in ChangeComputationJUnit. 
![image](uploads/004e4ee0b1480578d012c60ce3370fb2/image.png)

## Source Code 
* [ChangeComputation](https://class-git.engineering.uiowa.edu/swd2023fall/glflores/-/blob/main/oral_exam1/JUnit/src/ChangeComputation.java)
* [ChangeComputationTest](https://class-git.engineering.uiowa.edu/swd2023fall/glflores/-/blob/main/oral_exam1/JUnit/src/ChangeComputationTest.java)
* [ChangeComputationJUnit](https://class-git.engineering.uiowa.edu/swd2023fall/glflores/-/blob/main/oral_exam1/JUnit/src/ChangeComputationJUnit.java)

## JavaDocs 
[link](http://localhost:8000/oral_exam1/JUnit/doc/ChangeComputationJUnit.html)
