Temporal functions include a time component when calculating the result of a function. To work with its previous values in addition to the current value of the argument, they contain a cache of the argument with a time stamp. Time quantization is performed in whole instance of the **CalculisMechanism** by calling the _Iterate()_ function:
```csharp
var items = new List<IValueItem>();
var i1 = new DataItem("i1", 3);

var calculis = new CalculisEngine(items);
var delay = calculis.Add("delay", "DELAY(i1;3)");

var timer = new Timer((state) => {
    Console.WriteLine($"i1: {++i1.Value}; Delay: {delay.Value}");
    calculis.Iterate();
}, null, 0, 1000);
```
For more information about the implementation and components of temporary functions, see [Developing new functions](https://github.com/ErgoSm/Calculis/wiki/new-functions)

## List of functions
- **DELAY(expression;N)** - returns the result of _expression_ n iterations ago.
- **LASTOF(expression;interval;[n])** - returns the last value of _expression_ in _n-_ time period specified with _interval_ (n=1 by default).
- **MININ(expression;N)** - returns the minimal value of _expression_ for the last _n_ iterations.
- **MAXIN(expression;N)** - returns the maximal value of _expression_ for the last _n_ iterations.
- **STDEV(expression;N)** - returns the standard deviation of _expression_ based on _n_ last values.
- **SMA(expression;N)** - returns the standard moving average of _expression_ based on _n_ last values.
- **WMA(expression;N)** - returns the weighted moving average of _expression_ based on _n_ last values.
- **EMA(expression;N)** - returns the exponentially weighted moving average of _expression_ based on _n_ last values.