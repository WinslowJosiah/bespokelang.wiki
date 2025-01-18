> [!note]
> This tutorial uses a series of ["mnemonics"](https://github.com/WinslowJosiah/bespokelang/wiki/Documentation#mnemonics)
> to represent each instruction and number, to make them easier to explain and
> use. Keep in mind that these mnemonics are simply a useful abstraction; _any_
> words of the same length will work the same way.

## Comments

Bespoke programs are such that any words can be used for commands, as long as
they match the expected lengths. As such, clever Bespoke programmers can
technically make their programs self-documenting; for example, the following
Bespoke program does exactly what it says it does:

    Takes input of user, squaring; resulting value's outputted.

Of course, a more proper way to provide comments is available. Anything that's
converted to the digits `00` (most often, two 10-letter words) starts a comment,
which is ended by another `00`.

    COMMENTARY INITIALIZE
        This is an example of a comment.
        Nothing within a comment is executed as code.
        Comments can even include 10-letter words
        (but they can't be at the very end,
        or else they would be understood wrongly).
    COMMENTARY TERMINATED

This syntax doesn't allow for multiple `0` digits in a row within a comment. To
circumvent this, any number of nonzero digits can be placed between the pair of
`0` digits; the comment will then end with the same digit sequence.

    COMMENTARY here are some words INITIALIZE
        This is another comment.
        Unlike the previous one, this one can contain phrases
        like COMMENTARY INITIALIZE or COMMENTARY TERMINATED
        without prematurely ending the comment.
    COMMENTARY here are some words TERMINATED

## Stack pushing

Bespoke is a stack-based language; all programming is done by pushing, popping,
and otherwise manipulating a stack of values.

The `PUSH` command can be used push small numbers to the stack, from 0 to 9.
Numbers are pushed onto the stack from left to right.

    PUSH TRI
    PUSH I
    PUSH FOUR
    PUSH I
    PUSH FIFTH
    PUSH NUMBERZERO

    COMMENTARY INITIALIZE
        Now the stack contains [3 1 4 1 5 0].
    COMMENTARY TERMINATED

Note that pushing larger numbers with something like `PUSH NUMBERTWELVE` will
_not_ work; this gets converted to digits as `412`, which is interpreted as
`PUSH I` with a dangling 2 digit at the end.

Larger numbers can be pushed with the `PUT` command, up to 10 digits. The length
of the number comes first, and then its digits:

    PUT XXXXXX:TRI I FOUR I FIFTH NUMBERZERO
    PUT XXXXXXXXXX:SEXTET BI INTEIGHT TRI I INTEIGHT FIFTH TRI NUMBERZERO SEVENTH

    COMMENTARY INITIALIZE
        Now the stack contains [314150 6283185307].
    COMMENTARY TERMINATED

To push even _longer_ numbers (in case you ever need to), use the `CONTINUED`
command; this can be repeated to push numbers with as many digits as desired.

    PUT XXXXXXXXXX:TRI I I TRI I BI I I I TRI
    CONTINUED XXXX:I BI BI I

    COMMENTARY INITIALIZE
        Now the stack contains [31131211131221].
    COMMENTARY TERMINATED

## Output / Input

Numbers on the stack can also be outputted with the `OUTPUT` command.

There are two ways to output stack values. The first way is by using `OUTPUT`
with an odd digit after it; this will pop the top value off of the stack, and
output it as a number.

    PUT XXX:I BI TRI
    OUTPUT N

    COMMENTARY INITIALIZE
        Output "123"; this also pops that value.
        Note that OUTPUT INT, OUTPUT INTGR, OUTPUT INTEGER, or OUTPUT INTNUMBER
        would mean the same thing.
    COMMENTARY TERMINATED

The second way is by using `OUTPUT` with an even digit after it; this will
output the top stack value as a Unicode codepoint.

    PUT XX:SEVENTH BI
    OUTPUT CH
    PUT XXX:I NUMBERZERO FIFTH
    OUTPUT CH
    PUT XX:TRI TRI
    OUTPUT CH

    COMMENTARY INITIALIZE
        Output "Hi!"; this also pops each codepoint.
        Note that OUTPUT CHAR, OUTPUT STRING, OUTPUT STRINGCH, or OUTPUT STRINGCHAR
        would mean the same thing.
    COMMENTARY TERMINATED

Input of numbers and characters works in the same way, but with `INPUT` instead
of `OUTPUT`. When input is taken from the user, it is taken one number/character
at a time, and each number/codepoint is pushed onto the stack.

    INPUT N
    OUTPUT N
    COMMENTARY INITIALIZE
        Take a number as input,
        and output it.
    COMMENTARY TERMINATED

    INPUT CH
    OUTPUT CH
    COMMENTARY INITIALIZE
        Take a character as input,
        and output it.
    COMMENTARY TERMINATED

## Arithmetic

Bespoke has several arithmetic operations, which are prefixed with `STACKTOP`.
Most of the arithmetic operations work with the top two values on the stack,
which are popped off before the result is pushed.

The second-to-top value goes on the left-hand side of the operation, and the top
value goes on the right-hand side.

    PUSH FOUR
    PUSH INTEIGHT
    STACKTOP PLUS
    OUTPUT N (4 + 8 = 12)
    PUT XX:I NUMBERZERO; OUTPUT CH

    PUT XXXX:I TRI FOUR BI
    PUSH FIFTH
    STACKTOP MINUS
    OUTPUT N (1342 - 5 = 1337)
    PUT XX:I NUMBERZERO; OUTPUT CH

    PUSH SEXTET
    PUSH SEVENTH
    STACKTOP PRODUCTOF
    OUTPUT N (6 * 7 = 42)
    PUT XX:I NUMBERZERO; OUTPUT CH

    PUT XX:BI SEXTET
    PUSH TRI
    STACKTOP QUOTIENTOF
    OUTPUT N (26 / 3 = 8)
    PUT XX:I NUMBERZERO; OUTPUT CH

    PUT XX:BI SEXTET
    PUSH TRI
    STACKTOP MODULO
    OUTPUT N (26 % 3 = 1)
    PUT XX:I NUMBERZERO; OUTPUT CH

    PUSH BI
    PUSH INTEIGHT
    STACKTOP POW
    OUTPUT N (2 ^ 8 = 256)
    PUT XX:I NUMBERZERO; OUTPUT CH

Two of the arithmetic operations, `STACKTOP PLUSONE` and `STACKTOP MINUSONE`,
operate on the top value of the stack, which is popped before the result is
pushed. `STACKTOP PLUSONE` and `STACKTOP MINUSONE` are useful as a short way to
add or subtract 1 to the top value.

    PUSH FIFTH
    STACKTOP PLUSONE
    OUTPUT N (5 + 1 = 6)
    PUT XX:I NUMBERZERO; OUTPUT CH

    PUSH FIFTH
    STACKTOP MINUSONE
    OUTPUT N (5 - 1 = 4)
    PUT XX:I NUMBERZERO; OUTPUT CH

Finally, there are two _other_ operations that are classified as "arithmetic"
operations, even though they're better described as "boolean" or "conditional"
operations. `STACKTOP F` pops the top stack value, and then pushes 1 if that
value is zero, and 0 otherwise:

    PUSH NUMBERZERO
    STACKTOP F
    OUTPUT N (0 -> 1)

    PUSH FOUR
    STACKTOP F
    OUTPUT N (4 -> 0)

And `STACKTOP LT` takes the top two stack values, and pushes 1 if the left value
is less than the right value, and 0 otherwise:

    PUSH TRI PUSH FIFTH
    STACKTOP LT
    OUTPUT N (3 < 5 -> 1)

    PUSH SEXTET PUSH BI
    STACKTOP LT
    OUTPUT N (6 < 2 -> 0)

`STACKTOP F` and `STACKTOP LT` become most useful when dealing with control flow
commands, which will be discussed later.

## Stack manipulation

Items on the stack can also be rearranged with stack manipulation commands,
which are prefixed with `DO`.

The simplest of these commands operate on the top of the stack. `DO P` pops the
top value off of the stack:

    PUSH FOUR
    PUSH NUMBERZERO
    DO P ([4 0] -> [4])
    PUSH BI
    STACKTOP PRODUCTOF
    OUTPUT N (4 * 2 = 8)

`DO COPY` copies the top value of the stack:

    PUSH TRI
    DO COPY ([3] -> [3 3])
    STACKTOP MINUS
    OUTPUT N (3 - 3 = 0)

`DO SWITCH` switches the order of the top two values of the stack:

    PUSH BI
    PUSH FIFTH
    DO SWITCH ([2 5] -> [5 2])
    STACKTOP QUOTIENTOF
    OUTPUT N (5 / 2 = 2)

And `DO TURNOVER` reverses the order of all the numbers on the stack:

    PUSH I
    PUSH BI
    PUSH TRI
    PUSH FOUR
    DO TURNOVER ([1 2 3 4 -> 4 3 2 1])
    OUTPUT N

    COMMENTARY INITIALIZE
        Now 1 is on top of the stack;
        OUTPUT N outputs 1 in this case.
    COMMENTARY TERMINATED

`DO P`, `DO COPY`, `DO SWITCH`, and `DO TURNOVER` also have versions that take
arguments, respectively called `DO PN`, `DO COPYN`, `DO SWITCHN`, and
`DO TURNOVERN`. These commands first pop a value _n_ from the stack; then, on
the rest of the stack, it uses that argument to perform that same action.

    PUSH I
    PUSH BI
    PUSH TRI
    PUSH FOUR
    PUSH FIFTH
    PUSH SEXTET
    PUSH SEVENTH
    PUSH INTEIGHT
    PUSH DIGITNINE
    PUSH NUMBERZERO
    ([1 2 3 4 5 6 7 8 9 0])

    PUSH SEVENTH DO PN
    ([1 2 3 4 5 6 7 8 9 0] -> [1 2 3 5 6 7 8 9 0])
            ^
    PUSH SEXTET DO COPYN
    ([1 2 3 5 6 7 8 9 0] -> [1 2 3 5 6 7 8 9 0 5])
            ^
    PUSH FOUR DO SWITCHN
    ([1 2 3 5 6 7 8 9 0 5] -> [1 2 3 5 6 7 5 9 0 8])
                  ^     |
    PUSH SEVENTH DO TURNOVERN
    ([1 2 3 5 6 7 5 9 0 8] -> [1 2 3 8 0 9 5 7 6 5])
            ^___________|

Finally, two commands are available that pop a value _n_ from the stack, and
then "rotate" the top _n_ values of the rest of the stack. `DO ROT` "rotates"
the top value down to the *n*th position, and `DO ROTINVERSE` "rotates" the
*n*th value up to the top position.

    PUSH I
    PUSH BI
    PUSH TRI
    PUSH FOUR
    PUSH FIFTH
    PUSH SEXTET
    ([1 2 3 4 5 6])

    PUSH FOUR DO ROT
    ([1 2 3 4 5 6] -> [1 2 6 3 4 5])
         ^______|
    PUSH FOUR DO ROTINVERSE
    ([1 2 6 3 4 5] -> [1 2 3 4 5 6])
          |______^

> [!tip]
> `DO PN`, `DO COPYN`, `DO SWITCHN`, and `DO TURNOVERN`, can also take negative
> values of _n_; in that case, they count items from the bottom instead of the
> top.
>
>     PUSH I
>     PUSH BI
>     PUSH TRI
>     PUSH FOUR
>     PUSH FIFTH
>     PUSH SEXTET
>     PUSH SEVENTH
>     PUSH INTEIGHT
>     PUSH DIGITNINE
>     PUSH NUMBERZERO
>     ([1 2 3 4 5 6 7 8 9 0])
>
>     PUSH NUMBERZERO PUSH SEVENTH STACKTOP MINUS
>     DO PN
>     ([1 2 3 4 5 6 7 8 9 0] -> [1 2 3 4 5 6 8 9 0])
>                   ^
>     PUSH NUMBERZERO PUSH SEXTET STACKTOP MINUS
>     DO COPYN
>     ([1 2 3 4 5 6 8 9 0] -> [1 2 3 4 5 6 8 9 0 6])
>                 ^
>     PUSH NUMBERZERO PUSH FOUR STACKTOP MINUS
>     DO SWITCHN
>     ([1 2 3 4 5 6 8 9 0 6] -> [1 2 3 6 5 6 8 9 0 4])
>             ^           |
>     PUSH NUMBERZERO PUSH SEVENTH STACKTOP MINUS
>     DO TURNOVERN
>     ([1 2 3 6 5 6 8 9 0 4] -> [8 6 5 6 3 2 1 9 0 4])
>       |___________^
>
> `DO ROT` and `DO ROTINVERSE` can also take negative values of _n_; in that
> case, they "rotate" the opposite way in which they usually rotate.
>
>     PUSH I
>     PUSH BI
>     PUSH TRI
>     PUSH FOUR
>     PUSH FIFTH
>     PUSH SEXTET
>     ([1 2 3 4 5 6])
>
>     PUSH NUMBERZERO PUSH FOUR STACKTOP MINUS
>     DO ROT
>     ([1 2 3 4 5 6] -> [1 2 4 5 6 3])
>           |______^
>     PUSH NUMBERZERO PUSH FOUR STACKTOP MINUS
>     DO ROTINVERSE
>     ([1 2 4 5 6 3] -> [1 2 3 4 5 6])
>          ^______|

## Heap manipulation

Besides the stack, Bespoke also offers a "heap" for more permanent storage of
values. Values can be stored to and retrieved from the heap using commands
prefixed with `H`.

The heap works by storing values at certain "addresses"; if you store a value at
an address, it can be retrieved later at that same address.

`H` followed by an even digit will pop an address _addr_, then a value _val_;
_val_ will then be stored at heap address _addr_.

`H` followed by an odd digit will pop an address _addr_; the value at heap
address _addr_ will then be pushed onto the stack. (If no value exists at that
address yet, 0 is pushed instead.)

    PUSH INTEIGHT
    PUSH FOUR
    H SV
    COMMENTARY INITIALIZE
        Store the value 8 at heap address 4.
        Note that H STRV, H STOREV, H STOREVAL, or H STOREVALUE
        would mean the same thing.
    COMMENTARY TERMINATED

    PUSH FOUR
    H V
    OUTPUT N (8)
    COMMENTARY INITIALIZE
        Retrieve the value at heap address 4
        (which we had previously set to 8).
        Note that H LDV, H LOADV, H LOADVAL, or H LOADVALUE
        would mean the same thing.
    COMMENTARY TERMINATED

## Control flow

Control flow commands affect the order in which instructions are executed, and
they are prefixed with `CONTROL`.

The absolute simplest such command is `CONTROL ENDPROGRAM`; it immediately ends
the program, no matter where it is.

    PUT XX:SEXTET FIFTH
    OUTPUT CH
    COMMENTARY INITIALIZE
        Output "A".
    COMMENTARY TERMINATED

    CONTROL ENDPROGRAM

    PUT XX:SEXTET SEXTET
    OUTPUT CH
    COMMENTARY INITIALIZE
        This part would output "B", but it never runs.
    COMMENTARY TERMINATED

Code can be executed conditionally using `CONTROL IF`; this starts a block which
ends with `CONTROL END`. A value _cond_ is popped off, and the block only runs
if _cond_ is nonzero; otherwise, it's skipped.

    INPUT N

    COMMENTARY INITIALIZE
        If N % 2 is nonzero...
    COMMENTARY TERMINATED
    PUSH BI
    STACKTOP MODULO
    CONTROL IF
        COMMENTARY INITIALIZE
            ...output "odd".
        COMMENTARY TERMINATED
        PUT XXX:I I I
        OUTPUT CH
        PUT XXX:I NUMBERZERO NUMBERZERO
        DO COPY
        OUTPUT CH
        OUTPUT CH
    CONTROL END

To execute different code if the condition is true or false, use
`CONTROL OTHERWISE` at the same level as the corresponding `CONTROL IF` and
`CONTROL END`. This time, if _cond_ is nonzero, the first part of the block
runs; otherwise, the second part of the block runs.

    INPUT N

    COMMENTARY INITIALIZE
        If N % 2 is nonzero...
    COMMENTARY TERMINATED
    PUSH BI
    STACKTOP MODULO
    CONTROL IF
        COMMENTARY INITIALIZE
            ...output "odd".
        COMMENTARY TERMINATED
        PUT XXX:I I I
        OUTPUT CH
        PUT XXX:I NUMBERZERO NUMBERZERO
        DO COPY
        OUTPUT CH
        OUTPUT CH
    CONTROL OTHERWISE
        COMMENTARY INITIALIZE
            Otherwise, output "even".
        COMMENTARY TERMINATED
        PUT XXX:I NUMBERZERO I
        OUTPUT CH
        PUT XXX:I I INTEIGHT
        OUTPUT CH
        PUT XXX:I NUMBERZERO I
        OUTPUT CH
        PUT XXX:I I NUMBERZERO
        OUTPUT CH
    CONTROL END

Bespoke also has two different kinds of loops: `CONTROL WHILE` and
`CONTROL DOWHILE`; these loops also start a block that ends with `CONTROL END`.
Both loops pop off a value _cond_, and the loop only continues if _cond_ is
nonzero; otherwise, it's skipped.

The difference is in when _cond_ is popped off. `CONTROL WHILE` pops _cond_ at
the beginning...

    PUSH NUMBERZERO

    COMMENTARY INITIALIZE
        Start the loop if the top value is less than 10.
    COMMENTARY TERMINATED
    DO COPY
    PUT XX:I NUMBERZERO
    STACKTOP LT
    CONTROL WHILE
        COMMENTARY INITIALIZE
            Output the top value, followed by a newline.
        COMMENTARY TERMINATED
        DO COPY
        OUTPUT N
        PUT XX:I NUMBERZERO; OUTPUT CH

        COMMENTARY INITIALIZE
            Add 1 to the top value,
            and keep looping while the top value is less than 10.
        COMMENTARY TERMINATED
        STACKTOP PLUSONE
        DO COPY
        PUT XX:I NUMBERZERO
        STACKTOP LT
    CONTROL END

    COMMENTARY INITIALIZE
        Output: "0 1 2 3 4 5 6 7 8 9".
    COMMENTARY TERMINATED

... and `CONTROL DOWHILE` pops _cond_ at the end.

    PUSH NUMBERZERO

    COMMENTARY INITIALIZE
        The loop will start unconditionally.
    COMMENTARY TERMINATED
    CONTROL DOWHILE
        COMMENTARY INITIALIZE
            Output the top value, followed by a newline.
        COMMENTARY TERMINATED
        DO COPY
        OUTPUT N
        PUT XX:I NUMBERZERO; OUTPUT CH

        COMMENTARY INITIALIZE
            Add 1 to the top value,
            and keep looping while the top value is less than 10.
        COMMENTARY TERMINATED
        STACKTOP PLUSONE
        DO COPY
        PUT XX:I NUMBERZERO
        STACKTOP LT
    CONTROL END

    COMMENTARY INITIALIZE
        Output: "0 1 2 3 4 5 6 7 8 9".
    COMMENTARY TERMINATED

If the loop needs to be skipped prematurely, `CONTROL B` can be used during the
loop to "break" it.

    PUSH NUMBERZERO
    PUSH I
    PUSH BI
    PUSH TRI
    PUSH FOUR
    PUSH FIFTH

    DO COPY
    CONTROL WHILE
        COMMENTARY INITIALIZE
            If the top value is 3 (i.e. if the top value minus 3 is zero),
            skip the loop entirely.
        COMMENTARY TERMINATED
        DO COPY
        PUSH TRI
        STACKTOP MINUS
        STACKTOP F
        CONTROL IF
            CONTROL B
        CONTROL END

        OUTPUT N
        DO COPY
    CONTROL END

    COMMENTARY INITIALIZE
        Output: "5 4".
    COMMENTARY TERMINATED

## Functions

Like many other programming languages, Bespoke has functions! Functions can be
called at any point in the program to repeat the same commands. They're defined
with `CONTROL FUNCTION`, and called with `CONTROL CALL`.

To serve as the names of the functions, both of these commands take multi-digit
numbers after them, in the same way as the `PUT` command. (In fact, because they
are considered function names, you could think of them as multi-digit _names_ if
you'd like! But keep in mind that _word lengths_, not the names themselves, are
what matters here.)

    COMMENTARY INITIALIZE
        Define a function that prints "BOOM" with a newline.
    COMMENTARY TERMINATED
    CONTROL FUNCTION XX:DISPLAY BOOM
        PUT XX:SEXTET SEXTET
        OUTPUT CH
        PUT XX:SEVENTH DIGITNINE
        DO COPY
        OUTPUT CH
        OUTPUT CH
        PUT XX:SEVENTH SEVENTH
        OUTPUT CH
        PUT XX:I NUMBERZERO
        OUTPUT CH
    CONTROL END

    PUSH I
    OUTPUT N
    PUT XX:I NUMBERZERO; OUTPUT CH

    COMMENTARY INITIALIZE
        Call that function.
    COMMENTARY TERMINATED
    CONTROL CALL XX:DISPLAY BOOM

    PUSH BI
    OUTPUT N
    PUT XX:I NUMBERZERO; OUTPUT CH

    COMMENTARY INITIALIZE
        Call the function again.
    COMMENTARY TERMINATED
    CONTROL CALL XX:DISPLAY BOOM

    PUSH TRI
    OUTPUT N
    PUT XX:I NUMBERZERO; OUTPUT CH

    COMMENTARY INITIALIZE
        Output: "1 BOOM 2 BOOM 3"
    COMMENTARY TERMINATED

At the end of the function, control flow returns to just after where the
function was called. To return from a function early, use `CONTROL RETURN`.

    COMMENTARY INITIALIZE
        Define a function that prints the square root of a number.
        If the number is less than zero, return early.
    COMMENTARY TERMINATED
    CONTROL FUNCTION XXX:PRINT SQUARE ROOT
        DO COPY
        PUSH NUMBERZERO
        STACKTOP LT
        CONTROL IF
            CONTROL RETURN
        CONTROL END

        COMMENTARY INITIALIZE
            The square root of N
            is N to the power of -2.
        COMMENTARY TERMINATED
        PUSH NUMBERZERO PUSH BI STACKTOP MINUS
        STACKTOP POW
        OUTPUT N
    CONTROL END

    COMMENTARY INITIALIZE
        Call the function on the user's input.
    COMMENTARY TERMINATED
    INPUT N
    CONTROL CALL XXX:PRINT SQUARE ROOT
