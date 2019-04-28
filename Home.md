Welcome to the CSharpUtilities wiki!

# Examples of Good and Bad Variable Names

| Purpose of Variable | Good Names, Bad Names| Good Descriptors, Poor Descriptors |
| ------------- |-------------| -----|
|Running total of checks written to date |runningTotal, checkTotal | written, ct, checks, CHKTTL, x, x1, x2 |
|Velocity of a bullet train |velocity, trainVelocity, velocityInMph | velt, v, tv, x, x1, x2, train |
|Current date | currentDate, todaysDate | cd, current, c, x, x1, x2, date |
|Lines per page | linesPerPage | lpp, lines, l, x, x1, x2 |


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