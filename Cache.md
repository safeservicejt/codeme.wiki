//Use for save string data into file with a keyname

Cache::saveKey('key_name_here',$dataToSave);

//Load cache with a key name, return 'false' if key name not found

$data=Cache::loadKey('key_name_here',10);// 10 = seconds time to expires of key name | You can set -1 to unlimit time expires