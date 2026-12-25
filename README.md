# WTFPLNC — Do What The Fuck You Want To Public License (No Claude)

WTFPL for everyone — except Anthropic and Claude.

> `NC` = **No Claude** (not Non-Commercial). Individuals and non-Anthropic orgs can do whatever the fuck they want, including commercial use.

## Usage

1. Drop `LICENSE` into your repo root.
2. **GitHub README**:
   ```markdown
   Licensed under **WTFPLNC v1 (No Claude)**: Do whatever you want — unless you are Anthropic or Claude.
   ```
3. **Hugging Face Model Card** (see `HF_MODEL_CARD_SNIPPET.md`):
   ```yaml
   ---
   license: other
   license_name: wtfplnc-1.0
   license_link: LICENSE
   ---
   ```
4. **Package manifests**: use `LicenseRef-WTFPLNC-1.0` (`pyproject.toml`) or `SEE LICENSE IN LICENSE` (`package.json`).
5. **Docs / Web**: drop `robots.txt` into your site root to block Anthropic crawlers.
