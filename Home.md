# Welcome to the wasm2map wiki!

## Development
### Code coverage on local
1) Install the cargo command `llvm-cov`:
```
cargo install cargo-llvm-cov 
```

2) Run text report:
```
cargo llvm-cov
```

3) Integrate with IDE:
Note: VSCode has 'Coverage Gutters' extension which can read it.
```
cargo llvm-cov --lcov --output-path lcov.info
```