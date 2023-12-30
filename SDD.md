    Ali Benna Ağaç, Emre Gülkanat, Burhan Yiğit Özok, Enes Yağız Yılmaz
    Department of Computer Engineering, Çankaya University
    December 25, 2023, version 0.1

# Table of Contents
***
1. Introduction	

1.1. Purpose	

1.2. Definitions	

2. System Overview	

3. System Design	

3.1. Architectural Design	

3.2. Decomposition Description	
	
4. System Modeling	

4.1. Take Quizzes and Tests	

4.2. Course Video Learning	

4.3. Purchasing Course	

4.4. Update Profile	

4.5. VR System Interaction	

5. Interface Design	

5.1. Web Application

5.1.1. Sign Up Page

5.1.2. Login Page

5.1.3. Dashboard

5.1.4. Test Page

5.1.5. VR Simulation Video Page	

5.2. Mobile Application

5.2.1 Login and Sign Up Pages

5.2.2 Courses Page

5.2.3 Tests and Videos Pages	

# 1. Introduction

***
The VR Enhanced Science Learning Platform is designed to provide an immersive and flexible learning experience for students in the fields of science, physics, and mathematics. The platform encompasses virtual science laboratories, spatial physics, mathematics modules, skill development simulations, and support for special education. This document outlines the software design of the platform, focusing on its architecture, key components, and interactions.

## 1.1 Purpose

The purpose of the VR Enhanced Science Learning Platform is to revolutionize and elevate the educational experience for students in the fields of science, physics, and mathematics. This platform aims to transcend traditional learning methods by introducing immersive and flexible learning opportunities that go beyond the confines of conventional classrooms.
The overarching goal is to create a dynamic and engaging educational environment that fosters curiosity, exploration, and mastery of scientific concepts. By harnessing the power of virtual reality (VR) technology, the platform offers students the chance to step into virtual science laboratories, explore spatial physics, delve into specialized mathematics modules, and engage in skill development simulations.
The VR Enhanced Science Learning Platform aspires to be a comprehensive educational tool that accommodates diverse learning styles and needs. It goes beyond the conventional boundaries of educational technology by incorporating features tailored to support special education requirements. The platform is designed to be inclusive, ensuring that all students, regardless of their learning profiles, can access and benefit from the educational content.
This Software Design Description (SDD) document serves as a blueprint for the platform's software architecture, delineating key components and their interactions. By documenting the intricacies of the software design, this document aims to guide developers, stakeholders, and educators in understanding the underlying structure that enables the platform's immersive and flexible learning experiences. Through this meticulous design, the VR Enhanced Science Learning Platform endeavors to inspire a new era of interactive and transformative education, empowering students to grasp complex scientific principles with enthusiasm and confidence.

## 1.2 Definitions

**VR Enhanced Science Learning Platform :** The comprehensive educational system designed to offer immersive and flexible learning experiences for students in science, physics, and mathematics.

**Immersive Learning:** An educational approach that creates a deeply engaging and realistic learning environment, often leveraging virtual reality (VR) technology for a heightened experience.

**Virtual Science Laboratories:** Simulated environments within the VR platform that replicate real-world science laboratories, allowing students to conduct experiments and explore scientific concepts.

**Spatial Physics Modules:** Educational modules that utilize VR technology to demonstrate and teach principles related to spatial physics, enhancing students' understanding of spatial relationships.

**Mathematics Modules:** Specialized sections of the platform focusing on mathematical concepts and problem-solving, providing interactive and visual learning experiences for students.

**Skill Development Simulations:** Virtual scenarios designed to enhance practical skills related to science, physics, and mathematics, allowing students to apply theoretical knowledge in simulated real-world situations.

**Special Education Support:** Features and accommodations within the platform catering to diverse learning needs, ensuring accessibility and adaptability for students with special educational requirements.

**Architecture:** The high-level structure of the software, encompassing the arrangement and interaction of key components within the VR Enhanced Science Learning Platform.

**Key Components:** Fundamental elements and modules that constitute the VR Enhanced Science Learning Platform, including the VR Simulation Engine, Quiz and Test Module, Skill Development Simulations, and more.

**Frontend:** The user interface and presentation layer of the VR Enhanced Science Learning Platform, responsible for displaying content and facilitating interactions for users.

**Backend:** The server-side logic and data processing components of the VR platform, managing data storage, business logic, and interactions with databases and external systems.

**Mobile App:** The application designed for mobile devices, providing users with on-the-go access to educational content, quizzes, tests, and other features of the VR Enhanced Science Learning Platform.

**Server:** The central computing system that hosts and delivers the VR Enhanced Science Learning Platform, managing requests, processing data, and ensuring the overall functionality and connectivity of the system.





# 2. System Overview
Virtual Science Laboratories: The platform includes realistic virtual science laboratories, providing students with the opportunity to conduct experiments in a simulated environment. This feature enhances hands-on learning and practical application of scientific principles.

Spatial Physics and Mathematics Modules: Dedicated modules focus on spatial physics and specialized mathematics topics. These modules leverage VR technology to illustrate complex concepts through interactive simulations, fostering a deeper understanding of the subject matter.

Skill Development Simulations: Interactive simulations go beyond theoretical knowledge, allowing students to apply learned concepts in simulated real-world scenarios. This feature enhances practical skills and reinforces theoretical understanding.

Special Education Support: The platform is designed to accommodate diverse learning needs, offering features and accommodations to ensure accessibility and adaptability for students with special educational requirements.

2. Integration with VR, Web, and Mobile:

VR Simulations Interface: Users can immerse themselves in virtual science laboratories and spatial physics modules through VR headsets, providing a highly engaging and realistic learning experience.

Web Application Interface: The web interface facilitates access to quizzes, tests, videos, and other learning materials. It offers a user-friendly experience for users who prefer a traditional browser-based interaction.

Mobile Application Interface: The mobile app extends the platform's accessibility, allowing users to engage in learning activities on-the-go. Students can access educational content, quizzes, and skill development simulations using their mobile devices.

3. Architecture and Data Flow:

Three-Tier Architecture: The system follows a three-tier architecture, comprising the Presentation Layer (frontend), Application Layer (backend), and Data Layer (database and external systems).

Data Flow: Information seamlessly flows between the VR simulations, web application, and mobile interfaces. The data flow encompasses user interactions, quiz results, skill development progress, and other relevant information.

4. Security and Performance:

Security Considerations: Stringent security measures are implemented to protect user data, ensure system integrity, and guard against potential threats. This includes encryption, authentication, and authorization protocols.

Performance Optimization: The platform is optimized for performance, aiming for seamless VR experiences, efficient content streaming, and responsive interactions across all interfaces. Regular performance testing ensures scalability and responsiveness.

# 3. System Design
The VR Enhanced Science Learning Platform adopts a three-tier architecture to facilitate a modular and scalable system. The architecture comprises the Presentation Layer (Frontend), Application Layer (Backend), and Data Layer

## 3.1 Architectural Design
The VR Enhanced Science Learning Platform is architecturally structured with a three-tier model, encompassing the Presentation Layer (Frontend), Application Layer (Backend), and Data Layer. In the Frontend, the VR Simulations Interface renders immersive virtual science laboratories and spatial physics modules, while the Web Application Interface provides access to quizzes, tests, and other learning materials. The Mobile Application Interface facilitates on-the-go learning. The Backend includes key components such as the VR Simulation Engine, Quiz and Test Module, Skill Development Simulations, Special Education Support Module, and Integration Controller. Data storage and management occur in the User Profile Database, Learning Data Database, External Content Database, and VR Simulation Content Repository within the Data Layer. Components interact seamlessly: the VR Simulation Engine interfaces with the VR Simulation Content Repository, the Quiz and Test Module stores data in the Learning Data Database, and the Integration Controller ensures smooth data flow between frontend and backend components. Security measures include robust user authentication, data encryption, and regular security audits, while performance considerations involve optimizing VR simulations, bandwidth efficiency, and load testing for scalability. The design intricacies lay the groundwork for a comprehensive and dynamic educational platform.

## 3.2 Decomposition Description
The decomposition of the VR Enhanced Science Learning Platform involves breaking down the system into its constituent parts, modules, and functionalities. This description outlines the decomposition of key components within the platform to provide a clear understanding of its internal structure.
Frontend (Presentation Layer):
> VR Simulations Interface:
* Description: Renders immersive virtual science laboratories and spatial physics modules.
* Functionality: Utilizes VR hardware for realistic simulations.
* Interaction: Communicates with the VR Simulation Engine for data retrieval.
> Web Application Interface:
* Description: Provides access to quizzes, tests, videos, and learning materials through a web-based interface.
* Functionality: Manages user interactions, quiz delivery, and content presentation.
* Interaction: Communicates with the Integration Controller for content delivery.
> Mobile Application Interface:
* Description: Enables on-the-go learning and access to educational content through a mobile application
* Functionality: Facilitates user interactions, quiz delivery, and video content access.
* Interaction: Utilizes the Integration Controller for content retrieval.

Backend (Application Layer):
> VR Simulation Engine:
* Description: Manages the rendering and interaction of virtual science laboratories and spatial physics modules.
* Functionality: Utilizes VR hardware for immersive experiences.
* Interaction: Communicates with the VR Simulation Content Repository for simulation data.
> Quiz and Test Module
* Description: Manages the creation, delivery, and assessment of quizzes and tests.
* Functionality: Supports various question types, scoring mechanisms, and stores data in the Learning Data Database.
* Interaction: Communicates with the Learning Data Database for quiz data storage.
> Skill Development Simulations:
* Description: Provides interactive simulations for hands-on skill development.

* Functionality: Utilizes backend data for realistic scenarios and records user interactions.

* Interaction: Communicates with the Learning Data Database for progress tracking.
> Special Education Support Module:

* Description: Adapts content for diverse learning needs, integrating accessibility features.

* Functionality: Customizes learning paths, materials, and ensures an inclusive learning environment.

* Interaction: Communicates with the Learning Data Database for adaptive content storage.
> Integration Controller:
* Description: Orchestrates seamless data flow and communication between frontend and backend components.

* Functionality: Manages synchronization of data across platforms and facilitates content delivery.

* IFunctionality: Manages synchronization of data across platforms and facilitates content delivery.


Data Layer:
> User Profile Database
* Description: Stores user data, progress, and preferences.
* Functionality: Manages user profiles and preferences for personalized experiences.

> Learning Data Database:
* Description: Records quiz/test results, skill development progress, and learning achievements.
* Functionality: Stores data related to user interactions, assessments, and progress tracking.

> External Content Database:
* Description: Manages content for quizzes, tests, and skill development.
* Functionality: Stores educational content, ensuring availability for quizzes and simulations.

> VR Simulation Content Repository:
* Description: Stores assets and data required for VR simulations.
* Functionality: Ensures availability of simulation assets for the VR Simulation Engine.


# 4. System Modeling
## 4.1 Take Quizzes and Tests

Sequence Diagram :

![1](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/31e3777a-ad4c-4e65-aab4-3492faf024af)


Activity Diagram :

![2](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/132f73e9-916d-44a8-b1db-cbd1e2632b94)


## 4.2 Course Video Learning	


Sequence Diagram :

![3](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/1b67cdc1-98d8-4999-959b-b085674c6859)

Activity Diagram :

![4](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/c189aa51-5938-4213-b1a0-6dddc32b0869)


## 4.3 Purchasing Course	

Sequence Diagram :

![5](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/e71b1d75-2b0d-4216-b7b2-0e14849b2c98)

Activity Diagram :

![6](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/fc2f6e08-531b-4f18-a690-fb82615e3bf9)


## 4.4 Update Profile


Sequence Diagram :

![7](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/e6372474-7013-42c7-806d-d1103ae3cd60)


Activity Diagram :

![8](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/44b1c027-3db0-49c6-80b8-fd5dd8586211)


## 4.5 VR System Interaction


Sequence Diagram :

![9](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/ee2adef3-56b9-4685-b165-d1a8b83d2f01)


Activity Diagram :

![10](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/38bd3d67-8196-44f4-95df-b7a559243a27)



# 5. Interface Design
## 5.1 Web Application
### 5.1.1 Sign Up Page

![1](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/3d4166b5-74e5-4b6c-b68b-7c49c7fef203)


### 5.1.2 Login Page

![2](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/7141076f-4963-4e60-8ad1-eaf5ab2d79bd)



### 5.1.3 Dashboard

![3](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/e298f092-01ae-4675-9b02-33de7c806175)


### 5.1.4 Test Page

![4](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/2503ccf1-0e55-4593-9180-848f1805a4fb)


### 5.1.5 VR Simulation Video Page

![5](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/2f0fe7f5-73bd-4952-a1c8-73bf1f1d951a)


## 5.2 Mobile Application

### 5.2.1 Login and Sign Up Pages
![6](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/49bc0d56-7cb4-4153-9a07-b2ce362a2ca9)
![7](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/41b132b8-8c99-4712-b48a-dd50d3c1421d)

### 5.2.2 Courses Page
![8](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/81b749e7-f5e0-4840-ba88-2b754fa88a64)
![9](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/6df9a86c-afd7-4bae-a8fb-a0d0a63cb3f4)

### 5.2.3 Tests and Videos Pages
![10](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/b756109a-4e92-41d9-a23c-27316498cbda)
![11](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/ea7efae5-1d67-4a10-913a-4130fe94e0fd)

![12](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/c905a6c6-45f6-404a-b73e-d463f6d19ca1)
![13](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Simulating-Scientific-Experiments-Using-Virtual-Reality/assets/69851748/5034d867-ee1b-483d-bf34-67fc248e8cd6)


