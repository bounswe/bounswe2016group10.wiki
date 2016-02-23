One of the most popular software problems of all time: Y2K (Year 2000)

It is a problem based on date formatting in computer systems which occurred while the date changes from 31 December 1999 to 1 January 2000. In fact the problem had begun before 2000 as people realized that they will encounter such a problem and they tried to find solutions in *fear*.

Sources of the problem:
* **Two digit year format**: Mostly between 1940s and 1960s cost of memory storage was very expensive so that system developers prefered to use a prefix "19" for all years until 2000. In this way, they succeeded to store any date in form of 19XY just storing the last two digits ( XY ) of it saving the memory space for two digits prefix ( 19 ).
* **Strengtening the problem using Gregorian Rule**: At this stage, all was aware of the problem and was a bit afraid of the results of it. Then some clever guys from the British Standards Institute (BSI) developed a standard, in 1997, involving the decleration of "Year 2000 must be recognized as a leap year." ([ref](https://en.wikipedia.org/wiki/Year_2000_problem))

Gregorian Rule is to decide whether a year is leap year or not and the algorithm to decide it as follows:
* **if** (*year is not divisible by 4*) **then** (*it is a common year*)
* **else if** (*year is not divisible by 100*) **then** (*it is a leap year*)
* **else if** (*year is not divisible by 400*) **then** (*it is a common year*)
* **else** (*it is a leap year*)

Seems that they just made a mistake checking whether 2000 is a leap year or not. 

* **Fear of 9/9/1999**: At the same time there is also the fear of what's gonna happen at 9 September 1999. Because in some systems series of 9s was to indicate end of a program. Hovewer this was not as bad as a wrong Gregorian Rule or the Time Format problem.

## The observed effects of the problem:
* Wrong interest rate calculations in banks like the interest rate of -100 years!
* Because of timing usage in flight systems in 2000 the total number of flights decreased.
* 1900 and 2000 has been undistinguishable for a reasonable amount of time after 2000.
* There has been kind of a problem filling in the blanks, 97 98 99 .. which ends with 00

## What did it cost?
* U.S spent millions of dollars to combat with this problem.
* It is about in total 300 billion dollars for the damage and upgrades to solve the problem.

## What was the solution?
The simplest solution was the best: "Dates are expanded in 4 digits"

Final words: Such a problem will occur again in 2038 in 32-bit UNIX systems. Most popular job was about "every kind of Y2K problems can be solved".