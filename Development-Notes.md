# Development Notes

## .plusSeconds

Initially I began thinking about how to calculate the date and time 1 gigasecond (billion seconds) from a given date (and time). But soon came across the following methods, that can be used with LocalDate and LocalDateTime values:

- .plusDays(11574)
- .plusHours(1)
- .plusMinutes(46)
- .plusSeconds(40)

Of these the .plusSeconds method was key: **.plusSeconds(GIGASECOND)** where GIGASECOND is a static final (Java's version of a constant).

## Constructor Chaining

This is the first time I'd heard about constructor chaining, which in the context of its use within the gigasecond is reasonably straight forward. The code below uses constructor chaining.

``` 
class Gigasecond {

    public LocalDateTime dateTime;
    public static final int GIGASECOND = 1000000000;

    // first constructor method
    Gigasecond(LocalDate birthDate) {
      this(birthDate.atStartOfDay());
      // dateTime = birthDate.atStartOfDay(); // Code used prior to adding constructor chaining method above
    }

    // second constructor method
    Gigasecond(LocalDateTime birthDateTime) {
      dateTime = birthDateTime.plusSeconds(GIGASECOND);
    }

    LocalDateTime getDateTime() {
      return dateTime;
    }
}
```
When the program is called with a LocalDate parameter, as below:
```
new Gigasecond(LocalDate.of(1959, Month.JULY, 19));
```
the first constructor method is called (as that accepts a LocalDate type variable), the code within the first constructor:
```
this(birthDate.atStartOfDay());
```
then calls the second constructor method (as that accepts a LocalDateTime type variable).

So regardless of whether the program is called with a LocalDate parameter, of LocalDateTime, as below:
```
new Gigasecond(LocalDateTime.of(2015, Month.JANUARY, 24, 22, 0, 0));
```

The second constructor method is always called.