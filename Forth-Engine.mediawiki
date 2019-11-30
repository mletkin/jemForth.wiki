The heart of the jemForth system is the hierarchy of forth engine classes.
=JemEngine=
This is the base class. It contains 
*the forth interpreter and compiler
*some needful constants
*the implementation of return stack manipulating forth words
*basic I/O hooks
*the implementation of some basic forth words
*IDE support through the Incpectable interface
*fields for dictionary, return and data stack
The jemEngine class should only code that ist common to all thinkable forth variants
jemForth shall provide. Currently the only complete implementation is the Forth-83 variant.
Implementations of figForth, ANS Forth, Forth 2012 or what ever might interesting should be
possible using the JemEngine class.
=ForthEngine=
Contains only constants for forth word definitions in addition to the JemEngine from which it is
derived. This is obviously the way a java class should NEVER be designed - why?

The word definitions shall be separated from the engine core to keep the core as small as possible.
The usual way would be using a java enum. But that would have made it difficult to define proper
visibility for the word implementations. The constants in the ForthEngine class are protected, so every
derived engine may use the constants but nobody outside may. It would also be possible to define private
comstants for special engine specific words. You could do this by defining the enums as protected member classes
and maybe that will be done in a future version.
=Forth83Engine=
This is the implementation of a 8bit Forth-83 system. It
*adds (nearly) all words defined in the Forth-83 standard to the (default) dictionary.
*defines fields that implement forth-83 specific user variables such as blk hld scr and span.*instantiates the block buffer subsystem used for standard forth access to the mass storage (such as hard or floppy disks).
*adds some helpful words not contained in the Forth-83 standard.
Since it is derived from the JemForth engine, it supports number system prefixes like the dollar-sign
for hex numbers. This is a convenient way to define number literals in a specific numeral sytem without 
changing the base variable every time. This does not break the standard it only extends it. 

