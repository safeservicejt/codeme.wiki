Codeme Php Framework Docs:
----------------------------------------------------------------

- Route:

//Use anonymous function
Route::get('', function () {
echo 'Welcome to Codeme';
});

Route::get('page', function () {
echo 'Welcome to Codeme';
});

//Call to a Controller 
Route::get('', 'controllername');

Route::get('example1', 'examplecontroller');

//Call to a function of Controller 

Route::get('', 'controllername@page');

Route::get('example2', 'controllername@product');