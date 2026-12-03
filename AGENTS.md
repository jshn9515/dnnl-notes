# AGENTS.md

## Source and outputs

- This is a tutorial-based repository. Edit Quarto source in `en/`, `zh/`, or `courses/`. Keep the page's language and Quarto structure. Update the relevant navigation in `_quarto-html.yml` when moving or adding a page that belongs in the site navigation.
- Tutorial code appears as illustrative snippets. The full implementations live in the `dnnlpy` repository, available here as the `dnnlpy/` submodule.
- Use the existing `refs-*.bib` files for citations. Check links and relative asset paths when moving content.
- `dnnl-notebooks` receives generated notebooks from the Quarto source. Keep source edits here and generated output such as `_site/`, `_jupyter/`, and `_freeze/` out of commits.

## Reviewing tutorials

- Check the wording for grammar, clarity, and technical accuracy. Verify that the explanation accurately describes the concepts, equations, and code examples it refers to.
- Check formulas for mathematical correctness and consistent notation. Verify definitions, assumptions, signs, indices, dimensions, and derivation steps where relevant.
- Review snippets in the context of the surrounding tutorial. Consult the full implementation in `dnnlpy` to verify API usage and behavior when a snippet omits setup or implementation details.

## Python environment

- Run commands from this repository root. The project uses the Python pin in `.python-version` and a local `dnnlpy` submodule. If the submodule checkout is missing, run `git submodule update --init dnnlpy` before syncing dependencies.
- Reuse the existing `.venv` if it has the required tools. If it is missing or needs dependencies, run `uv sync --locked --extra dev`. Once it is ready, use `uv run --no-sync` for Python tools. Update `uv.lock` when the task changes dependencies.

## Formatting and checks

- Use `uv run --no-sync ruff format <paths>` on changed Python files and Python examples in `.qmd` files. Use `uv run --no-sync ruff check <paths>` on changed Python files. Scope both commands to the files you edited.
- For a page edit, run `uv run --no-sync quarto render <page.qmd> --profile html` with Quarto installed. For site-wide changes, use `uv run --no-sync quarto render --profile html`.
- Match the render profile to the output being changed. Dataset-backed pages may need local data. See `.github/workflows/quarto-ci.yml` for the website build's dataset setup.
- If you need to read a PDF, use `pdftotext`.
