There are three keywords. Require, Assert, Revert (Throw)

## Require
Using "require()" instead of "If Then" is more efficiency
### Example:
function send(uint amount) {
    require(amount < totalAmount); //It's better than "If amount<totalAmount then ..."
    ...
}
### Gas Cost:
Using "require()" will refund the remaining gas if ()=false

## Assert
It's about runtime errors such as overflow. Assert() will revert all changes if it catch an error
### Example:
function test(uint a) {
    ...
    temp = a;
        a -= b;
    assert(a < temp); // b>0
    ...
}
### Gas Cost:
"Assert" using up all remaining gas

## Revert (Throw)
Revert all changes made to the state of contract.

## Links
https://ethereum.stackexchange.com/questions/15166/difference-between-require-and-assert-and-the-difference-between-revert-and-thro
http://solidity.readthedocs.io/en/develop/control-structures.html#error-handling-assert-require-revert-and-exceptions