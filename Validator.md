//Check valid it wil return bool (true/false)


$valid=Validator::make(array(

//username have min length is 5 & must is alpha (a-z A-Z)

'username'=>'required|min:5|alpha',

//Email have email format & max length is 100

'email'=>'required|email|max:100',

//Phone must is number & min length is 9

'phone'=>'required|number|min:9'

));

if($valid)

{

//do something

}


//Check valid of any string you wanna

$valid=Validator::check(array(

//username have min length is 5 & must is alpha (a-z A-Z)

Request::get('username')=>'required|min:5|alpha',

//Email have email format & max length is 100

Cookie::get('password')=>'required|email|max:100',

//Phone must is number & min length is 9

'testemail@gmail.com'=>'required|number|min:9'

));

if($valid)

{

//do something

}
