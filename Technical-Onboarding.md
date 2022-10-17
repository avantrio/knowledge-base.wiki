# General Instructions (for the trainee)
1. Create a personal private repo. Use https://github.com/avantrio/boilerplate-v3 as the starting boilerplate.
2. Give repo access to supervisor.
3. Go through the exercise milestone by milestone. 
4. At the end of each milestone, Create a Pull request and request review from the supervisor.
5. Follow the internal git workflow standards described [here](https://github.com/avantrio/knowledge-base/wiki/Git-Decorum) for the above.

# Frontend
This is a bookmark manager for managing different types of links. (main focus is to manage google docs links, figma links etc. that we work with on a daily basis).
Following features are should be developed.
1. Users can register and create accounts for themselves.
2. Users can log-in to their account.
3. Users can create/view/update/delete collections.
4. Users can create/view/update/delete links.(link should always belong to one collection)

refer to the below postman collection for API documentation:
https://www.getpostman.com/collections/da6ea8d568271eae71da

## Milestone 1

Extending Bootstrap to implement a given design system. 

Implement the components show in the UI guide section in the Figma. You can use Storybook to preview components in the design system. Storybook is already setup in the boilerplate with all the relevant components.

Additional notes;
1. Use the first color out of the three options given for primary and secondary colors. Other are variants for additional action feedbacks. (highlight on hover etc.). You can ignore those additional ones for now.
![image](https://user-images.githubusercontent.com/17599341/179913250-79ee77be-bf66-480c-a483-3c8948ea8420.png)

Expected to gain following skills;

1. Usage of SCSS variables
2. Extending Bootstrap UI to implement the given design system

## Milestone 2

Plan the component breakdown and Implement the components in isolation. 

Expected to gain following skills;

1. Basic component breakdown practices in React
2. HTML/CSS Best practices

## Milestone 3

Put the implemented components into a responsive layout.

Expected to gain following skills;

1. Usage of Bootstrap for responsive UI implementations
2. Responsive UI implementation best practices.

## Milestone 4
Implement the login/register functionality.

Expected to gain following skills;

1. Understand how the auth flow work.
2. Form handling with Formik including form validation with Yup
3. Data fetching and state management through RTKQ.
4. Adhering to general coding practices.

## Milestone 5

Use boilerplate components and patterns to implement the rest of the functionality.

Expected to gain following skills;

1. Form handling with Formik including form validation with Yup
2. Handling Modals
3. Usage of Paginated Table Component
4. Data fetching and state management through RTK/RTKQ
5. Local state management through RTK
7. Adhering to general coding practices.

## Milestone 6 (optional)

1. Improve component breakdown
2. Add animations (use Framer motion)

# Backend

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

Users who wishes to travel in the near future can add their destination country to see the recommended vaccines before departure. They can also view the nearest pharmacies with vaccine availability. If the users prefer to consult a doctor before they can book a video consultation via the platform.

### Dispense Medicine

Prescribed medicine prescriptions can be dispensed by any pharmacy that has been registered on the GPService platform. Patients will be able to identify their nearest pharmacy according to the postal code. Once the patient brought the prescription to a registered pharmacy, pharmacy users can verify the prescription through GPService platform and dispense medicine according to availability. 
Pharmacy users can also access the prescription orders which are directly sent to pharmacies through the platform. They can either accept or reject each order with proper reason. Once the order is prepared, the patient will be notified.
