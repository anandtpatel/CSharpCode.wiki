# Yield return versus traditional loops

Let’s have a look at a different example. We’ll start with a traditional loop which returns a list:


    IEnumerable<int> GenerateWithoutYield()
    {
        var i = 0;
        var list = new List<int>();
        while (i<5)
            list.Add(++i);
        return list;
    }
 
    foreach(var number in GenerateWithoutYield()) 
        Console.WriteLine(number);

These are the steps that are executed:

1. GenerateWithoutYield is called.
2. The entire method gets executed and the list is constructed.
3. The foreach-construct loops over all the values in the list.
4. The net result is that we get numbers 1 to 5 printed in the console.


Now, let’s look at an example with the yield return statement:

    IEnumerable<int> GenerateWithYield()
    {
        var i = 0;
        while (i<5)
            yield return ++i;
    }
 
    foreach(var number in GenerateWithYield())
        Console.WriteLine(number);

