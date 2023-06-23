# Overview
This exercise aims to get you to familiarize you with our backend engineering practices and standards at Avantrio. You're given a scenario and a set of requirements. You'll be incrementally implementing the requirements. To manage the process we've broken the process into milestones. At the end of each milestone get your supervisor's feedback. Milestones and the scenario is described below.

# General Instructions (for the trainee)
1. Create a personal private repo. Use https://github.com/avantrio/boilerplate-v3 as the starting boilerplate.
2. Give repo access to supervisor.
3. Go through the exercise milestone by milestone. 
4. At the end of each milestone, Create a Pull request and request review from the supervisor.
5. Follow the internal git workflow standards described [here](https://github.com/avantrio/knowledge-base/wiki/Git-Decorum) for the above.

# Milestones

## Milestone 1

### Tasks

1. Understand the given requirement
2. Model the Entity-Relationship Diagram(ERD) with the relationships and cardinalities. Use [Crows Foot Notation](https://vertabelo.com/blog/crow-s-foot-notation/) for this.
3. Go through Django documentation and be familiar with the Django Models concept.
4. Implement the identified entities and relationships using Django models.

### Skills to develop

1. Ability to identify all the relevant entities and their relationships with correct cardinalities and properly model it in an ERD.
2. Ability to implement entities and relationships with Django models.

## Milestone 2

### Tasks

1. Study the Django REST boilerplate.
2. Go through Django REST  documentation and be familiar with concepts of serializers and viewsets.
3. Implement the basic CRUD operations following the basics of REST API guidelines for the identified entities while validating data from Django REST serializers and ViewSet classes. (No need to do any changes to the default auth enabled in the boilerplate).

### Skills to develop

1. Ability to develop a simple CRUD adhering to REST guidelines.
2. Ability to use ViewSet classes (ViewSet, ModelViewSet, APIViewSet .. simply any ViewSet class available in DjngoRest) for quick implementation of basic CRUDs.
3. Data validation using serializers

## Milestone 3

### Tasks

1. Handle permission levels for each method of all the endpoints for different types of user roles available.
2. Manage data returned from endpoints depending on the user accessing the endpoint.
3. Implement business logic in the services layer.

### Skills to develop

1. Handling multiple permission levels for different roles and defining permission classes.
2. Using multiple serializers to handle different scenarios of data returning.

## Milestone 4

### Tasks

1. Implement endpoints with nested resources.
2. Implement endpoints for action-like scenarios (e.g. dispatching an order).

### Skills to develop

1. Ability to identify and implement endpoints with nested resources.
2. Ability to understand properly the resources and the changes to them in a given action-like scenario and model in a RESTful way.

## Milestone 5

### Tasks

1. Implement a task with an async nature

### Skills to develop

1. Ability to understand when to use an async approach and implement it.

## Scenario
### Overview

The GPService platform allows doctors and patients to do online video assessments and offline medical form assessments. When a patient orders a service he has to pick the type of assessment he needs. The platform is capable of assisting the user from booking an appointment to receiving the medicine from the pharmacy. 

### Video Consultation

The doctors can add appointment slots of 15 mins to the system to mark their availability for online assessments and the patients can book from the doctors’ scheduled appointments. A doctor should not be able to mark any appointment slot with an overlapping time from his existing appointments and patients should also not be able to book two appointments with overlapping times. 
Patients can select a date and time from the available time slots and make an appointment. Patients have the capability to attach any notes, previous prescriptions, or any documents that may be relevant to their symptoms. 
Once an appointment is booked, the doctor and patient log in to the system at the appointment time and do the online consultation. The attached documents can be accessible to the selected doctor to make a proper evaluation of the patient's condition. Upon patient’s approval, consultation copies can be shared with patient’s GP. Furthermore, doctors can also access SCR if the patient provided their consent.
During the consultation, doctors can extend the consultation time, provide referral letters and fit notes if the patient accepts the extra charges that may cost for those services. 

### Form Assessments

A form assessment consists of a set of questions and the set of questions to be answered by the patient and this set of questions is picked from the form treatment type the patient selects at the order creation. The questions can be shared by form treatment types. Once a patient creates a form order with answers to the questions submitted, any of the doctors can pick it up for assessment. At any given time only one ongoing assessment can be related to a doctor. Doctors have the capability to add any modifications to the medicine and it will be notified to the patient.  
Similar to one-time forms, patients can also request a subscription form where it will be delivered on a monthly basis. These subscriptions are valid for six months. 

### Issue Prescriptions

During an online consultation or after assessing answers to a form’s questions, the doctor can issue a prescription to the patient prescribing medicines from the available medicines in the system. Patients have the capability to accept or reject the given prescription. A doctor can also finish an assessment without giving a prescription to the patient. These prescriptions are sent to a pharmacy preselected by the patient at the creation of the video or form assessment order. For each order, there should be an invoice with the details of patient charges. The items that a patient should be charged are; video or form assessment service and for issuing a prescription if there's one. 

### Request for Vaccines

Users who wish to travel in the near future can add their destination country to see the recommended vaccines before departure. They can also view the nearest pharmacies with vaccine availability. If the users prefer to consult a doctor before they can book a video consultation via the platform.

### Dispense Medicine

Prescribed medicine prescriptions can be dispensed by any pharmacy that has been registered on the GPService platform. Patients will be able to identify their nearest pharmacy according to the postal code. Once the patient brought the prescription to a registered pharmacy, pharmacy users can verify the prescription through GPService platform and dispense medicine according to availability. 
Pharmacy users can also access prescription orders which are directly sent to pharmacies through the platform. They can either accept or reject each order with the proper reason. Once the order is prepared, the patient will be notified.

## Use cases

https://avantrio.atlassian.net/wiki/spaces/GPS/pages/292159502/Specification