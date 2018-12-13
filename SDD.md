1. INTRODUCTION 
<br>   1.1 Purpose 
<br>   1.2 Scope 
  <br>1.3 Glossary 
  <br>1.4 Overview of Document 
  <br>1.5 Motivation 
2. ARCHITECTURE DESIGN 
  <br>2.1 License Plate Recognition Using Deep Learning Design Approach 
  <br>2.2 Architecture Design 
  <br>2.3 Activity Diagram 
3.USE CASE REALIZATIONS 
  <br>3.1 Brief Description of Use Case
4. USER INTERFACE DESIGN 
5. REFERENCES

# 1. INTRODUCTION
## 1.1 Purpose 
With the increasing number in vehicles, traffic problem has become a major part in our society.  The traffic problem in the world is getting bigger, complexity rises despite the work on this field. There are several fields regarding to work on traffic problems. With the rise of problems in traffic and today’s technology, solutions come parallel to that. The most important example is that development of smart cities in Europe, dynamic cross roads managements, electronic inspection systems, license plate recognition systems.
There are many different areas of the work done with traffic in the world.With the increase in the problems in traffic and the development of today's technology, common solutions have started to be found.The most important examples are the rapidly developing smart cities in Europe, dynamic junction management, electronic control systems, and license plate recognition systems.
The Plate Recognition System is widely used worldwide to produce common solutions in the field of traffic and security.These common systems bring complexity.Nowadays, the technologies that are in place can cause too much cost for plate recognition systems.For example, when we want to set up a plate recognition system in a city, the materials and processes we need to use are increasing too much.
This increases the cost. At the same time, License Plate Recognition systems have a high level of accuracy in terms of safety and traffic.Because an unreadable plate greatly increases the safety risk and complexity.
The license plate recognition system in Turkey is widely used in security systems and traffic control systems.At the city exits, the shopping center is used for security purposes in all places with a stadium and similar public parking, and in systems such as electronic control systems, for the solution of traffic complexity, and even in the management of customs entry and exit systems to increase security and reduce the traffic complexity.Developing and developing a dataset for Turkish plates for deep learning technique, which is one of the sub-branches of data science which is very developing in the world of computer science, aims to decrease the cost used in Turkish plates and increase the accuracy rate and compare the old techniques.

## 1.2 Scope 
This license plate recognition system is based on the principle of operation in Turkey image processing algorithms executed on the processor broadcasts from the camera. These algorithms determine the position of the plate on the camera broadcast and determine the characters on it by character analysis and then combine them as a whole. When the plate position is found and after the character analysis on the image, the pixel image processing methods are used. While these images work at 15 fps during the video, the image processing methods require a lot of processing power and are also reduced due to frameworks that the accuracy rate misses. Therefore, using our computer science techniques in our project, it is aimed to change the methods used and to achieve lower cost and higher accuracy rate. Our aim in this project is to explain plate recognition with deep learning and to compare these methods with image processing and performance. Turkey also had the license plate recognition systems, has been working with image processing methods. The purpose of the plate identification system using deep learning methods is to perform character analysis with deep learning methods instead of image processing and character analysis and to provide more efficiency in terms of power and performance. Deep learning methods can work at different angles and backgrounds with high efficiency and at the same time automatically adapt to changing lighting. It is more successful in identifying specific objects in mixed images and videos with the help of neural networks. In the prototypes and simulations, 95% accuracy rate is aimed in plate reading and character analysis with deep learning methods. In the current system, image processing algorithms are developed using the C ++ programming language and OpenCV library in the processor, and tests are carried out using MATLAB in the development phase. In this project, we aim to develop a deep learning model using the PYTHON programming language and to train a powerful gpu with the PYTHON language. We aim to convert the learned data formed after the training to the C ++ programming language in order to be able to work in older systems.

## 1.3 Glossary 
<table>
<tr><td><b>Term</b></td><td><b>Definition</b></td></tr>
<tr><td>Stakeholders</td><td>Any person who has contribution in the project</td></tr>
<tr><td>Data of Vehicles</td><td>Vehicles images and plate numbers</td></tr>
<tr><td>Data of Character</td><td>Character images</td></tr>
<tr><td>End User</td><td>Person who receive plate number</td></tr>
<tr><td>PR</td><td>Plate recognition</td></tr>
<tr><td>OCR</td><td>Optical Character Recognition</td></tr>
<tr><td>CNN</td><td>Convolutional neural network</td></tr>
</table>

## 1.4 Overview of Document 
The remaining chapters and their contents are listed below.
<br>Section 2 is Architectural Design which describes the project development phase. Also it contains activity diagram of the project.
<br>Section 3 is Use Case Realization. This section is designed according to use cases in SRS document.
<br>Section 4 is Interface Design. In this section, we have shown the user interface design.

## 1.5 Motivation 

Plate recognition systems are widely used in the world to produce common solutions in the field of traffic and security. These common systems bring complexity. Today's technologies are costing plate recognition systems. For example, when we want to install a plate recognition system in a city, the equipment power and equipment need to be used is increasing. This situation increases the cost greatly. At the same time, plate recognition systems, safety and traffic management in terms of accuracy must be high in terms of systems. Because each unreadable plate greatly increases the security risk and traffic complexity. This project started in one of the most important reasons for not being used in deep learning techniques available in Turkey and license plate recognition system is not created a data set consisting of Turkish plates.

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

##  2.3 Activity Diagram 
![](https://puu.sh/Ch6kJ/ae683273dd.png)

# 3. USE CASE REALIZATIONS 
![Use Case](https://puu.sh/C6uv0/d453c06e8d.png)

## 3.1 Brief Description of Use Case
Figure shows the interaction between the actors and basic operations related with the plate recognition system. Admin can execute functions of Upload labeled data, Train model, Approve request, Plate recognition and Test model. After these operations have finished, API user can perform functions of Integrate with API, Send request and Get response. User can also perform functions of Send request, Get response, Add member and Edit member details.

# 4. USER INTERFACE DESIGN 
![](https://puu.sh/Ch81g/4c4546daab.png)