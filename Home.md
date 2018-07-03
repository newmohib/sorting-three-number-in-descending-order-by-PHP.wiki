Welcome to the sorting three number in descending order by PHP wiki!
<code>
<?php

$a=(int)10;
$b=(int)20;
$c=(int)30;

if($a<$b){
  	$temp=$a;
	$a=$b;
	$b=$temp;
}
if($a<$c){
   $temp=$a;
   $a=$c;
   $c=$temp;
}
if($b<$c){
   $temp=$b;
   $b=$c;
   $c=$temp;
}

echo "the number is desinding order<br> $a." , ".$b." , ".$c";

?>

</code>