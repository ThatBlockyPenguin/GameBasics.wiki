GameBasics adds three classes for holding values of more than one object. These are the Tuple, the Triple, and the Quadruple. If you want to store two integers, lets say `x` and `y`, you could create a Tuple to store them like so:
```
int x = 4;
int y = 2;
Tuple<Integer, Integer> position = Tuple.of(x, y);
```

Another common use is a method that returns more than one output.
```
@Override
public void create() {
	Triple<String, String, Integer> t = getTuple();
	Gdx.app.log("Triple Example", t.getT1());      // [Triple Example] You can have
	Gdx.app.log("Triple Example", t.getT2());      // [Triple Example] different types too!
	Gdx.app.log("Triple Example", t.getT3() + ""); // [Triple Example] 101
}

public Triple<String, String, Integer> getTuple() {
	return Triple.of("You can have", "different types too!", 101);
}
```