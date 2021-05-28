# Quench

A programming language. Goals/plans (in no particular order):

- quench my desire to make a programming language
- garbage collected
- immutability
- steal Clojure's awesome philosophy of focusing on [open data](https://web.cecs.pdx.edu/~mpj/pubs/96-3.pdf)
- probably [don't use namespaced map keys](https://vvvvalvalval.github.io/posts/clojure-key-namespacing-convention-considered-harmful.html)
- bless JSON
- refinement types
- make backward compatibility easier
- [rapid](https://wallabyjs.com/) [code](https://quokkajs.com/) [reloading](https://scattered-thoughts.net/writing/making-live-repls-behave/) development style, in the spirit of Common Lisp's [REPL-driven development](https://news.ycombinator.com/item?id=25620256) but without some of the drawbacks
- make [package management](https://medium.com/@sdboyer/so-you-want-to-write-a-package-manager-4ae9c17d9527) easier
- target JavaScript so it can be used everywhere you'd want to use a garbage-collected language
- maybe figure out some way to do threads too
- tackle the tradeoff between abstraction and understandability
- make testing pleasant to do, while acknowledging [the realities of testing](https://engineering.fb.com/2020/12/10/developer-tools/probabilistic-flakiness/)
- allow reasoning about the world at multiple levels of certainty, as opposed to Haskell's blunt `IO` monad
- metaprogramming
- declarative, like Haskell's function declarations and unlike Lisps imperatively `defun`ing
- easy to make tools for
- well-integrated with editors
- easy to try in the browser
- Linux scripting
- use generative property-based testing to fill in the gaps and help out the refinement type system

Other possible goals:

- bidirectional programming
- [incremental programming](https://docs.rs/adapton/0.3.31/adapton/)
- make performance analysis easier?

Things that exist:

- differentiable programming
- probabilistic programming?
- the [Unison](https://www.unisonweb.org/) programming language