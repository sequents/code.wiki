# Simply typed lambda calculus: Nat/Fin/Elem, smallstep reduction, KAM(0) & C(E)K machines

* [DeBruijn](https://plfa.github.io/DeBruijn/) chapter of PLFA (& surrounding chapters)
* [STLC](https://softwarefoundations.cis.upenn.edu/plf-current/Stlc.html) chapter of SF (& surrounding chapters)
* [Swierstra, "From Mathematics to Abstract Machine: A formal derivation of an executable Krivine machine"](https://arxiv.org/abs/1202.2924)
  * [Idris port](https://github.com/clayrat/sequent-calc/tree/master/src/KAM/Alg)
* SECD machine:
  * Landin, "The mechanical evaluation of expressions"
  * [Danvy, "A Rational Deconstruction of Landin's SECD Machine"](http://www.brics.dk/RS/03/33/)
* Machines for strong reduction:
  * [Gregoire, Leroy, "A Compiled Implementation of Strong Reduction"](https://xavierleroy.org/publi/strong-reduction.pdf)
  * Cregut, "Strongly Reducing Variants of the Krivine Abstract Machine"
  * Kluge, "Abstract Computing Machines" (sec 6.4)
  * https://github.com/clayrat/sequent-calc/tree/master/src/Lambda/Untyped/Strong

## Homework

* Напишите call-by-value и сильную (CBN или CBV) small-step редукции для `Lambda.STLC`
* Посмотрите на реализацию SECD-машины в `Lambda.STLC.SECD`. Можно ли переписать её проще в стиле KAM/CEK?