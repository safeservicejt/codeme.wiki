// Create a json

$data=Response::json(array(

'title'=>'Title site',

'keyword'=>'key1,key2'

));

//Create a download

Route::get('download/a.txt',function(){

Response::download('a.txt'); 

});