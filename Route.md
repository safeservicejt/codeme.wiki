Route::get('','welcome');

Route::get('test',function(){

    echo 'Content of page';

});

//Use pattern

Route::pattern('id','\d+');

Route::get('example2/{id}','controller@functionname');

Route::get('example2','controller@functionname');

Route::pattern('all','.*?');

Route::get('{all}',function(){

    View::make('page_not_found');

});