#### Hashing an int, _x_ with n gen

n = 0 : Seed a random generator with _x_ and output a number

n = 1 : perform n = 0 and seed a new random generator the output of n = 0

n = x : perform n = x - 1 and seed a new random generator the output of n = x - 1

#### Hashing a string
1. Map each character to a number -> digits to themselves and letters to 10 - 36 and others to 37
1. Do some arithmetic with each which changes with order eg (p + n) * x * char `P is a prime, n is the position, x is a randomly assigned number`
1. Do a summation

### Possible function with an unordered list of numbers
1. Max/min
1. Standard deviation
1. Mean/Median/Mode
1. Summation (And some mapping)
1. Binary numbers to a decimal number // making a new number through digits
1. 