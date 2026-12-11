# Course: How the CAE Report Pipeline Understands PDFs

Chunking, embeddings, vector search and JSON schema, explained from zero, using the real code from the notebook **POC revised** (CAE Report Genie Pipeline).

Audience: someone who has never worked with AI search or document extraction. No prior knowledge assumed. Every concept is explained first in plain language, then shown in the notebook's code.

---

## Contents

- Module 0: The problem we are solving
- Module 1: Turning a PDF into data (parsing and elements)
- Module 2: JSON and JSON Schema
- Module 3: Structured extraction with a JSON schema (`ai_extract`)
- Module 4: From JSON to tables Genie can query
- Module 5: Chunking
- Module 6: Embeddings
- Module 7: Vector search (endpoint, index, sync)
- Module 8: Querying: semantic, keyword and hybrid search
- Module 9: Measuring search quality
- Module 10: How it all fits together with Genie
- Glossary
- Exercises and self-check quiz

---

## Module 0: The problem we are solving

We have CAE (FEA simulation) reports as PDF files in a Unity Catalog volume:

```
/Volumes/tedatacatalog_sandbox/te672648/josh-vol/drawings/
```

Engineers want to ask questions like:

1. "What insertion force did report 30044 find for a single latch?" (a **number** question)
2. "What assumptions were made about the model in report 30044?" (a **meaning / text** question)

A PDF is just a picture of a page to a computer. It has no columns, no rows, nothing you can `SELECT`. So the pipeline does two different things, one for each kind of question:

| Question type | Technique | Result |
| --- | --- | --- |
| Exact facts and numbers (forces, materials, nodes) | **JSON schema + `ai_extract`** | Typed tables (`cae_materials`, `cae_results_summary`, ...) |
| Free text, explanations, assumptions | **Chunking + embeddings + vector search** | A searchable index of passages (`cae_report_chunks_idx`) |

Keep this split in mind. It is the most important idea in the whole course: **structured extraction answers "how much", search answers "what does it say".**

The overall flow in the notebook:

```
PDF files
   |  Step 1  load bytes (binaryFile)
   v
Step 2  ai_parse_document  -> parsed VARIANT (text, tables, figures)
   |
   +--> Step 3  one row per element (cae_report_elements)
   |        |
   |        +--> Step 12  CHUNKING -> cae_report_chunks
   |                          |
   |                          +--> EMBEDDINGS + VECTOR INDEX (cae_report_chunks_idx)
   |                                    |
   |                                    +--> Step 12b/13 hybrid search
   |
   +--> Step 4  ai_extract with JSON SCHEMA -> extracted JSON
            |
            +--> Step 6  typed tables for Genie
```

---

## Module 1: Turning a PDF into data

Before we can chunk or extract anything, the PDF must become text. That is Step 2.

### 1.1 Loading the files (Step 1)

Spark reads each PDF as raw bytes, one row per file:

```python
file_df = (
    spark.read.format("binaryFile")
    .option("pathGlobFilter", "*.pdf")
    .option("recursiveFileLookup", "true")
    .load(SOURCE_DIR)
    .select(
        "path",
        F.element_at(F.split("path", "/"), -1).alias("file_name"),
        F.col("length").alias("file_size_bytes"),
        F.col("modificationTime").alias("file_modified_at"),
        "content",
    )
)
```

The notebook also computes a SHA-256 fingerprint of each file (`F.sha2("content", 256)`). Two files with the same fingerprint are byte-identical, so a copy like `FEM-30044_Report (1).pdf` is skipped instead of processed twice.

### 1.2 Parsing (Step 2)

`ai_parse_document` is a Databricks AI function. It reads the PDF and returns a structured result containing every section header, paragraph, table (as HTML) and figure. With `descriptionElementTypes '*'`, it also writes a short text description of each figure, which matters later: a picture cannot be searched, but its description can.

```python
PARSE_EXPR = (
    "ai_parse_document(content, map('version', '2.0', 'descriptionElementTypes', '*', "
    f"'imageOutputPath', {sql_str(IMAGE_OUTPUT_PATH)}))"
)
```

The output is stored as a **VARIANT**, a Databricks column type that holds semi-structured (JSON-like) data. You read inside it with the `:` path syntax, for example `parsed:document:elements`.

### 1.3 One row per element (Step 3)

The parsed document is a list of elements. The notebook "explodes" that list so each element becomes its own row:

```python
elements = (
    parsed_df
    .selectExpr("path", "file_name",
                "posexplode(try_cast(parsed:document:elements AS ARRAY<VARIANT>)) AS (element_index, el)")
    .selectExpr(
        "path", "file_name", "element_index",
        "el:type::STRING AS element_type",
        "try_cast(el:bbox[0]:page_id AS INT) + 1 AS page_number",  # page_id is 0-based
        "el:content::STRING AS content",
        "el:description::STRING AS figure_description",
    )
)
save(elements, T_ELEMENTS)
```

What each piece does:

- `posexplode(...)` turns one array into many rows and also gives the position (`element_index`). The position preserves **reading order**, which chunking relies on.
- `el:type::STRING` reads the `type` field and casts it to text (`section_header`, `text`, `table`, `figure`, `page_header`, ...).
- `page_number` is kept so every answer can later cite "page 4".

Result: the table `cae_report_elements`. This is the raw material for chunking.

---

## Module 2: JSON and JSON Schema

### 2.1 What is JSON?

JSON (JavaScript Object Notation) is a simple text format for structured data. It has only a few building blocks:

```json
{
  "report_number": "30044",          
  "contact_friction": 0.2,            
  "remarks": ["Quarter model used", "Glass fibre considered"],
  "materials": [
    {"designation": "Lanxess Pocan B3215", "youngs_modulus_mpa": 4200}
  ]
}
```

- `{ }` is an **object**: named fields (key: value).
- `[ ]` is an **array**: a list.
- Values are strings (`"30044"`), numbers (`0.2`), booleans, `null`, objects or arrays.

(The values above are illustrative.)

### 2.2 What is a JSON Schema?

A JSON Schema is a **description of what a JSON document must look like**: which fields exist, their types, and what they mean. Think of it as a form with labelled boxes. The JSON is the filled-in form; the schema is the blank form.

```json
{
  "report_number": {"type": "string", "description": "CAE Report No., e.g. 30044"},
  "contact_friction": {"type": "number", "description": "Contact friction coefficient used in the FE simulation"}
}
```

Each field has:

- `type`: `string`, `number`, `integer`, `array`, `object`.
- `description`: plain-language guidance. When an AI model fills the schema, **the description is effectively the prompt for that field**. Good descriptions are the single biggest lever on extraction quality.
- For arrays, `items` describes what each list entry looks like.
- For objects, `properties` lists the nested fields.

### 2.3 Why use a schema instead of just asking the AI?

If you ask a model "summarise this report", you get free text that is different every time. If you give it a schema, you get the same fields, same names, same types, for every report. That is what lets us build tables and compare 15 reports in one SQL query.

---

## Module 3: Structured extraction with a JSON schema (Step 4)

### 3.1 Small helper functions to write the schema

Writing raw JSON Schema is repetitive, so the notebook defines tiny helpers:

```python
def s(desc): return {"type": "string", "description": desc}
def n(desc): return {"type": "number", "description": desc}
def i(desc): return {"type": "integer", "description": desc}
def strings(desc): return {"type": "array", "description": desc, "items": {"type": "string"}}
def objects(desc, props): return {"type": "array", "description": desc,
                                  "items": {"type": "object", "properties": props}}
```

So `n("Poisson's Ratio")` produces `{"type": "number", "description": "Poisson's Ratio"}`.

### 3.2 The schema follows the report layout

The schema is organised in the same order as a CAE report (header, objective, CAD data, materials, remarks, boundary conditions, results). An excerpt:

```python
EXTRACTION_SCHEMA = {
    # Header table, page header and footer
    "report_number": s("CAE Report No., e.g. 30044"),
    "report_date": s("Date from the header table, in YYYY-MM-DD format"),
    "analysis_type": s("Analyses type from the header table, e.g. Mechanical"),
    "distribution": strings("People on the distribution list, names only"),

    # 4.3 Material data: a LIST of objects, one per material table
    "materials": objects("One item per material data table (Material For Cover / Material For Housing)", {
        "designation": s("Material Designation, e.g. Lanxess Pocan B3215"),
        "used_for": s("Part the material is used for, from the table caption, e.g. Cover or Housing"),
        "youngs_modulus_mpa": n("Young's Modulus [MPa], the first value"),
        "youngs_modulus_ref_mpa": n("Young's Modulus [MPa], the value in parentheses marked *"),
        "poissons_ratio": n("Poisson's Ratio")}),

    # 3. Summary of results
    "results_summary": objects("Rows of the section 3 Summary of Results table", {
        "process": s("Insertion or Retention"),
        "force_text": s("Force cell exactly as printed"),
        "force_single_latch_n": n("Force for a single latch, in N"),
        "force_full_model_n": n("Force for the full model, in N"),
        "cover_assessment": s("Cover column as printed, e.g. Safe")}),
    ...
}
```

Design lessons visible in this schema:

1. **Units go in the field name, not the value.** `youngs_modulus_mpa` is a `number`; the unit MPa is in the name. That way SQL can sort and compare it.
2. **Keep the original text too.** `force_text` stores the cell "exactly as printed" next to the parsed numbers, so a human can always check.
3. **Disambiguate tricky values.** The report prints values like `4200 (3900*)`. The schema separates them into `youngs_modulus_mpa` ("the first value") and `youngs_modulus_ref_mpa` ("the value in parentheses marked *").
4. **Use arrays of objects for repeating rows.** Materials, load cases and result plots appear several times per report, so they are `objects(...)`.
5. **Write descriptions that prevent known mistakes.** The `result_plots` description says: "Return ONE item per plot panel ... never merge two panels into one item ... Do NOT include force-displacement or stress-strain line charts." Each sentence there fixes an error the model made earlier.

### 3.3 Global instructions

Rules that apply to every field go in one instruction string:

```python
EXTRACTION_INSTRUCTIONS = (
    "This is a CAE (FEA) simulation report. Read every table, caption and plot legend. "
    "Copy text values as printed. For number fields give the number only, without units. "
    "Leave a field null when it is not printed in the report; never guess."
)
```

"Leave a field null ... never guess" is important: a wrong number is worse than a missing one.

### 3.4 Calling `ai_extract`

The schema (a Python dict) is converted to a JSON string with `json.dumps` and passed into the SQL function together with the parsed document:

```python
EXTRACT_EXPR = (f"ai_extract(parsed, {sql_str(json.dumps(EXTRACTION_SCHEMA))}, "
                f"map('version', '2.0', 'instructions', {sql_str(EXTRACTION_INSTRUCTIONS)}))")

to_extract = stale_paths(T_EXTRACTED, REEXTRACT, "extract_error")
extracted = (
    parsed_df.where(F.col("path").isin(to_extract))
    .withColumn("extracted", F.expr(EXTRACT_EXPR))
    .drop("parsed")
    .withColumn("extract_error", F.expr("try_cast(extracted:error_message AS STRING)"))
    .withColumn("extracted_at", F.current_timestamp())
)
upsert(extracted, T_EXTRACTED, to_extract)
```

- Input is `parsed` (the output of `ai_parse_document`), not the raw PDF, so the PDF is only parsed once.
- `stale_paths(...)` returns only reports that are new, re-parsed or failed last time. AI calls cost time and money, so unchanged reports are reused. Set `REEXTRACT = True` after editing the schema to re-run all.
- Errors are captured in `extract_error` instead of crashing the run.

### 3.5 Versioning the schema (Step 6c)

If you change the schema, old and new extractions are not comparable. The notebook gives each schema a version derived from its content:

```python
import hashlib
SIM_SCHEMA_VERSION = "cae_sim_v1." + hashlib.sha256(
    json.dumps(EXTRACTION_SCHEMA, sort_keys=True).encode()).hexdigest()[:8]
```

Any edit to any description changes the hash, so every extraction run records exactly which schema produced it (`extraction_schema_version` in the Bronze tables). `sort_keys=True` ensures the same schema always produces the same hash.

---

## Module 4: From JSON to tables Genie can query (Step 6)

`ai_extract` returns JSON inside a VARIANT column. Genie works best with ordinary typed tables, so Step 6 converts it.

```python
R = "extracted:response"
keys = extracted_df.selectExpr("path", "file_name",
                               f"{R}:report_number::STRING AS report_number", "extracted")

def explode_list(field: str, alias: str = "x"):
    """One row per item of an array field, with a 1-based line number."""
    return (keys.selectExpr("path", "report_number",
                            f"posexplode(try_cast({R}:{field} AS ARRAY<VARIANT>)) AS (line_no, {alias})")
                .withColumn("line_no", F.col("line_no") + 1))

# cae_materials: one row per material object in the JSON array
save(explode_list("materials", "m").selectExpr(
    "report_number", "line_no",
    "m:designation::STRING AS material",
    "m:used_for::STRING AS used_for",
    "try_cast(m:youngs_modulus_mpa AS DOUBLE) AS youngs_modulus_mpa",
    "try_cast(m:poissons_ratio AS DOUBLE) AS poissons_ratio", "path"), T_MATERIALS)
```

The pattern:

- Single-value fields (report number, customer, dates) become columns of `cae_report` (one row per report).
- Each array of objects becomes its own table (`cae_materials`, `cae_load_cases`, `cae_results_summary`, `cae_result_plots`, `cae_remarks`), joined to the report by `report_number` / `path`.
- `try_cast(... AS DOUBLE)` and `try_to_date(...)` return `null` instead of failing if the model wrote something unexpected.
- Clean-up of known model quirks happens here, for example `dropDuplicates(...)` because "ai_extract sometimes returns the same row twice", and removing a trailing full stop from "Safe.".

This is the general recipe: **JSON schema -> AI fills it -> VARIANT -> typed tables.**

---

## Module 5: Chunking

Now the second half: making the free text searchable.

### 5.1 What is a chunk and why do we need it?

A **chunk** is a piece of a document that is searched and returned as one unit. We do not search whole reports because:

- A whole report contains many topics. Turned into a single embedding (Module 6), its meaning gets blurred, so it matches everything weakly and nothing strongly.
- The answer to a question is usually in one section. Returning a whole report forces the reader (or Genie) to dig.
- Embedding models have a maximum input length.

We also do not search single sentences, because a sentence alone loses its context ("It was considered safe." What was?).

Good chunking means: **small enough to be about one thing, big enough to make sense on its own.**

### 5.2 Common chunking strategies

| Strategy | How it splits | Pros / cons |
| --- | --- | --- |
| Fixed size | Every N characters or tokens, often with overlap | Simple; can cut a sentence or table in half |
| Recursive / sentence | On paragraphs, then sentences | Better boundaries; ignores document structure |
| **Structure-aware** | On the document's own sections | Each chunk is a real topic; needs a parser that knows the structure |

Because `ai_parse_document` already tells us which elements are section headers, the notebook uses **structure-aware chunking**. CAE reports have a fixed layout with short sections, so one section is a natural chunk.

### 5.3 The three chunk types in the notebook

| chunk_type | One chunk per | Answers questions like |
| --- | --- | --- |
| `section` | report section | "Which contacts were frictional in report 30044?" |
| `summary` | report | "Which reports found a part failing?" |
| `remark` | remark / assumption | "Was only a quarter of the model simulated?" |

Remarks get their own chunks because they are short, important statements that would otherwise be buried in a larger section.

### 5.4 Step-by-step: building section chunks in SQL

**Step A. Number the sections with a running count.** Every time a `section_header` appears, the counter goes up by one. Every element after it belongs to that section until the next header.

```sql
SUM(CASE WHEN e.element_type = 'section_header' THEN 1 ELSE 0 END)
  OVER (PARTITION BY e.path ORDER BY e.element_index) AS section_id
```

Example:

| element_index | element_type | section_id |
| --- | --- | --- |
| 10 | section_header "4.4 Remarks" | 7 |
| 11 | text | 7 |
| 12 | text | 7 |
| 13 | section_header "4.5 ..." | 8 |

**Step B. Remove noise.** Page headers, footers and page numbers repeat on every page and add nothing. Figures without a useful description are dropped, and documents without a report number (not a CAE report) are excluded.

```sql
WHERE r.report_number IS NOT NULL
  AND e.element_type NOT IN ('page_header', 'page_footer', 'page_number')
  AND NOT (e.element_type = 'figure' AND length(trim(coalesce(e.figure_description, ''))) < 5)
```

**Step C. Turn every element into text.** Tables are stored as HTML, so tags are stripped; figures are replaced by their AI description. Labels like `[Table]` and `[Figure]` tell the reader what kind of content it was.

```sql
CASE WHEN element_type = 'figure' THEN concat('[Figure] ', figure_description)
     WHEN element_type = 'table'  THEN concat('[Table] ', regexp_replace(regexp_replace(content, '<[^>]+>', ' '), {WS}, ' '))
     WHEN element_type = 'section_header' THEN NULL
     ELSE content END
```

`<[^>]+>` is a regular expression meaning "anything between `<` and `>`", i.e. an HTML tag. `{WS}` collapses runs of whitespace into one space.

**Step D. Join the pieces in reading order.**

```sql
array_join(transform(array_sort(collect_list(named_struct('i', element_index, 't', <text>))), x -> x.t), char(10)) AS body
```

`collect_list` gathers all elements of the section, `array_sort` sorts them by `element_index` (reading order, because `collect_list` alone does not guarantee order), and `array_join` glues them with newlines.

**Step E. Add a context header to every chunk.** This is a key technique (sometimes called *contextual chunk headers*). A chunk that says "Friction coefficient 0.2" is ambiguous; one that starts with the report number, title, file, page and section is not.

```sql
concat('CAE report ', report_number, ' - ', coalesce(analysis_title, ''),
       char(10), 'Source: ', file_name, ', page ', page_start,
       CASE WHEN page_end > page_start THEN concat('-', page_end) ELSE '' END,
       char(10), 'Section: ', coalesce(section_title, 'Front matter'), char(10), body) AS chunk_text
```

A resulting chunk looks like this (illustrative):

```
CAE report 30044 - <analysis title>
Source: FEM-30044_Report.pdf, page 4
Section: 4.4 Remarks
<text of the section...>
```

Because the header is part of `chunk_text`, it is embedded too. A question that mentions "30044" therefore matches chunks of report 30044 more strongly.

**Step F. Skip empty sections and give each chunk a stable ID.**

```sql
SELECT concat(report_number, '_sec_', lpad(section_id, 3, '0')) AS chunk_id, ...
FROM sections WHERE body_elems > 0      -- skip heading-only sections
```

IDs like `30044_sec_008`, `30044_summary` and `30044_remark_004` are predictable. They are the **primary key** the vector index needs, and they make search tests (Module 9) possible.

### 5.5 Summary and remark chunks

The summary chunk is assembled from the extracted fields and the AI summary from Step 5:

```sql
SELECT concat(report_number, '_summary'), report_number, 'summary', 'Report summary', 1, CAST(page_count AS INT),
       concat('CAE report ', report_number, ' - ', coalesce(analysis_title, ''),
              char(10), 'Part: ', coalesce(part_description, ''), char(10), 'Customer: ', coalesce(customer, ''),
              char(10), 'Objective: ', coalesce(objective, ''), char(10), 'Conclusion: ', coalesce(conclusion, ''),
              char(10), 'Summary: ', coalesce(ai_summary, ''))
FROM {T_REPORT} WHERE report_number IS NOT NULL
```

Notice the two halves of the pipeline meeting: fields extracted with the JSON schema (objective, conclusion, customer) are reused to make a better search chunk.

### 5.6 Writing chunks incrementally with MERGE

```sql
MERGE INTO {T_CHUNKS} t
USING ({CHUNKS_SQL}) s
ON t.chunk_id = s.chunk_id
WHEN MATCHED AND NOT (... t.chunk_text <=> s.chunk_text ...) THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *
WHEN NOT MATCHED BY SOURCE THEN DELETE
```

- New chunks are inserted, changed chunks updated, chunks of removed reports deleted.
- **Unchanged chunks are not rewritten.** This matters because the vector index only re-embeds rows that changed (next module). `<=>` is a null-safe equals.

The table is created with Change Data Feed enabled, which is how the index learns which rows changed:

```sql
CREATE TABLE IF NOT EXISTS {T_CHUNKS} (
  chunk_id STRING NOT NULL, report_number STRING, chunk_type STRING,
  section_title STRING, page_start INT, page_end INT, chunk_text STRING
) TBLPROPERTIES (delta.enableChangeDataFeed = true)
```

The cell then prints a check per chunk type, including `max(length(chunk_text))`, which is a quick way to spot a chunk that grew too large.

---

## Module 6: Embeddings

### 6.1 The idea

An **embedding** is a list of numbers (a vector) that represents the meaning of a piece of text. An embedding model is trained so that texts with similar meaning get vectors that are close together.

A toy example in 2 dimensions:

```
"friction coefficient of the contact"   -> [0.81, 0.12]
"coefficient of friction between parts" -> [0.79, 0.15]   (close: same meaning)
"Young's modulus of the housing"        -> [0.10, 0.90]   (far: different topic)
```

Real models use far more dimensions. The model used here, `databricks-gte-large-en`, produces vectors with 1,024 numbers each. You never look at these numbers; you only compare them.

### 6.2 Measuring "closeness"

The usual measure is **cosine similarity**: the angle between two vectors. 1.0 means same direction (same meaning), around 0 means unrelated.

```python
import numpy as np
def cosine(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

cosine([0.81, 0.12], [0.79, 0.15])  # ~0.999 -> very similar
cosine([0.81, 0.12], [0.10, 0.90])  # ~0.25  -> not similar
```

(Teaching example; not in the notebook.)

### 6.3 Why embeddings beat plain keyword matching for some questions

The search tests in the notebook deliberately use different words from the report. Example:

- Question: "Was the whole part simulated or only a portion of it?"
- Report text: "quarter model"

No words overlap, yet an embedding model knows "portion of the part" and "quarter model" are related. That is **semantic search**.

### 6.4 How embeddings are created in this pipeline

You do not call the embedding model yourself. When the index is created, you tell it which column to embed and which model to use, and Databricks handles it:

```python
EMBEDDING_MODEL = "databricks-gte-large-en"
...
embedding_source_columns=[EmbeddingSourceColumn(name="chunk_text",
                                                embedding_model_endpoint_name=EMBEDDING_MODEL)],
```

This is called a **managed embeddings** index. Two consequences:

1. Every chunk's `chunk_text` (including its context header) is embedded on sync.
2. Every search question is embedded with the **same** model at query time, so questions and chunks live in the same vector space. Mixing models would make the comparison meaningless.

Building the chunks uses no AI; only the index's embedding model does.

---

## Module 7: Vector search: endpoint, index, sync

### 7.1 The three objects

| Object | Name in the notebook | What it is |
| --- | --- | --- |
| Source table | `cae_report_chunks` | Delta table with the chunks (your data) |
| Vector search endpoint | `cae_vs_endpoint` | The compute that serves searches |
| Vector search index | `cae_report_chunks_idx` | The vectors + columns, organised for fast nearest-neighbour lookup |

A vector index is to embeddings what a book index is to words: it finds the closest vectors among thousands without comparing the question against every chunk one by one.

### 7.2 Creating or syncing the index

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.errors import NotFound
from databricks.sdk.service.vectorsearch import (
    DeltaSyncVectorIndexSpecRequest, EmbeddingSourceColumn, EndpointType, PipelineType, VectorIndexType,
)

w_vs = WorkspaceClient()
try:
    w_vs.vector_search_indexes.get_index(VS_INDEX)          # index exists?
    w_vs.vector_search_indexes.sync_index(index_name=VS_INDEX)   # yes: pick up changes
    print(f"Sync started for {VS_INDEX}")
except NotFound:                                              # no: first run, create it
    if VS_ENDPOINT not in [e.name for e in w_vs.vector_search_endpoints.list_endpoints()]:
        w_vs.vector_search_endpoints.create_endpoint_and_wait(name=VS_ENDPOINT,
                                                              endpoint_type=EndpointType.STANDARD)
    w_vs.vector_search_indexes.create_index(
        name=VS_INDEX,
        endpoint_name=VS_ENDPOINT,
        primary_key="chunk_id",
        index_type=VectorIndexType.DELTA_SYNC,
        delta_sync_index_spec=DeltaSyncVectorIndexSpecRequest(
            source_table=T_CHUNKS,
            pipeline_type=PipelineType.TRIGGERED,   # syncs only when this cell asks
            embedding_source_columns=[EmbeddingSourceColumn(name="chunk_text",
                                                            embedding_model_endpoint_name=EMBEDDING_MODEL)],
            columns_to_sync=["chunk_id", "report_number", "chunk_type", "section_title",
                             "page_start", "page_end", "chunk_text"],
        ),
    )
```

Line by line:

- `primary_key="chunk_id"`: each vector is tied to one chunk row. Must be unique and non-null, which is why `chunk_id` was designed carefully.
- `VectorIndexType.DELTA_SYNC`: the index is automatically kept in step with a Delta table. You never insert vectors manually.
- `PipelineType.TRIGGERED`: the index updates only when `sync_index` is called (once per notebook run). The alternative, `CONTINUOUS`, updates constantly but costs more.
- Change Data Feed on the source table lets a sync process only inserted, updated and deleted rows, so a run that changes one report re-embeds only that report's chunks.
- `columns_to_sync`: extra columns stored alongside the vectors, so results can show report number, section and pages, and can be **filtered** on them.

The first build on a new endpoint can take 10 to 30 minutes. Later syncs are much faster.

---

## Module 8: Querying: semantic, keyword and hybrid search

### 8.1 Three ways to search

| Type | Matches on | Good at | Weak at |
| --- | --- | --- | --- |
| Keyword | exact words | identifiers, material grades ("Vectra E130i"), report numbers | synonyms, rephrasing |
| Semantic (vector) | meaning | paraphrased questions | exact codes and numbers |
| **Hybrid** | both | engineering documents, which mix prose and codes | slightly more complex |

Engineering reports are full of codes (`LS1`, `PBT GF10`, `30044`), so the notebook uses **hybrid** everywhere.

### 8.2 The Python search function (Step 13)

```python
def search(question: str, report: str = None, chunk_types=None, k: int = 5) -> pd.DataFrame:
    """Most relevant report passages for a question, best first."""
    filters = {}
    if report:
        filters["report_number"] = report
    if chunk_types:
        filters["chunk_type"] = [chunk_types] if isinstance(chunk_types, str) else list(chunk_types)
    res = w_search.vector_search_indexes.query_index(
        index_name=VS_INDEX,
        columns=SEARCH_COLUMNS,
        query_text=question,
        query_type="HYBRID",  # meaning + keywords
        num_results=k,
        filters_json=json.dumps(filters) if filters else None,
    )
    names = [c.name for c in res.manifest.columns]
    return pd.DataFrame(res.result.data_array or [], columns=names)

display(search("What friction coefficient was used in the contact settings?"))
display(search("What assumptions were made about the model?", report="30044"))
display(search("Which reports found a part unsafe or failing?", chunk_types="summary"))
```

- `query_text`: the question in plain words. The index embeds it with the same model as the chunks.
- `num_results=k`: how many passages to return ("top-k").
- `filters_json`: restricts the search **before** ranking using the synced metadata columns, e.g. only report 30044, or only summary chunks. This is why `report_number` and `chunk_type` were included in `columns_to_sync`.

### 8.3 Search from SQL, governed for Genie (Step 12b)

Genie works through SQL, so the notebook wraps search in Unity Catalog SQL functions. The `vector_search()` SQL function queries the same index:

```sql
SELECT chunk_id, CAST(row_number() OVER (ORDER BY search_score DESC) AS INT) AS vector_rank
FROM vector_search(index => '{CHUNK_INDEX}', query_text => question, num_results => 50, query_type => 'HYBRID')
```

The notebook also builds its own deterministic keyword function, `gold_search_keyword`, which scores a passage by the share of question words it contains, plus 1 if the whole phrase appears, plus 3 if it contains the report, project or part number.

### 8.4 Combining rankings: Reciprocal Rank Fusion (RRF)

`gold_search_reports` runs both the vector path and the keyword path, then merges the two ranked lists. Scores from different methods are not comparable (a cosine of 0.8 versus a keyword score of 2.3), but **ranks** are. RRF gives each passage:

```
fused_score = 1 / (60 + vector_rank) + 1 / (60 + keyword_rank)
```

```sql
coalesce(1.0 / (60 + v.vector_rank), 0) + coalesce(1.0 / (60 + kw.keyword_rank), 0) AS fused_score
```

Worked example:

| Passage | vector_rank | keyword_rank | fused_score |
| --- | --- | --- | --- |
| A | 1 | 5 | 1/61 + 1/65 = 0.0318 |
| B | 2 | (not found) | 1/62 = 0.0161 |
| C | 10 | 1 | 1/70 + 1/61 = 0.0307 |

A passage found by both methods wins. The constant 60 is a standard choice that stops a single first place from dominating.

### 8.5 Only published content, with citations

Vector hits are joined by `chunk_id` to the view `gold_document_chunk`, which only contains chunks of the **published** revision of each document. Revoked, unpublished or superseded revisions never appear, even though the vector index itself is unchanged. Each result returns report number, section, pages and figure references so the answer can cite the PDF.

---

## Module 9: Measuring search quality

You cannot improve what you do not measure. The notebook has a small labelled test set: questions written in different words from the reports, each with the chunk IDs that answer it.

```python
SEARCH_TESTS = [
    ("Was the whole part simulated or only a portion of it in report 30044?",
     ["30044_remark_004", "30044_sec_008"]),
    ("Which report simulated only half of the model?", ["30835_remark_004", "30835_sec_008"]),
    ("How many nodes and elements did the FE mesh have in report 30044?", ["30044_sec_006"]),
    ...
]
```

For each question it finds the rank of the first correct chunk in the top 5:

```python
rank = next((i + 1 for i, c in enumerate(top) if c in expected), None)
rows.append({"question": question, "rank": rank, "hit_at_1": rank == 1, "hit_at_5": rank is not None,
             "reciprocal_rank": 1 / rank if rank else 0.0, ...})
```

Three metrics:

- **hit@1**: share of questions where the best result is correct.
- **hit@5**: share of questions where a correct passage is somewhere in the top 5.
- **MRR** (Mean Reciprocal Rank): average of 1/rank. Rank 1 gives 1.0, rank 2 gives 0.5, not found gives 0. Closer to 1.0 is better.

Use it like a regression test: rerun it after changing the chunking, the context header, or after adding reports. If hit@5 drops, the change made search worse. Stable `chunk_id`s are what make this test possible.

---

## Module 10: How it all fits together with Genie

| User asks | What Genie uses | Built by |
| --- | --- | --- |
| "Insertion force for report 30044?" | `cae_results_summary` (typed table) | JSON schema + `ai_extract` + Step 6 |
| "Compare Young's modulus of cover materials across reports" | `cae_materials` | JSON schema |
| "What assumptions were made about the model?" | `gold_search_reports(...)` | chunking + embeddings + vector search |
| "Which reports reference FEM 29022?" | `gold_related_reports(...)` | explicit references, not embeddings |

Rules of thumb the design follows:

1. Numbers come from structured tables, never from search passages.
2. Text and explanations come from search, always with a citation (report, section, page).
3. Relationships between reports come from explicit references, not "these two look similar".

---

## Glossary

- **AI function**: a SQL function that calls an AI model, e.g. `ai_parse_document`, `ai_extract`, `ai_query`.
- **Chunk**: a passage of a document that is embedded, searched and returned as one unit.
- **Change Data Feed (CDF)**: a Delta setting that records which rows changed, so the index can sync only those.
- **Cosine similarity**: a measure of how close two vectors point in the same direction.
- **Delta Sync index**: a vector index kept automatically in step with a Delta table.
- **Embedding**: a vector of numbers that represents the meaning of a text.
- **Endpoint (vector search)**: the compute that hosts and serves vector indexes.
- **Hybrid search**: combining keyword matching and semantic (vector) matching.
- **JSON**: a text format for structured data made of objects, arrays and values.
- **JSON Schema**: a description of the fields, types and meanings a JSON document must have.
- **MERGE**: a SQL statement that inserts, updates and deletes rows in one step.
- **MRR / hit@k**: search-quality metrics based on the rank of the first correct result.
- **Primary key**: a column that uniquely identifies each row (`chunk_id`).
- **RRF (Reciprocal Rank Fusion)**: merging ranked lists by summing 1/(60 + rank).
- **Top-k**: the k best results returned by a search.
- **VARIANT**: a Databricks column type for semi-structured JSON-like data, read with `:` paths.

---

## Exercises

1. **Read a VARIANT.** Run `SELECT file_name, extracted:response:report_number::STRING, extracted:response:contact_friction FROM tedatacatalog_sandbox.te672648.cae_report_extracted` and compare with a PDF.
2. **Add a schema field.** Add `"mesh_size_mm": n("Typical element size in mm, if printed")` to `EXTRACTION_SCHEMA`. Set `REEXTRACT = True`, run Steps 4 to 6, and note that `SIM_SCHEMA_VERSION` changes.
3. **Inspect chunks.** Query `cae_report_chunks` for report 30044 and read 3 chunks. Is each one about a single topic? Does it make sense on its own?
4. **Try filters.** Run `search("friction", report="30044")` and `search("friction", chunk_types="remark")`. Explain why the results differ.
5. **Break and measure.** Temporarily remove the context header (the `'CAE report ' ... 'Section: '` part) from `chunk_text`, rebuild and sync the index, and rerun the search-quality test. Compare hit@5 and MRR. Restore the header afterwards.

## Self-check quiz

1. Why are forces extracted with a JSON schema instead of being answered from search passages?
2. What two things does a field's `description` do in the extraction schema?
3. Why does the notebook chunk by section instead of every 500 characters?
4. What is the purpose of the context header at the top of each chunk?
5. Why must the question and the chunks be embedded with the same model?
6. What does `PipelineType.TRIGGERED` mean, and when does the index update?
7. Why is `delta.enableChangeDataFeed = true` set on the chunk table?
8. In RRF, why do we combine ranks rather than raw scores?
9. A passage ranks 1st in vector search and is not found by keyword search. What is its fused score?
10. What does an MRR of 0.5 tell you?

Answers: (1) numbers must be exact and comparable in SQL; (2) it describes the field and acts as the instruction to the model; (3) sections are real topics and are not cut mid-table; (4) it adds report, section and page context so the chunk is unambiguous and citable; (5) vectors from different models are not comparable; (6) it syncs only when `sync_index` is called, once per notebook run; (7) so the sync re-embeds only changed rows; (8) scores from different methods are on different scales; (9) 1/61, about 0.0164; (10) on average the first correct passage is around rank 2.
