# Status

## Runtime

Allow using Elixir in Erlang without starting via `elixir` or `iex`

- [x] Discover from `elixir` executable and add to code path
- [x] Download to shared directory and use from there
- [ ] Consider a possible dependency
- [ ] Configure this in a smart way

## Resource

Allows using a precompiled Elixir release as a dependency

- [ ] Download
  - [x] To global shared directory (`~/.local/share/exerl`)
  - [ ] To rebar3 cache directory
- [x] Copy applications from there to the build directory
- [ ] Dependency tracking (s.t. depending on `mix` is enough to pull in `elixir` and `logger`)
- [ ] Version handling
  - [x] Explicit (1.14.4)
  - [ ] Partial (1.14)
- [ ] Use installed Elixir if available
- [ ] Locking
- [ ] Download

## Compiler

Compiles singular Elixir modules within an Erlang project

- [x] Compilation
- [x] Clean
- [ ] Dependency tracking

## Builder

- [x] Load mix and start it up in rebar3
- [x] Compile simple dependencies without sub-dependencies
- [ ] Handle sub-dependencies
- [ ] Discuss and upstream changes required to Elixir
  - [x] https://github.com/elixir-lang/elixir/pull/12502
  - [ ] `Mix.Dep.Loader.children() => []`
- [ ] [Handle Elixir version requirements in `rebar3`](https://github.com/erlang/rebar3/pull/2785)