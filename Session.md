//Get a session

$userid=Session::get('userid');

//Get value of a session array

$userid=Session::get('user.userid');

//Create a session

Session::make('username','admin');

//Remove a session

Session::forget('username');

//Or

Session::remove('username');

//Push value into a session array()

Session::push('user.userid','12434');

//It will add field userid with value is 12434 into Session array 'user'