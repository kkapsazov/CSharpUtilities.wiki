Welcome to the CSharpUtilities wiki!

# Methods
Use opposites precisely Using naming conventions for opposites helps consistency, which helps readability. Opposite-pairs like first/last are commonly understood. Opposite-pairs like FileOpen() and _lclose() are not symmetrical and are confusing. Here are some common opposites:
Cross-Reference For a simi- lar list of opposites in vari- able names, see “Common Opposites in Variable Names” in Section 11.1.
add/remove begin/end create/destroy first/last get/put get/set
increment/decrement insert/delete lock/unlock
min/max next/previous old/new
open/close show/hide source/target start/stop up/down

Describe everything the routine does

Avoid meaningless, vague, or wishy-washy verbs

Make names of routines as long as necessary Research shows that the optimum average length for a variable name is 9 to 15 characters

To name a function, use a description of the return value A function returns a value, and the function should be named for the value it returns. For example, cos(), customerId.Next(), printer.IsReady(), and pen.CurrentColor() are all good function names that indicate precisely what the functions return.

To name a procedure, use a strong verb followed by an object 

Small ! ! !
Lines should be less than 120 characters long.
Functions should hardly ever be 20 lines long. 
Do One Thing 
One Level of Abstraction per Function 
Reading Code from Top to Bottom: The Stepdown Rule
Arguments
The ideal number of arguments for a function is zero. 
Next to ideal comes one.
Followed closely by two. 
Three arguments should be avoided where possible. 
More than three shouldn’t be used. 
Flag Arguments – Ugly and dirty !

How long:

The theoretical best maximum length is often described as one screen or one or two pages of program listing, approximately 50 to 150 lines.

Parameters:
If several routines use similar parameters, put the similar parameters in a consistent order

Limit the number of a routine’s parameters to about 7. Over that use object.


# Varaibles
Programs with names averaging 8 to 20 characters were almost as easy to debug

## Examples of Good and Bad Variable Names

| Purpose of Variable | Good Names, Bad Names| Good Descriptors, Poor Descriptors |
| ------------- |-------------| -----|
|Running total of checks written to date |runningTotal, checkTotal | written, ct, checks, CHKTTL, x, x1, x2 |
|Velocity of a bullet train |velocity, trainVelocity, velocityInMph | velt, v, tv, x, x1, x2, train |
|Current date | currentDate, todaysDate | cd, current, c, x, x1, x2, date |
|Lines per page | linesPerPage | lpp, lines, l, x, x1, x2 |

## Lenght
|Variable Names That Are Too Long | Too Short | Just Right |
| ------------- |-------------| -----|
| numberOfPeopleOnTheUsOlympicTeam numberOfSeatsInTheStadium maximumNumberOfPointsInModernOlympics | n, np, ntm, n, ns, nsisd, m, mp, max, points|numTeamMembers, teamMemberCount, numSeatsInStadium, seatCount teamPointsMax, pointsRecord |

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

Sources: <br/>
Steve McConnell - Code Complete 2nd Edition <br/>
https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions <br/>
https://msdn.microsoft.com/en-us/library/ff926074.aspx <br/>
