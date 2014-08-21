//Connect to database

Database::connect();

//Connect to another db

Database::connect('custom-name');

//Make a query

$query=Database::query("select * from table_name"); 

//Get numrows

$numRows=Database::num_rows($query);

//Fetch assoc

$dataRow=Database:fetch_assoc($query);

//Get insert id

$id=Database::insert_id();
