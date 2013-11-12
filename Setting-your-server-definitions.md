Almost all of your websites definitions can be found in the web.xml file under the war->WEB-INF directories.

The file is an [xml file](http://en.wikipedia.org/wiki/XML).
All of it's available tags can be found [here](https://developers.google.com/appengine/docs/java/config/webxml)

## Difference between war directory and the WEB-INF directory
The war directory, is your public directory. anything under this directory, except for the WEB-INF directory, can be accessed directly from your web-site, and will be found under your direct domain (i.e. the file "myImage.jpg" will be found in "http://client-id.appspot.com/myImage.jpg").
The WEB-INF directory can only be accessed by the server, and gives you the chance to add stuff that will be used on the **server's level**.

## Calling a servlet
### Defining the servlet
The servlet is defined under the <code><servlet></code> tag.
In order to define a new servlet (which is not a jsp)
<code>	\<servlet>

		\<servlet-name>greetServlet\</servlet-name>

		\<servlet-class>myPackage.server.GreetingServiceImpl\</servlet-class>

	\</servlet>
</code>
In order to define a new jsp (which is also a servlet, just easier to use)
<code>
	\<servlet>
		\<servlet-name>myJSP\</servlet-name>
		\<jsp-file>/WEB-INF/myJSP.jsp\</jsp-file>
	\</servlet>
</code>

### Calling the servlet
There are two ways of calling the servlet. By url mapping, and by directly asking for it's functions (we will discuss the later one, later in this course).
The servlet mapping is used with a url pattern, where the servlet will be called by calling these pattern 
<code>

	<servlet-mapping>
		<servlet-name>greetServlet</servlet-name>
		<url-pattern>/greet</url-pattern>
	</servlet-mapping>
	<servlet>
</code>
The above example will be called in http://client-id.appspot.come/greet
Note that the servlet name is the same as above.

## Welcome file
The welcome file is the one directly associated with your domain (i.e., the one that will be shown when http://client-id.appspot.com will be called)
To define the page, define the tags
<code>
	<!-- Default page to serve -->
	<welcome-file-list>
		<welcome-file>default.html</welcome-file>
	</welcome-file-list>
</code>
Note that this can be a servlet mapping, or whatever you want.
Defining more then one file will result with the server looking for the files one by one, until he finds one, and display that file.
