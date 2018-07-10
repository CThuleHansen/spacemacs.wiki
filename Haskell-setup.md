This page describes my Haskell setup that consists of spacemacs, dante, hlint, cabal, and nix.
2. Setup[dante](https://github.com/jyp/dante) in spacemacs. This is carried out by adding the haskell layer and using the dante completion backend. See https://github.com/CThuleHansen/spacemacs/blob/master/thule/layers.el.  
1. [Install nix](https://nixos.org/nix/download.html).  
2. [Install ghc and cabal](https://nixos.org/nixpkgs/manual/#how-to-create-a-development-environment).
In case of zlib error, perform: `nix-shell -p zlib --run 'cabal install zlib` ([link](https://mail.haskell.org/pipermail/beginners/2016-April/016805.html)).  
3. Create a haskell project: `cabal init` (choose executable to make it easy)
4. Add a package `cabal install text`
5. Import Data.Text into main.hs
6. Create shell.nix: `cabal2nix --shell . > shell.nix` (this now includes the text module)
7. Build using nix: `nix-shell` followed by `cabal build` (why not just cabal build?)

Questions:
* Why run things inside nix-shell instead of in terminal?

Useful links:
* https://nixos.org/nix/download.html
* https://nixos.org/nixpkgs/manual/#how-to-create-a-development-environment
* https://www.kuznero.com/posts/nixos/haskell-devexp-in-nixos.html
* https://github.com/shajra/example-nix
