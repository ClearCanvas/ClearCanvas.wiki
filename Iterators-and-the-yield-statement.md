<!-- Name: KnowledgeBase/YieldAndCustomIterators -->
<!-- Version: 1 -->
<!-- Last-Modified: 2007/09/27 13:19:55 -->
<!-- Author: stewart -->
This is a good article.  We should try to use these tactics whenever possible/appropriate, instead of returning new lists/arrays from IEnumerable properties and methods.  Itâ€™s much more efficient.

http://msdn2.microsoft.com/vcsharp/bb264519.aspx

Hereâ€™s a simple example where we write out a sub-list of peopleâ€™s names who live in Toronto.

Consider:



    foreach(Person person in GetPeopleInToronto())
       Console.WriteLine(Person.FullName);
    
    Typically, we might do this:
    
    List<Person> _everybody;
    â€¦
    IEnumerable<Person> GetPeopleInToronto()
    {
           get { return _everybody.FindAll(delegate(Person person) { return person.City == â€œTorontoâ€; }); }
    }


Which returns a new List<Person> object.

Using custom iterators:



    List<Person> _everybody;
    â€¦
    IEnumerable<Person> GetPeopleInToronto()
    {
           get
           {
                  foreach(Person person in _everybody)
                  {
                         if (person.City == "Toronto")
                                yield return person;
                  }
           }
    }


This does not create a new List, but allows you to iterate over all the people in Toronto and write them to the screen.  Of course, there are cases when you *want* to return a new object containing the subset of values, but for most cases we can use iterators and save the memory.  Not to mention our code will be faster :)
