# Varaibles

### Naming
* Use intention-revealing names. A name should tell you why it **exists**, what it **does**, and how it is **used**.

| Purpose of Variable | Good Names, Bad Names| Good Descriptors, Poor Descriptors |
| ------------- |-------------| -----|
|Running total of checks written to date |runningTotal, checkTotal | written, ct, checks, CHKTTL, x, x1, x2 |
|Velocity of a bullet train |velocity, trainVelocity, velocityInMph | velt, v, tv, x, x1, x2, train |
|Current date | currentDate, todaysDate | cd, current, c, x, x1, x2, date |
|Lines per page | linesPerPage | lpp, lines, l, x, x1, x2 |

* If a name requires a **comment**, then the name does not reveal its intent.
* Variable names should be **8** to **20** characters long.

|Variable Names That Are Too Long | Too Short | Just Right |
| ------------- |-------------| -----|
| numberOfPeopleOnTheUsOlympicTeam, numberOfSeatsInTheStadium, maximumNumberOfPointsInModernOlympics | n, np, ntm, n, ns, nsisd, m, mp, max, points|numTeamMembers, teamMemberCount, numSeatsInStadium, seatCount, teamPointsMax, pointsRecord |

* The lenght of variable names should be **directly proportional** to the size of its scope.

### Boolean variables
* Give boolean variables names that imply **true** or **false**. <br/>
Then the _if_ statment is easier to read like: if(fileFound), if(processingComplete), if(jobDone).
* Use **positive** boolean variable names. <br/>
Negative names like _notFound_, _notDone_, and _notSuccessful_ are difficult to read.

# Functions/Methods/Routines

### Naming
* Functions should have **verb** or **verb phrase** names like _PostPayment_, _DeletePage_, or _Save_. <br/>
Make the names of functions **as long as necessary**. Overall, the emphasis when creating a function name should be to make the name **as clear as possible**, which means you should make its name as long or short as needed to make it understandable. <br/>
* The name must describe **everything** the function does. <br/>
* Avoid meaningless, vague, or wishy-washy verbs. <br/>
* The lenght of function names should be **inversely proportional** to the size of thier scope.

### Formatting
* Lines of a function should be less than **120** characters long. <br/>
* Functions should hardly ever be **20** lines long. <br/>
* The organisation of functions must be [**Single Level of Abstraction per Function**](http://principles-wiki.net/principles:single_level_of_abstraction). <br/>
* You must be able to read the code from top to bottom. See [**The Stepdown Rule**](https://dzone.com/articles/the-stepdown-rule).

### Arguments/paramenters
* The ideal number of arguments for a function is **zero**. <br/>
Next to ideal comes **one**. <br/>
Followed closely by **two**. <br/>
**Three** arguments should be avoided where possible. <br/>
For **more than three** you must use a class/object.
* Don't use **boolean arguments**. <br/>
Boolean arguments loudly declare that the function does **more** than one thing.
* If several functions use similar arguments, put the similar arguments in a consistent order. <br/>
The order of function parameters can be a mnemonic, and inconsistent order can make parameters hard to remember.

### Cyclomatic complexity
The number of linearly independent paths within a function.

| Number of paths | Result |
| --- | ---- |
| 0-5 | The function is probably fine. |
| 6-10 | Start to think about ways to simplify the function. |
| 10+ | Break part of the function into a second function and call it from the first function.|

How to measure it: <br/>
* Start with **1** for the straight path through the function.
* Add **1** for each of the following keywords, or their equivalents: **if**, **while**, **for**, **and** (&&), **or** (||) 
* Add **1** for each **case** in a case statement.

### Boolean functions
* If a function returns a **boolean**, consider putting **Is** in front of the name of the function. <br/>
Then the _if_ statments are easier to read like: if(array.IsEmpty()), if(validator.IsNameValid(name)), if(server.IsStarted())

### Function pairs
Use opposites precisely. Using naming conventions for opposites helps consistency, which helps readability. Opposite pairs like first/last are commonly understood. Opposite pairs like FileOpen() and _lclose() are not symmetrical and are confusing. Here are some common opposites:

| | | | |
|----|----|----|----|
|add / remove | begin / end | create / destroy | first / last |
|get / put | increment / decrement | insert / delete | lock / unlock |
|get / set | min / max | next / previous | old / new |
|open / close | show / hide | source / target | start / stop |
|up / down | source / destination | | |

# Classes/Objects
Classes must have [**High Cohesion**](https://en.wikipedia.org/wiki/Cohesion_(computer_science)). See ["Broken window theory"](https://en.wikipedia.org/wiki/Broken_windows_theory) <br/>
Classes must have [**Low Coupling**](https://en.wikipedia.org/wiki/Coupling_(computer_programming)). See ["Spaghetti code"](https://en.wikipedia.org/wiki/Spaghetti_code)

### Naming
* Classes should have **noun** or **noun phrase** names like _Customer_, _WikiPage_, _Account_, and _AddressParser_. <br/>
**Avoid** usage of words like _Manager_, _Processor_, _Data_, or _Info_. <br/>
* Use computer science terms, algorithm names, pattern names, math terms like _ShapeFactory_, _JobQueue_, and _HttpClient_. <br/>
* The lenght of class names should be **inversely proportional** to the size of thier scope.

### Formatting
* One class should typically be **200** lines long, with an upper limit of **500** lines.

# C#

### Capitalization Rules for Identifiers

| Identifier | Casing | Example |
| ------------- |-------------| -----|
| Namespace | Pascal | namespace System.**Security** { ... } |
| Type | Pascal | public class **StreamReader** { ... } |
| Interface | Pascal | public interface **IEnumerable** { ... } |
| Method | Pascal | public class Object <br/> { <br/> &nbsp;&nbsp;&nbsp;&nbsp; public virtual string **ToString**(); <br/>}|
| Property | Pascal | public class String <br/> { <br/> &nbsp;&nbsp;&nbsp;&nbsp; public int **Length** { get; } <br/>} |
| Event | Pascal | public class Process <br/> { <br/> &nbsp;&nbsp;&nbsp;&nbsp; public event EventHandler **Exited**; <br/> } |
| Field | Pascal | public class MessageQueue <br/> { <br/> &nbsp;&nbsp;&nbsp;&nbsp; public static readonly TimeSpan **InfiniteTimeout**; <br/> } <br/><br/> public struct UInt32 <br/> { <br/> &nbsp;&nbsp;&nbsp;&nbsp; public const **Min** = 0; <br/> } |
| Enum value | Pascal | public enum FileMode <br/> { <br/> &nbsp;&nbsp;&nbsp;&nbsp; **Append**, <br/> &nbsp;&nbsp;&nbsp;&nbsp; ... <br/> } |
| Parameter | Camel | public class Convert <br/> { <br/> &nbsp;&nbsp;&nbsp;&nbsp; public static int ToInt32(string **value**); <br/> } |

**Interface** names start with a capital **I** like _IEnumerable_, _IList_, _IIndex_. <br/>
**Attribute** types end with the word **Attribute** like _SerializableAttribute_, _AuthorAttribute_, _VersionAttribute_. <br/>
**Enum** types use a **singular** noun for non-flags, and a **plural** noun for flags. <br/>
**Identifiers** should not contain two consecutive _ characters. Those names are reserved for compiler generated identifiers.

Sources: <br/>
Robert C. Martin - Clean Code <br/>
Steve McConnell - Code Complete 2nd Edition <br/>
https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions <br/>
https://msdn.microsoft.com/en-us/library/ff926074.aspx <br/>
