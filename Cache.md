//Use inside Route. Also, it can be use inside controller

Route::get('test-cache',function(){

//Default expires is 1 min

Cache:enable();

View::make('viewname');

});

Route::get('test-cache2',function(){

//Change expires to 15 seconds

Cache:enable(15); 

View::make('viewname');

});