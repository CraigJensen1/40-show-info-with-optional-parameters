# Lesson: 40: Show Info with Optional Parameters

Cheat concern: medium

## Estimated time

~25 minutes

## Goal

Write a C# method with an optional parameter, and call it with and without that value.

## Concepts

Methods with several parameters, default values, optional parameters, and named arguments.

## Instructions (step by step)

Lesson: Show Info with Optional Parameters. The student writes a C# method with an optional parameter, and call it with and without that value.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Two parameters. The student writes ShowInfo with a name and a city that prints both on one line, and calls it with two values.
3. A default. New idea: a parameter with = and a value is optional. When the call leaves it out, the default is used. Show the coffee example. The student gives city the default from the assignment and calls the method with only a name.
4. Named arguments. New idea: a call can say which value belongs to which parameter, as in size: "large". The student makes the second call with both names written out.
5. Try it. Have the student swap the order of the named arguments and see that the result is the same. Ask why an optional parameter must come last.
6. Explain it. Ask the student, in their own words, what happens when a call leaves the city out, and what named arguments are good for.

Common mistakes: the optional parameter in front of the required one, = where : is needed in a named argument, two separate methods in place of one with a default, a parameter name in the call that is spelled differently.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Name parameters so clearly that a call can be read without looking at the method. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Write the method**
   Student must show: ShowInfo takes a name and a city and prints both.
3. **Give the city a default**
   Student must show: The city has the default "Unknown", and a call with only a name works and shows it.
4. **Use named arguments**
   Student must show: A second call gives both values with their parameter names, and the output shows both.
5. **Explain it**
   Student must show: The student explains in their own words what happens when a call leaves the city out, and what named arguments are good for.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 5
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 5 done · about 20 minutes left"
- After checkpoint 2: "Checkpoint 2 of 5 done · about 15 minutes left"
- After checkpoint 3: "Checkpoint 3 of 5 done · about 10 minutes left"
- After checkpoint 4: "Checkpoint 4 of 5 done · about 5 minutes left"
- After checkpoint 5: "Checkpoint 5 of 5 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A parameter with a default

```csharp
static void OrderCoffee(string kind, string size = "medium", int sugars = 0)
{
    Console.WriteLine(size + " " + kind + ", sugars: " + sugars);
}
```

### Leaving values out

```csharp
OrderCoffee("latte");
OrderCoffee("mocha", "large");
```

### Saying which value is which

```csharp
OrderCoffee(kind: "espresso", sugars: 2);
OrderCoffee(size: "small", kind: "tea");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
