In srping mvc most important file is pom.xml called project object model something. 

Difference between mvc and spring mvc is in normal mvc there is model view and controller but for each action/view there is different controller however, in spring mvc there is one frond controller which is a dispacter servlet. and from dispatcher servlet other controller are called using annotaion. 

The request to front controller goes to web.xml file. Here we give the description of dispatcherservlet controller, which is dispatcher servelet name and mapping.

pom.xml has all the dependencies.

Now there have to have a class/method that dispatcher will call when the request is sent which in this case is AddController. But how would it know it have to call that method. It is specified in xml file which is a config file for dispatcher servlet. It has a name like: {something}-servlet.xml  and here something is the name of the servlet which in this case is telusko. In this file we mention the package that dispatcher servlet should look for.

Now the dispatcher know which package to look but how it would it knw which method to look, so we have to add annotation @Controller in that method plus another annotaion called @RequestMapping with name of the request which in this case is @RequestMapping("/add") /add is the action name in the jsp file.


To make it work create the java file in src/main/java not src/main/resources idk why.

We need to create a request and response object like in servlet mvc to get parameter from the form. To pass the model we have to use ModelAndView object. In it we have to set the place where we want to send and give param what value we want to send. Once it is set in backend then in jsp page which is display.jsp we have to call that value as <%= request.getAttribute("result")%>