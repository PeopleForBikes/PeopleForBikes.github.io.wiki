## Requirements

- git
- [Rust]
- [xsv] (optional)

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
cargo run --example to_csv
```

The shortcode CSV file gets generated at `examples/output/shortcodes.csv`.

## Generate the brochures

```bash
cd ${PFB_HOME}
git@github.com:PeopleForBikes/svggloo.git
cd svggloo
```

Copy the shortcode file:

```bash
cp ../retrieve/retrieve/examples/output/shortcodes.csv examples/brochure/brochure_full.csv
```

Then for testing you can extract random 10 cities using [xsv]:

```bash
xsv sample 10 examples/brochure/brochure_full.csv > examples/brochure/brochure.csv
```

Otherwise just rename the file to `brochure.csv`:

```bash
mv examples/brochure/brochure_full.csv examples/brochure/brochure.csv
```

And finally, render the brochures:

```bash
cargo run -q --example brochure
```

> _Remark: the "brochure" example is just a convenience "script". The same can be achieved directly with `svggloo` with the following commands:_
>```bash
># From Cargo
>cargo run -- -e --field co --field st --field ci "examples/brochure/brochure.svg" "examples/brochure/output"
># From SVGgloo
>svggloo -e --field co --field st --field ci "examples/brochure/brochure.svg" "examples/brochure/output"
>```

[rust]: https://www.rust-lang.org/tools/install
[xsv]: https://github.com/burntsushi/xsv