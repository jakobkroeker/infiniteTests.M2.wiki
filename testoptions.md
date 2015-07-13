using options as method parameter is unfortunate:
```
foo = method(Options=>{
	 "bar"=>3});

foo (Ring) := Function => opts->(rng)->
(
    return(1);
)

    opts = new OptionTable from {
    
     "bar"  => random(1,2),
     "boo"  => random(1,2)
    };


foo(opts) -- error: boo unknown key or option
```
now imagine that you will add a new option parameter...