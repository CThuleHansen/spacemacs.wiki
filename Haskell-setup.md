# Introduction
This page describes my Haskell setup that consists of spacemacs, dante, cabal, and nix.

# Initial setup and a Haskell test project
1. [Install nix](https://nixos.org/nix/download.html) `curl https://nixos.org/nix/install | sh`  
2. [Install ghc and cabal](https://nixos.org/nixpkgs/manual/#how-to-create-a-development-environment)  
  `nix-env -f "<nixpkgs>" -iA haskellPackages.ghc haskellPackages.cabal-install`  
  In case of zlib error, perform: `nix-shell -p zlib --run 'cabal install zlib` ([link](https://mail.haskell.org/pipermail/beginners/2016-April/016805.html)).  
3. Create a haskell project: `cabal init` (choose executable to make it easy)
4. Add a package `cabal install text`
5. Import Data.Text into main.hs
6. Create shell.nix: `cabal2nix --shell . > shell.nix` (this now includes the text module)
7. Build using nix: `nix-shell` followed by `cabal build`

**TODO:**
* Understand how to define a snapshot of packages to use when building the haskell application, such that it is independent of other haskell projects
* Cabal build or cabal new-build?

# Dante in Spacemacs
I have created a private layer that configures dante and haskell-mode.  
The layer is available here https://github.com/CThuleHansen/spacemacs/tree/master/thule.

1. Place the directory thule in the same directory as .spacemacs.  
  It can be symlinked
2. Add `thule` to `dotspacemacs-configuration-layers` in the `.spacemacs` file

**TODO:**
* Setup Dante to use the local nix environment

# Resources
Useful links:
* https://nixos.org/nix/download.html
* https://nixos.org/nixpkgs/manual/#how-to-create-a-development-environment
* https://www.kuznero.com/posts/nixos/haskell-devexp-in-nixos.html
* https://github.com/shajra/example-nix
* https://qfpl.io/projects/infra/

# Thanks
* Thank you to Tony Morris (@dibblego on twitter) for support
* Thank you to Filippo Sestini (@FilippoSestini on twitter) for proposing dante
* Thank you to rotaerk from #nixos on Freenode for explaining answering questions on the intersection between nix and cabal (log here: https://github.com/CThuleHansen/spacemacs/issues/1)

# Questions:
