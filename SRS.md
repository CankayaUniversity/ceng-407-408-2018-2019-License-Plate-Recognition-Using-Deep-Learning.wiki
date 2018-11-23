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


[Use Case](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=PR%20Diagram.xml#R7Vxtc5s4EP41%2BdgMssTbRztNe53pzWQm7Vzvo2IUW1dArpDj5H79SSAwknCCW0yoc%2FkSWIkX7bO7enYlfAGvssePHG%2FWf7KEpBczL3m8gO8vZjPgoZn8pyRPlcT3vEqw4jTRnfaCW%2Fovqa%2FU0i1NSGF0FIylgm5M4ZLlOVkKQ4Y5Zzuz2z1Lzadu8Io4gtslTl3pXzQR60oazcK9%2FA9CV%2Bv6ySCIq5Y7vPy%2B4myb6%2BflLCdVS4br2%2BgxFmucsF1LBK8v4BVnTFRH2eMVSZVaa41V13040Nq8Mie56HMB0oN5wOlWD1u%2FmHiq9VCOhKgLvAu42K2pILcbvFStO4m8lK1FlsozIA8TyiUWlOXyvGBbNdzFPU3TK5YyXt4PhsFifi1HuigEZ99JqwXcYUBUyz3LRUt%2BX%2F5J%2BYrjhJLn29633mBHCqGaUlwU%2BgUbjauTJcvoUg%2FMVZ3W5gPhgjy2RFqVHwnLiOBPskvdGmlYtcUH%2BnS3Nx9UI79umY7va61jbbKr5tZ77OSBhu8AlC5yJJEGrU8ZF2u2YjlOr%2FfShYltC0epBP70TcvLk7%2FVyaUvT%2F8hQjxpf8VbwaRof%2FfPjG06Vb3lD%2BWDwHO6libDl%2Frt9XgE5iuie2kHU%2BN6Fg9OUizog%2BnIXcotL51zjp9aHTaM5qJo3flGCVowQ2jADG0ne6E%2FCDwL2OoN9jA3Q%2BmHPDp%2F5Ouo%2B%2BrQ%2Byb08CXozf4oGhh6%2F%2Fyhnyjy4DjkgTcs8sHPhHsDD9MM2lNhT5MwoO5rHz9rBQGYiBlYsd8%2FLvajoc3gZwLAb2wGs2giZmBFg%2BC4aOAHaFAz0Jpq0fh5ktHcsQ2J1UYdbrN0vhSKQy8UvaUy6%2FmM70h6wwqqufMdE4JlskOqGhZNTtPFvet7zFO6UtcKZqUFMhNIaS65fp2qed1s3iv%2FDrB5gks2b9jbQTvqz9qRSdqh57J22EHaa3L%2FK5zdzb6%2BblKGEykrtU7UUYIFvnS9PE1lIkxezsiGVtfMM%2FUVueoCXUkOGkBfkaOv6eoFoBEVEzuK%2BcKx8n8vq%2BoyQapc547Lo5VoBtzSmxylsBRkpOdlEcPM5bUIa6dfSt0R3hENMpok6SFEzOlnABxAbBEvvwOHLoeeDYADAA4QU7JQaxJC6NIfz0aBO0lNVzeoo3ZzOs34E9YMsubH0mriOA59P%2FJjGI5pQcGU9WRZ0GzM%2BA961HEnY0Gj%2BlYHx7qRmQEpU4QlW%2BUV3z3b6dCmJSgccTrsJGwVFUnog6Hx4MdWLXoslOLfaR3OZQ%2BtxqZ9T2Cq%2BxQbnNeyL6rcb1Ee%2BYrtLi1x%2BQbnzoZs%2BH2%2Fc84%2FmQG4xPSW5EnpfD%2B2JVxvh5kiC4vZmMwUdpUIFBAZye5KB3s7ONhF%2BTFDYl0PbOFwnVDRAsJLiMA0Ld4yJCOHqSB02dIpq6jNSVVFDU9bRoV6fbBdR%2FUHX1XpXfMCo%2Bh6XHXW0fWVy9IBiMzI9sLqhNN%2F4OXJsCMLGdGvxnerOrpPzQ5eWJ6w%2Bw%2B9PBFNKb56YxjC8FtVehMM5BCMr0UvgvdbLw7prV5D1y6C0Lv03GpX7VfAZY6nWisKojOLpaelIwcCXWimYCC2kKn8Wl9lgXPk3AfPDK92yEOBiyF6tZCH3Lrw%2FOaTFPwf%2BE4U%2BLoWN08V%2BNCUV33t2vaYq%2BHILa59ktm8NJKyvL2j8g1mXukJb7eSEI9Y2%2FEnvT5l73MZ01R9dxXmIxHlXFBsWC718YZNFI5po3VEnqSN2qsVo9povcO0zSI2G84eqrVCvVxxrkZpb5sZ1ShDN2d1jTJP5uqrrr0GE1ysG7LcZZXNZtVvDSVuGHJJlx%2BpaDa1yuM9cz6o0DYJrjmRQYL77k9tqdXv0Got%2B8V8py4ANktONloH8h3nRr69uy20blQpYZDEqcduGMEpzlcHvaNlDKajGKbR%2FiysnV11OOtzpJwzgTUXBx4aaIoIbNxi1xs7zAYM4YzuXC2DXLlqO8ng1wvTFkjvwqHmccu5QNf3fqeKmD2Soqk6CRpI%2F9D63BLOgq5Fw1O5iZt9nWDOQhAZs9al54XPzlxl1xvCqRyQ8qzn%2BYExnUXudFbvuJvKdAYsxMMG8WMnNOTHl6EfBTMviOLA94EZb%2BWN1eNgGEPgQeTDXrPdses0CFrjGfjroMjlVTRfptvk98m3jo7ug0WXGF5aOzo7KPGp4nvkkqC3mzBD2%2B3rgu8YuUnkFnWaj3Ropn5D4mUkXi2hhsD%2BXrlDcwMl1PJ0%2F8MVVbDa%2FzAIvP4P)

<img src="https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=PR%20Diagram.xml#R7Vxtc5s4EP41%2BdgMssTbRztNe53pzWQm7Vzvo2IUW1dArpDj5H79SSAwknCCW0yoc%2FkSWIkX7bO7enYlfAGvssePHG%2FWf7KEpBczL3m8gO8vZjPgoZn8pyRPlcT3vEqw4jTRnfaCW%2Fovqa%2FU0i1NSGF0FIylgm5M4ZLlOVkKQ4Y5Zzuz2z1Lzadu8Io4gtslTl3pXzQR60oazcK9%2FA9CV%2Bv6ySCIq5Y7vPy%2B4myb6%2BflLCdVS4br2%2BgxFmucsF1LBK8v4BVnTFRH2eMVSZVaa41V13040Nq8Mie56HMB0oN5wOlWD1u%2FmHiq9VCOhKgLvAu42K2pILcbvFStO4m8lK1FlsozIA8TyiUWlOXyvGBbNdzFPU3TK5YyXt4PhsFifi1HuigEZ99JqwXcYUBUyz3LRUt%2BX%2F5J%2BYrjhJLn29633mBHCqGaUlwU%2BgUbjauTJcvoUg%2FMVZ3W5gPhgjy2RFqVHwnLiOBPskvdGmlYtcUH%2BnS3Nx9UI79umY7va61jbbKr5tZ77OSBhu8AlC5yJJEGrU8ZF2u2YjlOr%2FfShYltC0epBP70TcvLk7%2FVyaUvT%2F8hQjxpf8VbwaRof%2FfPjG06Vb3lD%2BWDwHO6libDl%2Frt9XgE5iuie2kHU%2BN6Fg9OUizog%2BnIXcotL51zjp9aHTaM5qJo3flGCVowQ2jADG0ne6E%2FCDwL2OoN9jA3Q%2BmHPDp%2F5Ouo%2B%2BrQ%2Byb08CXozf4oGhh6%2F%2Fyhnyjy4DjkgTcs8sHPhHsDD9MM2lNhT5MwoO5rHz9rBQGYiBlYsd8%2FLvajoc3gZwLAb2wGs2giZmBFg%2BC4aOAHaFAz0Jpq0fh5ktHcsQ2J1UYdbrN0vhSKQy8UvaUy6%2FmM70h6wwqqufMdE4JlskOqGhZNTtPFvet7zFO6UtcKZqUFMhNIaS65fp2qed1s3iv%2FDrB5gks2b9jbQTvqz9qRSdqh57J22EHaa3L%2FK5zdzb6%2BblKGEykrtU7UUYIFvnS9PE1lIkxezsiGVtfMM%2FUVueoCXUkOGkBfkaOv6eoFoBEVEzuK%2BcKx8n8vq%2BoyQapc547Lo5VoBtzSmxylsBRkpOdlEcPM5bUIa6dfSt0R3hENMpok6SFEzOlnABxAbBEvvwOHLoeeDYADAA4QU7JQaxJC6NIfz0aBO0lNVzeoo3ZzOs34E9YMsubH0mriOA59P%2FJjGI5pQcGU9WRZ0GzM%2BA961HEnY0Gj%2BlYHx7qRmQEpU4QlW%2BUV3z3b6dCmJSgccTrsJGwVFUnog6Hx4MdWLXoslOLfaR3OZQ%2BtxqZ9T2Cq%2BxQbnNeyL6rcb1Ee%2BYrtLi1x%2BQbnzoZs%2BH2%2Fc84%2FmQG4xPSW5EnpfD%2B2JVxvh5kiC4vZmMwUdpUIFBAZye5KB3s7ONhF%2BTFDYl0PbOFwnVDRAsJLiMA0Ld4yJCOHqSB02dIpq6jNSVVFDU9bRoV6fbBdR%2FUHX1XpXfMCo%2Bh6XHXW0fWVy9IBiMzI9sLqhNN%2F4OXJsCMLGdGvxnerOrpPzQ5eWJ6w%2Bw%2B9PBFNKb56YxjC8FtVehMM5BCMr0UvgvdbLw7prV5D1y6C0Lv03GpX7VfAZY6nWisKojOLpaelIwcCXWimYCC2kKn8Wl9lgXPk3AfPDK92yEOBiyF6tZCH3Lrw%2FOaTFPwf%2BE4U%2BLoWN08V%2BNCUV33t2vaYq%2BHILa59ktm8NJKyvL2j8g1mXukJb7eSEI9Y2%2FEnvT5l73MZ01R9dxXmIxHlXFBsWC718YZNFI5po3VEnqSN2qsVo9povcO0zSI2G84eqrVCvVxxrkZpb5sZ1ShDN2d1jTJP5uqrrr0GE1ysG7LcZZXNZtVvDSVuGHJJlx%2BpaDa1yuM9cz6o0DYJrjmRQYL77k9tqdXv0Got%2B8V8py4ANktONloH8h3nRr69uy20blQpYZDEqcduGMEpzlcHvaNlDKajGKbR%2FiysnV11OOtzpJwzgTUXBx4aaIoIbNxi1xs7zAYM4YzuXC2DXLlqO8ng1wvTFkjvwqHmccu5QNf3fqeKmD2Soqk6CRpI%2F9D63BLOgq5Fw1O5iZt9nWDOQhAZs9al54XPzlxl1xvCqRyQ8qzn%2BYExnUXudFbvuJvKdAYsxMMG8WMnNOTHl6EfBTMviOLA94EZb%2BWN1eNgGEPgQeTDXrPdses0CFrjGfjroMjlVTRfptvk98m3jo7ug0WXGF5aOzo7KPGp4nvkkqC3mzBD2%2B3rgu8YuUnkFnWaj3Ropn5D4mUkXi2hhsD%2BXrlDcwMl1PJ0%2F8MVVbDa%2FzAIvP4P.img">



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
