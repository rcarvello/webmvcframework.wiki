## Introduction
In the next section a discussion about the organizational advantages deriving from the use of an MVC pattern to develop Web applications.



## Organizational benefits

In general, organizational benefits usually derive from a better organization of work through specialization and coordination. Specialization concerns the division of a work into smaller parts and their assignment to specialized workers.
This is a standard practice in modern software development methodologies where the work can proceed in parallel in relatively little increments assigned to software developers and testing activities can be pursued as soon as possible.
However, the specialization that comes from the division of work also requires coordination because what has been broken by specialization (subsystem decomposition) has to be reconducted to unity by coordination (system integration).

## SOC plus SOT plus SOR 

The advantages deriving from the division of work are evident also when we decide to use the MVC architectural pattern. 
The technologies used in each subsystem are homogeneous (e.g. HTML and Javascript for the View part, PHP for the Controller part and PHP / SQL for the Model part). The code reflects the separation of the professional skills necessary to deal with the various aspects of development as shown in the following table. The code is easier to design, implement, verify and maintain, and you can use pre-existing code where appropriate. The same information can be presented in several ways (e.g. textual/graphics) and on different devices. Note that the controller assumes the role of coordinator of view and model and this easy the system integration activity necessary to build a software system perceived as a unity.

Table  _Separation of skills and technologies for the development of Web MVC applications_.

![](https://github.com/notafrancescodavid/webmvcframework/blob/master/docs/Divisione%20del%20lavoro%20in%20MVC.PNG)