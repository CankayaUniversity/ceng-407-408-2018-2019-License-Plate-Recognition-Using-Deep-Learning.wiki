<br>1. INTRODUCTION 
<br>1.1 Purpose 
<br>1.2 Scope 
<br>1.3 Glossary 
<br>1.4 Overview of Document 
<br>1.5 Motivation 
<br>2. ARCHITECTURE DESIGN 
<br>2.1 License Plate Recognition Using Deep Learning Design Approach 
<br>2.2 Architecture Design 
<br>2.3 Activity Diagram 
<br>3. USE CASE REALIZATIONS 
<br>3.1 Brief Description of Figure 2 
<br>4. USER INTERFACE DESIGN 
<br>5. REFERENCES

# 1. INTRODUCTION
## 1.1 Purpose 
With the increasing number in vehicles, traffic problem has become a major part in our society.  The traffic problem in the world is getting bigger, complexity rises despite the work on this field. There are several fields regarding to work on traffic problems. With the rise of problems in traffic and today’s technology, solutions come parallel to that. The most important example is that development of smart cities in Europe, dynamic cross roads managements, electronic inspection systems, license plate recognition systems.
## 1.2 Scope 
## 1.3 Glossary 
## 1.4 Overview of Document 
## 1.5 Motivation 




#  2. ARCHITECTURE DESIGN 
## 2.1 License Plate Recognition Using Deep Learning Design Approach


## 2.2 Architecture Design 
###  2.2.1 Upload Dataset
Summary: This system is used by end user. End user can upload can any picture according to his or her choice by clicking upload picture button.

Actor: End User

Precondition: End user must run the program.

Basic Sequence:

User can open the program.
User can click the “Upload Picture” button.
User can choose any picture from his/her documents to upload.
Exception: None

Post Conditions: None

Priority: Low

### 2.2.2 Show results
Summary: End user can compare the results of image procesing and deep learning by clicking “Test” button.

Actor: End User

Precondition: End user must upload a picture and must click to “Test” button.

Basic Sequence:

End user can view the character analysis.
End user can click “Test” button to view the results of image processing and dep learning.
End user can view character analysis based on OCR and CNN.
End user can determine the best algorithm by comparing the results.
Exception: None.

Post Conditions: None.

Priority: Medium.



## 2.3 Activity Diagram 
![](https://puu.sh/Ch6kJ/ae683273dd.png)
