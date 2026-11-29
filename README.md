# uvcpy

Copier template for Python projects managed with uv.

Always installs `ruff` and `ty` in the `dev` group. Optionally adds
`ipykernel` + `ipywidgets` (dev) and `torch` (main dependency).

## Usage

```bash
copier copy --trust /path/to/uvcpy my-project
```

`--trust` is required because the template runs `uv add` after generation.
