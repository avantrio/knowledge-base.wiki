# General Instructions (for the trainee)
1. Create a personal private repo. Use https://github.com/avantrio/boilerplate-v3 as the starting boilerplate.
2. Give repo access to supervisor.
3. Go through the exercise milestone by milestone. 
4. At the end of each milestone, Create a Pull request and request review from the supervisor.
5. Follow the internal git workflow standards described [here](https://github.com/avantrio/knowledge-base/wiki/Git-Decorum) for the above.

# Scenario
This is a bookmark manager for managing different types of links. (main focus is to manage google docs links, figma links etc. that we work with on a daily basis).
Following features are should be developed.
1. Users can register and create accounts for themselves.
2. Users can log-in to their account.
3. Users can create/view/update/delete collections.
4. Users can create/view/update/delete links.(link should always belong to one collection)

refer to the below postman collection for API documentation:
https://www.getpostman.com/collections/da6ea8d568271eae71da  
alternatively you can manullay import the json: file https://www.dropbox.com/scl/fi/2aetf1tjpgwh45n76en9b/frontend-training-postman-collection.json?rlkey=s9pd0by6cckerrddi2cu35u2g&dl=0 (make sure to set the HOST url to `https://avantrio-frontend-training.herokuapp.com/` if you do the manual import)

UI design is available [here](https://www.figma.com/file/NAR6QkWgP2xesWykWhxvxK/Technical-Onboarding---FE?type=design&node-id=0-1&mode=design&t=7NQlUBLJzIaYbfDf-0)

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
2. HTML/CSS Best practices ([This CSS Guide](https://web.dev/learn/css) by Google is a really good refernce to learn the basics of CSS. The first 8 sections would be enough for you for this milestone)

## Milestone 3

Put the implemented components into a responsive layout.

Expected to gain following skills;

1. Usage of Bootstrap for responsive UI implementations
2. Responsive UI implementation best practices. (Follow the section 9 to 16 of the [Google CSS Guide](https://web.dev/learn/css) to learn about these. You can also stydy thes layout implementations patterns in the [this section](https://web.dev/patterns/layout) of their guide)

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


