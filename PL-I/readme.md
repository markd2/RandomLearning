# PL/I

¬

To insert the PL/I "not" (NOT) character `¬`: `Ctrl-X 8 [RET] 00ac [RET]` . On IBM-ecosystem keyboards,
it's Shift-6.

But be careful. If you save as UTF-8, then that character turns in to a two-character thingie that
confuses the compiler.

In emacs, can C-x RET f  and then change the file coding sytem to iso-8859-1.

Also can pass some compiler flags and use ^= instead (all of the samples use ^=, but I kind
of want to be authentic (young. #starCitizen))

emacs M-x auto-revert-mode for the listing file


(tmux tricks - split vertically with ^B % , switch with ^B o
)

Maybe doing Advent of Code 2026 in PL/I.

Good lord why? 

Two reasons.  First is I've been PL/I curious / adjacent in my past.  
Taking summer classes at UALR in high school (FORTRAN and VAX assembly), 
all my peers were doing their CS classes mostly in PL/I on the campus
VAX cluster.  It looked :alot: like Pascal, which I already knew, so I
didn't pay it much heed.  Plus I was a know-it-all punk.  _(as opposed to
now where I'm a know-it-all punk old guy)_

These days (late 2026) I'm volunteering at a [Computer History Museum](https://lssmuseum.org)
where we have VAXen **and** a lot of working IBM mainframes. And of course
we have PL/I on those.  I eventually want to program everything in the
building, so I'll want PL/I to program these guys on.

Plus [Advent of Code](https://adventofcode.com) is a great way to get over the hump of first using a
new language.  All you need is the baseline "get the thing installed, write
a hello world, open and read a file" and you're off to the races.  
Early AoC problems can often be solved with accumulator variables.  That gives
some time figuring out how data structures and algorithms are expressed in
the language. Sometimes I hit a very tall barrier and give up (like for FORTRAN needing
a dictionary/associative-array/hash table, given kind of annoying string
handling in the language).  Or what most often happens is December gets complicated because
of the crazy music schedule and I end up no longer having the time.  It's all love, though.

# Deets

Interesting books:
  * "Programming for Poets, A gentle Introdcution Using PL/I" - what it says on the tin.  It's a
    REALLY good (at 15% into it) intro for non-programmers who want to learn how program logic
    works.  Plus it's a very gentle introduction to the language.
  * "Programming Languages (Comptuer Science Series)" - a comparison / cookoff between ALGOL,
    FORTRAN, COBOL, PL/I, RPG, and SNOBOL(!).  Each language gets a technical deep-dive of features.
    Then there's three over-arching problems which each get implemented in several languages, with
    a compare-and-contrast.  PL/I ended up second-best in about everything. Not as good as the
    specialized languages (like FORTRAN for math and COBOL for businessy stuff), but a close
    second.

## Compiler

[Iron Spring](https://iron-spring.com) has a PL/I compiler for Linux. There's not a native one for
the Mac (which is my usual daily driver).  I have access to VAXen and
IBM mainframes here at the museum.  So I could run simh or hercules at
home, but I kind of want to stick with comfortable tools.  Absorbing
a new language, especially one that's a chonker like PL/I, will be enough.

I've gotten that installed.  Files in this directory are pl/i playing, and
advent of code jazz will be over at my somewhat embarassing [Advent of Code Repo](https://github.com/markd2/adventofcode).

## Emacs Mode

No pl1 mode in the standard emacs package ecosystem. There is a mode at 
https://github.com/marcoxa/iron-main . Do a `M-x package-vc-install`, then
paste in that URL.  Finally, add this verbage to your `.emacs.`:

```
(require 'pl1-mode)
(add-to-list 'auto-mode-alist '("\\.\\(pli\\|pl1\\)\\'" . pl1-mode))
```

To insert the PL/I "not" (NOT) character `¬`: `Ctrl-X 8 [RET] 00ac [RET]` . On IBM-ecosystem keyboards,
it's Shift-6.


## Building

There's a makefile here taken from "SA_Make" from the iron-spring samples
directory, that compiles a stand-alone sample linking against the PL/I
library (not anything C-related).  I'm planning on staying inside the 
iron-spring ecosystem, so that's ok.  `make blah` is good enough.


# Language Stuffs

- if `get list (number1, number2)` seems to hang, be sure to enter enough stuff to satisfy all of if.
  e.g. something like `1234 2345 [RET]`. It seems to want a space after things. Strings need to
  be delimited with single quotes
- print with `put skip list`
- numbers will print in scientific notation. Use `fixed(numvar)` to print out decimal styles
  (truncating decimals)
- declare string with `declare (str) character(100) varying;`
- typos in varaible names are implicitly given types.  got bitten by that...

Can set initial values with `initial`

```
    declare (y, t) fixed initial(0, 0);  // positional initialization- getting warning for this
    declare x fixed initial(0);  // one
    declare oogie(10) fixed init((10) 0);  // expand array value with repeat factor
    declare colors(3) character(10) init('red', 'green', 'blue');  // positional init of strings
```

And can make static values that persist in procedures with STATIC. AUTOMATIC is the default.

```
    declare blahxy fixed static initial(0);
```

Can enable array bounds checking with

```
(subscriptrange):
florbmonster: procedure options(main);
    declare flong(100) fixed;
    on subscriptrange do;
        put skip list ('oops all subscripts');
        stop;
    end;

    flong(101) = 23;
end florbmonster;
```


### Misc

Comments are `/* ... */`, newlines ok.  Can't nest.

repeat after me: THEY DO NOT NEST.

Whitespace between tokens is fine, as are newlines. Jsut don't split an element (like a keyword or
literal string)

Declare values like `declare blah decimal;`.  Also `declare (oop, ack)
character(100) varying` - the parentheis are factoring-parens, so the
type/options are applied to each of the goodies in the parens.

FIXED is also a data type, for integer values, to be printed as integer values without needing
"FIXED(x)". has automatic promotion to DECIMAL.

Can have multiple dimensions of arrays: `declare scores(10,5,20)`.  Is possible to overflow something
with too big of arrays (managed to segv the compiler by doing a fixed overflow with a redonk number
of dimensions, like 10,10,10,10,10,10...)

BEGIN starts a new scope block, can declare variables and whatnot.  Variables declared inside
only exist inside the block.  Can put variable declarations closer to use.

labels declared in a procedure or block will be used. If one isn't used in the block, then
enclosing blocks are searched.

can make dynamic arrays by using blocks "dynamic dimensioning", allows arrays to be sized
exactly right.


### loops

```
    printloop: do loopcount = 1 to 3 by 1;
        get list (st);
        put skip list (st);
        end printloop;
    end program;
```

can of course use variables for things, and can elide the 'by 1' _(get one free)_

while loop ('conditional loop') syntax  (the parens are important and easy to forget)

```
blork: do while (i < 10);
    i = i + ;
end blork;
```

The label is optional:

```
do i = 1 to length(a);
    blah;
end;
```

if not want to terminate everyting with a space (instead use CR), do

```
        get edit (value) (L);
```

Also, "do at least once"

```
    do until (k > 20);
        put skip list (k);
        k = k + 1;
    end;
```

### more labels

can have labels with numbers, and then be able to branch to one of them
based on an expression.

```
    goto splunge(i);

    stop;

    splunge(1):
        put skip list ('at 1');
    splunge(2):
        put skip list ('at 2');
    splunge(3):
        put skip list ('at 3');
    splunge(4):
        put skip list ('at 4');
    splunge(5):
        put skip list ('at 5');
    splunge(6):
        put skip list ('at 6');
    done:
        put skip list ('all done!');
```

"the unsubscripted label name represents the implicit declration
of a label array constant"

can also store label names into variables and use that for displach:

```
    declare spork label;

    if i = 1 then do;
        spork = oop1;
    end; else if i = 2 then do;
        spork = oop2;
    end; else do;
         spork = oop3;
    end;

    goto spork;
    ...
    oop1:
        ...
    oop2:
        ...
    oop3:
        ...
```

### ifs

```
if i <= 3 | i >= 7 THEN DO; 
    put skip list (value);
end;
```

The DO;END; is like bracing an if in C (and prevents the same classic class of errors).
Could do `IF BLAH THEN OOP; ELSE ACK;`

to 'continue' in a loop, use ITERATE;

```
    do i = 1 to length(route);
        if substr(route, i, 1) = ' ' then iterate;
        put skip list (i, substr(route, i, 1));
    end;
```

to `break` in a loop, use LEAVE

out of a simple loop

```
    do i = 1 to 10;
        if i = 5 then leave;
        put skip list (i);
    end;
```

or breaking out of nestage

```
    oof:
    do i = 1 to 5;
      do j = 1 to 3;
        if i = 3 & j = 2 then leave oof;
        put skip list (i, j);
      end;
    end;
```


### comparisons

for string comparisons, the shorter string is padded with spaces.  spaces always sort
lexically less than everything else.  digits sort after letters.

sort order:

```
'b' . < ( + & $ * ) ; ¬ - / , % _ > ? : # @ ' = " A-Z 0-9
```

### I/O

`PUT SKIP LIST (VAR);` prints out var.  do `FIXED(VAR)` if you're getting unwanted scientific notation.

Literals are ok,  `put skip list ('greeble bork');`

Print out multiple values with `PUT SKIP LIST (OOP, ACK, BILL);`

`GET LIST (var);` - can also have multiple variables in there.  `GET LIST (oop, ack, blorf);`  You need
to terminate each entry on the terminal, and also enclose it with quotes (see below way to not have
to do that)

They print out in tab stops. five columns is standard. (poet-book) "PL/I has very elaborate and flexible
facilities for formatting output", which I'll get to eventually. Appendix B.4 has some more info

When entering values, put a space after the name
```
'oop' |----
'ack' |----
'greeble' |----
```

The "SKIP" is what gives a newline before printing.  Omit to append to current output line.

Formatted I/O with `PUT [SKIP] EDIT (list of values)(list of formats)`, same number of items
in each list. Maybe more in the formats if you use X(w).

* `A(w)` - print a stiring in the next w positions (left-justified). only prints w if length(x) is
  too long, or space-pads
* `F(w,d)` - d digits to the right of the decimal point in column width of w. right-justified and ancient.
  be sure to account for decimal point and leading minus signs in your column width.
* `X(w)` - skip next w positions.

e.g. 

```
    put skip edit ('hello', 3.14159)(A(5), F(6,3));
...
hello 3.142
```

"card-image input", using GET EDIT to get string values without having to quote them at the terminal,
and then can do substr to get at various sub parts of it.  e.g.
```
    get edit (hoover) (col(1),a(80));
```

To get interactivity (that is, you can see puts and then enter for a get) via

```
    declare sysin file stream input env(interactive);
    declare sysprint file stream output env(interactive);   _(this might be a no-op)_
```

Reading humungous strings will blast out the default 120 character record size.
Embiggen with

```
    declare sysin file stream input env (v text recsize(4096));
```

#### EOF

Rather than having sentinal values in the data stream to know when to stop processing,
 can use `ON ENDFILE GO TO target-name;`



### String Stuffs

`varying` in a string declaration means it can have any length up to (or equal) to its
dimension. Tis incldues a two-byte hidden link prefix in memory.

`||` is the concatenation operator


substr - selects certain characters from a string value. 

`SUBSTR('hoover', 2, 3);` is 'oov'

Can be on the left as well: `SUBSTR(x, 2, 4) = 'hallo'` - will replace character 2,3,4,5 with "hall".
If the rhs is shorter, the lhs portion is filled with blanks.  Does not insert or delete characters,
just overwriters.  To delete/insert, need to rebuild the string with substr/length/||.

no character indexing (unless you play PREFIX games, but then it kind of breaks with
VARYING), so for `x(17)` you'd do `SUBSTR(x, 17, 1)`

### Some built-in functions

abs, atan, ceil (floor(x) + 1), cos, exp, floor, length, log, log10, mod(n/d), round, sin, sqrt,
substr, tan,

date: current date as a string of 6 characters.  can call as `date` or `date()`

time: 9 characters, hhmmssttt - ttt is milliseconds

max(a,b,c,d...)

min(a,b,c,d...)

repeat('-=', 20)


### Subroutines / User-Defined Functions

The poet book omits these through the narrative, but visiting in section B.9. (BNice...)

(I like the explanation of "personalizing the language for a particular type of program")

function procedure - can be used in expression, and (unprefixed?) procedures that are 
invoked by a CALL.

"see the conway-gries primer or introduction"

Example procedure. 

```
    swap: procedure(x, y);
        declare (x, y) fixed;
        declare t fixed;
        t = x;
        x = y;
        y = t;
    end swap;
```

Parameters passed by reference, unless the types differ, in which
case they're put into temporaries and effectively passed by value.
There is a BYVALUE you can decorate parameters with, but iron spring doesn't do it.

character(*) must be used for string parameters.  A(*) for one-D array, A(*,*) for two.
EXCEPT in the Iron spring compiler - that area is still being worked on. You can 
specify a fixed size in the parameter list and have array passing be reliable.


This needs to be inside the program: `options(main); end;` block.  Also could do

```
fnord: procedure options(main);
main/subprocedures
end fnord;
```

Can also RETURN out of the middle of a procedure.

Iron Spring seems to be RECURSIVE by default.  On IBMs (apparently)
you need to do

`factorio: procedure(n) returns(fixed) recursive;`

to have it use stack space instead of static allocation.

```
    declare (n, i) fixed;
    get list (n);
    fmb: begin;
        declare weight(n) float;
```

though iron mountain compiler seems to be blow up. Kind of weird - whatever is
entered for N, we get a bad pointer address there.

Functions work similarly with the returns(type) and an argumentative return.


```
Factorio: procedure(n) returns(fixed);
    declare n fixed;

    if n <= 1 then
        return(1);
    else
        return(n * factorio(n-1));
end factorio;
```

when declared

### Structs and and whatnot

a way of doing data structures with dynamic allocation (say making a tree or linked list)

```
    declare pointArray(10) pointer;
    declare p pointer;

    declare 1 point based(p),
        2 x fixed,
        2 y fixed;

    do i = 1 to 10;
        allocate point set(pointArray(i));
        pointArray(i)->x = i * 3;   /* pointArray(i)->point.x is the full syntax */
        pointArray(i)->y = i * 4;
    end;

    put skip list (pointArray(2)->x);

    do i = 1 to 10;
        free pointArray(i)->point;
    end;
```

knowing the count ahead of time (maybe can use BEGIN blocks to make more flexible):

```
    declare 1 points(10),
        2 x fixed,
        2 y fixed;

    do i = 1 to 10;
        points(i).x = i;
    end;
```

### Select-when

There's different froms of the select statement, running statements baed on the result
of a test.

Two forms:  expressions tested for truthiness / falsiness.  Other is whether have the same
values as another expression (a.k.a. the select-expression)
Both have an OTHER[WISE] catch-all

First form omits the select-expression:

```
    select;
        when (a = 2) x = 12;
        when (a = 3) x = 14;
        otherwise x = a;
    end;
```

WHEN expressions are evaluated in order.  Expression inside of a when might be evaluated in
any order (or not at all - looks like short-circuiting)

ANY lets picking from a set of values (OR-style), or prefix with ALL (AND-style)

Apparenlty this is a VAX extension
```
        when any (a=10, a=20, a=30) put skip list ('florbz');
        when all (a > 90, a < 95) put skip list ('flallal');
```

Iron Spring and IBM do something like

```
    select;
        when (a=10, a=20, a=30) put skip list ('florbz');
        when (a=50) put skip list ('flor5z');
        when (a=60) put skip list ('flor6z');
        when (a=70) put skip list ('flor7z');
        when (a=80) put skip list ('flor9z');
        when (a=90) put skip list ('flor8z');
        when (a > 90 & a < 95) put skip list ('flallal');

        otherwise put skip list ('.');
    end;
```

also using select-expression
```
    select(a);
        when (50) put skip list ('glong');
        when (60, 61, 62) put skip list ('glorp');
    end;
```

(iron spring doesn't support WHEN ANY and WHEN ALL)

Runtime error if you don't hit a WHEN inside a select.



