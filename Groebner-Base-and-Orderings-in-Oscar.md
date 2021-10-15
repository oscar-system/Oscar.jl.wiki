## Dates: 4-8 Oct 2021 (10:30 am - 6:30 pm)

## Location: TU Kaiserslautern Building 48, Room 419

## Participants

* Anne Frühbis-Krüger
* Matthias Zach
* Janko Boehm
* Hans Schönemann
* Dan Schultz
* Rafael Mohr (Remote)
* Jordi Welp
* Christian Eder (Remote)
* Julien Schanz
* Wolfram Decker
* Claus Fieker
* William Hart
* ~~Coronavirus~~ (*)

## Topics

1. Local and global orderings and module orderings interface (Monday)
2. Local rings interface
3. Noncommutative Groebner bases
4. Documentation
5. LibSing library interface
6. Groebner Bases examples database
7. Short presentations on Groebner basis applications/algorithms by participants (Wednesday)

## PolynomialRing/Module orderings : TODO list

* Add test cases for poly ring orderings that are NOT specified by a symbol
* ~~add missing monomial orderings~~
* ~~add weight vectors~~
* ~~add module orderings (combined with monomial orderings via concatenation)~~
* ~~add documentation for monomial orderings (incl. block and weighted orderings)~~
* ~~Fix _isless functions for weighted orderings (for sorting MPolys with specified ordering)~~
* ~~add documentation for module orderings~~
* add singular_assure for modules (Janko + student are working on this)
* add std for modules (Janko + student are working on this)
* Groebner basis for ideals use new orderings
* implement leading_ideal, etc. for orderings that are NOT specified by a symbol
* ~~make the function weights accept new orderings~~
* ~~add Block matrices to AbstractAlgebra~~
* add weight matrices for block orderings
* ~~print module orderings better~~

(*) We will use the [TU Kaiserslautern Intake](https://kontaktverfolgung.uni-kl.de/) to register all participants when they arrive/depart, for contact tracing. 

## Noncommutative Groebner bases: TODO list

* ~~implement the computation of partial Groebner bases in an updatable way, i.e. if the Groebner basis has been computed up to degree 3 and you need it up to degree 4, the already known elements should be reused.~~
* make the Groebner basis computation more efficient
* implement ideals in free associative algebras
* implement quotients of free associative algebras by ideals
* can it be useful to make ideals updatable? i.e. given an ideal where I know part of the Groebner basis and I want to add a new relation to the ideal, can I save computation time by reusing the known Groebner basis? 


## Progress

 * Matthias has written some documentation on existing code and the implementations that we wish to have in the following [branch](https://github.com/HechtiDerLachs/Oscar.jl/tree/Local_rings_and_space_germs) of a fork of Oscar. This is also thought for documenting our discussions on the topic. Anne will contribute some more things on the implementation of various space germs.

* Bill and Hans implemented module orderings at the Oscar level, see [this pull request](https://github.com/oscar-system/Oscar.jl/pull/723).

* Dan and Julien implemented the Free Associative Algebra and basic arithmetic in Oscar and started documentation thereof.

* Basic Groebner basis computation in Free Associative Algebras works via a simple Buchberger Algorithm

* Matthias has sketched the beginning of a framework on localizations of (free polynomial) rings on multiplicatively closed sets 
  in the file [mpoly-localizations.jl](https://github.com/HechtiDerLachs/Oscar.jl/blob/Local_rings_and_space_germs/src/Rings/mpoly-localizations.jl). Probably, the previous implementations due to Raul can be ported to such a more general framework.

* Anne has sketched the beginning of a framework for space germs, built on top of the localization at complements of maximal/prime ideals.
  For the first parts thereof, see Matthias [branch](https://github.com/HechtiDerLachs/Oscar.jl/tree/Local_rings_and_space_germs). 

## Open questions that we need to discuss

 * Will there be a construction of fraction fields for rings without gcd? Dan says yes. 
 * Related to that: Do we want to implement localizations of quotient rings directly? Or do we want to factor the implementation through localizations of free polynomial rings, localizations of ideals and subsequent quotients? Current answer: Internally, we want to factor through localization and subsequent quotient, but we plan to provide not just factorrings of localizations (according to the internal implementation), but also localizations of quotient rings (reducing to the internal implementation as localization commutes with forming a factor ring).