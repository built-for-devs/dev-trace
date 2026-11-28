# Contributing to Dev Trace (Python)

Thanks for helping. This repository is the Python CLI. The Node CLI and Claude Code skill live in [dev-trace-skill](https://github.com/built-for-devs/dev-trace-skill) and are separate code. A change to the waterfall usually needs a matching change there, or a note in the pull request saying why it does not.

## Ground rules

- **Public data only.** A field must come from a public source. Do not add anything that needs a private account or scraped personal contact data.
- **Every paid call is keyed, documented and gated.** A new paid call needs a key, a row in the Spend table in `README.md`, and a test that proves it is skipped without the key.
- **Keep the cost of a default run visible.** If a change alters which layers run by default, update the waterfall and Spend tables in the same pull request.
- **Never log or return a key.** Keys are read from the environment only.
- **No live vendor calls in tests.** HTTP is mocked. Tests must pass with no network and no keys.

## Setup and checks

```bash
python3 -m venv .venv && source .venv/bin/activate
python3 -m pip install -r requirements.txt dnspython
python3 -m pytest
```

Run the test suite before you open a pull request. Without `dnspython`, two MX tests fail. CI installs it.

## Adding or changing a layer

1. Put the vendor-specific request in `providers/keyed_sources.py`, or in `providers/free_sources.py` if no key is needed. Keep the field names and confidence values in the provider, not in `trace.py`.
2. Return the existing field envelope from `providers/envelope.py`. Use `field()` and `merge_field()`.
3. Wire the layer into `trace()` in `trace.py` at the correct depth. Record its status in `meta.depths`.
4. Add tests with mocked HTTP that cover: no key, a successful response, an HTTP error and a malformed response.
5. Update the waterfall and Spend tables in `README.md`, and `SKILL.md` if the description of a layer changed.

## Pull requests

- Use conventional commit messages: `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`.
- Describe what changed, the checks you ran, and any vendor request you could not verify against a live key.
- Do not commit `.env` or any file that contains a key.
