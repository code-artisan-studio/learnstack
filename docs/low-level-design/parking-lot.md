---
title: Design a Parking Lot
sidebar_label: Parking Lot
sidebar_position: 4
---

This is the most common low-level design question. It looks easy, and that is the trap: candidates create too many classes and run out of time before anything works.

## Agree on the scope

**Ask:**

- What sizes of vehicle and spot are there? Can a small vehicle use a larger spot?
- How is the price calculated?
- Is there more than one entrance, so that two cars can arrive at once?
- Do we need payments, reservations or several floors?

**Assume for this solution:**

- Motorcycles, cars and trucks, with small, medium and large spots.
- A vehicle takes the smallest free spot that fits.
- The price is per started hour and depends on the vehicle.
- Several entrances. No payments or reservations.

## The design

| Type | Responsibility |
|---|---|
| `Vehicle` | Its plate and size |
| `Spot` | Its number and size |
| `Ticket` | Who parked, where and when |
| `IPricing` | Calculates a fee |
| `ParkingLot` | Finds and frees spots, and tracks active tickets |

**What was left out, and why:**

- **No `Car` or `Truck` subclasses.** They would behave the same and differ only in size, so a value is enough.
- **No singleton.** A company may own many lots, and tests need a new one each time.
- **Pricing is an interface**, because it is the rule most likely to change.

## The code

```csharp
public enum Size { Small, Medium, Large }

public record Vehicle(string Plate, Size Size);

public record Spot(int Number, Size Size);

public record Ticket(Guid Id, Vehicle Vehicle, Spot Spot, DateTimeOffset EnteredAt);

public interface IPricing
{
    decimal Fee(Vehicle vehicle, TimeSpan stay);
}

public class HourlyPricing(IReadOnlyDictionary<Size, decimal> ratePerHour) : IPricing
{
    public decimal Fee(Vehicle vehicle, TimeSpan stay)
    {
        int hours = Math.Max(1, (int)Math.Ceiling(stay.TotalHours)); // at least one hour
        return hours * ratePerHour[vehicle.Size];
    }
}
```

`ParkingLot` keeps free spots grouped by size, so finding one does not need a search through the whole lot.

```csharp
public class ParkingLot
{
    private readonly Lock _gate = new();
    private readonly SortedDictionary<Size, Stack<Spot>> _free = [];
    private readonly Dictionary<Guid, Ticket> _active = [];
    private readonly HashSet<string> _parkedPlates = [];
    private readonly IPricing _pricing;
    private readonly TimeProvider _clock;

    public ParkingLot(IEnumerable<Spot> spots, IPricing pricing, TimeProvider clock)
    {
        _pricing = pricing;
        _clock = clock;

        foreach (var group in spots.GroupBy(spot => spot.Size))
            _free[group.Key] = new Stack<Spot>(group.OrderByDescending(spot => spot.Number));
    }

    /// <summary>Returns a ticket, or null when no suitable spot is free.</summary>
    public Ticket? TryPark(Vehicle vehicle)
    {
        lock (_gate)
        {
            if (_parkedPlates.Contains(vehicle.Plate))
                throw new InvalidOperationException($"{vehicle.Plate} is already parked.");

            // Sizes are sorted, so the smallest suitable spot comes first.
            foreach (var (size, spots) in _free)
            {
                if (size < vehicle.Size || !spots.TryPop(out Spot? spot)) continue;

                var ticket = new Ticket(Guid.NewGuid(), vehicle, spot, _clock.GetUtcNow());
                _active[ticket.Id] = ticket;
                _parkedPlates.Add(vehicle.Plate);
                return ticket;
            }

            return null;
        }
    }

    /// <summary>Frees the spot and returns the fee.</summary>
    public decimal Leave(Guid ticketId)
    {
        lock (_gate)
        {
            if (!_active.TryGetValue(ticketId, out Ticket? ticket))
                throw new KeyNotFoundException("The ticket is unknown or already used.");

            // Calculate first: if pricing fails, the lot has not changed.
            decimal fee = _pricing.Fee(ticket.Vehicle, _clock.GetUtcNow() - ticket.EnteredAt);

            _active.Remove(ticketId);
            _parkedPlates.Remove(ticket.Vehicle.Plate);
            _free[ticket.Spot.Size].Push(ticket.Spot);
            return fee;
        }
    }

    public int FreeSpots(Size size)
    {
        lock (_gate) return _free.TryGetValue(size, out var spots) ? spots.Count : 0;
    }
}
```

### Decisions to explain

- **A full lot returns null.** That is an expected result, not an error. An unknown ticket is a mistake by the caller, so it throws.
- **One lock covers all the shared data.** The free spots, tickets and plates must always agree. Without the lock, two entrances could give out the same spot.
- **The fee is calculated before anything changes**, so a failure leaves the lot in a valid state.
- **The clock is passed in**, so tests can move time forward.

**Cost:** parking and leaving are O(1), because the number of sizes is fixed.

## The tests

```csharp
public class ManualClock(DateTimeOffset start) : TimeProvider
{
    private DateTimeOffset _now = start;
    public override DateTimeOffset GetUtcNow() => _now;
    public void Advance(TimeSpan time) => _now += time;
}

public class ParkingLotTests
{
    private readonly ManualClock _clock = new(new DateTimeOffset(2026, 1, 1, 9, 0, 0, TimeSpan.Zero));

    private ParkingLot CreateLot(params Size[] sizes) => new(
        sizes.Select((size, i) => new Spot(i + 1, size)),
        new HourlyPricing(new Dictionary<Size, decimal>
        {
            [Size.Small] = 1, [Size.Medium] = 2, [Size.Large] = 5
        }),
        _clock);

    [Theory]
    [InlineData(0, 2)]    // at least one hour
    [InlineData(60, 2)]   // exactly one hour
    [InlineData(61, 4)]   // a second hour has started
    public void Charges_for_each_started_hour(int minutes, int expected)
    {
        ParkingLot lot = CreateLot(Size.Medium);
        Ticket ticket = lot.TryPark(new Vehicle("A1", Size.Medium))!;

        _clock.Advance(TimeSpan.FromMinutes(minutes));

        Assert.Equal(expected, lot.Leave(ticket.Id));
    }

    [Fact]
    public void Uses_the_smallest_spot_that_fits()
    {
        ParkingLot lot = CreateLot(Size.Large, Size.Medium, Size.Small);

        Assert.Equal(Size.Medium, lot.TryPark(new Vehicle("A1", Size.Medium))!.Spot.Size);
        Assert.Equal(Size.Large, lot.TryPark(new Vehicle("A2", Size.Medium))!.Spot.Size);
        Assert.Null(lot.TryPark(new Vehicle("A3", Size.Medium))); // small is too small
    }

    [Fact]
    public void Leaving_frees_the_spot_and_uses_up_the_ticket()
    {
        ParkingLot lot = CreateLot(Size.Medium);
        Ticket ticket = lot.TryPark(new Vehicle("A1", Size.Medium))!;

        lot.Leave(ticket.Id);

        Assert.Equal(1, lot.FreeSpots(Size.Medium));
        Assert.Throws<KeyNotFoundException>(() => lot.Leave(ticket.Id));
    }

    [Fact]
    public void Rejects_a_vehicle_that_is_already_parked()
    {
        ParkingLot lot = CreateLot(Size.Medium, Size.Medium);
        lot.TryPark(new Vehicle("A1", Size.Medium));

        Assert.Throws<InvalidOperationException>(() => lot.TryPark(new Vehicle("A1", Size.Medium)));
    }

    [Fact]
    public void Never_gives_out_the_same_spot_twice()
    {
        ParkingLot lot = CreateLot(Enumerable.Repeat(Size.Medium, 10_000).ToArray());
        var tickets = new ConcurrentBag<Ticket>();

        Parallel.For(0, 40_000, i =>
        {
            if (lot.TryPark(new Vehicle($"P{i}", Size.Medium)) is { } ticket) tickets.Add(ticket);
        });

        Assert.Equal(10_000, tickets.Count);
        Assert.Equal(10_000, tickets.Select(t => t.Spot.Number).Distinct().Count());
    }
}
```

If time is short, write the pricing test and the "never the same spot twice" test first. They cover the main rule and the main risk.

## How it changes

| New requirement | Change |
|---|---|
| Daily maximum or weekend prices | A new `IPricing` class that wraps the current one |
| Several floors | Add a floor to `Spot`. Show free counts by floor |
| Spot closest to the entrance | Replace each stack with a priority queue ordered by distance |
| Charging spots for electric cars | Add a feature to `Spot` and `Vehicle`, and match on it |
| Payment before leaving | Split `Leave` into "get the fee" and "confirm payment", with a time limit between them |
| Lost ticket | Find the active ticket by plate |

Being able to say "that is one new class" shows that the design works.

### Many servers

A lock protects only one process. If several servers share the lot, let the database decide. Claim a spot with an update that succeeds only if it is still free, such as `UPDATE ... WHERE id = @id AND ticket_id IS NULL`, and try another spot if no row changed.

## Common mistakes

- **Building a class hierarchy of vehicles** with no different behavior.
- **Searching every spot** for each car.
- **Using `double` for money.** Use `decimal`.
- **Calling `DateTime.Now`** inside the class.
- **Checking for a free spot and taking it in two separate steps.**

## 45-minute plan

| Minutes | Do this |
|---|---|
| 0 to 5 | Agree on the scope |
| 5 to 10 | List the types and the two public methods |
| 10 to 30 | Write `Ticket`, pricing, `TryPark` and `Leave` |
| 30 to 40 | Write two or three tests and fix problems |
| 40 to 45 | Explain threads and one new requirement |

Previous: [Concurrency Basics](./concurrency.md) · Next: [Cache with Expiry](./cache-with-expiry.md)
