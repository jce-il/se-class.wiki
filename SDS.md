SDS stands for Software Design Specification.

The SDS document is  used to help designing what later will be implemented. The specification itself should be a set of wiki pages. These wiki pages will be used to both have a dynamic document, which can be easily modified by all the members of the team, and letting outsiders evaluate your work so far.
We will review the SDS of two teams in class, but all teams should get feedback from the course stuff and/or from your client. You will fill a review report (like the SRS one) right after you get remarks and a grade on the SDS.

## General instructions
After finishing the SDS, you should be convinced that:
* You understand the project ideas, what the requirements are, and what will be considered a good result.
* You have a solid ideas on how to build it:
  * You know the environment and languages that will be used to implement it.
  * You can describe the general modules that will be used for the project.
  * You are aware of dependencies with other systems and various constrains.
* You have the required resources to build the project (you do!)

## Document structure

Each section should be in a different page.

The main tools we will use for this stage are UML diagrams and CRC cards. While UML defines many kinds of diagrams. We will use only 3 of them: deployment, class and sequence (in addition to the use-case diagram already used in the SRS).
The diagrams should not be in strict UML form (see more at [Week 4 resources](Week4#other-resources-and-links)).
You can use an online diagramming tool (e.g. www.draw.io), export the diagrams and embed in your pages or even just link to them (e.g., in draw.io you can share through google drive). You can also use your own tool (ppt, paint, "fingers") and upload and link to the images.

### Introduction
The introduction should describe the content of the SDS, give links to all the included and related pages, and describe the goals of the design (for example: preparation for implementation, efficiency check up, etc...)
The introduction should describe, in a few sentences, the main modules in the design, and how they meet the project's goal and handle the project's main risks.

### Deployment diagrams
Supply at list one diagram, that describes what is the main layers/modules used in your solution.
What are the interfaces used between the various parts and also external systems in use. This diagram should be much more detailed than the one used at the idea stage of the project.

Working on this diagram/s will enable you to explore issues with installing and deploying your system (hint: most taken care by GAE), explore the dependencies inside your system and outside components/systems. 

### CRC cards
You should include an initial design (or just brainstorming) for the main classes of your **core business logic**.
Supply at least 3 CRCs, and explain the responsibility and connections between those classes.
You don't need to get into the fields and arguments level, but you do need to talk about the functionality of each class (which implies that the interface of the class should be described as well)
Since most classes can be found on the server side, at least one class needs to have some none trivial logic.

### Class and Sequence diagrams
Supply at least 2 class or sequence diagrams (at least one sequence) that show the modules and actions used in important sequences in your project (for example, from the user filling out a form to the user getting the result).
Class diagrams are an elaboration of the analysis you did with the CRC cards. Sequence diagrams can further help investigate the dynamics of your system (you can use it for various levels - system, modules or even at the method level).

### Persistence diagrams
Describe which data your project will save.
Supply a list of files, or database tables, that you will need to have in order for your project to work.

### Other parts
#### Non-functional requirements
Describe in a few sentences how your design consider those requirements/constraints.

#### Risk management
You need to elaborate the risk assessment for your project.
Add a page with a table containing the development and project risks, with the following data:
* The risk
* How likely will the risk happen (Very likely to not likely at all)?
* How badly will it affect your project (Major affect to Minor affect)?
* What precautions you took to lower the chance of the risk from happening?
* What will you do if the risk will happen?
* If relevant, How is your design minimizing that risk?
Choose the worst risk, and describe how will you test your project in order to make sure that you can handle the chance.

### SDS Review
As stated above, after you finished working on your SDS, you need to get a feedback. The feedback could be from the course stuff and/or from a technical representative of your client.
The review summary should include:
* Where and when the meeting/s took place
* Who was in the meeting
* a list of issues found
* a task list derived from the issues found