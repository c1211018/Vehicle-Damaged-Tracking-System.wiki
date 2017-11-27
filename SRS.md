 
ÇANKAYA UNIVERSITY
FACULTY OF ENGINEERING
COMPUTER ENGINEERING DEPARTMENT

CENG 408


Spring 2016-2017


Innovative System Design & Development II



Software Requirements Specification



VEHICLE DAMAGE TRACKING SYSTEM

Bengi DEMİRSAHAN
201211019
Mustafa DEMİRMAN
201211018
Tahsin KILIÇARSLAN
201211033





Advisor: ERDOĞAN DOĞDU





1.	Software Requirements Specification

1.1	Introduction

3.1.1	Purpose

This document is prepared to describe a software application called Vehicle Damage Tracking System. By doing this project we target to support that people follow the automobile repairing. Thanks to this project, people who is customer can follow their car which is in repair. The purpose of this document are present the system's interfaces, software functionalities and requirements with detailed description. This document is prepared to address the concerns of stakeholders.


3.1.2	Scope of Project

The main purpose of vehicle damage tracking system is that following the damage of cars which comes from damaging place from costumer. People who have an accident the cars, bring to our company and they can say, my car is in which place now. This system will suggest vehicle damage to the people according to when their cars repair. In addition to this, the workers of company, works of insurance company and people who have an accident. Thus, all people can see the status of repaired car. Many people don’t know status of their cars when it is in repair.
 We aim that people who are both workers and costumers track their vehicle with this system. This system provide convenience especially for workers. Because, Many repair car companies are not include damage tracking easily. Barcode system provide making tracking repair of cars.


3.1.3	Glossary


Term 
	Definition
User	Someone who wants to follow process of their repair car.

 SRS
	Is software requirements specification

Stakeholders  	Owners of the project who is not a developer.

Admin	Person who configures and arranges everything for this system
Barcode	is included keeping the information of repaired vehicle from worker who is reading barcode and making repair 

Database
	Someone who wants to follow process of their repair car.

Tracking System
	A system is that someone can ensure that the tasks assigned to your personnel and the vehicle tracking process are monitored via barcodes..




3.1.4	Overview of the Document

The Overall Description part of this document mentions functionality of the Vehicle Damage Tracking System. It describes the informal requirements and is used to establish a context for the technical requirements specification in the next chapter.
The third chapter, Requirements Specification section, of this document is written primarily for the developers and describes in technical terms the details of the functionality of the tracking systems.


3.2	OVERALL DESCRIPTION

3.2.1	System Environment

This system can be used by 3 different actors. If the costumer make a accident and come from our company, the officer should enter the information about the accident within barcode. If the costumer or workers of insurance company or manager of company wants to follow process of repair cars, they can use this application and learn the status of repair.

 
Figure 1-Application Environment Use Case
3.3	Functional Requirements
3.3.1	User Use Case
 Use Case:
•	Login to Website


Diagram :
 

Figure 2-Login Application Use Case



User Use Case: Login Application
Brief Description :User can login application thanks to taking barcode ID from officer. The user can follow status of the own car. 
Initial Step-By-Step Description:
	1.The user clicks the login button.
	2.The user enters barcode id.
	3.The user follows steps while the car is repaired by worker.
	
Exception Path:
	1.If the barcode id is not valid, the user will not enter the system.

Diagram:


 

Figure 3-Following Status of the Car

User Use Case: Following Status of the Car.
Brief Description: After the user enters barcode id, the user can follow repairing steps.
Initial Step-By-Step Description:
	1.The user clicks follow button.
	2. The user follows steps repairing steps.
Exception Path:
	1.If the worker does not enter the information of the car ,the user cannot see anything about car.

3.3.2	User Use Case

•	Create User
•	Create barcode Id
•	Enter accident information
•	Calculate the payment
•	Send notice to user




Diagram:
 
Figure  4- Create User

Officer Use Case: Create User
Brief Description: After the damaged vehicle arrives, the officer creates a new user.
Initial Step-By-Step Description: 
	1. The officer enters the necessary credentials such as name, surname, car brand and  e-mail.
	2.The officer clicks the save button.




Diagram :

 

Figure 5- Create Barcode ID

Officer Use Case: Create Barcode ID.
Brief Description: After the creating user, the officer creates a new barcode ID.
Initial Step-By-Step Description: 
	1.The damaged cars arrives  the repairing spot.
	2.The officer creates  a new barcode ID.
	3.The officer matches user and barcode ID.
	4. The officer gives barcode ID to user.
Exception Path:
	1.If the user does not contact with officer, the user will not have the barcode ID. 
	2.If the officer did not match user and barcode ID, the user can not see information.





Diagram: 

 

Figure 6-Enter Accident Information

Officer Use Case: Enter Accident Information.
Brief Description: The officer enters damaged vehicle information but the worker should give to officer these information  for entering system.
Initial Step-By-Step Description: 
	1.The officer enters information about damage.
	2.The officer enters which piece of vehicle require to change.
Exception Path:
	1.If the worker did not give information about vehicle, the officer cannot enter information the system.
	2.If the officer did not enter information about vehicle, the user cannot see which piece of vehicle will change.



Diagram :

 


Figure 7- Calculate The Payment

Brief Description: When car is ready, the officer have to calculate payment. The officer examines which piece of vehicle repaired. According the repairing, the officer calculates the payment.
Initial Step-By-Step Description: 
	1.The worker give information about repairing to officer.
	2.The officer calculate the payment.

Exception Path:
	1.The worker did not give information about repairing ,the officer cannot calculate payment and the officer cannot enter payment on application.






Diagram: 

 


Figure 8- Send Notice to User


Brief Description: When the payment was calculated by officer, the officer send notice to user on application.
Initial Step-By-Step Description: 
	1.The officer send notice to user on application.
	2.The user take information about own vehicle on application.
Exception Path:
	1.If the user does not look at application, the user cannot know any information about vehicle.



3.3.3	Worker Use Case
Use Case:
•	Reading barcode
•	Enter status of damaged vehicle

Diagram:


 

Figure 9- Reading Barcode

Brief Description: After the officer create a user and barcode ID, the worker reads barcode ID for entering information about damaged vehicle.

Initial Step-By-Step Description: 
	1.The worker reads barcode ID.	
	
Exception Path:
	1.If the officer did not create a user and barcode ID, the worker cannot read barcode.




Diagram: 

 

Figure 10- Enter Status of the damaged vehicle

Brief Description: The user wants to know status of the own vehicle. Therefore, the worker gives information about vehicle step-by-step.
Initial Step-By-Step Description: 
	1. The worker makes a review to know the damage on the car.
	2. After doing the review, the car goes into damage detection machines.
	3. After this part, the damage of the vehicle is determined.
	4. The worker give information to officer for entering the application.
Exception Path:
	1.If the detection machines gave  wrong data, the worker will give wrong information to officer.
	







Diagram: 

 

Figure 11-Enter Estimated Remaining Time

Brief Description: The worker give estimated remaining time for finish but this time may not always be true.

Initial Step-By-Step Description: 
	1. After each part, the worker give estimated remaining time for finish.
Exception Path:
	1. This step is not used if the vehicle is not damaged too much.( If the vehicle can be delivered daily.)




Diagram: 

 

Figure 12- Inform the Officer When the Car is Ready


Brief Description: The worker call to the officer when the vehicle is ready. Then, the officer send notice to user about vehicle on application.
Initial Step-By-Step Description: 
	1.After repairing, the worker informs to officer.
	2.The officer send message on application.
	3.The worker saves whole information about this vehicle.

