//Send post to a url

$post=array(

'user'=>'test',
'pass'=>'demo'

);

Http::sendPostTo('http://localhost/api.php',$post,'./cookie.txt','yes');// 'yes' is enable CURLOPT_FOLLOWLOCATION

//Send get to a url

$data=Http::getDataUrl('http://pastebin.com/rgert44');

//Copy data from url then save into a file

Http::copyDataUrl('http://pastebin.com/rgert44','./test.txt');

