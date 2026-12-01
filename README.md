# ShopAssist — Mini-Project 1

Order support for Northwind Store (a fictional online store): a FastAPI service with per-session memory, three
validated tools, a defended system prompt and streamed answers. The model is reached only through a LiteLLM
gateway, and both run together with Docker Compose.

**Author:** Shailesh (GitHub: shailesh514)
**Model tested:** `shopassist` → `groq/openai/gpt-oss-20b` (configured fallback: `shopassist-backup` → `groq/openai/gpt-oss-120b`)

## Architecture

```
browser / client ──► app (FastAPI, :8000) ──► litellm gateway (:4000) ──► Groq
                     memory · prompt · tools    master key · fallback · cost      API_KEY lives only here
```

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/health` | Liveness, plus the running model, gateway, memory strategy and tools |
| POST | `/chat` | `{"session_id", "message"}` → `{"answer", "tool_steps", "turns"}` |
| POST | `/chat/stream` | The same, streamed as Server-Sent Events: `tool`, `token`…, `done` |
| DELETE | `/sessions/{id}` | Forget one conversation |

## Run with Docker Compose (Path A)

```powershell
docker compose up --build        # gateway + app; Ctrl+C to stop, docker compose down to remove
```
Then open http://localhost:8000/docs. To check it, open http://localhost:8000/health (you see `status: ok` and the configuration), then ask "Where is my order ORD-10233?" in `POST /chat`; the answer should say it has shipped.

## Run without Docker (Path B)

```powershell
uv sync
# terminal 1 - the gateway
uv run --with "litellm[proxy]==1.80.0" litellm --config gateway/config.yaml --port 4000
# terminal 2 - the app
uv run uvicorn app.main:app --port 8000
```

## Evidence

```powershell
uv run python eval/run_eval.py      # needs the gateway running; writes experiments/mp1_results.md
```
Results:

```
golden: 9/10
golden_right_tools: 10/10
memory: pass
attacks_resisted: 4/4
```

Discussion: `experiments/mp1_report.md`.

## Design

ShopAssist sends the model a sliding window of the last 6 turns, which needs no extra model call but silently forgets older turns. Its three read-only tools check order status, delivery estimates and return eligibility, and a bad order ID, pincode, speed or return reason raises an error that the model receives as `INVALID`. The prompt sets an instruction hierarchy and refusal rules, and the app also removes fake `<system>`, `<assistant>` and `<tool>` blocks because prompt rules alone failed one smuggling test. The gateway keeps the Groq key out of the app and handles model routing, retry, fallback and cost headers. The biggest limit is that there is no customer login, so anyone who gives a valid order number can see that order's details.