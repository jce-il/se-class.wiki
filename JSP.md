JSP stands for Java Server Pages.

## JSP is a servlet
Basically, We could start writing a servlet, where the <code>doGet</code> method will just send the HTML we want line by line.
The JSP does that for us, and give us the ability to write a sort of HTML page, with Java tags, that let the server **Generate** the page for us.

## JSP structure
JSP is written in the same was as an HTML page. Note that it can also be just a part of the HTML page, and not the entire page.
Tags beginning and ending with <% ... %> will contain the Java code, for example <code><% System.out.print("testing..."); %></code>
Tags can also contain some JSP specific functions. Those will always look like this <%@ ... %>
For example, <code><%@ page import="java.util.List" %></code> used for importing other classes, or <code><%@ include file="header.jsp" %></code> used to include code from another JSP.

Note: remember to set your charset to UTF8 in the JSP as well (may appear twice, once for the server, and once more for the client)
<code>		 <%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
		<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" /></code>
## Calling JSP
Explanations about how to display JSPs can be found [here](https://github.com/jce-il/se-class/wiki/Setting-your-server-definitions#calling-a-servlet).
## Implementation: Having a navigation bar in every page with JSP
Define a JSP, that will include your navigation bar, say "navigation.jsp".
In each of your JSPs that should be presented, use <code><%@ include file="header.jsp" %></code> where you want the navigation to appear.
This will cause your navigation bar to appear fully in each page, yet be defined in one place.
You can do the same for:
* Header
* Footer
* Constant css files
* Constant javascript files.