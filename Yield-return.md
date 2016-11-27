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