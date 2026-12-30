# Java interview notes

Predict each result before opening the explanation. The examples use Java 17+ and can be pasted into JShell. Start with `import java.util.*;`.

## 1. Can a method replace the caller's list?

```java
void revise(List<String> items) {
    items.add("SQL");
    items = new ArrayList<>();
    items.add("OS");
}
var topics = new ArrayList<>(List.of("Java"));
revise(topics);
System.out.println(topics);
```

<details>
<summary>Show the result</summary>

The output is `[Java, SQL]`. Java copies the reference value into the parameter. Both references initially point to the same object. Reassigning the local parameter changes only that local variable.

</details>

## 2. Does a record make its contents immutable?

```java
record Round(List<String> tasks) {}
var source = new ArrayList<>(List.of("BFS"));
var round = new Round(source);
source.add("DFS");
System.out.println(round.tasks());
```

<details>
<summary>Show the result and a repair</summary>

The output is `[BFS, DFS]`. The component reference is final, but the underlying list can change. Take a snapshot in a compact constructor.

```java
record Snapshot(List<String> tasks) {
    Snapshot { tasks = List.copyOf(tasks); }
}
```

This works for immutable strings. A list of mutable task objects would still share the individual objects.

</details>

## 3. Which collection considers the entries equal?

```java
var words = List.of("cat", "dog", "owl", "bee", "horse");
var byLength = new TreeSet<String>(Comparator.comparingInt(String::length));
byLength.addAll(words);
System.out.println(new HashSet<>(words).size());
System.out.println(byLength);
```

<details>
<summary>Show the result</summary>

The hash set has size 5. The tree set prints `[cat, horse]` because its comparator treats all words of the same length as equivalent. Add `.thenComparing(Comparator.naturalOrder())` to the length comparator to keep distinct words of equal length.

</details>

## 4. Overloading or overriding?

```java
class Reporter {
    String show(Object x) { return "base"; }
}
class ConsoleReporter extends Reporter {
    @Override String show(Object x) { return "override"; }
    String show(String x) { return "overload"; }
}
Reporter reporter = new ConsoleReporter();
System.out.println(reporter.show("done"));
```

<details>
<summary>Show the dispatch sequence</summary>

The result is `override`. The declared type Reporter exposes show(Object), so the compiler selects that signature. At runtime the receiver supplies the overriding implementation. Declare the variable as ConsoleReporter and the more specific String overload becomes available.

</details>

## 5. Does volatile prevent a lost update?

Two threads each call `count++` once on the same volatile integer, initially zero. After both threads finish, can the result be 1?

<details>
<summary>Show a possible interleaving</summary>

| Step | Thread A | Thread B |
| --- | --- | --- |
| 1 | Reads 0 | |
| 2 | | Reads 0 |
| 3 | Writes 1 | |
| 4 | | Writes 1 |

Yes. A volatile variable provides visibility guarantees, but the read, increment and write are separate operations. For an independent counter use AtomicInteger.incrementAndGet(). If an update must also maintain a related balance, guard the whole operation with the same lock.

</details>

## 6. What happens when cleanup also fails?

```java
class Resource implements AutoCloseable {
    public void close() { throw new IllegalStateException("close"); }
}
try (var resource = new Resource()) {
    throw new IllegalArgumentException("body");
} catch (Exception e) {
    System.out.println(e.getMessage());
    System.out.println(e.getSuppressed()[0].getMessage());
}
```

<details>
<summary>Show the exception order</summary>

The body failure remains primary. The output is `body` followed by `close`. Try-with-resources preserves the cleanup exception as a suppressed exception.

</details>

**Mock round** — take 90 seconds per question. Give the result, explain the mechanism and change one line to produce a different result. For a design exercise, try the [print desk pricing lab](https://github.com/akshaydamarla/oop-print-desk).
