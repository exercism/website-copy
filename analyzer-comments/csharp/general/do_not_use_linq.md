# do not use LINQ

As the instructions mention, the point of this exercise is to build this functionality yourself, without the built-in LINQ methods. Your solution uses: `%{methods}`.

Try replacing them with your own code. You'll find there is no magic behind LINQ: a `foreach` loop gets you most of the way, and [`yield return`][iterators] lets your methods return their results lazily, one item at a time, just like LINQ does.

Once your own version works, it can be fun to compare it with [how LINQ itself is implemented][linq-source].

[iterators]: https://learn.microsoft.com/en-us/dotnet/csharp/iterators
[linq-source]: https://github.com/dotnet/runtime/tree/main/src/libraries/System.Linq/src/System/Linq
