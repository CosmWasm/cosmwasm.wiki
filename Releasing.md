1. Make sure you have [`cargo-release`](https://github.com/crate-ci/cargo-release) installed
2. Run `cargo release [patch/minor/major] -x` (`patch`, `minor`, or `major` varying by what version you want to release)

That should be it. The changelog should be automatically updated, the tags created, and releases pushed to crates.io.
