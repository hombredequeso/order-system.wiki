Example: class MessageStreamName

The question of whether two things are equal is a pretty basic one in software development. Having well defined behaviour in this area is crucial to being able to write code that functions in an intuitive way.

C#, along with a good many other languages provides two forms of equality: reference equality and value equality.

## Reference Equality
Two objects are referentially equal when they refer to the same object. In other words, they are pointing to the same thing in memory.

```csharp
Widget w = new Widget();
Widget w2 = w;
Widget anotherWidget = new Widget();

Assert.IsTrue(w == w2);
Assert.IsFale(2 == anotherWidget);
```

## Value Equality

Reasoning about code quickly breaks down when using reference equality. For instance:

```csharp
Money m1 = new Money(10.0, Currency.AUD);
Money m2 = new Money(10.0, Currency.AUD);
Money m3 = m1;

Assert.IsFalse(m1 == m2);
Assert.IsFalse(m1.Equals(m2));
Assert.IsTrue(m1 == m2);
```

In other words, it isn't true that AUD10 equals AUD10, unless they happen to be pointing to the same object. At least, that is the world of reference equality.

For this reason, classes can implement their own equality functions to ensure value equality.


```csharp

public enum Currency
{
    AUD,
    USD,
    NZD
}
public class Money : IEquatable<Money>
{
    public Money(Currency currency, decimal amount)
    {
        Currency = currency;
        Amount = amount;
    }

    public Currency Currency { get; }
    public Decimal Amount { get; }

    public bool Equals(Money other)
    {
        if (ReferenceEquals(null, other)) return false;
        if (ReferenceEquals(this, other)) return true;
        return Currency == other.Currency && Amount == other.Amount;
    }

    public override bool Equals(object obj)
    {
        if (ReferenceEquals(null, obj)) return false;
        if (ReferenceEquals(this, obj)) return true;
        if (obj.GetType() != this.GetType()) return false;
        return Equals((Money) obj);
    }

    public override int GetHashCode()
    {
        unchecked
        {
            return ((int) Currency * 397) ^ Amount.GetHashCode();
        }
    }

    public static bool operator ==(Money left, Money right)
    {
        return Equals(left, right);
    }

    public static bool operator !=(Money left, Money right)
    {
        return !Equals(left, right);
    }
}

```

Now things behave more rationally:


```csharp
Money m1 = new Money(10.0, Currency.AUD);
Money m2 = new Money(10.0, Currency.AUD);
Money m3 = m1;

Assert.IsTrue(m1 == m2);
Assert.IsTrue(m1.Equals(m2));
Assert.IsTrue(m1 == m2);
```

Unfortunately the cost is that the contents of our Money class is dominated by the value equality implementation, but it is probably a small price to pay for code that is easy to reason about.

