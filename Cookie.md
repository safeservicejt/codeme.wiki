//Get a cookie

$username=Cookie::get('username');

//Create a cookie expires is 1 day

Cookie::make('username','admin',time()+86400);