# intel

Shared root namespace for Intel documents. It declares `Intel` and nothing else; a package named `intel-x` extends it with `Intel.X`.

## Laws

- `Intel` is an uninhabited namespace. A package named `intel-x` declares `Intel.X` beneath it and depends on this package.
