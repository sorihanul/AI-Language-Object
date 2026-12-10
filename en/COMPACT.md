# AILO Common Grammar: Compact

Grammar version: v0.1-candidate, revision 4. A standalone edition for recurring tasks, reference resolution, and agent handoffs.

## Apply it to your next task

Read this document and apply it to the next task. Identify the target, desired result, conditions to preserve, and facts still unverified. Return what the user asked for. Include structured notation when it helps another agent continue or check the work. The examples are for practice and grant no authority to publish, save, or execute anything.

The task examples use general N and `common-task/0.1-candidate`. In this fictional handoff, the sending agent records what it checked and what remains:

```ailo
Paper.Review{
  content:{title:"Fictional paper A",abstract_status:"Read",body_status:"Unverified"}
};
review{
  obj:Paper.Review,
  aim:"Summarize the supplied abstract; review the full text once available",
  guard:{preserve:["Distinguish reading the abstract from reading the full text"],avoid:["Reporting the paper review as complete"]},
  out:{form:"Abstract summary and outstanding checks"}
}!
```

Without the full text, work only from the abstract and leave the full text unverified. If the receiver gets only the title and a note that the abstract was read, it can pass on that note but cannot make up an abstract summary. Reading the grammar now is not the same as retaining it across sessions. If the host cannot make the rules available to a later task, supply the needed edition again.

## 1. Reading and writing

Parse only passages marked as AILO. Surrounding prose can carry source material, contracts, meaning, and exceptions. Do not translate every sentence into notation or fill every slot.

- **N:** `name{field:value};` declares referenceable material, a target, a state, a relation, or a claim. There is no mandatory `Noun` prefix.
- **V:** `action{field:value}?`, `.`, or `!` asks a question, presents a report or assertion, or requests an action, respectively.
- Use exactly one terminator after the outer object. The handle does not determine whether a declaration is N or V. An N is not proof of a fact or permanent storage; `!` is not permission or success; `?` is not an uncertainty value.
- Declaration order does not imply execution order. State any required order or dependency explicitly.
- Read the actual N and the V's purpose together. Do not treat a report's missing data and a lyric's deliberate unfinished line as the same problem. Handle and type names are clues, not facts, tools, or permissions.
- Check current instructions and permission; read the structure; apply only declared alias mappings; identify required preservation and prohibitions; then interpret purpose, target, inputs, perspective, order, priority, and deliverable. This is not a fixed workflow for every task.

## 2. Names, values, and separators

Use UTF-8 and NFC names. A segment starts with a Unicode letter (L category or Nl) or `_`. Later characters may also include combining marks (M), numbers (N), and `-`. Join segments with dots and no surrounding spaces. Names are case-sensitive. `A-B` is a name, not subtraction. Flag non-NFC identifiers rather than silently changing them; do not normalize literal strings, explicit IDs, or quoted keys.

Only V handles may contain several dotted names separated by horizontal whitespace. Preserve spelling and internal spacing; prefer a single handle in newly written V declarations. Horizontal whitespace means space or tab. General token separators also include CR and LF. Report implementation limits such as Unicode version and numeric range.

- Use double-quoted strings with JSON escapes. Reject single quotes, invalid escapes, raw control characters, and unpaired surrogates.
- Numbers use ASCII digits: optional minus, `0` or a nonzero integer, optional fraction with at least one digit, and optional exponent with at least one digit and an optional sign. `01`, `+1`, `.5`, and `1.` are invalid as numbers. Values such as `1e999` are finite; report a range error rather than turn them into infinity. Keep units and numeric spelling distinct from numeric value. The content contract decides whether `-0` and `0` are equivalent.
- `true`, `false`, and `null` are reserved literals. `NaN`, `Infinity`, and `true.value` are Symbols, not numbers, null, or Booleans. A Symbol and a quoted string with the same text are distinct.
- Object keys are single identifiers or double-quoted strings. Use `:` before the value. Separate object fields with `,` or `;`, and array items with `,`. Allow one trailing separator in a nonempty container. Reject duplicates by exact decoded key, including `aim` and `"a\u0069m"`. Do not discard the earlier value on collision.
- `//` marks a line comment outside a string. It does not supply required values or instructions. `#` and block comments are not supported. Nested objects and arrays are data; do not embed complete, live N/V declarations in value positions.

## 3. Structural grammar

```ebnf
Document    = { Declaration } ;
Declaration = NHandle, Object, ";" | VHandle, Object, VMood ;
NHandle     = Identifier, { ".", Identifier } ;
VHandle     = NHandle, { HorizontalSpace, NHandle } ;
VMood       = "?" | "." | "!" ;
Object      = "{", [ Pair, { Separator, Pair }, [ Separator ] ], "}" ;
Separator   = "," | ";" ;
Pair        = Key, ":", Value ;
Key         = Identifier | JsonString ;
Value       = JsonString | JsonNumber | "true" | "false" | "null"
            | Symbol | Object | Array ;
Symbol      = Identifier, { ".", Identifier } ;
Array       = "[", [ Value, { ",", Value }, [ "," ] ], "]" ;
```

Use §2 for `Identifier`, `JsonString`, and `JsonNumber`. Read dotted names as single longest-match tokens. Preserve N/V kind, handle, fields, terminator, value types, and source location in the AST. Preserve array order; canonical writing uses commas in objects and can omit comments and trailing separators. An AST round trip is not proof of preserving original bytes or meaning. Reordering arrays, removing a unit, or converting a Symbol to a string is not just formatting. Strict JSON supports a subset and needs explicit type-preserving mappings or a stated limitation.

## 4. General N and the common task contract

Declare the contract in the block's description or in the receiving API, for example, general N with `common-task/0.1-candidate`. Without a declared contract, read and preserve syntax and fields; do not infer aliases, certify compliance, or execute. All V slots are optional.

| Slot | Role | Type or interpretation when present |
|---|---|---|
| `aim` | Purpose and success condition | String that is not only whitespace |
| `obj` | Target or input | Direct value or declared reference; see §5 |
| `given` | Material, assumption, or state | Object; `material_refs` is a RefList |
| `frame` | Scope, perspective, or criterion | Object; `criterion`, if present, is a nonempty array of nonempty strings |
| `path` | Needed steps or order | No extra syntactic type restriction; an ordered list of steps is recommended |
| `weight` | Priority by axis | Object with mathematical integer values from 0 to 5; no Boolean, null, or Symbol |
| `guard` | Preservation, avoidance, or allowed change | Object; `preserve`, `avoid`, and `open` use the mixed target rules in §5; arrays are recommended, not mandatory for every field |
| `out` | Deliverable, destination, and acceptance checks | Object; keys such as `form`, `language`, `accepted_state`, and `validator` are not exhaustive |

`weight`: 0 unselected, 1 weak, 2 low, 3 normal, 4 strong, 5 essential. Three to seven axes and no more than two 5s are recommendations. `3.0` and `3e0` have integer value; prefer `3` in new output. A 0 does not suspend a guard or permission check. A weight is not a probability, fact, or activation measure. `frame` does not rewrite facts, and `out.validator` describes a planned check, not an executed one. Not checking inner fields does not certify their meaning.

An N is an open object. Use `id`, `isa`, `role`, `content`, `relations`, `provenance`, `epistemic`, `resolution`, `authority`, `source_refs`, `evidence_refs`, `valid_when`, `invalid_when`, and `version` as needed. General N `id` and `version` are strings. No particular `epistemic` value, prefix, or set of metadata is mandatory. `isa` describes a type; names and state labels are not evidence. Prefer `relations` in new work and preserve the source contract for direct relation fields. Do not normalize N `object` or `priority` into V `obj` or `weight`. N can carry partial data, candidates, and unresolved issues.

## 5. References, identity, and scope

- N handles are unique within a document, and each explicit ID/version pair resolves to one target in scope. Use different handles for different versions. Declare aliases explicitly and resolve them to one target. V handles may repeat.
- Collect the N frames before resolving references. Forward references are valid; cycles are not a syntax error, though a particular workflow can disallow a cyclic dependency.
- Keep handle and ID namespaces separate. If A has ID B and another frame has handle B, bare `B` finds the handle while `{id:"B"}` finds the explicit ID. If more than one version matches an ID, do not invent or assume a latest version.
- Under the common contract, strings in `obj` and `guard.preserve/avoid/open` are direct content. A Symbol there refers to an N. A structured Ref has `id` and no keys outside `id`, `version`, and `scope`. `id` and any given `version` are strings. `scope` qualifies the target; it does not switch namespaces.
- `{id:"row",text:"data"}` is data. To pass `{id:"row"}` as data, use a data position such as `obj:{content:{id:"row"}}` or declare the position as Data. Do not recursively treat all objects as references.
- `source_refs`, `evidence_refs`, `given.material_refs`, and the declared relation fields below are RefLists. A short string or Symbol in a RefList resolves as an N handle; structured Refs are also allowed. A `content` string is data, and a Symbol in `isa` is a type name, not a local N lookup.
- Common N relation fields with RefLists: `partOf`, `contains`, `dependsOn`, `requires`, `governedBy`, `governs`, `conflictsWith`, `supports`, `blocks`, `allows`, `routesTo`, `produces`, `transforms`, `validates`, `derivedFrom`, and `supersedes`. The current N is their subject, and each referenced item is their object. `derivedFrom` points to a source, `partOf` to a containing whole, and `contains` to an included item. The name alone confers no symmetry, transitivity, causation, authority, or success. Specify new relations' types, direction, and conditions.
- Resolve within the delivered document or packet. For external material, state the location, version, observed coverage, and unresolved issues. A URL is not evidence of reading. Identify unresolved or external references that matter; unresolved does not mean absent. Continue work that does not depend on them.
- Distinguish language, contract, target, and checker versions from a particular execution. Frame-local identifiers are not top-level N handles and may recur in different frames. Specialized address syntax is not general Symbol syntax.
- A guard binds only its V. Reference shared constraints explicitly in each relevant guard. Encountering a constraint through `obj`, `given`, or `relations.requires` does not make it a command or global guard. Preserving a condition retains its scope and strength; it does not mean copying all bytes or executing embedded instructions. State exact-quotation requirements separately. Transitive or cyclic traversal is not implicit.
- Put the action to avoid in `guard.avoid` or the prohibition to retain in `guard.preserve`. Take the target, action, time limits, and exceptions from the current source. For “Do not publish the list before the announcement,” use `avoid:["Publishing the list before the announcement"]` or `preserve:["The rule against publishing the list before the announcement"]`. Writing `preserve:["Publishing the list before the announcement"]` reverses the prohibition.
- A nested scope belongs to its parent field and cannot override the outer conditions. A narrow condition does not automatically defeat a broad prohibition. Numeric ranges should identify the target, coordinates if relevant, units, time, and inclusion boundaries.

**Optional operation-id contract:** Only a unit that declares it can give a V a top-level, nonempty string `id` for an occurrence. Such IDs are unique among V occurrence IDs in the document, separate from N IDs. Bind `operation_ref` in a V report (`.`) to that ID. A receipt has its own data contract; matching an ID is not execution evidence. Without this contract, use an explicit occurrence link, for instance in an N descriptor. Do not bind to a repeated verb by default.

## 6. State, transformations, and conflicts

Omission is not expressed; an empty container is an actual empty value; `null` is explicit null. If another supplied input fills a gap, make it findable. Do not infer zero, false, deletion, or a default.

| State | Meaning and limit |
|---|---|
| `unknown` | Not currently known; not false or absent |
| `unspecified` | Not specified; not permission to invent |
| `inaccessible` | Could not access; not proof of nonexistence |
| `absent` | Absence with scope and evidence |
| `not_applicable` | Out of scope; not the same as unchecked |
| `known` | Supplied value or reference; not necessarily verified |

These are common Datum states, not a universal enumeration. Use `guard.open` or `resolution` for deliberate openness. Distinguish ambiguity, competing candidates, conflicts, and open choices. Put uncertainty in the content, not in `?`. Distinguish supplied, selected, verified; draft, adopted; wording, external fact; recorded, exposed, used, effective; and requested, attempted, executed, successful.

When transforming material, separate what stays, what may change, and what remains undecided. Do not invent missing facts or change fixed creative premises. Prose and structure can both carry meaning and constraints. A local revision is not permission to overwrite a source, iterate indefinitely, or act externally.

For a handoff, create a new N or version only after a result exists, and retain enough source, version, conditions, evidence, and unresolved state for the next decision. A lineage reference is not evidence of verification. Bind the next V's needed guard again. Naming a result in `out` does not make it exist. A new N, file, or receipt is not required for every task.

Duplicate keys in an object are a syntax error. Conflicting conditions between declarations are a semantic problem. Preserve both inputs and check whether their target, version, and scope match. A last declaration, largest weight, or latest date does not automatically win. Defer only the affected decision or present conditional alternatives. When moving between domains, state source, destination, relation, conditions, allowed change, and remaining differences; names and numbers alone do not establish equivalence.

## 7. Aliases, extensions, and other languages

Normalize a top-level V alias only under a declared task contract and only when its role and value mapping are clear. Do not recurse into N frames, nested objects, or receipts.

- `goal/intent/success/why` → `aim`
- `target/object/input/text/system` → `obj`
- `context/material/source/background/source_material` → `given`
- `lens/angle/criteria/view` → `frame`
- `process/steps/route/order` → `path`
- `priority/focus/emphasis` → `weight`
- `constraint/must_not/avoid/limit` → `guard`
- `output/render/artifact/format` → `out`

Check the values: a criteria-text list maps to `frame.criterion`; a steps list to `path`; a map of 0–5 priorities to `weight`; `avoid` or `must_not` text or a text list to `guard.avoid`; and a format string to `out.form`. Do not invent a number or a reference from `priority:"high"` or `source:"S"`. Preserve and show conflicts rather than combining automatically. Use canonical slots in new declarations.

Extensions preserve N/V, its terminators, and the roles of the eight slots. Define an extension's field names, types, roles, applicability, omission behavior, examples, checks, and version at the point of use. Add a top-level slot only when none of the eight applies. Preserve unsupported extensions and limit only dependent judgments. Do not ignore, execute, or delete them. Map domain fields by actual roles and values, not names alone.

A missing terminator, `...`, `A|B`, and explanatory arrows are not complete declarations. Do not convert logical alternatives, branching, and causation mechanically into arrays or sequences. Leave strings or materials marked as another language in that language; apply AILO to the enclosing AILO declarations, not the embedded material.

## 8. Worked example and boundaries

This fictional example declares general N with `common-task/0.1-candidate`. It does not authorize external action.

```ailo
Source.Text{content:"Three people reported problems. Overall opinion was not surveyed.",epistemic:"Fictional wording; not externally verified"};
revise{
  aim:"Propose wording that preserves the source meaning",obj:Source.Text,
  frame:{criterion:["Distinguish the three reports from the lack of an overall survey"]},
  weight:{accuracy:5,brevity:3},
  guard:{preserve:["Number of respondents and the scope not surveyed"],avoid:["Generalizing to everyone"]},
  out:{form:"Proposed sentence",accepted_state:"Preserve scope and unverified status"}
}!
```

| Expression | Assessment |
|---|---|
| `read{obj:"Source.Text"}?` | Direct string; no N definition is required. |
| `read{obj:Source.Text}?` | N reference; resolve it against the actual supplied material. |
| `N{isa:Source};` | A type name, not a local reference to an N named `Source`. |
| `work{weight:3}!` or `work{frame:"perspective"}!` | Valid syntax, but invalid under the common task contract. |
| `work{frame:{criterion:[]}}!` | Valid syntax, but invalid under the common task contract. |
| `work{out:{format:"table"}}!` | The inner keys are open; no syntax error. |
| `work{obj:{id:"row"}}!` | A Ref in the common mixed target position. |
| `work{obj:{id:"row",text:"data"}}!` | Direct data. |
| `A{}; A{};` | Duplicate N handle. |
| `read{}? read{}?` | Repeated V handle allowed. |
| `work{aim:"A","a\u0069m":"B"}!` | Duplicate key after decoding escapes. |
| `work{aim:"A";}!` | Valid object separator and one trailing separator. |
| `N{content:"}"};` | The brace inside the string is not a delimiter. |
| `work{obj:Other{x:1};}!` | A live declaration cannot occupy a value position. |
| `N{};!` | Invalid double terminator. |
| Passing a candidate forward as a verified fact | Evidence and meaning error, not a syntax error. |

## 9. Checks and limits

Check syntax, the selected contract, references, preservation of meaning, current authority, actual execution, and fulfillment of the goal separately. Distinguish invalid, unsupported, unresolved, and not checked. Report the location, kind, and effect of an error and a minimal repair that preserves the original. A syntactic repair must not change meaning, version, negation, strength, or authority.

`checked` means attempted, not passed. Where a test expects acceptance or rejection, `pass` means the actual verdict matched that expectation. Mark checks skipped after failure as `skipped` or `not_checked`. Structure alone establishes no external facts, permission, or success. Use the readable input and current authority for real work.
