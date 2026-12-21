2026-12-21 12:00

Status: [[complete]]

Tags: [[AI Engineering]]


# Structured Outputs

**One line:** Give the API a **schema** (the shape of the JSON you want), and the model is **forced** to reply with JSON that fits it, so your code can parse it straight into an object.

Builds on [[Calling LLM APIs]] and [[Prompt Engineering]].

**Key point:** structured outputs guarantee the **shape**, not the **truth**. You still validate.

## 1. Why it exists
Code can't read "The invoice is from Acme, total is around $1,200". It needs:

```json
{ "vendor": "Acme Corp", "total": 1200.00, "currency": "USD" }
```

| Approach                    | How                                       | Problem                                                  |
| --------------------------- | ----------------------------------------- | -------------------------------------------------------- |
| **Just ask**                | "Reply only in JSON"                      | Adds "Here is your JSON:", drops fields, broken brackets |
| **Ask + few-shot examples** | Prompt plus example JSON                  | Better, still no guarantee                               |
| **Structured outputs**      | JSON schema in `output_config.format`     | API **guarantees** valid JSON matching the schema        |

**How the guarantee works (constrained decoding):**
- The API compiles your schema into a **grammar**.
- At each step of next-token prediction ([[How LLMs Work]] section 3), tokens that would break the schema are **blocked**.
- So the model **cannot** skip a required field or put text where a number belongs.

**Old ways it replaces:** prefill (starting the reply with `{`), which current Claude models no longer allow, and regex-cleaning the model's text.

## 2. Request shape (raw HTTP)
```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 2048,
  "messages": [{ "role": "user", "content": "Extract the contact: John Smith (john@example.com) wants a demo." }],
  "output_config": {
    "format": {
      "type": "json_schema",
      "schema": {
        "type": "object",
        "properties": {
          "name":  { "type": "string" },
          "email": { "type": "string", "format": "email" },
          "demo_requested": { "type": "boolean" }
        },
        "required": ["name", "email", "demo_requested"],
        "additionalProperties": false
      }
    }
  }
}
```
- The JSON arrives as **text** in the normal `content` block.
- The schema applies only to the **final answer**. The model can still think freely before it.
- The API adds a small hidden system prompt about the format, so input tokens go up a little.

## 3. Schema ↔ Java record
SDKs can **build the schema from your class**, so you don't write JSON Schema by hand. The Anthropic Java SDK does it from a record or class:

```java
record LineItem(String description, int quantity, double unitPrice) {}

record Invoice(
    String invoiceNumber,
    String vendorName,
    String invoiceDate,       // ask for "YYYY-MM-DD"
    String currency,          // "USD", "EUR", "INR"
    List<LineItem> lineItems,
    double total
) {}

StructuredMessageCreateParams<Invoice> params = MessageCreateParams.builder()
    .model("claude-sonnet-5-5")
    .maxTokens(2048)
    .addUserMessage("Extract the invoice fields:\n<invoice>" + text + "</invoice>")
    .outputConfig(Invoice.class)        // schema built from the record
    .build();
```
The reply comes back already typed as `Invoice`, with no `ObjectMapper` code of your own.

**Schema rules to remember**

| Works                                                   | Does not work (400 error)                        |
| ------------------------------------------------------- | ------------------------------------------------ |
| string, number, integer, boolean, null, object, array   | `minimum`, `maximum` (number ranges)             |
| `enum`, `const`                                         | `minLength`, `maxLength`                         |
| formats: `date`, `date-time`, `email`, `uri`, `uuid`    | `oneOf` (use `anyOf`), `not`, recursive schemas  |
| simple `pattern` regex                                  | `Map<String, X>` fields (no keys listed)         |
| nested objects, `$ref` / `$defs`                        | `additionalProperties` anything but `false`      |

- **Every key must be listed.** For unknown keys, use a list of `{key, value}` objects instead of a map.
- **Required fields come first** in the output, then optional ones.
- **The first request with a new schema is slower** (grammar compile). After that it's cached for 24 hours.
- Ranges and lengths you can't put in the schema → **check them in Java** (next section).

## 4. Validation: four layers
| Layer                  | Example                                                        | Who checks it        |
| ---------------------- | -------------------------------------------------------------- | -------------------- |
| 1. Valid JSON          | No broken brackets                                             | API (guaranteed)     |
| 2. Matches schema      | `total` is a number, all required fields present               | API (guaranteed)     |
| 3. **Business rules**  | Total = sum of line items, date not in future, quantity > 0, real currency code | **Your code** |
| 4. **Truth**           | Is this invoice number actually in the text, or invented?      | **Your code / human** |

- Layer 3 in Java: **Bean Validation** (`@NotBlank`, `@Positive`, `@Pattern`) or checks in the record's constructor.
- Layer 4: check that key values (IDs, amounts) **appear in the source text**, or ask for a `sourceQuote` field next to important values.

**Avoid forced hallucination**
- A **required** field forces the model to put *something* there, even when the data is missing.
- So make fields that can be missing **nullable**, and say in the prompt: "Use null if the value is not in the document."
- Example: an invoice without a due date + required `dueDate` = a made-up date.

## 5. Retrying on bad output
Don't resend the same request. **Send the error back** so the model can fix it.

```mermaid
flowchart TD
    A["Send request with schema"] --> B{"stop_reason?"}
    B -->|"max_tokens or refusal"| X["Stop: raise limit<br/>or handle refusal"]
    B -->|"end_turn"| C["Parse into Invoice record"]
    C --> D{"Business rules pass?"}
    D -->|"yes"| E["Save it"]
    D -->|"no"| F{"Attempts under 3?"}
    F -->|"yes"| G["Add user message with the exact error<br/>e.g. total 1250 but items sum to 1200"]
    G --> A
    F -->|"no"| H["Human review queue<br/>or save as unverified"]
```

**Rules**
1. **Check `stop_reason` first.** If the reply was cut off by `max_tokens` or refused, the JSON might **not** match the schema. Only parse on `end_turn`.
2. **Retry with feedback**: name the field, the rule and the actual values.
3. **Cap retries** at 2 or 3. Every retry costs tokens.
4. **Have a fallback**: human review, or store with an `unverified` flag.
5. **Normalise enums**: a value can come back as `"Usd"` instead of `"USD"` with no error.
6. **Log failures** and add them to your eval set ([[Prompt Engineering]] section 6).

## 6. Structured outputs vs strict tool use
| Feature                     | What it guarantees                                  | Use when                                  |
| --------------------------- | --------------------------------------------------- | ----------------------------------------- |
| **Structured outputs** (`output_config.format`) | The model's **answer** matches a schema  | Extraction, classification, API responses |
| **Strict tool use** (`strict: true` on a tool) | The model's **tool-call arguments** match the tool's schema | The model calls your functions (agents) |

You can use both in one request. Structured outputs can't be combined with **citations** (400 error).

## 7. Project checklist: invoice / email extractor
- [ ] 5 to 10 sample invoices or emails, including **messy** ones (missing due date, typo in total, two currencies)
- [ ] A Java `record` for the fields, **nullable** where data can be missing
- [ ] Call with structured outputs, document wrapped in `<invoice>` tags (section 3)
- [ ] Check `stop_reason` before parsing (section 5)
- [ ] Validate business rules: totals, dates, currency, required IDs (section 4)
- [ ] Retry with the error message, max 2 retries, then mark for review (section 5)
- [ ] Print each record with ✅ or ⚠️, plus tokens and cost per file (reuse the [[Calling LLM APIs]] cost code)
- [ ] Bonus: expected JSON for each sample, then count how many fields are correct (a tiny eval)

**Example output**
```
invoice_01.txt  ✅  Acme Corp  INV-1042  USD 1,200.00  (3 items)   in: 812  out: 164  $0.0033
invoice_02.txt  ⚠️  Globex     INV-??    retried 2x: total mismatch -> needs review
email_03.txt    ✅  Initech    PO-7781   EUR 450.00    dueDate: null
```

## 8. Interview questions
Try to answer first, then click to open.

> [!question]- How do you get reliable JSON out of an LLM?
> Use the provider's structured outputs feature with a JSON schema, which constrains decoding so the output always matches the schema. Then check `stop_reason`, validate the business rules in code, and retry with the error message if a rule fails.

> [!question]- If structured outputs guarantee the schema, why validate at all?
> The schema only guarantees shape and types. It can't check that the total equals the sum of the line items, that a date makes sense, or that a value was really in the document instead of invented. Some constraints, like number ranges and string lengths, can't even be expressed in the schema.

> [!question]- How does constrained decoding work?
> The schema is compiled into a grammar. At each generation step, tokens that would make the output break the grammar are masked out, so the model can only produce valid continuations.

> [!question]- The model invents values for fields that aren't in the document. Fix?
> Make those fields nullable, tell the model to use null when a value is missing, and ask for a source quote for key fields. Then verify that important values appear in the source text.

> [!question]- Validation fails. What does your retry look like?
> I send a new user message with the specific error and the actual values, for example "total is 1250 but line items sum to 1200, re-check the document". I retry at most 2 or 3 times, then send it to human review and log it as an eval case.

> [!question]- Structured outputs vs strict tool use?
> Structured outputs shape the model's final answer. Strict tool use guarantees the arguments of tool calls match the tool's schema. Extraction uses the first, agents calling functions use the second, and one request can use both.

> [!question]- A client wants to turn 50,000 invoices into database rows. Design it.
> A Java record or schema per document type; structured outputs on a small or medium model chosen by evals; the Batch API for about 50% off since it isn't real-time; code validation with retries; a review queue for failures; a sample of outputs checked by humans; and the prompt, schema and model versions logged per row.

## 9. Quick revision
- **Structured outputs**: schema in, matching JSON out (guaranteed)
- **How**: schema → grammar → invalid tokens blocked
- **Java**: SDK builds the schema from your record
- **Schema limits**: no min/max/length, no maps, list every key
- **Validate**: shape is guaranteed, business rules and truth are yours
- **Nullable fields**: stop forced hallucination
- **Retry**: check `stop_reason`, send the error back, cap at 2 to 3, then human review

# References
- [Structured outputs (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Schema rules and limits (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)
- [Extracting data with structured outputs (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/extract-data)
- [Troubleshooting structured outputs (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)
- [Strict tool use (Anthropic)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- [JSON Schema basics](https://json-schema.org/understanding-json-schema/about)
