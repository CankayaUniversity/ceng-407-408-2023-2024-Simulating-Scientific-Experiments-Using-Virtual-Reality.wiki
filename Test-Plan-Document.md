    Ali Benna Ağaç, Emre Gülkanat, Burhan Yiğit Özok, Enes Yağız Yılmaz
    Department of Computer Engineering, Çankaya University
    March 28, 2024, version 0.1

# 1. Introduction
## 1.1. Version Control
| Version No    | Description of Change | Date            |
| ------------- | -------------         | -------------   |
| 1.0           | First Version         | March 28, 2024  |

## 1.2. Overview
The VR Enhanced Science Learning Platform will encompass a range of features, including virtual science laboratories, historical and cultural simulations, spatial physics and mathematics modules, language and culture learning experiences, simulations for skill development, and support for special education. The scope extends to both VR-specific functionalities and the integration with mobile and web applications to ensure flexibility and widespread accessibility. The SRS document provided a description of the system's use case. The system will be tested in a variety of settings using these characteristics.

## 1.3. Scope of the Document
The SRS document contains the system's test plan, which includes use cases, a requirements matrix, and design specifications. The following sections will describe how the test cases will be carried out and the criteria that will be used to evaluate their success.

## 1.4. Terminology
| Acronym       | Definition            | 
| ------------- | -------------         | 
| SRS           | Software Requirements Specification         | 
| SDD           | Software Design Document         | 

# 2. Features to be Tested
Mainly user actions will be tested on the mobile and web application side. On the VR side, mainly user interface, interaction, motion tracking and visual quality will be tested.

# 3. Features Not to be Tested
While our testing efforts are comprehensive, there are certain features within the VR Enhanced Science Learning Platform that are not within the scope of testing. These features are either handled by external systems, have been thoroughly validated in previous versions, or are not critical to the core functionality of the platform. Below are the features that will not be tested:

**Third-Party VR Hardware Compatibility:**
As the platform supports a variety of VR hardware devices, compatibility with specific third-party devices will not be tested in this document. Users are encouraged to refer to device specifications and compatibility guides provided by manufacturers.

**External Content Integration:**
Integration with external content sources or APIs, such as external databases, libraries, or content providers, will not be tested as part of this document. However, basic functionality and data integrity checks may be performed during integration testing phases.

**User Account Management:**
While basic user account creation and login functionalities will be tested, extensive testing of user account management features, such as profile customization, password recovery, and subscription management, is outside the scope of this document.

**Advanced VR Settings Customization:**
Advanced settings customization within VR environments, such as personalized graphics settings, controller configurations, or advanced VR hardware settings, will not be tested in this document. Standard default settings will be assumed for testing purposes.

**Backend System Performance:**
Performance testing of backend systems, including server response times, database query optimizations, or load balancing configurations, is not covered in this document. Performance testing may be conducted separately by the infrastructure and backend teams.

**Legal and Compliance Checks:**
While the platform adheres to legal and compliance standards, such as data privacy regulations and accessibility guidelines, specific legal checks or compliance audits are not included in this test plan. Compliance verification is handled by relevant legal and compliance teams.

**Financial Transactions:**
Testing of financial transactions, such as in-app purchases, payment gateways, or billing systems, is excluded from this document. Financial transaction testing is typically conducted in secure, controlled environments by dedicated testing teams.

# 4. Item Pass/Fail Criteria
## 4.1. Exit Criteria
* 100% of the test cases are executed.
* 80% of the test cases passed.
* All High and Medium Priority test cases passed.

# 5. References
**[1]** CENG408_Group3_SRS, December 03, 2023. Available: https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/wiki/SRS

**[2]** CENG408_Group3_SDD, December 25, 2023 Available: https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/wiki/SDD

# 6. Test Design Specifications
## 6.1. Sign Up
Registration process to the platform with the user's name, password and e-mail address.

## 6.2. Login
Login process of the user who has successfully registered to the system.

## 6.3. Take Quiz
The process of the user solving any of the quizzes listed as easy, medium and difficult.

## 6.4. View Quiz Result
The process of displaying the success status of the user as a result of the quizzes solved in the form of a detailed report

## 6.5. Work and Energy Simulation
Validation of the interactive Work and Energy simulation module within the VR environment.

## 6.6. Electric Circuit Simulation
Interactive engagement with the electric circuit simulation using VR controllers.

## 6.7. Solar System Simulation
Navigational process through the Solar System with emphasis on Earth and Moon relationships.

# 7. Test Cases
## 7.1. Sign Up

| TC_ID         | Requirement           | Priority        |    Scenario Description                                  | 
| ------------- | -------------         | -------------   |      -------------                                       | 
| SU.01         |                       | High            |  Enter valid username, email and password                | 
| SU.02         |                       | High            |  Enter valid username, existing email and valid password |
| SU.03         |                       | High            |  Enter blank username, valid email and valid password    |
| SU.04         |                       | High            |  Enter valid username, blank email and valid password    |
| SU.05         |                       | High            |  Enter valid username, valid email and blank password    |   

## 7.2. Login 

| TC_ID         | Requirement           | Priority        |    Scenario Description                                  | 
| ------------- | -------------         | -------------   |      -------------                                       | 
| LG.01         |                       | High            |  Enter valid email and password                | 
| LG.02         |                       | High            |  Enter invalid email and valid password |
| LG.03         |                       | High            |  Enter valid email and invalid password    |
| LG.04         |                       | High            |  Enter valid email and blank password    |
| LG.05         |                       | High            |  Enter blank email and valid password    |   

## 7.3. Take Quiz

| TC_ID         | Requirement           | Priority        |    Scenario Description                                  | 
| ------------- | -------------         | -------------   |      -------------                                       | 
| TQ.01         |                       | Medium |  Take the quiz               | 
| TQ.02         |                       | Medium |  Finish the quiz |
| TQ.03         |                       | Low |  Return home    |
| TQ.04         |                       | Medium |  Retake a quiz you've already solved    |

## 7.4. View Quiz Result

| TC_ID         | Requirement           | Priority        |    Scenario Description                                  | 
| ------------- | -------------         | -------------   |      -------------                                       | 
| VQR.01         |                       | Low |  Click user menu and choose “My Profile”                | 

## 7.5. Work and Energy Simulation

| TC_ID | Requirement            | Priority | Scenario Description                                                 |
|-------|------------------------|----------|-----------------------------------------------------------------------|
| WE.01 | Accurate Physics Model | High     | User performs an experiment that demonstrates the conversion of work into energy |
| WE.02 | Interactive Environment| High     | User interacts with various objects within the simulation to apply forces and measure work done |
| WE.03 | Valid Response to Errors| High     | Simulation responds correctly to user input that violates the laws of physics (e.g., applying force in the wrong direction) |

## 7.6. Electric Circuit Simulation

| TC_ID | Requirement             | Priority | Scenario Description                                          |
|-------|-------------------------|----------|---------------------------------------------------------------|
| EC.01 | Circuit Completion Check| High     | Connect a simple circuit using VR controllers and validate the flow of electricity |
| EC.02 | Error Feedback          | High     | Incorrectly connect a circuit and expect an error or guidance message            |
| EC.03 | Component Interaction   | High     | Replace a component in the circuit and observe correct change in behavior        |

## 7.7. Solar System Simulation

| TC_ID | Requirement              | Priority | Scenario Description                                                   |
|-------|--------------------------|----------|------------------------------------------------------------------------|
| SS.01 | Accurate Spatial Modeling| High     | Navigate from Earth to Moon and observe accurate spatial relationships |
| SS.02 | Navigational Error Handling | High  | Enter incorrect navigational commands and receive corrective feedback  |
| SS.03 | Educational Interactivity| High     | Interact with Earth's atmosphere to trigger educational content        |

# 8. Detailed Test Cases
## 8.1. SU.01

| TC_ID                  | SU.01                                          |
| -------------          | -------------                                  |
| Purpose                | Enter valid username, email and password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             |                                                |
| Setup                  | User should have an internet connection        |
| Procedure              | Click sign up page                             |
|                        | Enter a valid username                         |
|                        | Enter a valid e-mail                           |
|                        | Enter a valid password                         |
|                        | Click on the “continue” button                 |
|                        | Get the “User is created successfully” message |
|                        | Redirect to login page                         |
| Cleanup                | Close the application                          |

## 8.2. SU.02

| TC_ID                  | SU.02                                          |
| -------------          | -------------                                  |
| Purpose                | Enter valid username, existing email and valid password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             |                                                |
| Setup                  | User should have an internet connection        |
| Procedure              | Click sign up page                             |
|                        | Enter a valid username                         |
|                        | Enter an e-mail in use                          |
|                        | Enter a valid password                         |
|                        | Click on the “continue” button                 |
|                        | Get the “E-mail is in use” message |
| Cleanup                | Close the application                          |


## 8.3. SU.03

| TC_ID                  | SU.03                                          |
| -------------          | -------------                                  |
| Purpose                | Enter blank username, valid email and valid password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             |                                                |
| Setup                  | User should have an internet connection        |
| Procedure              | Click sign up page                             |
|                        | Enter a blank username                         |
|                        | Enter a valid e-mail                           |
|                        | Enter a valid password                         |
|                        | Click on the “continue” button                 |
|                        | Get the “Cannot be null” message |
| Cleanup                | Close the application                          |


## 8.4. SU.04

| TC_ID                  | SU.04                                          |
| -------------          | -------------                                  |
| Purpose                | Enter valid username, blank email and valid password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             |                                                |
| Setup                  | User should have an internet connection        |
| Procedure              | Click sign up page                             |
|                        | Enter a valid username                         |
|                        | Enter a blank e-mail                           |
|                        | Enter a valid password                         |
|                        | Click on the “continue” button                 |
|                        | Get the “Cannot be null” message |
| Cleanup                | Close the application                          |


## 8.5. SU.05

| TC_ID                  | SU.05                                          |
| -------------          | -------------                                  |
| Purpose                | Enter valid username, valid email and blank password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             |                                                |
| Setup                  | User should have an internet connection        |
| Procedure              | Click sign up page                             |
|                        | Enter a valid username                         |
|                        | Enter a valid e-mail                           |
|                        | Enter a blank password                         |
|                        | Notice that the continue button is not active when the password field is empty.   |               |
| Cleanup                | Close the application                          |


## 8.6. LG.01

| TC_ID                  | LG.01                                          |
| -------------          | -------------                                  |
| Purpose                | Enter valid email and password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be registered in the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Click login page                               |
|                        | Enter a valid e-mail                           |
|                        | Enter a valid password                         |
|                        | Click on the “continue” button                 |
|                        | Observe the login process is successful        |
|                        | Redirect to login page                         |
| Cleanup                | Close the application                          |

## 8.7. LG.02

| TC_ID                  | LG.01                                          |
| -------------          | -------------                                  |
| Purpose                | Enter invalid email and valid password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be registered in the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Click login page                               |
|                        | Enter an invalid e-mail                           |
|                        | Enter a valid password                         |
|                        | Click on the “continue” button                 |
|                        | Observe the login process is  unsuccessful and “Invalid credentials” warning appears        |
| Cleanup                | Close the application                          |


## 8.8. LG.03

| TC_ID                  | LG.03                                          |
| -------------          | -------------                                  |
| Purpose                | Enter valid email and invalid password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be registered in the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Click login page                               |
|                        | Enter a valid e-mail                           |
|                        | Enter an invalid password                         |
|                        | Click on the “continue” button                 |
|                        | Observe the login process is  unsuccessful and “Invalid credentials” warning appears|       
| Cleanup                | Close the application                          |


## 8.9. LG.04

| TC_ID                  | LG.04                                          |
| -------------          | -------------                                  |
| Purpose                | Enter valid email and blank password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be registered in the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Click login page                               |
|                        | Enter a valid e-mail                           |
|                        | Enter a blank password                         |
|                        | Notice that the "Continue" button is not active when the password field is empty.                 |
| Cleanup                | Close the application                          |


## 8.10. LG.05

| TC_ID                  | LG.05                                          |
| -------------          | -------------                                  |
| Purpose                | Enter blank email and valid password       |
| Requirements           |                                                |
| Priority               | High                                           |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be registered in the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Click login page                               |
|                        | Enter a blank e-mail                           |
|                        | Enter a valid password                         |
|                        | Click on the “continue” button                 |
|                        | Observe the login process is  unsuccessful and “Invalid credentials” warning appears        |
| Cleanup                | Close the application                          |


## 8.11. TQ.01

| TC_ID                  | TQ.01                                          |
| -------------          | -------------                                  |
| Purpose                | Taking a quiz       |
| Requirements           |                                                |
| Priority               | Medium |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be logged in to the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Go to main page                               |
|                        | Choose a class                           |
|                        | Choose a quiz                 |
|                        | Click “Take test” button        |
| Cleanup                | Close the application                          |

## 8.12. TQ.02

| TC_ID                  | TQ.02                                          |
| -------------          | -------------                                  |
| Purpose                | Finish the quiz       |
| Requirements           |                                                |
| Priority               | Medium |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be logged in to the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Go to main page                               |
|                        | Choose a class                           |
|                        | Choose a quiz                 |
|                        | Click “Take test” button        |
|                        | After answering all the questions, press the "Finish" button and you will be directed to the page with your score, the questions you answered incorrectly and the answer key        |
| Cleanup                | Close the application                          |


## 8.13. TQ.03

| TC_ID                  | TQ.03                                          |
| -------------          | -------------                                  |
| Purpose                | Return home       |
| Requirements           |                                                |
| Priority               | Low |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be logged in to the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Go to main page                               |
|                        | Choose a class                           |
|                        | Choose a quiz                 |
|                        | Click “Return home” button and you will be redirected to home page        |
|                        | If you choose to take the quiz:        |
|                        | After answering all the questions, press the "Finish" button and you will be directed to the page with your score, the questions you answered incorrectly and the answer key. Then click “Return home” button and you will be redirected to home page        |
| Cleanup                | Close the application                          |


## 8.14. TQ.04

| TC_ID                  | TQ.04                                          |
| -------------          | -------------                                  |
| Purpose                | Retake a quiz you've already solved       |
| Requirements           |                                                |
| Priority               | Low |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be logged in to the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Go to main page                               |
|                        | Choose a class                           |
|                        | Choose a quiz                 |
|                        | Click “Take test” button       |
|                        | Click “finish” button       |
|                        | Go to my profile page        |
|                        | Be aware that whichever quiz you get the higher score from is valid.       |
| Cleanup                | Close the application                          |


## 8.15. VQR.01

| TC_ID                  | VQR.01                                          |
| -------------          | -------------                                  |
| Purpose                | Viewing the quiz results       |
| Requirements           |                                                |
| Priority               | Low |
| Estimated Time Needed  | 1-2 sec                                        |
| Dependency             | The user must be logged in to the system                                             
| Setup                  | User should have an internet connection        |
| Procedure              | Go to main page                               |
|                        | Click on the user icon at the top right of the screen                          |
|                        | Click “My Profile”               |
|                        | Access the page where you can see in detail the scores you have received from the tests you have solved so far.      |
| Cleanup                | Close the application                          |

## 8.16. WE.01

| TC_ID                  | WE.01                                          |
|------------------------|-----------------------------------------------|
| Purpose                | Ensure the simulation accurately demonstrates the physics of work and energy conversion. |
| Requirements           | Accurate physics engine, interactive simulations, user feedback mechanisms. |
| Priority               | High                                          |
| Estimated Time Needed  | 10-15 minutes                                 |
| Dependency             | Functioning VR equipment, stable software build. |
| Setup                  | Ensure the VR environment is ready and the Work and Energy module is accessible. |
| Procedure              | Start the Work and Energy simulation module.  |
|                        | Perform a predefined set of actions that demonstrate work-energy principles. |
|                        | Interact with the simulation objects to apply forces and create motion. |
|                        | Observe the energy conversion and ensure it reflects realistic physics. |
| Cleanup                | Reset the simulation for the next user or testing session. |

## 8.17. WE.02

| TC_ID                  | WE.02                                          |
|------------------------|-----------------------------------------------|
| Purpose                | Evaluate user engagement and interaction with the simulation. |
| Requirements           | Intuitive interface, clear instructions, responsive controls. |
| Priority               | High                                          |
| Estimated Time Needed  | 15-20 minutes                                 |
| Dependency             | Intact VR controllers, calibrated sensors.    |
| Setup                  | Calibration of VR controllers and sensors before starting the simulation. |
| Procedure              | Engage with various objects and tools within the simulation to perform work. |
|                        | Apply different amounts of force and measure the work done using the simulation's tools. |
|                        | Complete the experiment and review the summary or feedback provided by the simulation. |
| Cleanup                | Clear the session data and prepare for the next set of interactions. |

## 8.18. WE.03

| TC_ID                  | WE.03                                          |
|------------------------|-----------------------------------------------|
| Purpose                | Verify the simulation's response to erroneous user inputs. |
| Requirements           | Robust error handling, user guidance for correct physics interactions. |
| Priority               | High                                          |
| Estimated Time Needed  | 5-10 minutes                                  |
| Dependency             | Simulation must have built-in error detection and messaging systems. |
| Setup                  | Start with a scenario that is likely to induce user error. |
| Procedure              | Attempt actions that go against the principles of work and energy, like pushing an object in a direction that it should not move. |
|                        | Observe the feedback from the simulation and ensure it guides the user to correct the error. |
| Cleanup                | Document the type of errors and feedback received for later analysis. |

## 8.19. EC.01

| TC_ID                  | EC.01                                          |
|------------------------|-----------------------------------------------|
| Purpose                | Test the functionality of creating an electric circuit within the VR simulation. |
| Requirements           | Accurate simulation of electrical components and their interactions. |
| Priority               | High                                          |
| Estimated Time Needed  | 15-20 minutes                                  |
| Dependency             | Correctly functioning simulation software, calibrated VR equipment. |
| Setup                  | Initialize the simulation with all necessary electrical components available. |
| Procedure              | Use VR controllers to place components on a virtual breadboard.|
|              | Connect components to form a circuit that would theoretically conduct electricity.|
|              | Activate the circuit and check for the expected outcome (e.g., a light bulb lighting up).|
| Cleanup                | Document the type of errors and feedback received for later analysis. |

## 8.20. EC.02

| TC_ID                  | EC.02                                          |
|------------------------|-----------------------------------------------|
| Purpose                | Confirm that the simulation provides the correct error messages when circuits are built incorrectly. |
| Requirements           | Error detection algorithms, informative user feedback. |
| Priority               | High                                          |
| Estimated Time Needed  | 10 minutes                                  |
| Dependency             | Variety of electrical components with pre-programmed error states. |
| Setup                  | Start with an incomplete or incorrectly set up circuit scenario. |
| Procedure              | Incorrectly connect components within the simulation.|
|              | Attempt to activate the circuit and observe any error messages or alerts that are triggered.|
| Cleanup                | Record the error states and messages for quality assurance purposes. |

## 8.21. SS.01

| TC_ID                  | SS.01                                          |
|------------------------|-----------------------------------------------|
| Purpose                | Ensure the simulation provides an accurate representation of spatial relationships in the solar system. |
| Requirements           | High-fidelity graphics, precise scaling, accurate celestial mechanics. |
| Priority               | High                                          |
| Estimated Time Needed  | 30 minutes                                  |
| Dependency             | Advanced graphics processing capability, realistic solar system model. |
| Setup                  | Launch the solar system simulation, focusing on Earth and Moon. |
| Procedure              | Navigate the spacecraft from Earth towards the Moon.|
|              | Observe and record the distance and size relationship between the two celestial bodies.|
|              | Successfully land on the Moon's surface and conclude the navigation exercise.|
| Cleanup                | Return to the main menu or shut down the simulation. |

## 8.22. SS.02

| TC_ID                  | SS.02                                          |
|------------------------|-----------------------------------------------|
| Purpose                | Examine the simulation's handling of incorrect navigation inputs and its ability to guide users accordingly. |
| Requirements           | User guidance system, error prevention mechanisms, instructional feedback. |
| Priority               | High                                          |
| Estimated Time Needed  | 20 minutes                                  |
| Dependency             | Pre-programmed navigational scenarios with potential user errors.|
| Setup                  | Prepare a scenario with common navigational mistakes. |
| Procedure              | Enter incorrect commands for spacecraft navigation.|
|              | Assess the simulation's response and the guidance provided for correction.|
| Cleanup                | Document the user experience when errors are made for future improvements.|

