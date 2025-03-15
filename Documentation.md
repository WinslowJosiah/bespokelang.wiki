## Data

The only form of data in Bespoke is the number. Numbers are integers which can
be as large or as small as needed, and they can be negative or positive (or
zero). Bespoke offers two places to store numbers: the **stack** and the
**heap**.

The **stack** is a Last In, First Out (LIFO) data structure; numbers are pushed
onto the top of the stack, and popped off the top of the stack. Various
operations can also be done to move values around within the stack.

The **heap** is a data structure that maps addresses to values; any number can
be used as an address, and values can be stored to and retrieved from the heap
by their address.

## Instruction format

Bespoke programs are a series of words, in any natural language. Before a
program runs, the lengths of each of its words are counted and converted to a
series of digits, which encode the instructions. An _n_-letter word will be
converted to:

- The digit _n_ if _n_ < 10
- The digit 0 if _n_ = 10
- Two consecutive digits if _n_ > 10 (e.g. a 12-letter word is converted to the
digits 1, 2)

Apostrophes can be used within words, and they do not count towards the word
length; for example, the word `couldn't` will be converted to 7. Only alphabetic
characters and apostrophes are considered part of a word; all other characters
are ignored and treated as word separators.

Once the words are converted to digits, certain sequences of digits will
represent the different instructions; for example, the digit sequence `47` will
push 7 onto the stack when run, and the digit sequence `24` will duplicate the
top value of the stack.

## "Mnemonics"

To make the instructions easier to explain and use, these docs will use a set of
"mnemonic" words to represent each instruction; for example, the digit sequence
`24` will be represented with `DO COPY` (to get across the idea that it
duplicates the top value of the stack).

Some instructions take numbers as arguments, and these docs will represent these
numeric arguments with the following mnemonics:

| Number | Mnemonic     |
| ------ | ------------ |
| 1      | `I`          |
| 2      | `BI`         |
| 3      | `TRI`        |
| 4      | `FOUR`       |
| 5      | `FIFTH`      |
| 6      | `SEXTET`     |
| 7      | `SEVENTH`    |
| 8      | `INTEIGHT`   |
| 9      | `DIGITNINE`  |
| 0      | `NUMBERZERO` |

For example, the digit sequence `47` (which pushes 7 onto the stack) will be
represented with `PUSH SEVENTH`.

Keep in mind that these mnemonic words are simply a useful abstraction; _any_
words of the same length will work the same way.

## Instructions

There are 10 different "categories" of instructions, based on their first digit.
Each category deals with a different type of instruction.

### 1: Heap storage/retrieval (`H`)

#### `11` (`H V`); `13` (`H LDV`); `15` (`H LOADV`); `17` (`H LOADVAL`); `19` (`H LOADVALUE`)

Pop _addr_ from the stack; then, push the value at heap address _addr_ onto the
stack. If no heap value exists at that address, the number 0 is pushed instead.

`11`, `13`, `15`, `17`, and `19` all represent this instruction; the choice of
which one to use is just a matter of taste.

#### `12` (`H SV`); `14` (`H STRV`); `16` (`H STOREV`); `18` (`H STOREVAL`); `10` (`H STOREVALUE`)

Pop _addr_ then _val_ from the stack; then, store _val_ at heap address _addr_.

`12`, `14`, `16`, `18`, and `10` all represent this instruction; the choice of
which one to use is just a matter of taste.

### 2: Stack manipulation (`DO`)

#### `21` (`DO P`)

Pop the top value from the stack.

#### `22` (`DO PN`)

Pop _n_ from the stack; then, remove the *n*th value from the top of the stack.

If _n_ is negative, the *n*th value from the bottom of the stack is removed
instead. _n_ cannot be 0.

#### `23` (`DO ROT`)

Pop _n_ from the stack; then, move the top value of the stack to the *n*th
position from the top. This effectively "rotates" the top values of the stack,
hence the `DO ROT` mnemonic.

If _n_ is negative, the top value of the stack is moved to the *n*th position
from the bottom instead. _n_ cannot be 0.

#### `24` (`DO COPY`)

Push a copy of the top stack value onto the stack. This effectively duplicates
the top value of the stack.

#### `25` (`DO COPYN`)

Pop _n_ from the stack; then, push a copy of the *n*th value from the top of the
stack onto the stack.

If _n_ is negative, the *n*th value from the bottom of the stack is copied
instead. _n_ cannot be 0.

#### `26` (`DO SWITCH`)

Switch the order of the top two values of the stack.

#### `27` (`DO SWITCHN`)

Pop _n_ from the stack; then, switch the top value of the stack with the *n*th
value from the top of the stack.

If _n_ is negative, the *n*th value from the bottom of the stack is switched
with instead. _n_ cannot be 0.

#### `28` (`DO TURNOVER`)

Reverse the order of the stack.

#### `29` (`DO TURNOVERN`)

Pop _n_ from the stack; then, reverse the order of the top _n_ values of the
stack.

If _n_ is negative, the bottom _n_ values are reversed instead. If _n_ is 0,
nothing happens.

#### `20` (`DO ROTINVERSE`)

Pop _n_ from the stack; then, move the *n*th value from the top of the stack to
the top. This effectively "rotates" the top values of the stack, but in the
opposite direction of `DO ROT`, hence the `DO ROTINVERSE` mnemonic.

If _n_ is negative, the *n*th value from the bottom of the stack is moved to the
top instead. _n_ cannot be 0.

### 3: Push multi-digit numbers (`PUT`)

This instruction will push a multi-digit number onto the stack. The digit after
`PUT` will be the number of digits the number has (for this purpose, 0
represents 10); the digits after that will be the digits of the number to push.

Here are some examples of valid `PUT` commands:

| Digits         | Mnemonic                                                                        | Number Pushed |
| -------------- | ------------------------------------------------------------------------------- | ------------- |
| `315`          | `PUT X:FIFTH`                                                                   | 5             |
| `3210`         | `PUT XX:I NUMBERZERO`                                                           | 10            |
| `33123`        | `PUT XXX:I BI TRI`                                                              | 123           |
| `3516180`      | `PUT XXXX:I SEXTET I INTEIGHT NUMBERZERO`                                       | 16180         |
| `306283185307` | `PUT XXXXXXXXXX:SEXTET BI INTEIGHT TRI I INTEIGHT FIFTH TRI NUMBERZERO SEVENTH` | 6283185307    |

If you want to push numbers longer than 10 digits, you must use the `9`
(`CONTINUED`) command immediately after this instruction.

### 4: Push single-digit numbers (`PUSH`)

This instruction will push a single-digit number onto the stack. The digit after
`PUSH` will be the number to push.

Here are some examples of valid `PUSH` commands:

| Digits | Mnemonic          | Number Pushed |
| ------ | ----------------- | ------------- |
| `42`   | `PUSH BI`         | 2             |
| `44`   | `PUSH FOUR`       | 4             |
| `47`   | `PUSH SEVENTH`    | 7             |
| `40`   | `PUSH NUMBERZERO` | 0             |

### 5: Input (`INPUT`)

#### `51` (`INPUT N`); `53` (`INPUT INT`); `55` (`INPUT INTGR`); `57` (`INPUT INTEGER`); `59` (`INPUT INTNUMBER`)

Take a number as input, and push it onto the stack.

`51`, `53`, `55`, `57`, and `59` all represent this instruction; the choice of
which one to use is just a matter of taste.

#### `52` (`INPUT CH`); `54` (`INPUT CHAR`); `56` (`INPUT STRING`); `58` (`INPUT STRINGCH`); `50` (`INPUT STRINGCHAR`)

Take a character as input, and push its Unicode codepoint onto the stack. If no
more characters are available from the input stream (e.g. end-of-file), push -1.

`52`, `54`, `56`, `58`, and `50` all represent this instruction; the choice of
which one to use is just a matter of taste.

### 6: Output (`OUTPUT`)

#### `61` (`OUTPUT N`); `63` (`OUTPUT INT`); `65` (`OUTPUT INTGR`); `67` (`OUTPUT INTEGER`); `69` (`OUTPUT INTNUMBER`)

Pop _n_ from the stack; then, output _n_ as a number.

`61`, `63`, `65`, `67`, and `69` all represent this instruction; the choice of
which one to use is just a matter of taste.

#### `62` (`OUTPUT CH`); `64` (`OUTPUT CHAR`); `66` (`OUTPUT STRING`); `68` (`OUTPUT STRINGCH`); `60` (`OUTPUT STRINGCHAR`)

Pop _n_ from the stack; then, output the *n*th Unicode codepoint as a character.
If _n_ is outside the range of Unicode codepoints, _n_ modulo 1,114,112 is used
instead (to bring _n_ into this range).

`62`, `64`, `66`, `68`, and `60` all represent this instruction; the choice of
which one to use is just a matter of taste.

### 7: Control flow (`CONTROL`)

#### `71` (`CONTROL B`)

Break out of the current `CONTROL WHILE` or `CONTROL DOWHILE` loop.

This immediately skips past the end of the loop, without testing a condition or
popping any values. This command is invalid outside of a loop.

#### `72` (`CONTROL IF`)

Start an "if" block, which should end in a `73` (`CONTROL END`) command.

An "if" block has two forms: "**if-end**" and "**if-otherwise-end**". The
"**if-end**" form has the general pattern `CONTROL IF ... CONTROL END`, and the
"**if-otherwise-end**" for has the general pattern
`CONTROL IF ... CONTROL OTHERWISE ... CONTROL END`.

"**if-end**": _n_ is popped from the stack, and if _n_ is nonzero, the body of
the block is run; otherwise, the block is skipped entirely.

"**if-otherwise-end**": _n_ is popped from the stack, and if _n_ is nonzero, the
body of the block is run from the start to just before the matching
`CONTROL OTHERWISE`; otherwise, the block is run from just after the matching
`CONTROL OTHERWISE` to the end.

#### `73` (`CONTROL END`)

End the current block.

#### `74` (`CONTROL CALL`)

Call a function that has previously been defined. The function's name is a
multi-digit number, represented in the same way as the `3` (`PUT`) command.

Here are some examples of valid `CONTROL CALL` commands:

| Digits    | Mnemonic                                    | Function "Name" |
| --------- | ------------------------------------------- | --------------- |
| `7419`    | `CONTROL CALL X:DIGITNINE`                  | 9               |
| `74232`   | `CONTROL CALL XX:TRI BI`                    | 32              |
| `7446130` | `CONTROL CALL XXXX:SEXTET I TRI NUMBERZERO` | 6130            |

If you want to call functions with names longer than 10 digits, you must use the
`9` (`CONTINUED`) command immediately after this instruction.

#### `75` (`CONTROL WHILE`)

Start a "while" loop, which should end in a `73` (`CONTROL END`) command.

At the start of the loop, a value _cond_ is popped from the stack, and the body
of the loop only runs if _cond_ is nonzero; otherwise, the loop is skipped past.
At the end of the loop, the loop runs again from the beginning, popping and
testing a new value of _cond_ to determine whether to continue looping.

In a `75` (`CONTROL WHILE`) loop, the _cond_ value is popped at the start of the
loop. In a `77` (`CONTROL DOWHILE`) loop, however, the _cond_ value is popped at
the end of the loop.

#### `76` (`CONTROL RETURN`)

Return from the current function. This command is invalid outside of a function.

#### `77` (`CONTROL DOWHILE`)

Start a "do-while" loop, which should end in a `73` (`CONTROL END`) command.

The first time through the loop, the body of the loop runs normally, without
first popping a value. At the end of the loop, a value _cond_ is popped from the
stack, and the loop runs again from the beginning if _cond_ is nonzero;
otherwise, the loop is skipped past.

In a `77` (`CONTROL DOWHILE`) loop, the _cond_ value is popped at the end of the
loop. In a `75` (`CONTROL WHILE`) loop, however, the _cond_ value is popped at
the start of the loop.

#### `78` (`CONTROL FUNCTION`)

Define a function, which should end in a `73` (`CONTROL END`) command. The
function's name is a multi-digit number, represented in the same way as the `3`
(`PUT`) command.

Here are some examples of valid `CONTROL FUNCTION` commands:

| Digits    | Mnemonic                                        | Function "Name" |
| --------- | ----------------------------------------------- | --------------- |
| `7819`    | `CONTROL FUNCTION X:DIGITNINE`                  | 9               |
| `78232`   | `CONTROL FUNCTION XX:TRI BI`                    | 32              |
| `7846130` | `CONTROL FUNCTION XXXX:SEXTET I TRI NUMBERZERO` | 6130            |

If you want to define functions with names longer than 10 digits, you must use
the `9` (`CONTINUED`) command immediately after this instruction.

#### `79` (`CONTROL OTHERWISE`)

This instruction will extend an "if-end" block into an "if-otherwise-end" block,
and is invalid anywhere else. See docs for `72` (`CONTROL IF`).

#### `70` (`CONTROL ENDPROGRAM`)

Immediately end the program. This will work even inside loops, blocks, and
functions.

### 8: Operations on stack values (`STACKTOP`)

#### `81` (`STACKTOP F`)

Pop _n_ from the stack; then, push 1 if _n_ is zero, and 0 otherwise. This
effectively "flips" a condition, and can be useful just before `72`
(`CONTROL IF`), `75` (`CONTROL WHILE`), or `77` (`CONTROL DOWHILE`).

#### `82` (`STACKTOP LT`)

Pop _b_ then _a_ from the stack; then, push 1 if _a_ < _b_, and 0 otherwise.

#### `83` (`STACKTOP POW`)

Pop _b_ then _a_ from the stack; then, push _a_ raised to the *b*th power.

If _b_ is negative, a root is calculated instead of a power (rounded down, not
truncated, to an integer). 0 to the power of 0 is considered to be 1. _a_ and
_b_ cannot both be negative.

#### `84` (`STACKTOP PLUS`)

Pop _b_ then _a_ from the stack; then, push _a_ + _b_.

#### `85` (`STACKTOP MINUS`)

Pop _b_ then _a_ from the stack; then, push _a_ - _b_.

#### `86` (`STACKTOP MODULO`)

Pop _b_ then _a_ from the stack; then, push _a_ modulo _b_.

The result will have the same sign as _b_. _b_ cannot be 0.

#### `87` (`STACKTOP PLUSONE`)

Pop _n_ from the stack; then, push _n_ + 1.

#### `88` (`STACKTOP MINUSONE`)

Pop _n_ from the stack; then, push _n_ - 1.

#### `89` (`STACKTOP PRODUCTOF`)

Pop _b_ then _a_ from the stack; then, push _a_ * _b_.

#### `80` (`STACKTOP QUOTIENTOF`)

Pop _b_ then _a_ from the stack; then, push _a_ / _b_ (rounded down, not
truncated, to an integer).

### 9: Continue multi-digit numbers (`CONTINUED`)

This instruction will continue a multi-digit number defined in an immediately
prior `3` (`PUT`), `74` (`CONTROL CALL`), or `78` (`CONTROL FUNCTION`) command.
It can even be used after another `9` (`CONTINUED`) command to push numbers with
even more digits.

The way to specify the digit continuation is the same as in the `3` (`PUT`)
command. For example, to push the number 1123581321345589, the `CONTINUED`
command can be used in this way (`301123581321 96345589` in digit form):

    PUT XXXXXXXXXX:I I BI TRI FIFTH INTEIGHT I TRI BI I
    CONTINUED XXXXXX:TRI FOUR FIFTH FIFTH INTEIGHT DIGITNINE

### 0: Comments (`COMMENTARY`)

This command allows for writing comments, which are ignored by the interpreter.

Comments start and end with `00` (`COMMENTARY INITIALIZE` /
`COMMENTARY TERMINATED`). Any digits/words can go in between the pair of `00`s -
even 0 itself (though two 0 digits next to each other will still end the
comment). The following is an example of how this can be used in a program:

    COMMENTARY INITIALIZE
        Calculate the squareroot of the top stack value.
    COMMENTARY TERMINATED
    PUSH NUMBERZERO
    PUSH BI
    STACKTOP MINUS
    STACKTOP POW

If needed, some sequence of the digits 1 through 9 can be placed in the middle
of each `00` (e.g. `010` or `04260`); this comment will end at the next
occurrence of that digit sequence. For example:

    COMMENTARY this is longer INITIALIZE
        This comment can contain multiple ten-letter words next to each other,
        unlike the COMMENTARY INITIALIZE syntax.
    COMMENTARY this is longer TERMINATED
