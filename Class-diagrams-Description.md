
# Back-end Class Diagram Description

![backend-classes](https://user-images.githubusercontent.com/6259054/142269088-c0e334f6-784f-4c60-9847-a32f9ead4b76.png)

The following describes the concept used in the class diagram

* relationship
    

* "referential bidirectional integrity"

* Inheritance

   In the above class, the diagram describes the classes for the bank app project. The Administrator and the customer class inherits the 
   User class. Other classes like Account are a separate class connected to user Class. The Administrator and the customer class acquires the 
   properties of the User class and can use them in their class.

* cardinality of relationships

   In the class diagram, one transaction may include multiple Trace and one User may include multiple trace, while one user may have one account, This 
   is denoted using the notation 1...1.