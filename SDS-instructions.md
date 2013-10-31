SDS stands for Software Design Specification.
The SDS document is  used to define the content that later on will be implemented. The specification itself should be a set of wiki pages. The wiki page will be used to both have a dynamic document, which can be easily modified by all the members of the team, and letting outsiders evaluate your work so far.
Two teams will need to present their SDS, and everyone will need to fill in a report when they get a grade on their SDS.

## General instructions
After finishing the SDS, you should be convinced that:
* You understand the project ideas, what the requirements are, and what will be considered a good result.
* You have a solid ideas on how to build it:
  * You know the environment and languages that will be used to implement it.
  * You can describe the general modules that will be used for the project.
* You have the required resources to build the project (you do.).

As stated above, after you finished with your SDS, you need to find a technical representative of your client (if you don't have a client, student from another team who volunteers will do)
The review should include:
* Where and when the meeting took place
* Who was in the meeting
* ...
**I don't imagine anyone who is not a real client who will do a good job in this... :(**

## Document structure (each section should be in a different page)
### Introduction
The introduction should describe the content of the SDS, give links to all the pages, and describe the goals of the design (for example: preperation for implementation, efficiency check up, etc...)
The introduction should describe, in a few sentences, the main modules in the design, and how they meet the project's goal and handle the project's main risks.

### Deployment diagrams
Supply at list 1 diagram, that describe what is the ...
**I think thats not needed. We are using GAE so they won't have to considered the deployment process... I think thats a good practice, using a deploy system when possible...**

### Class diagrams
Supply at least 3 CRC, and explain the responsibility and connections between those classes.
You don't need to get into the fields and arguments level, but you do need to talk about the functionality of each class (which implies that the interface of the class should be described as well)
Since most classes can be found on the server side, at least one class needs to have some none trivial logic.
### Sequence diagrams
Supply at least 2 UML diagrams that show the modules and action use in sequences in your project (for example, from the user filling out a form to the user getting the result).
### Persistence diagrams
Describe which data your project will save.
Supply a least of files, or database tables, that you will need to have in order for your project to work.
### Other requirements
#### Testings and documentation
Describe which features and properties of your project will be tested, and explain why that's enough.
For each feature and property tested, describe:
* Whether the test is a usability or integration test.
* What actions will be taken to test it?
* How frequently will it be tested?
* Who will be responsible for writing the test?
* Who will be responsible for performing the test?
* How will you monitor the test results?

Try to link the tests, as much as possible, to functionalities written in the SRS.

#### Risk management
Add a table of the development and project risks, with the following data:
* The risk
* How likely will the risk happen (Very likely to not likely at all)?
* How badly will it affect your project (Major affect to Minor affect)?
* What precautions you took to lower the chance of the risk from happening?
* What will you do if the risk will happen?
* How is your design minimizing that risk?**Is that necessary? design doesn't really handle risks other then "not knowing what im doing risk"**
Choose the worst risk, and describe how will you test your project in order to make sure that you can handle the chance. **I don't think they can describe the results at the moment**