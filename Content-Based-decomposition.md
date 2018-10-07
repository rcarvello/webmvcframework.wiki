## Introduction
You just learned how WebMVC let you decompose an application into subsystems.  
Unfortunately, decomposition by subsystems is not the only way to organize a complex web application into cooperating, easily programmable and, above all, reusable parts.
In the previous example, we showed how a web page for browsing products of an e-commerce application can have sections of content shared with other pages, such as navigation bar, status bar, and credit information.
So, in this case, furthermore to apply a decomposition by subsystems to logically organize our e-commerce application (subsystems such as the store, orders, users) we can think of decomposing its web pages in many small sections of content when we need to reuse them because shared across different pages.