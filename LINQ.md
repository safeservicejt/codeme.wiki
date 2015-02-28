Select query:

$rows=LINQ::table('users')->select(array('username','password'))->where('uid','>','3')->get();

$rows=LINQ::table('users')->select(array('username','password'))->whereIn('uid',array(3,4))->get();

$rows=LINQ::table('users')->select(array('username','password'))->whereBetween('uid','14/08/1990|14/08/2014')->get();

$rows=LINQ::table('users')->select(array('username','password'))->whereNotBetween('uid','14/08/1990|14/08/2014')->get();

$rows=LINQ::table('users')->select(array('username','password'))->where('uid','>','3')->orWhere('uid','>','4')->get();

$rows=LINQ::table('users')->select(array('username','password'))->where('uid','>','3')->andWhere('uid','>','4')->get();

$rows=LINQ::table('users')->select(array('username','password'))->where('uid','>','3')->andWhere('uid','>','4')->orWhere('uid','>','4')->get();

$rows=LINQ::table('users')->select(array('username','password'))->whereNotIn('uid',array(3,4))->get();

$rows=LINQ::table('users')->with('categories','catid','catid')->with('pages','prodid','prodid')->get();

$rows=LINQ::table('users')->select(array('users.username as uname'))->with('categories','catid','catid')->with('pages','prodid','prodid')->get();

$rows=LINQ::table('users')->select(array('username','password'))->where('uid','>','3')->offset(1)->take(5)->get();

Update data

$rows=LINQ::table('users')->where('uid','>','3')->update(array(

'data'=>array(

'password'=>'minhtien'

)

));

Delete data

$rows=LINQ::table('users')->where('uid','>','3')->delete();

Insert data

LINQ::table('users')->insert(array(

'data'=>array(

'username'=>'15y5y5yh54y45',

'password'=>String:encrypt('ytyty')

)
));