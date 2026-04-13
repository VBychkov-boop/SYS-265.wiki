### PHP And MySQL Integration and SQL Injection 


## PHP and MySQL 
* mysqli() is a class of functions that allows PHP to interact with the database.

* To open connection: 
 - new mysqli(server,user_name,password,database);

## PHP an MySQL Queries

* mysqli->query(query syntax) in function to send query

* e.g. mysqli->query(SELECT * from customers where zip=05401);


## PHP , MySQL and variables

* Many queries built with PHP scripts include user provided variables

* $zip=$_POST['zipcode'];

* e.g: mysqli->query(SELECT* from customers where cust+zip=zip$zip

* what happens if user provides something other than just a zipcode?

### SQL injection examples

* user posts 0401 as zicode:

 $zip=$_post[;zipcode;];
 mysqli->query(SELECT * from customers where cust_zip='$zip');

Would be: SELECT * from customers where cust_zip='05401';

What if user posts x' or 1=1;? 

It would comeback true and it would be:

SELECT* from customers where cust_zip='X' or 1=1

Returns ALL the records
