Our Server side, will be written in Java. Most instructions here, will stay the same for any type of Java server, such as the Apache Tomcat, and not just for the GAE[Google app engine].
All the communication between the client side and the server side will be done with servlets.
As always, there is a better tutorial, which can be found [here](http://www.vogella.com/articles/EclipseWTP/article.html)

## The class <code>HttpServlet</code>
A servlet is any class extending <code>HttpServlet</code>. It has two major functions to overload:
* <code>doGet(HttpServletRequest request, HttpServletResponse response) </code>
Handles a request from the client
* <code>doPost(HttpServletRequest request, HttpServletResponse response) </code>
Handles data from the client

## Creating a new servlet
In your project, right click the project, New->Other and search for Servlet.
The sources should be located somewhere under the src directory.
The package is whatever you want it to be.

The servlet will be created in the chosen location, under the src (sources) directory.

Note: if you cannot add a servlet (i.e. there is no such option), download (inside the eclipse!) from updates for eclipse (in http://download.eclipse.org/releases/kepler) everything in "Web, XML, Java EE Development and OSGi Enterprise Development".

## Calling the servlet
We will discuss how to call a servlet later in this course. Some information regarding that subject can be found [here](https://github.com/jce-il/se-class/wiki/Setting-your-server-definitions#calling-a-servlet)
## Programming the servlet
Note that the servlet, as a Java class, can call any other class in the normal ways.
The servlet's <code>doGet</code> method will be called when requested by the client, for example by just calling the servlet's services by name (see [calling the servlet](Server side#Calling the servlet)).
The servlet's <code>doPost</code> method will be called on post by the client (for example, when defining a post method for a form).

### HttpServletRequest request
The <code>HttpServletRequest request</code> will contain the input for the servlet (we will talk about that later on)
### HttpServletResponse response
The <code>HttpServletResponse response</code> will give the serlvet the ability to send data to the client.
This is done in 3 simple steps:
* Define the type of data to send, for example <code>response.setContentType("text/plain");</code> or <code>response.setContentType("text/html");</code>
* Get a PrintWriter compononet, used to write the data: <code>PrintWriter printWriter  = response.getWriter();</code>
* Write the data <code>printWriter.write("\<h1>Hello world!\</h1>");