# License Plate Recognition Using Deep-Learning 
### Group Members:
* Mert Sert
* Bengisu Şeyma Aydoğdu
* Mert Yumuşak
* Rüştü Kaan Varlı

**Advisor:** Doc.Dr. Reza Zare Hassanpour <br>
**Co-Advisor:** Prof.Dr. Erdoğan Doğdu

###  Project Description:

Comparison of plate recognition systems using image processing algorithms and using deep learning methods. At the same time faster to recognize and recognize using less power. We will gather data from a certain companies database, this company is currently using image processing to recognize plate data, we will use deep learning methods to improve the efficiency and lower the power consumption of CPU compared to the current used method(image processing).

### This wiki page includes:
* [Project Work Plan](https://docs.google.com/spreadsheets/d/1Ffa1HwMdCqMHdenra2ThH0o4HozWeRREr93mRPA_vV0/edit#gid=0)
* [Literature Review](https://github.com/CankayaUniversity/ceng-407-408-License-Plate-Recognition-Using-Deep-Learning/blob/master/LiteratureReview.docx)
### Projects and Software

### Datasets


### Publications
1. LeCun, Y., Bengio, Y., & Hinton G. (2015). Deep learning. Nature International Journal of Science. 521(7553), 436-444.
 https://www.evl.uic.edu/creativecoding/courses/cs523/slides/week3/DeepLearning_LeCun.pdf

1. Sermanet, P., Chintala, S., & LeCun, Y. (2012). Convolutional Neural Networks Applied to House Numbers Digit Classification. arXiv:1204.3968.
 http://yann.lecun.com/exdb/publis/pdf/sermanet-icpr-12.pdf

1. Mnih, V., Kavukcuoglu, K., Silver, D., Graves, A., Antonoglou, I., Wierstra, D., & Riedmiller, M. (2013).Playing Atari with Deep Reinforcement Learning. arXiv:1312.5602.
 https://arxiv.org/pdf/1312.5602.pdf)

1. Wang, N., Yeung, G. Y., Learning a Deep Compact Image Representation for Visual Tracking (2013). Advances in Neural Information Processing Systems 26 (NIPS 2013).
 http://winsty.net/papers/dlt.pdf

1. Selmi, Z., Halima. M. B., Alimi, A. M., (2017). Deep Learning System for Automatic License Plate Detection and Recognition. 14th IAPR International Conference on Document Analysis and Recognition.
 https://www.researchgate.net/publication/322779765_Deep_Learning_System_for_Automatic_License_Plate_Detection_and_Recognition

1. Arsenovic, M., Sladojevic, S., Anderla, A., Stefanovic, D. (2017). Deep Learning Driven Plates Recognition System. XVII International Scientific Conference on Industrial Systems (IS'17).
 https://www.researchgate.net/publication/320911914_Deep_Learning_Driven_Plates_Recognition_System

1. Polishetty, R., Roopaei, M., & Rad, P. (2016, December). A next-generation secure cloud-based deep learning license plate recognition for smart cities. In Machine Learning and Applications (ICMLA), 2016 15th IEEE International Conference on (pp. 286-293). IEEE.
 https://www.computer.org/csdl/proceedings/icmla/2016/6167/00/07838158.pdf

1. Puarungroj, W., Boonsirisumpun, N. (2018). Thai License Plate Recognition Based on Deep Learning. Procedia Computer Science, 135, 214-221.
 https://www.sciencedirect.com/science/article/pii/S1877050918314571

1. Alata, M., Al-Shabi, M. (2006). TEXT DETECTION AND CHARACTERRECOGNITION USING FUZZY IMAGE PROCESSIN. Journal of Electrical Engineering, 57(5), 258–267.
 https://www.researchgate.net/publication/250802079_Text_detection_and_character_recognition_using_fuzzy_image_processing

1. Deshmukh, A., Meshram, R., Kendre, S., Shah, K. (2014). Handwritten Devanagari Character Recognition. International Journal of Engineering Research & Technology (IJERT), 3(4), 842.
 https://www.researchgate.net/publication/275641623_Handwritten_Devanagari_Character_Recognition

1. Ben-Ari, M., Mondada, F. (2018). Image Processing. Elements of Robotics.
 https://www.researchgate.net/publication/320674832_Image_Processing

1. Wang, Z. (2012). The Applications of Deep Learning on Traffic Identification.
 http://www.covert.io/research-papers/deep-learning-security/Applications%20of%20Deep%20Learning%20On%20Traffic%20Identification.pdf

1. Nagare, A. P. (2011). License plate character recognition system using neural network. International Journal of Computer Applications, 25(10), 36-39.

1. Polishetty, R., Roopaei, M., & Rad, P. (2016, December). A next-generation secure cloud-based deep learning license plate recognition for smart cities. In Machine Learning and Applications (ICMLA), 2016 15th IEEE International Conference on (pp. 286-293). IEEE.

1. Zang, D., Chai, Z., Zhang, J., Zhang, D., & Cheng, J. (2015). Vehicle license plate recognition using visual attention model and deep learning. Journal of Electronic Imaging, 24(3), 033001.

1. Jørgensen, H. (2017). Automatic License Plate Recognition using Deep Learning Techniques (Master's thesis, NTNU).

1. Masood, S. Z., Shu, G., Dehghan, A., & Ortiz, E. G. (2017). License plate detection and recognition using deeply learned convolutional neural networks. arXiv preprint arXiv:1703.07330.


## License Plate Recognition Using Deep Learning
Literature Review <br>
6.11.2018, version 0.1

### Abstract
Automatic License Plate Recognition (ALPR) used in various areas such as security, monitoring and gathering vehicle’s data. This is a literature review that searches previous works about license plate recognition using image processing methods and license plate recognition using deep machine learning methods. This literature review aims to inform about differences between these methods and their efficiency. Our vision is to prove that deep machine learning methods is way more accurate and efficient compared to image processed license plate recognition. Therefore, our project name is “License Plate Recognition Using Deep Learning”.

### 1.	Introduction
As a technology that has been used in variety of fields and has multi purposes Automatic License Plate Recognition (ALPR) using image processing techniques or deep machine learning methods has been applied to identify vehicles by their license plates and it has an importance in transportation applications. Character segmentation is a key element of an Automatic License Plate Recognition system. Character segmentation extracts images of each character for an optical character recognition (OCR). For gathering the needed accuracy levels for OCR, acquiring fairly segmented characters is needed. Therefore, maintaining recognition system’s quality is an important aspect for OCR accuracy.

### 2.	Image Processing
Image processing can be clustered into a few groups such as checking for presence, object detection and localization, measurement, identification and verification. In most cases, the acquired image from the camera is not directly processed within the application. Instead, it is preprocessed, to enhance the image according to the specific task. Examples of preprocessing are noise reduction as well as brightness and contrast enhancement. Some of these steps can be done directly by the camera itself, and thus save CPU load on the host side. To use the camera as a measuring device, it must be calibrated to the physical world. [11] Furthermore, we can also determine the relationship between the camera’s natural units, meaning pixels and the real-world units, like millimeters or inches, for example. With color calibration we ensure an accurate reproduction of colors. The better the preprocessing, the better the image quality the better the preprocessing, the better the image quality and the results of the image processing within your application. When it comes to locating parts, usually matching is involved. This means looking for regions that are similar to or the same as a predefined template. This template can either be also an image or a geometric pattern which contains information regarding edges and geometric features. These methods are called correlation pattern matching and geometric pattern matching respectively. But for character recognition we use a method called optical character recognition, also called OCR. One way to manage optical character recognition is by separating the characters in the image and comparing them with a set of templates. [9] Afterwards, the software can convert the captured data into editable and searchable data. [11] A popular example for OCR is automatic number plate recognition, also known as ANPR. Each of these processing techniques covers a wide spectrum of machine vision applications but combining them can give you even more possibilities. 

### 3.	Optical Character Recognition
Optical character recognition (OCR) represents the procedure of data changes gathered from images and video records with deep learning techniques. These techniques comprise the combination of the state-of-the-art deep neural systems for both crucial tasks: plate detection, character segmentation and character recognition which are prepared and approved on artificially generated vehicle plates’ dataset [6]. The different frameworks proposed in license plate (LP) detection depends on various properties. These properties utilize basic rules based on deterministic methods such as environment analyze, morphological operations and some kind of measurable analyzes while others settle on learning and grouping frameworks [5]. Context shape technique, contour detection in low light conditions and vehicle image color localization can be good example to these operations and analyzes. The second step in license plate recognition with deep learning methodologies is the character segmentation phase which organizes procedures and techniques have been performed for identify the region character in a license plate image [8]. Character segmentation based on two approaches which are reinforcement learning and hybrid learning. Reinforcement learning approach revealed by behaviorism, which arranges with actions to do for achieving the most efficient way in an environment. State, reward, policy, value and environment might be an element of a reinforcement learning. In the other hand, hybrid approach deals with speed and simplicity for segmenting the character. The last step in license plate recognition is the character recognition phase which is built on breaking down each character to constituent elements like curves and corners. In this phase, the machine will look for matching physical features and actual letters with comparing the collected previous data.

### 4.	Deep Learning
 Artificial intelligent is a field of computer engineering which is aims to create machines think, behave and act like human beings. Machine learning is subfield of Artificial intelligent. It creates a software that can predicts outcomes with experience from pervious data. And finally, deep Learning is subfield of machine learning [1]. It is inspired by working principle of human brain. The purpose of using human brain is making learning algorithms easier and better to use. Deep learning has neural networks capable of learning from data like machine learning, but deep learning is more advance with more layers, neurons and large amount of data . Deep learning models use large set of labeled data and neural networks with many layers. Using labeled data is called supervised learning. Every neuron level selects more acceptable prediction and carry it to next level. Eventually last level come with an outcome. Complexity increase from level to level [1]. Deep learning models learn classifications from images, text and sounds. They can also achieve state-of-the-art accuracy.
 Deep learning is also known as deep neural network. The “deep” expression was first used by Geoffrey Hinton who is the grandfather of deep learning . “Deep” refers to number of hidden layers in neural networks. Deep learning theorized in 80’s but it recently become popular. There are two main reasons for that. First, it requires larges amount of labeled data. Second, it requires high GPU performance which have parallel architecture. We use deep learning applications almost in every are in our life’s.  For example, voice control in electronic devices, phones, automated driving cars, automatically detecting cancer cells, speech translations… 

### 5.	Image Processing with Deep Learning
Computers can automatically classify images with deep learning. They can also describe and distinguish objects in pictures. Convolutional Neural Networks are one of the common and effective neural networks to do image processing. It learns patters, takes images and classifies them according to patterns. First it takes images as input data. Then categorize them. Input data needed to label so by time deep learning model will be able to label them automatically [2]. Region based convolution neural network can be used to detect locations of objects in images. Deep learning models is very useful with their multilevel structures. It helps to classify complicated images. It is also very useful in terms of reduce computation time with high GPU performance. 

### 6.	Character Recognition with Deep Learning
If we want to create a deep learning model for character recognition, first we need to define large amount of number images as input data. Deep learning model gets these images as pixels and locate them into neurol network[3]. The neural network is enlarged as the number of input data. According to image classification neural network will has several outputs. These outputs are defining according to characters. If we want to predict the image is “1” outputs are “It is one” and “It is not one”. There are separate outputs for each object, so model can classify objects into groups. All these images train neural network. In time, it starts to learn and classify by itself.

### 7.	Data Sets

### 8.	Conclusion
Image processing and image processing using deep learning are relevant subjects. Both based on processing input data, but they have different mythologies. Image processing is a traditional method, better for low processing power. Image processing techniques can be used for increasing the power of deep learning. Deep learning is a rising method. It has better, faster solutions for high processing power.  It also has better prediction ration with big data sets. 

### References 
1.	LeCun, Y., Bengio, Y., & Hinton G. (2015). Deep learning. Nature International Journal of Science. 521(7553), 436-444. 
2.	Sermanet, P., Chintala, S., & LeCun, Y. (2012). Convolutional Neural Networks Applied to House Numbers Digit Classification. arXiv:1204.3968. 
3.	Mnih, V., Kavukcuoglu, K., Silver, D., Graves, A., Antonoglou, I., Wierstra, D., & Riedmiller, M. (2013). Playing Atari with Deep Reinforcement Learning. arXiv:1312.5602. 
4.	Wang, N., Yeung, G. Y., Learning a Deep Compact Image Representation for Visual Tracking (2013). Advances in Neural Information Processing Systems 26 (NIPS 2013). 
5.	Selmi, Z., Halima. M. B., Alimi, A. M., (2017). Deep Learning System for Automatic License Plate Detection and Recognition. 14th IAPR International Conference on Document Analysis and 
6.	Arsenovic, M., Sladojevic, S., Anderla, A., Stefanovic, D. (2017). Deep Learning Driven Plates Recognition System. XVII International Scientific Conference on Industrial Systems (IS'17). 
7.	Polishetty, R., Roopaei, M., & Rad, P. (2016, December). A next-generation secure cloud-based deep learning license plate recognition for smart cities. In Machine Learning and Applications (ICMLA), 2016 15th IEEE International Conference on (pp. 286-293). IEEE.  
8.	Puarungroj, W., Boonsirisumpun, N. (2018). Thai License Plate Recognition Based on Deep Learning. Procedia Computer Science, 135, 214-221. 
9.	Alata, M., Al-Shabi, M. (2006). TEXT DETECTION AND CHARACTERRECOGNITION USING FUZZY IMAGE PROCESSIN. Journal of Electrical Engineering, 57(5), 258–267. 
10.	Deshmukh, A., Meshram, R., Kendre, S., Shah, K. (2014). Handwritten Devanagari Character Recognition. International Journal of Engineering Research & Technology (IJERT), 3(4), 842. 
11.	Ben-Ari, M., Mondada, F. (2018). Image Processing. Elements of Robotics.
12.	Wang, Z. (2012). The Applications of Deep Learning on Traffic Identification.  
13.	Nagare, A. P. (2011). License plate character recognition system using neural network. International Journal of Computer Applications, 25(10), 36-39.
14.	Polishetty, R., Roopaei, M., & Rad, P. (2016, December). A next-generation secure cloud-based deep learning license plate recognition for smart cities. In Machine Learning and Applications (ICMLA), 2016 15th IEEE International Conference on (pp. 286-293). IEEE.
15.	Zang, D., Chai, Z., Zhang, J., Zhang, D., & Cheng, J. (2015). Vehicle license plate recognition using visual attention model and deep learning. Journal of Electronic Imaging, 24(3), 033001.
16.	Jørgensen, H. (2017). Automatic License Plate Recognition using Deep Learning Techniques (Master's thesis, NTNU).
17.	Masood, S. Z., Shu, G., Dehghan, A., & Ortiz, E. G. (2017). License plate detection and recognition using deeply learned convolutional neural networks. arXiv preprint arXiv:1703.07330.







