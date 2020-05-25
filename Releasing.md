1. Run `./devtools/set_version.sh NEW_VERSION`
2. Update the `./contracts` [as documented](https://github.com/CosmWasm/cosmwasm/blob/master/contracts/README.md) and ammend the commit from step 1 to include the changes
3. Run
```sh
(cd packages/std && cargo publish) \
  && (cd packages/schema && cargo publish) \
  && (cd packages/storage && cargo publish) \
  && (cd packages/vm && cargo +nightly publish)
```
4. Run `git tag vNEW_VERSION` (mind the little `v`)
5. Run `git push && git push --tags`