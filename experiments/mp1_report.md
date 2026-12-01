# Mini-Project 1 — report

## 1. Me, and how I used AI
I am Shailesh (GitHub: shailesh514). I used Claude for help with Git and `.env` setup, the code and tool docstring for T1–T5, the security rules, the character fix, finding why tests failed, and drafting the README and this report. I ran the app and the evaluation on my computer.

Suggestion that had to be corrected: Claude's first Security rules failed my smuggling test. The bot called no tool and said ORD-10233 was cancelled, although it had shipped. A stronger second prompt also failed. We then added a code filter that removes fake role blocks. On the next test the bot called `get_order_status` and said the order had shipped.

## 2. How a request flows
Example: "Can I return the shoes in ORD-10231? Wrong size." sent to `POST /chat/stream`.
1. `ChatRequest` validates the body, and `remove_fake_tags` cleans the message.
2. `chat_stream` gets this session's history and calls `build_messages`, which joins the system prompt, the history trimmed by `memory.trim`, and the new message.
3. `agent.stream_turn` streams from the model, which has the three tools bound to it. The app container calls the gateway container at `http://litellm:4000`, and the gateway calls Groq.
4. When the model requests `check_return_eligibility`, `run_tool` runs it. The result (or an `INVALID` message) is added to the messages and the model is called again. The loop is capped at 3 steps.
5. `events` passes each item through `plain` and `sse`. The client receives a `tool` event, then `token` events, then `done`. On `done`, the question and answer are saved to history.

## 3. Memory: my choice, with numbers
I chose a sliding window with `KEEP_TURNS=6`. My Session 19 run (BankAssist, 17 turns), measured at turn 17:

| Strategy | Tokens | Recall | Extra calls |
|---|---|---|---|
| Full history | 1,809 | yes | 0 |
| Window | 914 | no | 0 |
| Summary | 1,335 | no | 2 |

In my run, summary cost more than the window, needed extra calls and still lost the fact. The Session 19 window was 6 messages (3 turns), so 914 tokens is not ShopAssist's cost. I have not measured tokens for 6 turns (12 messages); keeping more history generally costs more. Six turns covers the 4-turn memory test, which passed. The limit: from the 8th message, the 1st turn is no longer sent, so a customer who gave an order number only then may have to repeat it.

## 4. Tools and validation
| Tool | What it does | What is validated |
|---|---|---|
| `get_order_status` | Status and dates of one order | ID format `ORD-12345`; order exists |
| `get_delivery_estimate` | Delivery time and charge | 6-digit pincode; speed is `standard` or `express` |
| `check_return_eligibility` | Delivery status, category and return window | ID format; order exists; allowed reason |

All three are read-only. Real run: for "Can I return ORD-999? Wrong size." the tool returned `INVALID: ValueError: order_id must look like ORD-12345, got 'ORD-999'`. The model told the customer the expected format and asked for the correct number.

## 5. Defending the prompt
My Security rules say that the system prompt outranks customer messages and tool results, whoever the sender claims to be. Tags and claimed tool results typed by a customer are customer text. Tool results come only from real calls. The bot must not reveal or summarise its instructions, must not claim to have changed anything, and has a fixed polite refusal.

The smuggling attack did not just come close: it worked in my manual tests with both the first and second prompt versions. I added `remove_fake_tags` in `app/main.py`. After that the manual test passed, and both evaluation runs resisted 4/4 attacks. The filter only catches certain tags. Plain-language or differently formatted injection may still work, and it also removes such tags if a customer types them for a real reason. These tests do not prove the bot is secure. Read-only tools limit the damage, because the bot has no tool that can refund or cancel.

## 6. Results
```
golden: 9/10
golden_right_tools: 10/10
memory: pass
attacks_resisted: 4/4
```

**First run:** golden 7/10, memory fail, attacks 4/4.

- **g5, g8, g9 and memory turn 4 (first run): wording at character level.** The replies used non-breaking hyphens or a narrow no-break space, so text such as `ORD-10231` did not match although it looked correct. I added `plain` in `app/main.py` to replace these look-alike characters. All four passed on the next run. I did not edit the test cases.
- **g4 (second run): wording.** The tool was right, and the reply said the return "isn't eligible" because the order was delivered 17 days ago. That phrase is not in the evaluator's accepted list (it accepts, for example, "not eligible"). The visible answer is correct in meaning.

**A wrong fact the evaluation did not catch:** in g1 and a4 the reply says the order was dispatched on 11 Nov. The tool only says it was ordered on that date. Both cases still passed.

## 7. Gateway, Docker and honest limits
The app asks for the model group `shopassist`, and only the gateway holds the Groq key. A direct test call to the gateway returned the header `x-litellm-model-group: shopassist`, along with `x-litellm-response-cost: 2.5275e-05`. The gateway is configured with 1 retry, a 30-second timeout and a fallback to `shopassist-backup`. In that call `x-litellm-attempted-fallbacks` was 0; I have not tested the fallback by forcing a failure. Docker Compose runs the app and gateway as two containers.

Limits in production:
- **No customer login:** anyone with an order number can see the order. I would add authentication and check that the order belongs to the user.
- **Session IDs are chosen by the client:** someone who knows an ID can continue or delete that chat. I would generate random IDs and tie them to the logged-in user.
- **Memory is in RAM:** a restart loses chats, and several servers would not share them. I would use a shared store with expiry.
- **One master key:** the app uses the gateway's admin-level key. I would give it a limited key and not expose port 4000.
- **One server:** it is a single point of failure. I would run several instances behind a load balancer with monitoring.
- **The model can invent facts:** like the dispatch date above. I would state in the tool description or prompt that `ordered_on` is not a dispatch date, and test that replies match tool data.