**1) Encoding**

```php
$build_fn = function($obj)
{
    $obj->enterArray()
        ->name("a")->value(1)
        ->name("b")->value(false)
    ->leaveArray();
}

$b1  = new Binson($build_fn);
$raw_bytes1 = $b1->serialize();

$arr = ['a'=>1, 'b'=>false];
$b2  = new Binson($arr);
$raw_bytes2 = $b2->serialize();

//experimental
$tpl = <<<'BINSON'
{
    "a": [1,2,false],
    "b": {"c":<cval>},
    "d": <dval>
}
BINSON;

$tpl_arg = ['cval'=>1, 'dval'=>"abcdef"];

$b3  = new Binson(new BinsonTemplate($tpl, $tpl_arg));
$raw_bytes3 = $b3->serialize();
```

**2) Decoding**

```php
$bytes = '\x42...\x43';
$a = 0;
$b = 0;
$parse_fn = function($obj) use (&$a, &$b)
{
    $obj->enterArray()
        ->name("a");
        $a = $obj->value();
        $obj->next;
        $b =$obj->value();
    $obj->leaveArray();
    return 'a:'.$a.' b:'.$b;
}

$b = new Binson($bytes);
$arr = $b->deserialize();
$res = $b->deserialize($parse_fn);  //deserializing logic is inside of closure 'parse_fn'

//experimental
$tpl_arg = $b->deserialize(new BinsonTemplate($tpl));
/// now $tpl_arg sould be:  ['cval'=>1, 'dval'=>"abcdef"];
```

**3) string representation**
```php
$bytes = '\x42...\x43';
$b = new Binson($bytes);

$str = $b->toString();
//or
echo $b;
```

**4) verification**
```php
$bytes = '\x42...\x43';

$is_valid1 = new Binson($call_seq)->verify();
$is_valid2 = new Binson($arr)->verify();
$is_valid3 = new Binson($bytes)->verify();
```
