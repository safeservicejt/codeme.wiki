//Example use with route.Also, it can use inside controller

Route::get('view-1',function(){

View::make('view-name');

//Put data

$data=array(

'title'=>'TItle of page',
'hello'=>'Hello world'

);

View::make('view-name',$data);

});


