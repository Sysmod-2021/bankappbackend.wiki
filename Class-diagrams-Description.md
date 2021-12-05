
# Back-end Class Diagram Description

![backend-classes](https://user-images.githubusercontent.com/6259054/142269088-c0e334f6-784f-4c60-9847-a32f9ead4b76.png)

* relationship
    


* "referential bidirectional integrity"

* inheritance

   In the below example the class diagram describes the classes from the Product warehouse exercise. The ProductWarehouseWithHistory class inherits the 
   ProductWarehouse class, which, in turn, inherits the Warehouse class. ChangeHistory is a separate class connected to the ProductWarehouse. 
   ProductWarehouseWithHistory knows about the ChangeHistory but the ChangeHistory does not know about the ProductWarehouseWithHistory.

* cardinality of relationships