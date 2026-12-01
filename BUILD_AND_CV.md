# Build RenderCV and create a CV

Run these commands from the repository root.

## Set up the project

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and
[just](https://just.systems/man/en/introduction.html). On macOS with Homebrew:

```bash
brew install uv just
```

Initialize the submodules, including the bundled Font Awesome assets required
for PDF rendering:

```bash
git submodule update --init --recursive
```

Install Python 3.13 and pin it for this checkout, then install the project and
its dependencies:

```bash
uv python install 3.13
uv python pin 3.13
just sync
```

The pin writes a `.python-version` file. Python 3.13 avoids the Python 3.15
`pydantic-core` build failure encountered with the current locked dependencies.
If an existing `.venv` uses another Python version, uv may recreate it.

## Create and render a CV

Generate a starter YAML file:

```bash
uv run rendercv new "Your Name"
```

Edit `Your_Name_CV.yaml`, then render it:

```bash
uv run rendercv render Your_Name_CV.yaml
```

The output is written to a `rendercv_output` directory next to the input file.
It includes PDF, Typst, PNG, Markdown, and HTML files.

To render the existing CV in this checkout instead:

```bash
uv run rendercv render examples/quangkhai_cv.yaml
```

Its PDF is `examples/rendercv_output/Quang_Khai_Nguyen_CV.pdf`. To
automatically rerender after edits, add `--watch`:

```bash
uv run rendercv render --watch examples/quangkhai_cv.yaml
```

## Build a distributable package

To build a wheel and source distribution in `dist/`:

```bash
uv build
```

For development, `just test` runs the tests and `just check` runs the lint,
type, and pre-commit checks.

See the [user guide](docs/user_guide/index.md) and
[CLI reference](docs/user_guide/cli_reference.md) for additional options.
