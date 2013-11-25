## Calling servlets Put with forms
Every form has two attributes that you can use:
### action
The action attribute will be the **url mapping** to the servlet you want to call.
### method
Method will be the method you want to call, either get or post. Default value is post.

## Getting Data from Form
Quick reminder and some definitions:
* The servlet doGet and doPost both has a parameter called <code>HttpServletRequest request</code>
* Every input field in the form has an attribute called name

So reading the field named "password" from the HTML will be done by calling the method <code>request.getParameter("password");</code>

## Sessions
HttpSession is a class used to store data for a temporary amount of time, between a constant client side and the server side.
For example, a Session is a nice way to store who is the current username, between two pages.
### Enabling sessions
In order to use Sessions, go to appengine-web.xml and add the line </code>

    \<sessions-enabled\>true\</sessions-enabled\>
</code>

### Using sessions
Every value in the session should have a key.
To store a value use <code>session.setAttribute("somefield", "somevalue");</code>

To get a value use <code>session.getAttribute("somefield");</code>

## Data in the URL
Passing data in the URL is done like so:
A question mark marks where the data starts.
Each parameters is passed with <name>=value
& is used between parameters.
For example this page is https://github.com/jce-il/se-class/wiki/_new**?wiki[name]=Servlets%20continued** (the square brackets are allowed on php sites).

Reading those parameters is done by using the <code>request.getParameter("parameterName");</code> function.
