# Quench

A programming language. Goals/plans (in no particular order):

- quench my desire to make a programming language
- garbage collected
- immutability
- steal Clojure's awesome philosophy of focusing on open data
- bless JSON
- refinement types
- make backward compatibility easier
- rapid code reloading development style, in the spirit of Common Lisp's [REPL-driven development](https://news.ycombinator.com/item?id=25620256) but without some of the drawbacks
- make [package management](https://medium.com/@sdboyer/so-you-want-to-write-a-package-manager-4ae9c17d9527) easier
- target JavaScript so it can be used everywhere you'd want to use a garbage-collected language
- maybe figure out some way to do threads too
- tackle the tradeoff between abstraction and understandability
- make testing pleasant to do, while acknowledging [the realities of testing](https://engineering.fb.com/2020/12/10/developer-tools/probabilistic-flakiness/)
- allow reasoning about the world at multiple levels of certainty, as opposed to Haskell's blunt `IO` monad
- metaprogramming
- declarative, like Haskell's function declarations and unlike Lisps imperatively `defun`ing
- easy to make tools for
- well-integrated with editors via a [language server](https://microsoft.github.io/language-server-protocol/) written [in](https://docs.rs/lsp-server/0.5.0/lsp_server/) [Rust](https://docs.rs/lsp-types/0.86.0/lsp_types/)
- easy to try in the browser, so core tools must compile to JS or Wasm
- Linux scripting
- use generative property-based testing to fill in the gaps and help out the refinement type system
- incrementally parsed using [tree-sitter](https://tree-sitter.github.io/tree-sitter/)

Other possible goals:

- bidirectional programming
- [incremental programming](https://docs.rs/adapton/0.3.31/adapton/)
- make performance analysis easier?

Things that exist:

- differentiable programming
- probabilistic programming?
- the [Unison](https://www.unisonweb.org/) programming language