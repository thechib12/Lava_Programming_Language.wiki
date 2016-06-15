#Example Programs

Example program: *hello.magma*
```
  chamber hello {
      erupt (){
          explode("Hello 7 tectonic plates!");
      }
  }
  
  /^\ Prints a String to the console
```

Example program: *gcd.magma*
```
  chamber gcd {
      rock $count;
  
      rupture rock gcd (rock $a, rock $b){
          $count = 0;
          rock $result = 0;
          if ($a == $b) then {
              $result = $a;
          } else if ($a > $b) then {
              $result = gcd(($a-$b), $b);
          } else {
              $result = gcd(($b-$a), $a);
          }
          $count = $count + 1;
          return $result;
      }
  
  }
  

```

Example program: *gauss.magma*
```
  chamber gauss {
      erupt() {
          explode("Number? ");
          mine $x = implode();
          rock $x1 = x.toRock();
          rock $count = 0;
          rock $y     = 0;
          while ($count < $x1){
              $y = $y + $count;
              $count = $count + 1;
          }
          explode("Gauss: " + $y);
       }
  
  }

```

Example program: *max.magma*
```
  chamber max {
      erupt(){
          rock[] $array = [0,45,2,7,4];
          rock $x = max ($array);
          explode("Maximum: "  + $x);
      }
  
      rupture rock max (rock[] $a){
          rock $maximum = 0;
          rock $counter =0;
          while ($counter < $a.length()){
            if ($a[$counter] >= $maximum) then {
              $maximum = $a[$counter];
            }
            $counter = $counter + 1;
          }
          return $maximum;
      }
  }

```