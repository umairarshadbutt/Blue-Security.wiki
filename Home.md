## 1.	Summary 
This is a final year project proposal for a security related application using face detection, recognition and gait recognition techniques, the purpose of this document is to give some brief estimations of what we wanted to implement, how we got there and how we are going to implement this all.
## 2.	Problem Statement
Today’s growing security issues forced individuals and organizations to increase their security and catch criminals asap, so it is always a problem for police to manually find an un-authorized/criminal person, needed high resources. Many criminals can easily doge strong security system especially in the public area by changing their appearance, wearing some makeup or hiding their faces from the camera. It takes additional staff and time taking process to finding a suspect /wanted across country and if somehow suspect is found in the camera system still the location of the suspect is a big problem to find.
## 3.	Project Description 
This is a security related project which will help concerned authority to find /detect location of a wanted subject, spot terrorists, criminals or a missing person, creating more 'secure cities, all over country where CCTV cameras are installed, only a little bit of upgradations will be needed. The concerned authority only has to upload the picture of wanted subject or the video of walking (if picture is not available) the application will do the rest work. It will Send location of Subject as soon as the subject passes through any of the camera installed. Once the subject is recognized its gait will automatically be captured in case if he left that location and covered his face using some technique next time he will be recognized by his walking style.
Main components we will use are GPS, IP, CCTV, Gait recognition algorithms and face detection techniques. A GPS tracking unit is a device, normally carried by a moving vehicle or person, that uses the Global Positioning System to determine and track its precise location, and hence that of its carrier, at intervals. The recorded location data can be stored within the tracking unit, or it may be transmitted to a central location database, or Internet-connected computer, using a cellular (GPRS or SMS), radio, or satellite modem embedded in the unit. This allows the asset's location to be displayed against a map backdrop either in real time or when analysing the track later, using GPS tracking software. 
IP surveillance is a digitized and networked version of closed-circuit television (CCTV). In an IP surveillance system, an IP camera records video footage and the resulting content is distributed over an IP (Internet protocol) network.  It also improves search capability and it is easy to use. 
An IP camera is a networked digital video camera that transmit its data to an IP address over the network it is connected. IP cameras are most often used for IP surveillance. They can be remote administration from any location and can have digital zoom. These cameras can do progressive scanning, which enables better quality images extracted from the video, especially for moving targets.
These images will further used for face recognition and gait recognition purpose Thus, this ideal system should be able to recognise the identity of the subject if they detect a wanted subject. Basically, such systems, having monitored the process, should be able to identify the subject from the crowd immediately and to give the location of these subject using GPS. The gait recognition is the most suitable biometric measure for these purposes. Also, its unobtrusiveness feature that does not require observed subjects’ makes gait recognition more attractive to study for security reasons. Thus, the gait recognition will be a very useful and powerful tool to identify perpetrators.
## 4.	Motivation
Recent incidents of child abuse and murder made security and finding a criminal location very necessary ,news social media and every digital news was talking about finding that particular person ,we have gone through brain storming and google to find an efficient way to detect the location of subject and came to know that many advanced countries are using biometrics for this purpose but sadly in Pakistan we have not any progress related to it, and that was the main motivation for us to choose that project ,to make an efficient system which can detect location of subject using some biometrics. The 1st thing came to mind was to recognize them by face but it wasn’t good enough because the subject can change his face appearance or just cover it so we came up with the idea of gait recognition.
## 5.	Type of Project 
It is a development project though we may need to configure GPS detector with CCTV.
## 6.	Expected Outcomes
We can expect intelligence from this system as it automatically finds subject and it will report the concerned person immediately with the exact position of the subject. We expect this project would make the capturing of the criminals and irregular activists easy and faster, without letting them know. Which ultimately will shorten the time for the suspect to run or escape, ultimately assuring the capturing of the suspect. Moreover, as the people will get to know about this technology, they will resist to do criminal or irregular activities which will ultimately reduce the crime rate. As the camera system will be intelligent enough to detect criminals and report the exact location to the concerned authority, this system will also reduce the human effort. 
After doing this project we will be having grip on image processing, machine learning and computer vision. Moreover, more ideas can also be generated from this system and it can be used to make the technology more advanced and our world secure.
## 7.	Project Scope
Blue security system consists of following 3 parts. In part 1, system will identify the suspect, in part 2, system will check that if the identified suspect has already been identified and wanted, in part 3, the system will report the concerned authorities.
### I.	Identification
•	The Blue security system will get the video feed from multiple IP cameras
•	The system will try to detect the face of the subject. If it doesn’t happen the system will detect the gait pattern of the suspect.
### II.	Re-identification
•	If the subject appeared on the camera has already been in wanted list the system will gather the information of the person through his/her face and gait recognition.
•	If the person is not recognized before then the system will simply ignore that person.
### III.	Reporting and updating
•	If the subject is matched and found to be wanted person the system will be notifying the concern authority the location of the subject.
## 8.	Tools, Technologies & Techniques
The main fields which would be used in this project would be Computer Vision, Artificial Intelligence, Database and Image processing. .NET Framework is used to develop the project. Media server is used to store and record the live stream of the videos from the cameras. The techniques to identify Model-free approaches which focus on either shapes of silhouettes or the whole motion of human bodies, rather than modelling the whole human body or any parts of body. Model-free approaches are insensitive to the quality of silhouettes and have the advantage of low computational costs comparing to model-based approaches. Transudative support vector machine (TSVM) to perform semi-supervised classification on gait signature extracted. The TSVM take high-dimensional features as input and effectively investigate correlational structures of gait features. Viola jones algorithm will be used for face detection and recognition, most coding will be done in Visual studio, anaconda navigator can be used for developing some gait recognition algorithms. Our preferred language is C# based on our expertise but Python, MATLAB, OpenCV can also be used in case of need.

## 9.	Related Projects and Papers 
Many projects have been done in the field of surveillance cameras in order to increase the security level but none of them exists in Pakistan also they lack the ability to detect location of subject.
### I.	Criminal Face Identification System
Mayuri S. Takore1, Pallavi R. Wankhade2 Department of Computer Science & Engineering, HVPM, COET, Amravati. In this research paper they tell the face is our primary focus of attention in social inters course playing a major role in conveying identify and emotion. Although the ability to infer intelligence or character from facial appearance is suspect, the human ability to recognize face is remarkable.
### II.	Criminal Identification using Face
This project was done by Alireza Chevelwalla, Ajay Gurav, Sachin Desai, Prof Sumitra Sadhu khan. In this to evaluate face detection and recognition techniques and provide a complete solution for image-based face detection and recognition with higher accuracy, better response rate and an initial step for video surveillance. But this lacks the ability to detect covered faces.
### III.	Criminal Identification System Using Face Recognition & Fingerprint
This thesis written by W. H. R. Fernando, C. Karunaratne, M. L. D. M Vimukthi, S. Saneek, H. T. K. Atapattu and C. Jayawardena Department of Information Technology, Sri Lanka Institute of Information Technology, Malabe This paper presents a web-based multimodal biometrics system with a centralized database that uses face recognition and fingerprint identification to identify a criminal with higher precision
### IV.	Silhouette Analysis-Based Gait Recognition for Human Identification
This project was done by Liang Wang, Tieniu Tan, Senior Member, IEEE, Huazhong Ning, and Weiming Hu, in this paper, a simple but efficient gait recognition algorithm using spatial-temporal silhouette analysis is proposed. Extensive experimental results on outdoor image sequences demonstrate that the proposed algorithm has an encouraging recognition performance with relatively low computational cost.

## 10.	Tentative schedule 
Requirement Specification	February –March
Design and Analysis	April – May
Implementation	June - October
Testing	October -November
Deployment	November -December
Maintenance	On wards
Table 1.0
## 11.	High Level Diagram 
 
Fig 1.0
















## 12.	References 
1.	M. Piccardi, "Background subtraction techniques: a review," in 2004 IEEE International Conference on Systems,
2.	Man, and Cybernetics, 2004, pp. 3099-3104 vol.4.
3.	L. Lee and W. E. L. Grimson, "Gait analysis for recognition and classification," in Proceedings of the Fifth IEEE
4.	International Conference on Automatic Face and Gesture Recognition, 2002, pp. 148-155.
5.	D. K. Wagg and M. S. Nixon, "On automated model-based extraction and analysis of gait," in Proceedings of the Sixth
6.	IEEE International Conference on Automatic Face and Gesture Recognition, 2004, pp. 11-16.
7.	D. Cunado, M. S. Nixon, and J. N. Carter, "Automatic extraction and description of human gait models for
8.	recognition purposes," Computer Vision and Image Understanding, vol. 90, pp. 1-41, 2003.
9.	J. Han and B. Bhanu, "Individual recognition using gait energy image," IEEE Transactions on Pattern Analysis and
10.	Machine Intelligence, vol. 28, pp. 316-322, 2006.
11.	M. Abdel-Mottaleb and A. Elgammal, Face detection in complex environments, in Proceedings International Conference on Image Processing, 1999.
12.	Albiol, A simple and efficient face detection algorithm for video database applications, in Proceedings of the 2000 International Conference on Image Processing, 2000, p. TA07.09.
13.	Albiol, C. A. Bouman, and E. J. Delp, Face detection for pseudo semantic labeling in video databases, in Proceedings International Conference on Image Processing, 1999.
14.	Y. Amit, D. Geman, and B. Jedynak, Efficient focusing and face detection, in Face Recognition: From Theory to Application, Springer-Verlag,Berlin/New York, 1998.
15.	K.Y. Tan and A. K. B. See, “Comparison and Implementation of Various Methods in Facial Recognition Technology,” ICGST
16.	International Journal on Graphics, Vision and Image Processing, vol. 05, pp. 11-19, Dec. 2005.
17.	M. Rizon, et al.,“Face recognition using eigenfaces and neural networks,” American Journal of Applied Sciences, vol. 03, pp. 1872-1875, June 2006.
