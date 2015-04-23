Welcome to the webtechGroup12-courseOutline wiki!
#department.php class reference 
Department class
 A class to interact with mysql. It holds all the sql php functions which interact with the database and server. It is designed to hold the necessary functions needed to manage the department section of the course repository.



#Methods


##Add_department($name,$description)
It inserts into the department a new department with attribute name and description. It returns the query.


##get_department($id)
It returns a row from department where department id is $id and returns the query.


##search_department($name)
This returns a query which retrieves the search department corresponding with the input in the search field. It returns false if the query is not successful.


##update_department($id,$name,$description)
This sets into the row of the corresponding id, a new  name and description. It also returns the query.


##get_all_department()
this retrieves all rows in the department table and returns the query.


##delete_department($id)
this removes from the department where department_id is $id. It returns the query.



