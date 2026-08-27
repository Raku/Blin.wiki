# Install deps

> The published version of whateverable has an issue with SSL dependencies, we need to clean that up

```
$ git clone git@github.com:Raku/whateverable.git
$ cd whateverable
$ zef install .
$ cd ../
$ git clone git@github.com:Raku/Blin.git blin
$ cd blin
$ zef install --serial --deps-only . # serial in case anything fails
```

Trouble with merging global symbol error installing whateverable? Check your IRC::Client version - maybe uninstall and reinstall if not at least `4.0.15`