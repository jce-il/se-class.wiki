SDS stands for Software Design Specification.
The SDS document is  used to define the content that later on will be implemented. The specification itself should be a set of wiki pages. These wiki pages will be used to both have a dynamic document, which can be easily modified by all the members of the team, and letting outsiders evaluate your work so far.
Two teams will need to present their SDS in class, but and teams should fill a review report (like for the SDS) when they get a grade on their SDS.

## General instructions
After finishing the SDS, you should be convinced that:
* You understand the project ideas, what the requirements are, and what will be considered a good result.
* You have a solid ideas on how to build it:
  * You know the environment and languages that will be used to implement it.
  * You can describe the general modules that will be used for the project.
* You have the required resources to build the project (you do!)

## Document structure (if too long, each section should be in a different page)

Diagrams should be in a semi UML form (see [[Week4 resources]])

### Introduction
The introduction should describe the content of the SDS, give links to all the included and related pages, and describe the goals of the design (for example: preparation for implementation, efficiency check up, etc...)
The introduction should describe, in a few sentences, the main modules in the design, and how they meet the project's goal and handle the project's main risks.

### Deployment diagrams
Supply at list one diagram, that describes what is the main layers/modules used in your solution.
**TODO: maybe an example**

### CRC diagrams
You should include an initial design for the main classes of your **code business logic**
Supply at least 3 CRCs, and explain the responsibility and connections between those classes.
You don't need to get into the fields and arguments level, but you do need to talk about the functionality of each class (which implies that the interface of the class should be described as well)
Since most classes can be found on the server side, at least one class needs to have some none trivial logic.

### Class/Sequence diagrams
Supply at least 2 UML diagrams (**class or sequence**) that show the modules and actions used in sequences in your project (for example, from the user filling out a form to the user getting the result).

### Persistence diagrams
Describe which data your project will save.
Supply a list of files, or database tables, that you will need to have in order for your project to work.

### Other parts
#### Non-functional requirements
Describe in a few sentences how your design take consider those requirements/constraints.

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