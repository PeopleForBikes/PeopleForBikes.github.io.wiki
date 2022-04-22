## Requirements

- Rust: <https://www.rust-lang.org/tools/install>

## General setup

```bash
export PFB_HOME="${HOME}/projects/PeopleForBikes"
cd ${PFB_HOME}
```

## Generate the shortcode CSV file

This part will guide you through the steps to convert the City Ratings CSV file to a Shortcode CSV file which could be used by `svggloo` to generate the brochures.

```bash
git clone git@github.com:PeopleForBikes/retrieve.git
cd retrieve
cargo run  --example to_csv
```

The shortcode CSV file gets generated at `examples/output/shortcodes.csv`.