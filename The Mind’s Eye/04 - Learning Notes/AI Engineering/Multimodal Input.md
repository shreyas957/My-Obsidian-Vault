2026-12-22 17:00

Status: [[needs-review]]

Tags: [[AI Engineering]]


# Multimodal Input

**One line:** Modern LLMs can **see**: you send **images and PDFs** in the same message as text, and the model reads them: scanned pages, charts, tables, screenshots, handwriting.

Builds on [[Calling LLM APIs]] and [[Structured Outputs]]. Numbers below are for Claude (check your provider's docs).

## 1. Sending an image
An image is just another **content block** in a user message, next to the text.

```json
{
  "role": "user",
  "content": [
    { "type": "image",
      "source": { "type": "base64", "media_type": "image/png", "data": "iVBORw0KGgo..." } },
    { "type": "text", "text": "What is the total amount on this receipt?" }
  ]
}
```

**Ways to pass the image**
| Source     | How                                           | When                                    |
| ---------- | --------------------------------------------- | --------------------------------------- |
| `base64`   | Image bytes encoded in the request            | Simple; files on your server            |
| `url`      | A public image URL                            | Images already hosted                   |
| `file`     | Upload once with the **Files API**, reuse the `file_id` | Same image or PDF in many requests |

**Facts to know (Claude)**
- Formats: **JPEG, PNG, GIF, WebP** (GIF: only the first frame).
- Max **8000 × 8000 px** per image. With **more than 20 images** in one request, a stricter size limit applies (keep each under ~3000 px).
- Big images are **resized** automatically (long edge over 1,568 px on most models, 2,576 px on Claude 4.7 and later). Sending bigger just wastes upload time.
- **Put the image before the question** (like documents before the question in [[Prompt Engineering]]).

## 2. How images cost tokens
Claude splits an image into **28 × 28 pixel patches**; each patch is one visual token:
```
tokens = ⌈width / 28⌉ × ⌈height / 28⌉
```

| Image size        | Visual tokens | Cost on Sonnet 5.5 ($2 / M input) |
| ----------------- | ------------- | --------------------------------- |
| 200 × 200 px      | 64            | ~$0.0001                          |
| 1000 × 1000 px    | 1,296         | ~$0.0026                          |
| 1568 × 1568 px    | 3,136         | ~$0.0063                          |

**Tip:** **crop** to the part you care about (the table, the total, the signature). It's cheaper **and** more accurate.

## 3. Sending a PDF
```json
{ "type": "document",
  "source": { "type": "base64", "media_type": "application/pdf", "data": "JVBERi0xLjQK..." } }
```
- Each page is sent as **extracted text + an image of the page**, so the model sees layout, tables, charts and scanned content.
- Limits: up to **600 pages** per request (**100** when the context window is under 1M tokens), and a maximum request size.
- **Dense pages cost more**: each page = its text tokens + image tokens. A 100-page report can be well over 100k tokens.
- For big documents: **split** into sections or pages, process separately, combine.

## 4. What vision is good for
| Use case                       | Example                                                        | Tip                                                   |
| ------------------------------ | -------------------------------------------------------------- | ----------------------------------------------------- |
| **Scanned pages**              | Old contracts, signed forms with no text layer                 | Ask it to **transcribe first**, then answer           |
| **Tables**                     | Price list in a PDF → rows of JSON                             | Use [[Structured Outputs]] with a row schema          |
| **Charts**                     | "Which quarter had the highest revenue?"                       | Good for trends; exact values are **estimates**       |
| **Invoices / receipts**        | Vendor, date, total from a photo                               | Validate totals in code                               |
| **Screenshots**                | Error dialog → explain the problem; UI → test steps            | Crop to the relevant window                           |
| **Diagrams**                   | Architecture diagram → list of components and flows            | Ask for components first, then connections            |
| **Handwriting**                | Handwritten notes, filled forms                                | Ask for `null` when unreadable                        |

## 5. Example: scanned invoices into records
The [[Structured Outputs]] invoice project, but with **scanned PDFs**:

```mermaid
flowchart LR
    A["Scanned invoice PDF"] --> B["Split into pages<br/>(or send whole PDF)"]
    B --> C["Vision model +<br/>Invoice JSON schema"]
    C --> D["Invoice record"]
    D --> E{"Validate in code<br/>totals, dates, currency"}
    E -->|"ok"| F["Save"]
    E -->|"fails"| G["Retry with the error<br/>or human review"]
```

**Prompt sketch**
```text
<invoice> [the PDF or page image] </invoice>

Extract the invoice fields into the schema.
- Read numbers exactly as printed. Do not calculate missing values.
- If a field is unreadable or missing, use null. Do not guess.
- Line items: one entry per table row, in order.
```

**Then validate**: line items add up to the total, the date is a real date, the currency is valid. Vision can misread a `7` as a `1`, so checks matter even more than with text.

## 6. Traditional OCR vs vision LLM
| Traditional OCR (e.g. Tesseract, cloud OCR)      | Vision LLM                                             |
| ------------------------------------------------ | ------------------------------------------------------ |
| Outputs raw text only                            | Understands layout, tables and meaning                 |
| Cheap and fast at huge volume                    | More expensive per page                                |
| Needs extra code to find "the total"             | "What is the total?" just works                        |
| Very consistent                                  | Can misread or hallucinate; needs validation           |
| Good for: millions of clean pages, search indexing | Good for: messy layouts, mixed content, extraction to JSON |

**Common pattern:** OCR or text-layer extraction for **search indexing**; a vision LLM for **understanding** the pages that matter.

## 7. Limits and pitfalls
- **Tiny text or low resolution**: misreads. Crop and zoom instead.
- **Rotated or skewed scans**: fix orientation first.
- **Exact chart values**: approximate unless the numbers are printed on the chart.
- **Counting** many small objects and **precise positions** are weak spots.
- **Multi-page tables**: process page by page, then merge the rows.
- **No identifying people** from their faces (the model refuses this).
- **Prompt injection through images**: an image can contain written instructions ("ignore previous instructions"). Treat image text as **data** ([[LLM Security]]).

## 8. Interview questions
Try to answer first, then click to open.

> [!question]- How do you send an image or PDF to an LLM?
> As a content block in the user message, next to the text: base64 data, a URL, or a file ID from a Files API upload. For Claude, an image block or a document block for PDFs, placed before the question.

> [!question]- How are images priced?
> In tokens. Claude splits an image into 28 × 28 pixel patches, so a 1000 × 1000 image is about 1,300 tokens. Large images are resized, so cropping to the relevant area cuts cost and improves accuracy.

> [!question]- Would you use OCR or a vision model for 1 million scanned forms?
> Probably a mix. OCR or the text layer is cheap and consistent for bulk text and indexing. A vision LLM with a JSON schema handles messy layouts and extraction of specific fields. I'd evaluate both on a sample and validate every extracted field in code.

> [!question]- How do you extract a table from a PDF reliably?
> Send the page, ask for one object per row with structured outputs, tell the model to read values exactly and use null for unreadable cells, handle multi-page tables page by page, and validate totals and row counts in code.

> [!question]- What are the limits of vision models?
> Small or blurry text, rotated scans, exact values from charts, counting many objects and precise positions. They can also be prompt-injected through text inside images, so image text is untrusted data.

## 9. Quick revision
- **Images and PDFs** = content blocks next to the text; image before the question
- **Claude**: JPEG/PNG/GIF/WebP, max 8000 px, resized above ~1,568 px
- **Tokens** ≈ (width / 28) × (height / 28); 1000 × 1000 ≈ 1,300 tokens
- **PDF** = text + page image per page; up to 600 pages (100 on smaller windows)
- **Good for**: scans, tables, charts, receipts, screenshots, diagrams
- **Always**: crop, transcribe first, use null for unreadable, validate in code

# References
- [Vision (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/vision)
- [PDF support (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/pdf-support)
- [Files API (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/files)
