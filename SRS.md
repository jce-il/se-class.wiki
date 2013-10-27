_SRS_ stands for Software Requirements Specification.
The SRS should include a few parts as defined below.
Once the SRS is approved, it is a type of a signed document between the client (who orders a project) and the programming team.

Usually, the SRS is made out of hundreds or even thousands of pages. For this exercise, the SRS including the use cases together should consist of about 10 pages.

Note that you need at least 2 use cases.

## SRS product
The product of the SRS is either a bunch of wiki pages, or a doc.
A template for the SRS document can be found [here](https://github.com/jce-il/se-class/blob/master/project/se14a-proj03-srs.docx) (if windows refuses to open it, download it yourself form the [project folder](https://github.com/jce-il/se-class/blob/master/project) of this repository)

## General requirements
In addition to the requirements given at previous stages, there are some general requirements from your project:
* The final product should be user friendly.
* The product should be able to handle all rational user actions, including incorrect input, mistakes and so on.
* The product should have at least two logical sides: a client side and a server side. both cannot be trivial.
* The product must be easily installed on an available platform (in most cases, PC).
* Unless you got permission, your code must be open source.
* The SRS should consider the MVP (minimum viable product), and not go behind the scopes of the first iteration.
Address those requirements inside the SRS.

## SRS requirements
The SRS should address the following issues:
* Product description, with remarks about the scope of the project.
* Requirements from the product, explained as user stories (which will later on be uploaded as GitHub issues).
* General requirements (as described above) and non-functional requirements (hardware, special software, etc.)
* Description of the functionality of the system, from user input to server actions:
 * Users possible actions
 * Client side functionality (initiated by the user, by the server, or periodically)
 * Server side functionality (initiated by the client side)
 * Other components and functionality (external APIs, DBs, etc.)
Note that some functionality requires a lot of logic in both the client side and the server side (for example, transferring data back and forth). This kind of functionality should be described in the Use cases section.
* Some pictures of your [[prototype]], with explanations (This is usually done by designers, where they determine how the product will look like).
* Unresolved or problematic requirements, left for the next iterations.

## Use Cases
Use cases describe a single process or task done by your product.
In this case, describe the process by:
* Describe all the actors involved in a table(client, server, users, etc.)
* Describe the various identified processes in a UML use case diagram.
* Detail 2 uses cases in a "formal" way (as we learned)