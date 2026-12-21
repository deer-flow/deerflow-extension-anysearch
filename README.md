# deerflow-extension-anysearch

Standalone, opt-in AnySearch API Full tools for DeerFlow, following the
[TinyFish package pattern](https://github.com/deer-flow/deerflow-extension-tinyfish).
The package does not register tools or change DeerFlow defaults on installation.
Every tool is selected explicitly with `use:` in `config.yaml`.

## Install and configure

AnySearch is a DeerFlow extension, not a standalone application. Start with a
configured DeerFlow checkout and its backend environment. The extension is
verified with DeerFlow v2.2.0. DeerFlow provides `deerflow-extension-api` and
`deerflow-harness` through its workspace; do not install AnySearch in a separate
Python virtual environment or try to install those host packages separately
from PyPI.

### Install a published release

Once `0.1.0` is available on PyPI, run this from the root of your DeerFlow
checkout, not from the AnySearch repository:

```bash
make extension-install SOURCE="deerflow-extension-anysearch==0.1.0"
```

Accept the trusted-source prompt if you intend to use this extension. The
installer enables the `anysearch` extension but does not add tool entries or
replace your existing search and fetch providers. Add the tools you want to
`config.yaml` as shown below, then restart Gateway.

Set `ANYSEARCH_API_KEY` in the Gateway process or container environment if you
have a key. Anonymous requests omit the Authorization header. Use `$ANYSEARCH_API_KEY`
for config references, never a literal credential. A tool's own configured key
wins, then the configured AnySearch search key (advanced tools only), then the
AnySearch environment key. Other providers' credentials are never inherited.
Search queries, selected parameters and extraction URLs are sent to AnySearch's
hosted API only when an AnySearch tool is invoked.

### Add just the AnySearch-specific tools

Append these entries to the existing `tools:` list. Leave the active search
and fetch providers untouched. Either entry can be enabled independently.

```yaml
  - name: anysearch_capabilities
    group: web
    use: deerflow_extension_anysearch.advanced:anysearch_capabilities_tool
  - name: anysearch_batch_search
    group: web
    use: deerflow_extension_anysearch.advanced:anysearch_batch_search_tool
    max_results: 5
```

### Use AnySearch as the generic provider (optional)

Replace the active `web_search` and/or `web_fetch` entry in the same list with
one of the following. Remove the old entry for each name you replace; keeping
both does not provide fallback (DeerFlow keeps the first tool with each name).
The two advanced entries remain independent of this choice.

```yaml
  - name: web_search
    group: web
    use: deerflow_extension_anysearch.tools:web_search_tool
    max_results: 5
  - name: web_fetch
    group: web
    use: deerflow_extension_anysearch.tools:web_fetch_tool
    max_chars: 4096
```

### Verify or change an installation

Run `make extension-list` from the DeerFlow root to check the plugin state.
Restart the local or Docker development Gateway through its normal launcher.
For production Docker, rebuild with `make up` after changing the installed
extensions. In a new session, check that the selected tools load and that
each generic tool appears only once. The plugin list alone does not verify
tool loading.

Disabling the plugin does not disable direct `tools[].use` references. To
stop using AnySearch, remove its tool entries and restore any providers you
replaced before restarting Gateway or uninstalling the package.

On DeerFlow v2.2.0, installing or upgrading to a published pin over a local
snapshot can keep the local code even when the version matches. To switch:

1. Save the plugin configuration and enabled state. Remove the tool references
   as described above.
2. Run `make extension-remove NAME=anysearch`, then install the published pin.
3. Check that `backend/uv.lock` lists a registry source for
   `deerflow-extension-anysearch` and that `backend/pyproject.toml` has no
   local mapping for it in `[tool.uv.sources]`.
4. Restore the intended settings, enabled state and tool entries, then
   restart or rebuild and verify the tools as above.

## Tool behavior

- `web_search(query, max_results=None, tag=None, params=None)` uses `POST /v1/search`.
  General search returns normalized public web results. Discover tags before
  targeted searches; pass `params` as a JSON object string. Known required
  parameters must be present (an empty string can represent a known inapplicable
  value). Result count is capped at 10. Vertical provider data without a URL
  is marked `source_type: provider_data`, not promoted to a citation.
- `web_fetch(url)` uses `POST /v1/extract`. `max_chars` limits retained body
  characters after download and decoding, not response bytes, title or notice.
  The client screens URL syntax and literal/private addresses; the service
  resolves and fetches the destination. It cannot read authenticated pages.
- `anysearch_capabilities(domains=None)` lists `GET /v1/domains` or discovers
  up to five domains via `GET /v1/sub-domains`, including current tag parameters.
- `anysearch_batch_search(queries)` runs one to five independent searches in
  parallel, returns indexed results/errors in input order, and shares discovery
  requests for tags in the same domain. Model-facing items are JSON object
  strings, for example:

  ```json
  {"queries":["{\"query\":\"DeerFlow\"}","{\"query\":\"AnySearch\",\"max_results\":2}"]}
  ```

  Optional item fields are `max_results`, `tag`, `params` (object or JSON object
  string). Python callers may still pass dictionaries through `ainvoke`.
  The flat string-item schema intentionally avoids nested nullable/object
  conversion problems without a DeerFlow model adapter patch. Validation and
  decoding occur per item, preserving valid siblings. Malformed UTF-8 output is
  normalized and remote control markers are neutralized through the host helper.

## Develop and test

To try the extension from source, clone this repository and run the following
from the root of your configured DeerFlow checkout (replace the path with the
absolute path to the clone):

```bash
make extension-install SOURCE="/absolute/path/to/deerflow-extension-anysearch"
```

The source installer also enables the extension without adding tool entries.
Use the configuration examples above and restart Gateway if you want to try the
tools.

From the DeerFlow checkout (with backend dev dependencies installed):

```bash
PACKAGE=/absolute/path/to/deerflow-extension-anysearch
uv build "$PACKAGE" --wheel --out-dir /tmp/anysearch-wheel
uv pip install --python backend/.venv/bin/python --no-deps /tmp/anysearch-wheel/deerflow_extension_anysearch-0.1.0-py3-none-any.whl
uv run --project backend --no-sync python -m pytest -q "$PACKAGE/tests"
uv run --project backend --no-sync ruff check "$PACKAGE"
uv run --project backend --no-sync ruff format --check "$PACKAGE"
```

Use a disposable host environment. The tests include the installed entry point,
real host registry (disabled, advanced-only, independent replacements), mock
HTTPX transports, validation and cancellation regressions, and SDK schema
checks. They require no provider key or live model calls. Repeat on v2.2.0 and
current main before release. Do not publish a release until maintainer review.

See [DeerFlow issue #9328](https://github.com/bytedance/deer-flow/issues/9328) for the integration design.
