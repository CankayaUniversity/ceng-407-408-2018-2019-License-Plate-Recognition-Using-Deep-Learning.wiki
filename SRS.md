1. 	Introduction
<br>	1.1 Purpose
<br>	1.2 Scope of Project
<br>	1.3 Glossary
<br>	1.4 Overview of the Document
2.	Overall Description
<br>	2.1 Product Perspective
<br>	2.1.1 Development Methodology
<br>	2.2 User Characteristic
<br>	2.2.1 Participants
3.	Requirements Specification
<br>	3.1 External Interface Requirements
<br>	         3.1.1 User Interfaces
<br>	         3.1.2 Hardware Interfaces
<br>	         3.1.3 Software Interfaces
<br>	         3.1.4 Communications Interfaces
<br>	3.2 Nonfunctional Requirements 
<br>	        3.3.1 Performance 
<br>	        3.3.2 Accuracy
<br>	        3.3.3 Availability
<br>	        3.3.4 Security
<br>	3.3  Functional Requirements
<br>	    3.2.1 Plate Recognition System Use Case
<br>	    3.2.2 Brief Description
<br>	    3.2.3 Initial Step by Step Description

# 1.Introduction

## 1.1 Purpose 
This document describes the License Plate Recognition with Deep Learning. Current license plate recognition systems use image processing, but deep learning has become the state of art in character recognition. The purpose of License Plate Recognition with Deep Learning is using deep learning techniques for character recognition instead of image processing techniques.  

## 1.2 Scope of Project
The goal of this project is comparing license plate recognition with image processing and license plate recognition with deep learning.  Proving that deep learning has higher accuracy rate than image processing. Image processing is the oldest form of character recognition. Deep learning has become a popular term recently. Deep learning can work with different angles, backgrounds. It can also automatically learns changing the lighting, flipping the image. It has neural networks, so it is better in detecting specific objects in complicated images, videos. Deep learning can be applied to many image processing problems like license plates recognition, hand writing recognition, human faces detection. 
License plate recognition has many application areas. It is most commonly used in traffic monitoring. There are cameras almost in every road, street, cross road… They are monitoring us 7/24. They can detect violation of traffic rules. For example, vehicles with high speed, red light violations, vehicles driving on bus line. They are also used in automated systems like KGS. They can even detect stolen cars. All systems use almost the same principle. When sensors capture a violation, cameras take picture of the vehicle. Find the location of the plate in the picture, the after necessary read the license plate numbers. Driver can be found with license plate number. 

## 1.3 Glossary
<table>
<tr><td><b>Term</b></td><td><b>Definition</b></td></tr>
<tr><td>Stakeholders</td><td>Any person who has contribution in the project</td></tr>
<tr><td>Data of Vehicles</td><td>Vehicles images and plate numbers</td></tr>
<tr><td>Data of Character</td><td>Character images</td></tr>
<tr><td>End User</td><td>Person who receive plate number</td></tr>
<tr><td>PR</td><td>Plate recognition</td></tr>
</table>

## 1.4 Overview of the Document
The second part of the document describes functionalities of License Plate Recognition with Deep Learning project.  Informal requirements are described, and it is a context for technical requirement specification in the Requirement Specification part. Requirement Specification part is written for software developers and details of the functionality of the project are described in technical terms.

# 2.	Overall Description

# 3.	Requirements Specification
## 3.1	External Interface Requirements
3.1.1	User Interfaces
The user interface will be worked on Windows.
## 3.1.2 Hardware interfaces
The simulation requires a camera and computer hardware. Also, it requires HDMI and USB support.
## 3.1.3 Software interfaces
Image handler software might be needed.
## 3.1.4 Communications interfaces
There are no external communications interface requirements.

## 3.2	Non-Functional Requirements:
## 3.2.1 1.Performance
Performance is one of the most important aspect for this system. The system should have a high performance such that the user can see the view of the area streaming with 15 fps. Works on blurry and dark images.
## 3.2.2 Accuracy
The system should have at least 95% accuracy.
## 3.2.3 Availability
System will be available while the computer is running on.
## 3.2.4 Security
The data gathered from databases should be only accessible for certain security forces and police.

## 3.3 Functional Requirements 
## License Plate Recognition with Deep Learning System Use Case


![Use Case](https://puu.sh/C6uv0/d453c06e8d.png)




Use Case:
<br>•	Upload labeled data
<br>•	Train model
<br>•	Approve request
<br>•	Plate recognition
<br>•	Test model
<br>•	Integrate with API
<br>•	Send request
<br>•	Get response
<br>•	Add member
<br>•	Edit member details

## 3.3.2	Brief Description
Figure shows the interaction between the actors and basic operations related with the plate recognition system. Admin can execute functions of Upload labeled data, Train model, Approve request, Plate recognition and Test model. After these operations have finished, API user can perform functions of Integrate with API, Send request and Get response. User can also perform functions of Send request, Get response, Add member and Edit member details.

## 3.3.3	Initial Step by Step Description
Actor (Admin) 
1.	If admin uses Upload labeled data function, images and license plate number information will be uploaded to the database.
2.	If admin uses Train and Test model functions, new PR model will be trained and tested.
3.	Admin can approve requests gathered by API and general users.
4.	If admin uses Plate recognition function, plate recognition performed with using a given picture and trained model.

Actor (API) 
1.	API User can Integrate with plate recognition deep learning API.  
2.	Then, API User can Send request with lines of API codes.
3.	After these operations performed, API User can get response.

Actor (User)
1.	User can send request and get response.
2.	If User performs Add member function, new member will be added to the model.
3.	User can Edit member details.
