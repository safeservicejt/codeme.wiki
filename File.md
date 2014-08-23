//Check exists

$valid=File::exists('./test.txt');

if($valid)

{

//do something

}

//Create a file with data

File::create('a.txt','Data write into file','w');// 'w' is create new file mode | 'a' is write continue

//Remove a file

File::remove('a.txt');

//Get mine content type

$mimeType=File::getcontenttype('a.jpg');

//Get extension of file

$ext=File::getextension('a.jpg');


//Move file to other path

File::move('a.jpg','uploads/a.jpg');

//Copy file to other path

File::copy('a.jpg','uploads/a.jpg');

//Rename 

File::rename('uploads/a.jpg','b.jpg');

//Get file name

$fileName=File::name('http://abc.com/a.jpg');




