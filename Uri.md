//Location: http://yousite.com/admincp/test/analytic

$class=Uri::getNext('text'); // Result: $class=analytic

if(Uri::has('test'))

{

//do something there

}


if($matches=Uri::match('test\/(\w+)'))
{

//do something there

$func=$matches[1]; // $func=analytic

}

if(Uri::pattern('test\/\d+'))
{

//do something there

}
