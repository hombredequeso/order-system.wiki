Example: class MessageStreamName

Some types get thrown around like they are going out of fashion. Particularly notorious are "string" and "int". But not all types are created equal. Frequently strings are not, well, just strings. And ints are not just ints.

For instance:
```csharp
var guidStr = "9a6778b3-cb65-4c9b-9e33-801e788d5525";
var jsonStr = "{'name': 'john smith'}";
var description = "Widget";
var fileContents = File.ReadAllText("very/big/file.txt");

// ...
// sometime later

description = jsonStr;
jsonStr = fileContents;
guidStr = description
```

The intent of the code would indicate that these assignments are nonesense, but nothing stops it being done. If the point isn't clear enough, it might be worth considering why you probably wouldn't write code with only one class, a string. After all, everything can be serialized to a string, so why not avoid the overhead of all that annoying type stuff and just use strings everywhere?

Or who has ever been caught out by something like this:

```csharp
int orderId = 123;
int quoteId = 456;

// ...
// sometime later

orderId = quoteId;
```

It is pretty obviously wrong, and most likely would not happen over the course of a couple of lines. But it can, and does happen, once variables are getting passed through function chains and into methods, and not everyone is 100% clear by virtue of naming what id is in mind.

Strong typing gets rid of such ambiguities. It uses one of those language features that is meant to be used in a language like C#, the type system. The mental overhead of translating strings and ints into whatever they actually are, usually based on their name, is replaced by the compliler doing a good deal of the checking for you.

Strong types are typically implemented as [[value objects|Value-Object]], as opposed to entities. in other words, they aim to implement value equality as opposed to reference equality.

In terms of usage, the point at which simple types gets translated into strong types should occur at the outermost boundaries of an application. Imagining a hexagonal architecture, this translation is happening right at the outer most edges of the hexagon - certainly never in the centre where the domain is.

The primary advantages of this pattern are:
* it helps prevent incorrect assignments.
* it places virtually all validation to the outter edges of the application. The constructor validates that the instance of the type is valid, and forever after it can be used without any concern for checking (except of course, for that great blight on our existence, it might be null!).


