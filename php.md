```php
<?php
echo '" "';
echo "</br>";

echo "' '";
echo "</br>";

echo 2 ;

echo "</br>";

echo 1.2;

$a = 2 ;
$b = 1.2;

echo $b*$a;
echo "</br>";
echo $b+$a;
echo "</br>";
echo $b-$a;
echo "</br>";
echo $b/$a;
echo "</br>";

if($b>$a){
    echo "prawdą jest że $b większy od $a";
}elseif($a==$b){
    echo "prawdą jest że $b równy jest $a";
}else{
    echo "prawdą nie jest że $b większy od $a oraz prawdą nie jest że $b równy jest $a";
}

echo "</br>";
echo "</br>";
echo "</br>";

echo "Tablica standardowa po indeksach od 0";
$tab = [1,2,3,4,5,6,"xD"];
echo $tab[6];

$tab_assoc =[
    "key" => "value",
    "key2" => "value2"
];
echo "</br>";
echo "Tablica Asosjacyjna: <br>";
echo $tab_assoc["key"];

echo "</br><hr></br>";

echo "<pre>";
print_r($tab);
print_r($tab_assoc);
echo "/<pre>";

?>

```
