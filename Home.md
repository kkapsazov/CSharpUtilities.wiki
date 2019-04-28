Welcome to the CSharpUtilities wiki!

# Functions/Methods/Routines
Use opposites precisely. Using naming conventions for opposites helps consistency, which helps readability. Opposite-pairs like first/last are commonly understood. Opposite-pairs like FileOpen() and _lclose() are not symmetrical and are confusing. Here are some common opposites:

| | | | |
|----|----|----|----|
|add / remove | begin / end | create / destroy | first / last |
|get / put | increment / decrement | insert / delete | lock / unlock |
|get / set | min / max | next / previous | old / new |
|open / close | show / hide | source / target | start / stop |
|up / down | source / destination | | |

Describe everything the function does.

Avoid meaningless, vague, or wishy-washy verbs.

Make names of methods as long as necessary.
Overall, the emphasis when creating a function name should be to make the name as clear as possible, which means you should make its name as long or short as needed to make it understandable.

Small ! ! ! <br/>
Lines should be less than 120 characters long. <br/>
Functions should hardly ever be 20 lines long. <br/>
Do One Thing <br/>
One Level of Abstraction per Function <br/>
Reading Code from Top to Bottom: The Stepdown Rule <br/>

### Function arguments
The ideal number of arguments for a function is zero. <br/>
Next to ideal comes one. <br/>
Followed closely by two. <br/>
Three arguments should be avoided where possible. <br/>
More than three shouldn’t be used. <br/>
Flag Arguments – Ugly and dirty ! <br/>

How long:
The theoretical best maximum length is often described as one screen or one or two pages of program listing, approximately 50 to 150 lines.

Parameters:
If several methods use similar parameters, put the similar parameters in a consistent order.

Limit the number of a methods’s parameters to about **7**. Over that number you must use an object.

Methods should have verb or verb phrase names like PostPayment, DeletePage, or Save. 


The length of a name should correspond to the size of its scope. 
* For variable names it is directly proportional
* For method and class names it is inversely proportional



### Cyclomatic complexity
The number of linearly independent paths within a method.

| Number of paths | Description |
| --- | ---- |
| 0-5 | The function is probably fine. |
| 6-10 | Start to think about ways to simplify the function. |
| 10+ | Break part of the function into a second function and call it from the first function.|

How to measure it: <br/>
Start with **1** for the straight path through the function. <br/>
Add **1** for each of the following keywords, or their equivalents: **if**, **while**, **for**, **and** (&&), **or** (||) <br/>
Add **1** for each **case** in a case statement.


# Varaibles
Programs with variable names averaging **8** to **20** characters are easiest to debug.
Use intention-revealing names.

### Lenght
|Variable Names That Are Too Long | Too Short | Just Right |
| ------------- |-------------| -----|
| numberOfPeopleOnTheUsOlympicTeam numberOfSeatsInTheStadium maximumNumberOfPointsInModernOlympics | n, np, ntm, n, ns, nsisd, m, mp, max, points|numTeamMembers, teamMemberCount, numSeatsInStadium, seatCount teamPointsMax, pointsRecord |


### Examples of Good and Bad Variable Names
| Purpose of Variable | Good Names, Bad Names| Good Descriptors, Poor Descriptors |
| ------------- |-------------| -----|
|Running total of checks written to date |runningTotal, checkTotal | written, ct, checks, CHKTTL, x, x1, x2 |
|Velocity of a bullet train |velocity, trainVelocity, velocityInMph | velt, v, tv, x, x1, x2, train |
|Current date | currentDate, todaysDate | cd, current, c, x, x1, x2, date |
|Lines per page | linesPerPage | lpp, lines, l, x, x1, x2 |


#Classes
Classes and objects should have noun or noun phrase names like Customer, WikiPage, Account, and AddressParser. 

Avoid words like Manager, Processor, Data, or Info !!!

Use computer science terms, algorithm names, pattern names, math terms like ShapeFactory, JobQueue, and HttpClient.

Classes should be small !!!
One class file should typically be 200 lines long, with an upper limit of 500 lines.
High cohesion
The “Broken window theory”
Low coupling



# Capitalization Rules for Identifiers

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

Interface names start with a capital **I**.
Attribute types end with the word **Attribute**.
Enum types use a singular noun for non-flags, and a plural noun for flags.
Identifiers should not contain two consecutive _ characters. Those names are reserved for compiler generated identifiers.

Sources: <br/>
Steve McConnell - Code Complete 2nd Edition <br/>
https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions <br/>
https://msdn.microsoft.com/en-us/library/ff926074.aspx <br/>
