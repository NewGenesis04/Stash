# OpenAI-Compatible Provider: Design Decisions

This document captures the decisions made for the `feat/openai-compat-provider` branch. Its purpose is to give any agent or contributor picking up this work a complete picture of what was decided and why, so no decision needs to be re-litigated.

---

## Context

Stash currently uses the Ollama SDK exclusively for LLM inference. The developer cannot test the full agent flow locally because their hardware cannot run capable models. The goal of this branch is to add support for OpenAI-compatible HTTP endpoints (OpenRouter, DeepSeek, etc.) so the app can be tested against a cloud provider on any machine with an internet connection.

Ollama itself exposes an OpenAI-compatible endpoint at `/v1`, so this change unifies both local and cloud providers under one code path.

---

## Decision 1 — No provider abstraction, direct replacement

**Decision:** Replace the `ollama` SDK calls directly with the `openai` SDK. No `Provider` ABC or protocol layer.

**Reasoning:** The goal is to unblock testing, not to build a provider marketplace. A formal abstraction adds files, indirection, and maintenance surface for a benefit (easy third provider) that isn't needed. The `openai` SDK is already the de-facto standard for this class of API. Any credible future provider will also be OpenAI-compatible, so the abstraction would never be exercised.

---

## Decision 2 — `ProviderConfig` dataclass centralises all config access

**Decision:** Introduce a `ProviderConfig` dataclass (in `agent.py`) built once in `Agent.__init__`. All provider config reads go through it — no raw `.get("provider", {}).get(...)` chains at call sites.

```python
@dataclass
class ProviderConfig:
    base_url: str
    model: str | None
    api_key: str | None
    max_steps: int
    context_window: int
    history_limit: int

    @classmethod
    def from_config(cls, config: dict) -> "ProviderConfig":
        p = config.get("provider", {})
        return cls(
            base_url=p.get("base_url", "http://localhost:11434/v1"),
            model=p.get("model"),
            api_key=os.getenv("STASH_API_KEY"),
            max_steps=p.get("max_steps", 20),
            context_window=p.get("context_window", 32768),
            history_limit=p.get("history_limit", 20),
        )
```

`Agent.__init__` becomes:
```python
self._provider = ProviderConfig.from_config(config)
self._client = OpenAI(
    api_key=self._provider.api_key or "ollama",
    base_url=self._provider.base_url,
)
self._model = self._provider.model
self._max_steps = self._provider.max_steps
```

`_loop()` reads `self._provider.context_window` and `self._provider.history_limit` directly. No chained dict lookups anywhere else in the class.

**Reasoning:** `config["ollama"]` is accessed in at least 10 places across `agent.py`, `main.py`, and `app.py`. A mechanical find-replace of every call site is error-prone and leaves the defaults scattered. One dataclass with one set of defaults is the single source of truth. The `api_key or "ollama"` fallback also handles Ollama gracefully — Ollama's `/v1` endpoint doesn't authenticate, so any non-empty string works.

---

## Decision 3 — `[provider]` config section, clean break from `[ollama]`

**Decision:** Replace the `[ollama]` section in `config.toml` with a `[provider]` section. No backwards-compatibility shim.

**New shape:**
```toml
[provider]
base_url      = "https://openrouter.ai/api/v1"
model         = "deepseek/deepseek-chat"
max_steps     = 20
context_window = 32768
history_limit  = 20
```

**Reasoning:** Keeping `[ollama]` while adding `[provider]` creates two sources of truth. This is a personal project on a feature branch — there is no fleet of existing config files to protect. Testers will be informed of the breaking change at merge time. `max_steps`, `context_window`, and `history_limit` are ReAct loop concerns, not Ollama-specific, so they move into `[provider]` cleanly.

---

## Decision 3 — Model picker uses manual entry for cloud providers

**Decision:** When the provider `base_url` points to a cloud endpoint, pass `available_models=[]` to `ModelPickerScreen`. This activates the existing manual entry path. Update the copy to be provider-neutral (remove "No models detected", remove the `ollama pull` hint, update the placeholder to a cloud model example).

**Reasoning:** The current picker was designed around Ollama's "what's locally installed" model. For OpenRouter, `/v1/models` returns 300+ entries — a `ListView` of that is unusable. For DeepSeek it would work, but designing the picker around one provider's list size is wrong. The user already knows their model string before opening the app. A searchable filtered list is the right long-term solution but is out of scope for this branch.

---

## Decision 4 — Keep the provider status indicator, make it provider-aware

**Decision:** Retain the status indicator in the title bar and the `ProviderStatusChanged` message (renamed from `OllamaStatusChanged`). Polling behaviour differs by provider:

- **Local (localhost):** Poll every 30 seconds, same as current Ollama behaviour.
- **Cloud:** One-time check at startup — is `STASH_API_KEY` set and non-empty? No ongoing polling.

**Reasoning:** The status indicator is a core UX feature of the app and should not be removed. For local providers, polling a daemon is meaningful and cheap. For cloud providers, polling OpenRouter every 30 seconds is wasteful and semantically wrong — "is the internet up?" is not a useful question. The one-time key check gives the user immediate feedback if they forgot to set their key, without hammering a remote API.

---

## Decision 5 — Infer local vs cloud from `base_url`

**Decision:** No explicit `type` field or feature flag. If `base_url` starts with `http://localhost` or `http://127.`, treat as local and apply Ollama-style polling. Otherwise treat as cloud.

**Reasoning:** Two sources of truth for the same thing (a `type` field and a `base_url`) will diverge and cause confusion. The `base_url` already fully encodes the user's intent. Explicit is better than implicit only when implicit is ambiguous — here it is not.

---

## Decision 6 — API key lives in `.env`, never in `config.toml`

**Decision:** The API key is read from `os.getenv("STASH_API_KEY")` at startup. It is never stored in `config.toml`. The `.env` file is already in `.gitignore`.

**Reasoning:** `config.toml` is not gitignored and holds non-sensitive runtime settings (endpoint, model name, step limits). Mixing secrets into it creates a leak risk. `.env` is the conventional home for secrets in local development and is already gitignored in this repo. No new dependency is needed — `os.getenv` is sufficient.

---

## Decision 7 — `base_url` is the single source of truth for provider mode

**Decision:** No boolean flag (e.g. `STASH_EXTERNAL_PROVIDER=true`) in `.env`. The `base_url` alone determines all provider behaviour.

**Reasoning:** A flag and a `base_url` encode the same information. They will eventually disagree. One signal is enough.

---

## Decision 8 — `tool_call_id` in the agent loop; stored history is unaffected

**Decision:** Update `agent.py`'s `_loop()` to use OpenAI-format tool call parsing and tool result messages.

**What changes in `_loop()`:**
```python
# Before (Ollama)
fn_name = tool_call["function"]["name"]
fn_args = tool_call["function"]["arguments"]        # already a dict
messages.append({"role": "tool", "content": observation, "name": fn_name})

# After (OpenAI-compat)
fn_name = tool_call.function.name
fn_args = json.loads(tool_call.function.arguments)  # JSON string → dict
tool_call_id = tool_call.id
messages.append({"role": "tool", "tool_call_id": tool_call_id, "content": observation})
```

**Stored history is unaffected.** `sqlite.py` only persists plain `{"role": "user/assistant", "content": "..."}` pairs. Tool call messages live only in the in-memory `messages` list during a single run and are never written to the database. No migration needed.

**`_ollama_tools()` → `_format_tools()`:** The helper that strips non-standard keys from tool schemas before sending them to the API must be renamed but the stripping logic stays identical. The `readonly` key is a custom Stash field — neither the Ollama SDK nor the OpenAI SDK accepts it, so it is stripped in both cases. The output format `{"type": "function", "function": {...}}` is the same for both APIs. The OpenAI SDK accepts plain dicts matching this shape directly.

---

## Decision 9 — Soft warning on missing API key, no hard exit for cloud

**Decision:** If `STASH_API_KEY` is not set and the provider is a cloud endpoint, log a warning and continue launching the TUI. Surface the error when the first real request fails (it will appear in the chat bubble). Do not exit.

**Reasoning:** A hard exit is appropriate for Ollama because the entire app is useless without the local daemon. For a cloud provider, the key might be set in the shell environment but not in `.env`, or the user might be testing the TUI itself without making LLM calls. A hard exit in that case is confusing and unhelpful.

---

## Decision 10 — Remove `ollama` dependency, add `openai`

**Decision:** Remove `ollama>=0.6.1` from `pyproject.toml`. Add `openai`. Retain `context_window` as a configurable field in `[provider]`.

**Reasoning:** Ollama's OpenAI-compatible `/v1` endpoint means the native Ollama SDK is redundant. Keeping it adds a dependency with no benefit. `context_window` is kept because the token-count heuristic in the agent loop is a useful safety check regardless of provider — the user can override it to match their model's actual window.

---

## Decision 11 — Rename `health/ollama.py` → `health/provider.py`

**Decision:** Rename the file and update all internal names: `OllamaUnavailableError` → `ProviderUnavailableError`, `set_ollama_status` → `set_provider_status`, `OllamaStatusChanged` → `ProviderStatusChanged`. Remove `pull_model` (Ollama-specific, no cloud equivalent). Update all import sites.

**Reasoning:** The health module's concepts are valid for any provider — reachability, model selection, status reporting. Keeping the Ollama name after the refactor would be misleading. `pull_model` has no equivalent for cloud providers and would be dead code.

---

## Files touched by this branch

| File | Change |
|---|---|
| `pyproject.toml` | Remove `ollama`, add `openai` |
| `config.toml` | `[ollama]` → `[provider]` |
| `stash/core/agent.py` | Add `ProviderConfig` dataclass; replace `ollama.Client` with `openai.OpenAI`; rename `_ollama_tools` → `_format_tools`; update response parsing and tool result format |
| `stash/health/ollama.py` | Rename → `health/provider.py`, update all names, remove `pull_model` |
| `stash/main.py` | Update imports, replace hard exit with soft warning for cloud, read from `[provider]` |
| `stash/tui/app.py` | Rename messages/methods, update config key reads, update model picker call |
| `stash/tui/screens/loading.py` | Update import, update "Connecting to Ollama..." copy |
| `stash/tui/screens/model_picker.py` | Pass `[]` for cloud providers, update copy to be provider-neutral |
