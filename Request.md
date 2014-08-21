//Get a request POST/GET

$username=Request::get('username');

//Check a request is valid or not. Return true/false.

$phone=Request::has('phone');

//Get all request submited to a page. It is array()

$all=Request::all();

//Get only one or some request you wanna

$need=Request::only('username'); 

//Or array

$needs=Request::only(array('username','password','email')); 

//Except 1 or some request you not wanna

$except=Request::except(array('userid','phone'));

