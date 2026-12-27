# demes-forward

This crate provides a Rust API for iterating over [demes](https://popsim-consortium.github.io/demes-spec-docs/main/introduction.html) graphs forward in time.

* [`crates.io`](https://crates.io/crates/demes-forward)
* [documentation](https://docs.rs/demes-forward)
* [change log](https://github.com/molpopgen/demes-rs/blob/main/demes-forward/CHANGELOG.md)

## Example

The `island` deme grows from 100 to 200 individuals.
Demes measures time backwards from the present, but `deme_size_history`
returns sizes from past to present. With zero generations of burn-in,
the three sizes below correspond to times 2, 1, and 0.

```rust
use demes_forward::demes;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let yaml = "
time_units: generations
demes:
  - name: island
    epochs:
      - {start_size: 100, end_time: 2}
      - {start_size: 200}
";
    let model = demes::loads(yaml)?;
    let graph = demes_forward::ForwardGraph::new_discrete_time(model, 0)?;
    let sizes: Vec<_> = graph
        .deme_size_history("island")?
        .map(|generation| generation.size())
        .collect();

    assert_eq!(sizes, [100.0, 200.0, 200.0]);
    Ok(())
}
```
