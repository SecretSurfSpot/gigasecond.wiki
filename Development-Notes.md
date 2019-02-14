# Development Notes

Initially I began thinking about how to calculate the date and time 1 gigasecond (billion seconds) from a given date (and time). But soon came across the following methods, that can be used with LocalDate and LocalDateTime values:

- .plusDays(11574)
- .plusHours(1)
- .plusMinutes(46)
- .plusSeconds(40)

Of these the .plusSeconds method was key: **.plusSeconds(GIGASECOND)** where GIGASECOND is a static final (Java's version of a constant).

