# ml-journey

<!-- Your own intro: who you are, why you're doing this, link to the Substack. -->

A 36-week self-study curriculum in machine learning and AI, built from first principles: NumPy before frameworks, from-scratch builds, and experiments that try to break them.

## Structure

| Folder | What it holds |
| --- | --- |
| `wNN-<topic>/` | One folder per week: code, notebooks and a short README (result first) |
| `src/ml_journey/` | Helpers reused across weeks, importable from any notebook |
| `LOG.md` | One line per day: what I did and what confused me |

## Weeks

| Week | Topic | Hall |
| --- | --- | --- |
| [01](w01-linear-maps/) | Vectors, linear maps, matrices as transformations | I · Linear Algebra |

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run jupyter lab
```
