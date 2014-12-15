Route::get('','welcome');

Route::get('test',function(){

    echo 'Content of page';

});

//Use pattern

//You can write pattern direct in routename

Example: 

Route::get('admincp\/\w+\/(\d+)','admincp');

Or use Uri class to set permission of Uri

Route::get('admincp',function(){

//It will return a page not found if not match pattern in Uri::allow()

Uri::allow('admincp\/\w+\/(\d+)');


//Call to Controller 'admincp' if pattern right.

Controller::load('admincp');


});