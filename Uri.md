//Location: http://yousite.com/admincp/test/analytic

$class=Uri::getNext('text'); // Result: $class=analytic

if(Uri::has('test'))

{

//do something there if isset 'test'

}


if($matches=Uri::match('test\/(\w+)'))
{

//do something there if after 'test' is a word

$func=$matches[1]; // $func=analytic

}

if(Uri::pattern('test\/\d+'))
{

//do something there if after 'test' is number

}
