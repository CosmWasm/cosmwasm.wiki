1. Run `./devtools/set_version.sh NEW_VERSION`
2. Run
```sh
(cd packages/std && cargo publish) \
  && (cd packages/schema && cargo publish) \
  && (cd packages/storage && cargo publish) \
  && (cd packages/vm && cargo +nightly publish)
```
3. Run `git tag NEW_VERSION`
4. Run `git push && git push --tags`