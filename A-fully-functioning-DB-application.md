## Introduction

The purpose of this example is to provide a simple but fully functioning customer management application. The **systems requirements** of our system are the following:  

A generic application user must be able:  

* To browse customers list
* To select a customer from the list for showing, editing its data or, eventually, delete its record from the DB
* To add a new customer record to the DB


So, we decided to implement two user scenario, or better two web pages, for covering  all previous system requirements:
* First for providing the browsing and a customer selection
* Then for providing for showing, editing the data record of a previously selected customer, to delete it, or to add a new one.

We implement those two scenarios by using two Web MVC Assemblies: `CustomersManager` for browsing customers and `CustomerRecord` for customer data manipulation.

