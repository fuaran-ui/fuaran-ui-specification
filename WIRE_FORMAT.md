# Fuaran wire format (canonical JSON)

**Status:** stable (see [`STABILITY.md`](../fuaran-dotnet/STABILITY.md) → "Wire format"). **Version:** wire format v1 – profile `core@1.0`, language rev **0.2.0** (see §15 for the version/profile + forward-compatibility contract, and §1.1 for the 0.2.0 revision summary).

This document is the **permanent, language-neutral specification** of the Fuaran UI tree's JSON wire format. It is the authority; the F# encoder ([`Fuaran.UI.OpStream.Abstractions.CanonicalJson`](../fuaran-dotnet/src/Fuaran.UI.OpStream.Abstractions/CanonicalJson.fs)) and decoder ([`Fuaran.UI.Ops.JsonDecode`](../fuaran-dotnet/src/Fuaran.UI.Ops/JsonDecode.fs)) are one *conformant host* – the reference – of this contract. The other conformant codec hosts (TypeScript, Python, Go, Rust) and any third-party host implement the same contract from this doc + the conformance corpus – **without reading F# source**. The **§11.0 roster** is the authoritative list of hosts and their roles (codec host vs native render projection).

The executable conformance suite is the fixture corpus [in this repository](./), indexed by [`manifest.json`](./manifest.json) – the authoritative enumeration of every fixture family and count. A decoder/encoder pair built from this document alone must pass every fixture assertion the manifest enumerates.

The conventions this specification and its corpus are written under – canonical bytes, the corpus as oracle, the manifest as the authoritative enumeration, forward coupling, and how a specification in this family extends – are stated once in [`SPEC_CONVENTIONS.md`](./SPEC_CONVENTIONS.md) and are **normative here**.

---

## 1. Scope and shape

The wire format serialises two top-level artefacts:

| Artefact | F# type | Encode | Decode | Round-trip target |
|---|---|---|---|---|
| **Node** (a UI tree) | `Node<'Msg>` | `encodeNode` | `decodeNode` | `Result<Node<obj>, DecodeError>` |
| **TreeOp** (a tree edit) | `TreeOp<'Msg>` | `encodeOp` | `decodeOp` | `Result<TreeOp<obj>, DecodeError>` |

Both are produced as a single JSON document (RFC 8259) with no leading/trailing whitespace. The decode side is **storage-shape erased**: it always yields `Node<obj>` / `TreeOp<obj>` because the wire form carries no typed-`'Msg` information (every `'Msg` payload encodes as the `"<closure>"` sentinel – see §4). Typed callers re-attach a real `'Msg` downstream via their own `moduleMsgDecoder`.

The fundamental conformance property is **byte-stable round-trip**:

```
encode(decode(encode(x))) == encode(x)     for every value x
```

The corpus stores `encode(x)` for each round-trip fixture; a conformant host asserts `encode(decode(inputFile)) == inputFile` byte-for-byte.

### 1.1 The 0.2.0 revision (pre-publish coordinated rev – clean break)

The 0.2.0 language rev is a **single coordinated change** to the canonical bytes, taken while the
language is pre-launch so no legacy aliases for the *retired* names ship (retired vocabulary is a
hard decode error, not a deprecation). Sanctioned by §15.4's pre-1.0 posture; every corpus fixture
was regenerated on the new bytes in the same change-set. The six strands:

1. **Rename law – scalar `value`, collection `source`.** A *scalar displayed value* is named
   `value` (`Metric` / `LabelValueRow` / `Fact`); `source` is reserved for *collection feeds*
   (`Sparkline` / `DataGrid` / `Chart` / `Map` / `Select`, `Binding.Format.source`,
   `Binding.Transform.source`). The old `Metric.source` / `LabelValueRow.source` are **not**
   accepted (clean break); the web-prior `data` alias remains (§3.6).
2. **Filters unification.** The parallel `FilterKind` DU (`TextFilter` / `ChoiceFilter` /
   `RangeFilter` / `SegmentedFilter`) is **retired**; a filter chip's control is an ordinary
   `FormFieldKind`, and a new `FormFieldKind.Range` absorbs the dual-thumb range control. A chip
   control with **no `value` field** decodes to the auto binding `Filter(<chip name>)` – the
   declarative floor for filters (§3.3).
3. **`Binding.Filter.defaultValue`.** The Filter binding gains an optional slot-typed
   `defaultValue` (mirror of `State.defaultValue`) – the value the resolver yields before the
   filter is first written (§3.3).
4. **Bare-string `TextSource.Literal` is canonical.** The bare JSON string is the *encoder's*
   Literal form; the `{"$type":"Literal"}` envelope moves to the lenient-accept side (§16).
5. **Sentinel omission.** The three no-information closure sentinels are off the wire:
   `Binding.Query.accessor`, `Binding.Selection.accessor`, `Action.Dispatch.msg` (§4).
6. **Behavioural omitted-when-default.** Five behavioural flags join the §3.6 omit-when-default
   discipline on BOTH boundaries: `DataGrid.editable` (false), `Progress.indeterminate` (false),
   `Tabs.orientation` (`Horizontal`), `Toast.dismissable` (**true** – the one omit-when-TRUE),
   `Callout.dismissable` (false); segmented `orientation` omission becomes encoder-symmetric.

**0.2.1 addendum – the symmetric form-field auto-bind.** Strand 2's omission rule extends to its
fixpoint: a **Form field** whose `value` slot is absent decodes to
`{"$type":"State","key":<the field's own id>,"defaultValue":<the slot's typed placeholder>}` and
the encoder symmetrically omits a `value` that is exactly that auto-binding – so ONE rule covers
the whole control vocabulary: *every control may omit `value`; a filter chip auto-binds
`$filters.<name>`, a form field auto-binds `$state.<field id>`*. The typed placeholders (empty
string / `0` / `false` / null-choice / `{min 0, max 0}` / ISO-empty date) are pinned by the
reference implementations and the `form-declarative-minimal` fixture; input carrying the explicit
auto-shape normalises to the omitted form (`lenient-596-form-explicit-auto-state`). Eval-driven:
the first 0.2.0 cohort's largest failure class (38/122 first-time parse fails, every provider) was
exactly this omission – the intent was unambiguous, so the language legalised it.

---

## 2. JSON syntax conventions (the canonical encoder rules)

These twelve rules make the encoding **deterministic**: two structurally-equal inputs (modulo closures) produce byte-for-byte identical output across .NET, Fable, process restarts, and machines. This is load-bearing for hash-chain integrity and for the AI pre-emit wire-shape gate. A conformant *encoder* MUST follow all twelve; a conformant *decoder* MUST accept the output and (per rule 2) any key ordering.

1. **UTF-8 source, ASCII for control chars only.** Structural punctuation is ASCII. Non-ASCII characters inside strings pass through as their literal UTF-8 sequence – **no `\uXXXX` escaping for non-control characters** (escaping would inflate output and confuse the wire-shape gate).

2. **Object keys are sorted alphabetically by Ordinal comparison** on encode (`StringComparer.Ordinal` – *not* culture-aware, *not* case-insensitive). Empty objects render `{}`. **Decoders MUST accept any key order** – the structural shape is what matters, not the byte order. (Encoder enforces order; decoder tolerates any order. Field lookup is by name.)

   **"Ordinal" means UTF-16 code-unit order, and the distinction is observable.** Comparing by UTF-16 code unit, by Unicode code point and by UTF-8 byte agree on every key up to `U+FFFF`, and code point and UTF-8 byte agree everywhere — but UTF-16 disagrees with both above the BMP, because a surrogate pair begins at `U+D800`–`U+DBFF` and therefore sorts *below* a key starting in `U+E000`–`U+FFFF` that it sorts *above* under the other two. So an object carrying an astral key beside a private-use or specials-block key canonicalises to two different byte sequences, and therefore to two different hash-chain and teleport digests, depending on which comparison a host reached for. This rule pins **UTF-16 code-unit order** everywhere, including for astral keys, and a host whose native string sort is by code point or by byte must map into it rather than assume agreement. It applies to author-supplied keys as much as to spec-minted ones — the rule-12 payload positions (`Custom` props, `Notify` / `SetState` / `AiTool` payloads, `I18n` args, row-feed field names) are where a non-BMP key actually arrives, and the `custom-nonascii-keys` fixture pins the boundary.

3. **Lists / arrays preserve source order.** A list is an *ordered* structure (sibling order matters for layout). Empty arrays render `[]`.

4. **`None` / null fields are EXCLUDED from object output.** An `option` that is `None` does **not** render as `"key":null` – the key is omitted entirely. `Some x` renders the unwrapped `x`. This keeps emissions minimal. **Corollary for decoders:** an absent optional key means `None`; never synthesise `null`.

   **There is NO exception (Phase 677).** `null` does not appear anywhere in a canonical Fuaran emission. It is not a value in this model: **absence is structural**, expressed by a missing key. Until 0.2.x the obj-erased `Binding.Static` seam and `Binding.State.defaultValue` carved themselves out and emitted `"value":null` / `"defaultValue":null`; they now omit the key, and the carve-out is gone. That exception was not free — it left `Fuaran.Core.Wire.JVal` unable to parse two of this corpus's own fixtures, and produced a host bridge that silently turned a null into an empty string.

   **Decoders still ACCEPT `null` at those two positions** as a §16 lenient shorthand for absence (models emit null naturally, and the intent is unambiguous), normalising it to the omitted form. Accepting is not emitting: `encode(decode(x))` never reproduces a null. Everywhere else — the rule 12 structured-payload positions — `null` remains a hard decode error.

5. **Numbers.**
   - **Integers** render as decimal with no leading zeroes, no decimal point, no exponent (`42`, `-7`, `0`).
   - **Floats** render in the **canonical layout** of .NET `Double.ToString("R", InvariantCulture)` – the shortest digit sequence that round-trips (`parse(toString(x)) == x`), laid out as follows. This layout is **mandatory for every finite double across the whole range**, not implementation-defined outside int53 (Phase 117):
     - The **shortest round-trip significant digits** (both .NET `"R"` and the JS `Number.prototype.toString()` produce the same digit sequence since .NET Core 3.0 / V8 – they differ only in *layout*, which this rule pins).
     - Let `e` be the base-10 exponent of the leading significant digit (`x = d₀.d₁d₂… × 10ᵉ`). Use **fixed-point** notation iff `-4 ≤ e ≤ 16`; otherwise **scientific** notation.
     - Scientific notation is `<mantissa>E<sign><exp>`: an uppercase `E`; an **always-present** exponent sign (`+`/`-`); the exponent **zero-padded to at least two digits** (`1E+21`, `1E-07`, `1.2345678901234568E+17`, `5E-324`). The mantissa has no decimal point when it is a single digit (`1E+21`), otherwise a single leading digit then `.` then the rest (`1.602E-19`).
     - This differs from the JS native `String(x)` form (lowercase `e`, no sign-padding, a wider fixed-point threshold), so the TypeScript host **normalises** `String(x)` into this layout (see `@fuaran-ui/ops` `encode.ts` `formatFiniteDouble`); the F# host emits it natively via `ToString("R")`. The two are byte-identical over the full finite-double range – exercised by the `metric-float-*` corpus fixtures (1e21, 1e-7, a 17-significant-digit value, an integer > 2^53) and the cross-host property fuzzer.
   - **Negative zero collapses to positive zero** (`0`, never `-0`).
   - **Special values** `NaN`, `+∞`, `-∞` render as the **quoted strings** `"NaN"`, `"Infinity"`, `"-Infinity"` (RFC 8259 forbids them as bare numbers). See §7 for the decode side.
   - **Integer identity, and where it stops.** The two layouts above are chosen by the SLOT, not by the token. At a **typed float slot** the decoded value is an IEEE-754 double and re-encodes under the float layout whatever the token looked like: `100000000000000000.0` at a float slot re-encodes as `1E+17`, its base-10 exponent being 17 and the fixed-point window ending at 16. At a **typed integer slot** (§7) it is an integer and re-encodes under the integer layout. In a **rule-12 structured payload position**, where no slot declares a type, the token decides: a token with no `.`, no `e`/`E` and a magnitude within **±(2⁵³−1)** keeps integer identity and re-encodes under the integer layout; every other token is a double and re-encodes under the float layout.

     **±(2⁵³−1) is a boundary of the FORMAT, not of one host.** Beyond it a decimal integer token has no representation every host holds exactly — three hosts route every number through a double, one keeps an `int64`, one an arbitrary-precision integer — so one document canonicalises to different bytes on different hosts and therefore to different hash-chain and teleport digests. A conformant **encoder MUST NOT emit** an integer token outside that range: carry a uint64 column or a 19-digit identifier as a **string**. A conformant **decoder MUST refuse** one it receives with `INVALID_JSON`, **unless** the token is the canonical float layout (above) of the double it reads as — `10000000000000000`, the fixed-point layout of `1E+16`, is read, because a conformant encoder writes exactly those bytes for that double and they survive decode-then-encode unchanged; `9007199254740993`, which reads as the double `9007199254740992`, is refused, and so is a 19-digit identifier. The test is on the TOKEN, never on the parsed double, because 2⁵³ + 1 rounds to 2⁵³ and a range check on the value would wrongly admit it. **Amended by Phase 2286 (2026-10-22)**: until then a decoder treated such a token as a double and accepted the rounding, a §16-class lenient normalisation pinned by a `lenient/` fixture. That admitted a document whose canonical bytes differ from its own, which the substrate's grammar refuses at every entry point of the reference host; refusing it costs no legitimate document, since no conformant encoder can emit the token (the `reject-json-integer-beyond-int53` fixture pins the refusal).

6. **Strings** are quoted with these escapes, and **only** these:
   - `"` → `\"`
   - `\` → `\\`
   - control chars `U+0000`–`U+001F` → `\uXXXX` (lower-case hex, four digits)
   - everything else passes through literally – including `/`, which is **not** escaped (RFC 8259 permits `\/` but does not require it; the canonical form is un-escaped).

7. **Booleans** render `true` / `false`.

8. **DU cases** render as an object with a `"$type"` discriminator (sorted by rule 2 it lands before any lower-case data key) whose value is the case's **short name** (`"Static"`, `"Query"`, `"EditNode"` – never fully-qualified), followed by the case's payload fields. Example: `Binding.Static 42.0` → `{"$type":"Static","value":42}`. See §3 for the full discriminator map.

9. **Tuples** render as positional arrays (`(1, "x")` → `[1,"x"]`).

10. **Closures / function values / unobservable runtime payloads** render as the sentinel string `"<closure>"`. See §4.

11. **`obj`-typed values** (the remaining erased seams: untyped `Binding.Static` statics, a `PropValue.Native` op value) are best-effort: if the runtime type matches a recognised JSON primitive (string, bool, `int`, `int64`, `float`, `float32`, `DateTimeOffset`, `DateTime`), encode that. `DateTimeOffset`/`DateTime` encode as Unix **seconds** (`int64`). Anything else renders the sentinel `"<opaque>"`. **No reflection over arbitrary CLR objects.** The slot-typed `Static` payloads the language enumerates (options / values / series / markers / **row feeds**) bypass this rule with typed encodings – see §5 for the table and the residual-opaque boundary. Rule 11 still governs *inside* a row, at the individual cell.

12. **Structured JSON payload positions** – `Custom` props, `Action.Notify` / `SetState` / `AiTool` payloads, `I18n` args, and a wire-form `UpdateProp` value – carry a structured JSON value (`JVal` on the F# host) and round-trip **faithfully at any nesting depth within the §21 resource limits**: objects re-encode with Ordinal-sorted keys, numbers under rule 5, no `"<opaque>"` collapse. (This rule read "at any nesting depth" unqualified until §21 landed, which made unboundedness normative and put the format's totality guarantee out of reach – see §21.3.) A JSON `null` anywhere inside such a position is **rejected at decode** (`WRONG_TYPE`, message naming the rule) – the wire model has no null (rule 4): omit the field instead. Since Phase 1661 an `I18n` argument is a `Binding<JSON>` rather than a bare value, and this rule governs its LITERAL arm – which is every argument any host has emitted; see §5, *`TextSource.I18n` arguments*, for the inspection that decides which arm an argument is.

### 2.1 Reserved `$`-prefixed keys

**Object keys beginning with `$` are reserved for this specification and its certified extensions; a host MUST NOT mint one.** The spec uses `$`-keys for the two structural roles a canonical wire needs: the DU discriminator `$type` (§3) and the versioning-envelope keys `$profile` / `$payload` / `$requiredProfile` (§15). Two properties follow from the reservation:

- **Canonical sort position.** Because rule 2 sorts keys by Ordinal and `$` (`U+0024`) precedes every letter and digit, a `$`-key always sorts **before** any lower-case data key on the same object – so a reserved key is deterministically first, never interleaved with a host's data fields.
- **Forward tolerance.** An **unknown** `$`-key on an otherwise-known kind is treated exactly as any unknown key under rule 2 – **ignored on decode**, not an error, and **kept on re-encode** at its ordinal place, first among the keys (§15.8) – so a newer spec revision may reserve a further `$`-key without breaking an older decoder. (This is distinct from an unknown *kind*, which §15.3's transport-only `Unknown` preserves; a `$`-key is object-local metadata, not a kind.)

Host-specific opaque data does **not** ride a `$`-key: it rides the sanctioned wire-omitted / extension slots (`Node.ExtraAttributes`, §9; the theme manifest's `$extensions` pocket) – those are lower-case, host-filled, and outside the reserved namespace by construction.

---

## 3. `"$type"` discriminator dispatch

Every DU position on the wire is a JSON object carrying a `"$type"` string + that case's payload fields. A decoder reads `$type`, dispatches to the per-case parser, and surfaces `UNKNOWN_DU_CASE` (see §6) for unrecognised discriminators, with an `ExpectedShape` hint enumerating the valid cases.

### 3.1 Node envelope

A `Node` has exactly two **required** keys – `id` and `kind`. `state`, `style`, `accessibility`, `tooltip`, `visible` and `fallback` are **optional** and omitted when empty / all-default / `None`. A fully-default node is just `{ "id": …, "kind": … }`.

```json
{ "id": "<non-empty string>",
  "kind": <NodeKind>,
  "state": <StateBehaviour>,         // optional — omitted when empty
  "style": <SemanticStyle>,          // optional — omitted when all-default
  "accessibility": <Accessibility>,  // optional — omitted when None
  "tooltip": <TextSource>,           // optional — omitted when None
  "visible": <Binding<bool>>,        // optional — omitted when None
  "fallback": <Node>                 // optional — omitted when None (Phase 1812; §15.3)
}
```

- `state` (`StateBehaviour`) is an object with optional keys `onLoading` (Node), `onEmpty` (Node), `onError` (always the `"<closure>"` sentinel when present – the `ErrorPayload -> Node` callback is unobservable). **Omitted entirely from the node when all three are `None`** (the common case); a decoder restores the empty `StateBehaviour` on absence.
- `style` (`SemanticStyle`) is `{ "emphasis": <Emphasis>, "tone": <ToneVariant>, "weight": <StyleWeight> }`, each a bare enum string (§3.5), plus the Phase 147 `role`/`voice`. **Omitted entirely when all fields are the default** (`emphasis` = `"Normal"`, `tone` = `"Default"`, `weight` = `"Standard"`, `role`/`voice` default); a decoder restores the default on absence. Each of `emphasis`/`tone`/`weight` is **individually** omitted-when-default on both boundaries (§3.6, Phase 460), matching `role`/`voice`: an absent field restores its identity default on decode, and the encoder omits a field at its identity default even when the object is emitted for the other fields. The Phase 1472 `direction` (`TextDirection`, default `"auto"`) joins them on exactly those terms and is documented below — it is the one member of this record that is not presentational.
- `accessibility` carries optional keys `label` (`Binding<string>`), `labelledBy` (NodeId string), `describedBy` (NodeId string), `role` (ARIA role string), `liveRegion` (`"polite"`/`"assertive"`/`"off"`), `hidden` (`Binding<bool>`), and — since Phase 1812 — `speak` (`TextSource`). Omitted entirely when `None`.

  **`speak` (Phase 1812) is the node's SPOKEN rendering for a voice surface**: what a speech
  projection reads aloud for this node, as authored, translated content — a `TextSource`, exactly as
  `tooltip` is, with the same bare-string canonical form for a literal. It is **inert to every visual
  renderer**: a conformant host MUST NOT let it reach `aria-label`, `aria-describedby`, the visible
  text or any other emitted attribute — the accessible NAME is `label`, and a speech line that leaked
  into the name would rename the node for every screen reader — and a node with `speak` MUST produce
  byte-identical visual and ARIA output to the same node without it. Its consumer is the speech
  projection, which is a separate render target rather than a member of the projection below.
  `nodes/a11y-speak.json` pins the wire; the `a11y-speak` behaviour vector in
  [`a11y-contract.json`](./a11y-contract.json) pins the inertness, by listing the projection
  exhaustively without it. Charter §2.1 field tier: no new kind, no new case.

  > **Ruling (2026-08-25): the trait's `Binding` slots are ordinary `Binding` slots, and the §3.6
  > bare-scalar shape coercion applies to them — stated here explicitly because two hosts have
  > already mis-read this position once.** A bare JSON string in `label` (`"label": "Home"`) and a
  > bare bool in `hidden` decode as `{"$type":"Static","value": …}` under the general "any
  > `Binding<'T>` slot" rule, decode-only, re-encoding to the canonical envelope — they are the
  > sanctioned lenient shorthand, not invalid wire, and equally not a second canonical form. The
  > considered alternative — rejecting the bare string with a didactic — was declined: the general
  > §3.6 scalar rule already normatively covered every `Binding` slot when the question arose (its
  > own admission evidence was measured: `fraction: 0.9` / `activeStep: 1` in the launch evals),
  > and carving this one position out of it would have made the trait the single exception to a
  > position-independent rule. What the defect that raised the question actually showed was two
  > hosts implementing the slot as bare-string-ONLY (dropping the canonical envelope) — the
  > opposite error, fixed host-side. Pinned cross-host by
  > `lenient/lenient-shape-a11y-label-bare-scalar`; per §16 the profile is decode-only and does
  > not change the negotiated wire version (§15) — no optional field is added, so §15.4's
  > additive-minor question does not arise.

  **Normative render obligations for the trait's two `Binding` slots (Phase 1665).** A conformant
  rendering host, given a node carrying `accessibility`:

  1. MUST resolve `label` and `hidden` through the **SCALAR path** (§3.6, §3.3.2) — the same path a
     `Binding` in any other scalar slot takes, so a `Transform` yielding exactly one cell and an
     `Expr` both work at either slot. Resolving either through a ROW-shaped generic path is
     non-conformant: a typed host throws, an erased one yields the rows array, and in both cases the
     slot renders nothing while every byte-parity leg stays green.
  2. MUST emit no `aria-label` when the name resolves to the empty string. An empty accessible name
     is worse than none: it silences the content that would otherwise have named the node.
  3. MUST emit no `aria-label` when the name does not resolve, or resolving it errors — never a
     placeholder, and never a fallback to the node's visible text. This is the same asymmetry
     `visible` has below, and for the same reason: an unresolved binding is not an authored value.
  4. MUST emit `aria-hidden="true"` only on a resolved `true`. An explicit `Static false`, an
     unresolved binding and an errored one all emit nothing — an explicit `false` is distinct on the
     wire from an omitted `hidden`, and a host that collapses the two loses the author's explicit
     "this is NOT hidden".
  5. MUST take these decisions identically on the server and on the client it hydrates, from the
     same seeded sources — the property hydration depends on, stated for the same reason it is
     stated for `visible`.
  6. MUST NOT project `speak` (Phase 1812) into any attribute or text: it is not a member of this
     projection, and the projection's attribute list is exhaustive with it absent.

  **Why this is stated normatively rather than left to the slot's type.** It was left to the type,
  and all five hosts read the name slot through their generic binding path while `hidden` was routed
  to the scalar one — the two adjacent slots of one trait resolved by two different rules. The trait
  is the one part of a node with **no visible output**, so nothing downstream reported it: a region
  whose computed name never arrived rendered exactly like one that had no name to begin with. The
  cross-host behaviour vectors live beside this document in
  [`a11y-contract.json`](./a11y-contract.json)'s `behaviour` section, keyed by node-fixture id, with
  `nodes/a11y-wrapper-transform-label.json` the fixture that pins rule 1.

- `tooltip` (`TextSource`) is a supplementary **hint** about the node — the text a reader is shown on hover or focus, and which assistive technology receives as the node's description. Omitted entirely when absent. It takes every `TextSource` arm, and note that the CANONICAL encoding of a literal hint is a BARE STRING (`"tooltip": "Updated nightly."`) rather than an object: `Literal` is `TextSource`'s transparent case wherever it appears, and `Bound` / `I18n` are the arms that carry a `$type` envelope. The `{"$type":"Literal","text":…}` spelling is decode-accepted and normalises to the bare form on re-encode, exactly as at every other `TextSource` slot.
- `visible` (`Binding<bool>`) decides whether the node is **present in the rendered output at all**. A resolved `false` removes it — no element, no layout, no accessibility-tree entry; any other outcome, including an unresolved or errored predicate, renders it. Omitted entirely when absent. It is NOT `accessibility.hidden`, which is `aria-hidden` over a node that IS rendered; the two are set out side by side below.
- `fallback` (`Node`, Phase 1812) is the **author-declared degraded rendering**: a full node that a reader **behind** this node's kind — one whose decoder meets the kind as a transport-only `Unknown` (§15.3) — renders **in place of** its labelled placeholder. Omitted entirely when absent. It sits on the envelope and not in the kind's spec for the one reason that decides it: a reader that does not understand the kind cannot open the spec, and the envelope is the only place it can still find something to show. The rules are set out below.

#### The author-declared fallback — `fallback` (Phase 1812)

**What each reader does with it.** A **current** reader — one that decodes the node's kind — decodes
`fallback`, preserves it (it re-encodes byte-for-byte like any other envelope field) and **never
renders it**: it has the real node. A **behind** reader lifts it out of the `Unknown`'s preserved
payload — through the same policy-gated node decoder a top-level node meets, so a `DecodePolicy`
(§23) that refuses a kind refuses it inside a fallback exactly as at the root, and the §21 bounds
apply — and renders it where the placeholder would have gone. **The lift does not edit the preserved
bytes**: must-ignore-but-preserve (§15.3) is untouched, the unknown payload re-encodes verbatim with
its `fallback` inside it, and the op-stream hash chain is unaffected. A fallback that is authored but
does not decode on the behind reader degrades to the placeholder — never a partial render, never a
crash. `envelope/envelope-unknown-fallback.json` pins the preservation; `nodes/envelope-fallback.json`
pins the current reader's round-trip.

**Three shape rules, enforced by the emitter (pre-emit), not the decoder** — each is semantic over a
structurally legal shape, and §8.1's reasoning about whole-tree properties applies:

1. **The fallback must be readable at a profile strictly lower than the node's own** (§15.1): a
   fallback the behind reader also cannot read is no fallback. A host enforces this against its
   vocabulary's per-kind profile table where it carries one; every host MUST at minimum refuse a
   fallback whose subtree carries the very kind it stands in for — the one kind the behind reader is
   known to lack — and that is the reference host's **`FUARAN156`** (Error). Today the whole
   vocabulary sits at one profile (`core@1.0`, §15.1) and no per-kind table exists, so the same-kind
   check IS the computable rule; the profile form is stated so that a later minor does not have to
   re-derive it.
2. **No nested `fallback`** — **`FUARAN157`** (Error). A behind reader lifts one level, the fallback
   of the node it cannot read; a fallback's own fallback has no reader, and admitting it would make
   the depth a fallback can hide unbounded.
3. **NodeId uniqueness (§8.1) holds across the fallback subtree.** The fallback is walked like any
   subtree: its ids share the document's one id space, and a duplicate is `FUARAN` duplicate-id like
   any other.

**Ops address into it.** A `TreeOp` path that names a node inside a fallback is **legal and targets
it like any child position** — the ids are document-unique, so the target is unambiguous, and the
fallback is reached through the same lens as the `state.onEmpty` / `state.onLoading` arms, which are
alternative renderings too. The fallback's ROOT is a slot, not a list member, and behaves exactly as
a State arm's root does. A behind reader, which holds the carrier as verbatim `Unknown` bytes, cannot
apply an op addressed inside it — exactly as it cannot apply one into any unknown payload, which is
§15.3's existing rule and not a new one.

**A current reader's reactive walk does not subscribe the fallback's bindings**, because it never
renders it; its analysis walk does see them, because a dangling reference inside the fallback is the
defect the behind reader meets first. A behind reader that lifts it subscribes the lifted node like
any other.

**Emit it sparingly.** A fallback costs bytes on every reader and is shown by none that is current;
an emitter reaches for it only when it knows it is emitting a kind above the floor profile its
readers may hold. Charter §2.1 field tier: no new kind, no new case; every pre-1812 document is
byte-unchanged.

#### Conditional presence — `visible` (Phase 1535)

**It is a node-level TRAIT, on the envelope beside `accessibility` and `tooltip`, for the reason the
trait tier exists**: "should this be here at all" is uniform across every kind, and forty-odd
per-spec spellings of it would be forty-odd independently driftable decisions about one concept.

**`visible` and `accessibility.hidden` are DIFFERENT, and the difference is the whole of this
section.** They are adjacent optional `Binding<bool>` slots on one envelope, they have opposite
polarity, and a host that treats either as the other produces a rendering the document did not ask
for:

| | `visible: false` | `accessibility.hidden: true` |
|---|---|---|
| The element | not emitted | emitted |
| Layout | occupies nothing | occupies its space |
| Accessibility tree | absent | present but `aria-hidden="true"` |
| Reader with assistive technology | nothing is there | nothing is announced |
| Reader without | nothing is there | the content is visible |

**The one-line rule for which to emit: is the node CONTENT the reader should not have now, or
DECORATION the reader should never hear?** Content the reader should not have now — a panel for a
step they have not reached, an empty-state message while there are rows, a badge that only applies to
a full basket — takes `visible`. Decoration a reader should never hear — a purely ornamental glyph
beside a label that already says the same thing, a spacer character, a duplicate of adjacent text —
takes `accessibility.hidden`. A node that must be *seen and not announced* is the only case for
`hidden`; every "not now" is `visible`.

**Normative render obligations.** A conformant rendering host, given a node carrying `visible`:

1. MUST resolve the binding through the SCALAR path (§3.6, §3.3.2) — the same path a
   `Binding<bool>` in any other scalar slot takes, so a `Transform` yielding one cell and an `Expr`
   both work here.
2. On a resolved `false`, MUST emit **nothing at all** for that node and its whole subtree: no
   element, no placeholder, no comment marker, no `aria-hidden`, nothing in the layout and nothing
   in the accessibility tree.
3. On a resolved `true`, MUST render the node exactly as it would have with no `visible` at all.
   The slot changes presence, never appearance.
4. **On any other outcome — the binding does not resolve, or resolving it errors — MUST render the
   node.** An unresolved predicate is not a `false`. A host MAY warn on the errored case; it MUST
   NOT hide.
5. A server-rendering host MUST take decisions 2–4 identically to the client host it hydrates, from
   the same seeded sources. This follows from the rules above rather than adding to them, and is
   stated because it is the property hydration depends on: a node one host emits and the other omits
   is a tree-shape mismatch.

**`visible` is an ORDINARY `Binding<bool>`, and the shared `Binding.State` rule applies to it
unchanged — which has a consequence worth stating in full, because it is the one way a node can
disappear without the rules above being broken.** Under §3.3, a `State` binding carrying no
`defaultValue` on a key nothing has written resolves to the slot's default representation, which at
`bool` is `false`. So `"visible": {"$type":"State","key":"banner.shown"}` on a key nothing writes does
not FAIL to resolve — it resolves `false`, and rule 2 removes the node. This is the same rule
`Modal.open` and `Disclosure.open` already follow (an unwritten `open` key is closed, not open), and
carving `visible` out of it would make one slot the exception to a position-independent rule.

**The spelling for "visible unless something says otherwise" is therefore an explicit default** —
`{"$type":"State","key":"banner.dismissed","defaultValue":true}` — and the reference host reports the
omission as **FUARAN148** (Warning), which stands down under a declared default, under a writer
anywhere in the tree, and under any opaque writer. `nodes/node-visible.json` carries both spellings on
sibling nodes.

**Why an unresolved predicate renders, rather than hiding.** Hiding on absence is the one failure a
reader cannot see, cannot report and cannot work around — the content is simply not there, and
nothing anywhere says a source was missing. Rendering leaves the failure visible to somebody. This is
the opposite default from a predicate `case` (§3.6, `SwitchCase`), and deliberately: a case that
falls through lands on a `default` branch the author wrote, so nothing disappears; a node with no
verdict has no fallback to land on.

**A `false` is not a smaller document.** The subtree is still decoded, still counts against every
§21 limit, and its node ids still participate in the §8 uniqueness rule. `visible` is a rendering
decision, not a decode-time prune — an author who wants the bytes gone removes them.

#### The declared direction (Phase 1472)

**It is a `SemanticStyle` member, and it is the only one that is not presentational.** `emphasis`,
`role`, `tone`, `voice` and `weight` are all statements a host may ignore and still render a document
that says the same thing. `direction` is a **correctness** statement: a value declared `"ltr"` inside
right-to-left prose is reordered by the Unicode bidirectional algorithm unless the run is isolated,
and the reader then reads its digits back in the wrong order (WCAG 1.3.2, Meaningful Sequence). A
host that drops it renders a document that says something else.

```json
{ "id": "reference",
  "kind": { "$type": "Badge", "label": "RR123456789IL", "variant": "Neutral" },
  "style": { "direction": "ltr" } }
```

**The vocabulary is closed and lower-case** — `"auto"` | `"ltr"` | `"rtl"` — spelled in the
values the isolation is ultimately expressed in, on the `liveRegion` posture. `"auto"` is the
identity and is omitted at it (§3.6), so a document that declares nothing is byte-identical to
what it was before this member existed. **An unrecognised token MUST be REFUSED, never coerced to
the default**: a document that meant `"rtl"` and misspelled it would otherwise render as reordered
digits with nothing said anywhere, which is the failure this member exists to prevent. The refusals
are pinned on both arms the member reaches — the node envelope's `style` and `UpdateStyle`'s —
because they are separate decoder paths in every host and a vector on one proves nothing about the
other.

**What it declares is ONE VALUE's own base direction, and nothing else.** Nothing here names the
document's direction, the reader's locale, or which side the layout runs from. **Layout mirroring is
host chrome and has no vocabulary in this format, deliberately**: a mirrored tree and an unmirrored
one are identical in every respect a consumer can observe, and the reader's locale is a fact the host
holds and the emitter does not. A direction declared at a document root would be a per-emitter guess
at a per-reader fact.

**Why a document can say this and a host cannot.** A host is handed a string. It cannot know that
`RR123456789IL` is an opaque identifier rather than more prose, and the bidirectional algorithm's
own inference — first strong character wins — is exactly what gets such a value wrong. Only the
tree knows which of its values are identifiers.

**Normative render obligations.** A conformant rendering host, given a node whose `style.direction`
is `"ltr"` or `"rtl"`:

1. MUST emit the declared direction on the element that carries the node's run — as HTML `dir`, or
   the receiving surface's equivalent — so the run resolves in the declared direction rather than
   from its own characters.
2. MUST **isolate** the run from the surrounding bidirectional context (`unicode-bidi: isolate`, a
   `<bdi>` element, or the surface's equivalent). Direction without isolation is half the contract
   and leaves the neighbouring text reordered around the value.
3. MUST let the declaration WIN over any direction the host would otherwise infer for that node. The
   inference exists for values whose direction is unknown; the declaration exists for the values the
   inference gets wrong.
4. MUST treat `"auto"` as the absence of a declaration — identical in every respect to a node that
   omits the member.
5. MUST NOT derive any other behaviour from it: not a layout side, not a locale, not a text
   alignment, and not a direction for the node's descendants beyond whatever the receiving surface's
   own inheritance already does.

**In the render-fidelity manifest.** Rules 1-5 are carried as the FIRST entry of §13's `traits`
array, the subject population for a member that rides the node envelope rather than any one kind
(`style.direction`, `appliesTo.scope` = `allKinds`, one claim per numbered rule). A conformant
rendering host enumerates them from `render-fidelity.json` rather than from this paragraph and
reports any it does not assert, on the same "not checked is not passed" terms every kind obligation
carries. Rules 4 and 5 are declared as COMPARISONS for the reason §13 records: `auto` is checked by
rendering the declaring node and the omitting node and comparing the bytes, because the reference
host's own `dir="auto"` heuristic makes "emits nothing" a claim that would mean different things on
different hosts. _(Phase 1696. Before it, these five rules were normative prose no gate reached: the
reference host, `fuaran-go` and `fuaran-rs` met them, `fuaran-ts` emitted the isolation without the
direction, and `fuaran-py` emitted neither - and every one of those hosts reported full conformance
for the member, because its CODEC conformance was complete and its RENDER obligation was
undeclared.)_

**The pure-SSR degradation is stated here rather than left to hosts, and there is nothing to
degrade.** Obligations 1–5 are satisfiable with markup and stylesheet alone — no script
participates in any of them — so a server-rendered page with no hydration carries the same
isolation as a fully interactive one. This is stated normatively because a reader who has met the
tooltip trait next door, where one obligation genuinely needs script, would otherwise be right to
wonder which half of this one survives without it. Both halves do.

**Host adoption.** The reference host (`fuaran`) emits and decodes the member; every other codec host
in the §11.0 roster is **pending** until its own change-set lands, on the §11 step-5 terms. A
pending host is not exempt: an undeclared direction is unaffected, but a document that declares one
decodes on a pending host with the member dropped, which is silently the pre-1472 rendering.

#### The tooltip trait (Phase 1112)

**It is a node-level TRAIT, not a field of any kind.** A hint is uniform across kinds — nothing about
"a short supplementary description of this thing" varies with whether the thing is a button or a
metric — so it sits on the envelope beside `accessibility`, and a per-kind spelling of it is not this
trait. In particular `ButtonSpec` carries a legacy host-only `tooltip` slot (§10.1) which is **never
emitted and never decoded**: on a `Button` it is that declared host-only row, read past and dropped;
inside any other kind a `tooltip` is an undeclared member, ignored on decode and kept on re-encode
(§15.8). Neither is a second spelling of the trait.

**It is a DESCRIPTION, never a NAME.** `accessibility.label` names the element; the tooltip
supplements a name that already exists. A host MUST project it as `aria-describedby` and MUST NOT
project it as `aria-label` — an icon-only control needs both slots, saying different things, and a
host that conflated them would leave such a control with two competing names and no description.

**The gesture is not on the wire.** Hover, focus, long-press, touch reveal, placement and delay are
the renderer's own affordance: nothing here names any of them, no event enters the vocabulary, and a
document says WHAT the hint is and never HOW it appears.

**Normative render obligations.** A conformant rendering host, given a node whose `tooltip` resolves
to non-empty text:

1. MUST emit the hint as a rendered element carrying `role="tooltip"` and a stable id, and MUST
   reference that id from `aria-describedby` on the node.
2. MUST place `aria-describedby` on **the element that takes keyboard focus**, and MUST ensure such
   an element exists — giving the node's wrapper a focus stop where the node's own body is not one.
   A description on an element the keyboard never reaches is announced on no interaction at all, and
   a description on a control while a different element is the focus stop is the same failure with
   the parts swapped.
3. MUST render the hint so that moving the pointer onto the hint itself does not dismiss it
   (**hoverable**), and so that it does not disappear on a timer (**persistent**) — WCAG 1.4.13.
   Emitting the hint as a descendant of the hover target satisfies both structurally.
4. MUST merge, not replace, an `accessibility.describedBy` already present: `aria-describedby` is an
   id list, and the document has declared two descriptions.
5. MUST emit nothing at all — no hint element, no `aria-describedby`, no focus stop — when the hint
   resolves to empty or whitespace. Advertising a description that is not there is worse than
   silence.
6. SHOULD bound the hint's size so that its own text is never clipped and it never exceeds the
   viewport's usable width.

**The pure-SSR degradation is stated here rather than left to hosts.** Obligations 1–5 are all
satisfiable with no script at all, and a server-rendered page therefore carries the hint, its
description, and a CSS-driven hover/focus reveal. **Dismissal — WCAG 1.4.13's third half — is not
achievable without script and is NOT required of a pure-SSR host**: a host with a client tier MUST
provide it (Escape, without moving pointer or focus); a host without one degrades to a rendered,
adjacent, always-described hint. Collision-aware repositioning at a viewport edge requires
measurement, is likewise a client-tier concern, and is **not** claimed by any conformance leg.

**Not byte-compared.** These are render obligations, not wire shape: the corpus pins that the slot
round-trips, and the emitted markup is fixed by each host's own render tests. Nothing in
`manifest.json` measures them — stated plainly, because §11.2 vocabulary attestation enumerates
CASES and so covers no field (§11).

#### Near-miss slot names are refused, not ignored (Phase 959)

Rule 2's tolerance of unknown keys has a second **enumerated** exception, on the `accessibility`
trait — the §3.2 grid narrowing applied at the position where its cost is highest. These names decode
to a `WRONG_TYPE` error naming the canonical slot:

| Family | Name | Canonical slot |
|---|---|---|
| ARIA attribute name | `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-role`, `aria-live`, `aria-hidden` | `label`, `labelledBy`, `describedBy`, `role`, `liveRegion`, `hidden` |
| its camelCase (JSX) spelling | `ariaLabel`, `ariaLabelledBy`, `ariaDescribedBy`, `ariaRole`, `ariaLive`, `ariaHidden` | the same six |
| the un-prefixed or un-cased slot name | `labelledby`, `describedby`, `live`, `liveregion` | `labelledBy`, `describedBy`, `liveRegion` |

**Why the trait is the sharpest position for this rule.** Everywhere else a tolerated near miss has
*some* feedback channel: a mislabelled column is on screen, an ignored `currentPage` shows a pager
that does not move. The accessibility trait has **no visible output at all**. An ignored `ariaLabel`
looks identical to an honoured one from the author's side and from the emitting model's side, so the
declaration silently reaches assistive technology as nothing, and nothing anywhere will ever say so.
The refusal is the only feedback that can exist.

**Why they are refused rather than aliased — and note the argument differs from §3.2's.** There the
names were not synonyms. Here `ariaLabel` *is* an unambiguous synonym, so admission turns on §16's
other half: a shorthand earns its place by being a **genuine assist to the emitting model**, and a
six-character key rename is not one. Aliasing would buy no tokens and spend the only channel that
teaches the vocabulary. `live` is the case that settles it — it is not merely a rename, because the
HTML idiom it is borrowed from also spells a **boolean**, so an alias would bind a possibly-boolean
prior onto a closed three-token set. Refusing names the key *and* the tokens.

**Two entries are named by measured evidence, not derived.** Across 12,722 language-tier emissions in
the evaluation corpora, `live` appears 6 times against `liveRegion`'s 12 — a third of every
live-region declaration was being discarded — and `ariaLabel` once against `label`'s 44. The other
fourteen are the rest of those two names' families: a set refusing only the spellings that happened
to be observed would teach nothing about the third one.

**The enum TOKENS need no entry, and that is not an omission.** An unrecognised bare-enum token
already raises `UNKNOWN_DU_CASE` naming the closed set (§3.5, `reject/reject-a11y-liveregion-unknown`),
and `role` is deliberately open to any role *name*. Only the keys were ever silent, because only
unknown keys are tolerated.

`schema.json` forbids each name with `not: { required: [...] }`, so the two artefacts agree, and the
`reject/reject-nearmiss-a11y-*` fixtures pin one per family plus the two measured spellings.

### 3.2 `NodeKind` discriminators (`kind.$type`)

The `kind` object's `$type` is the node's primitive discriminator **directly** – the wire is **flat**, with no behavioural-category envelope and no `spec` wrapper. A node carrying a label/value row is `{"$type":"LabelValueRow","emphasis":…,"label":…,"value":…}` – the spec's fields hoisted directly under `$type`, exactly as `Custom`/`ErrorBoundary` and every nested DU carry their fields. The four behavioural categories – Layout / Display / Input / Visualisation – are a **host-side classification recovered on decode** (each primitive belongs to exactly one category), not a level of wire nesting. A fifth category, **Meta**, holds the structural cases: they are node kinds with no behavioural role of their own.

The `kind.$type` is one of – and **only** one of – the following primitives or structural cases. Anything else is `WRONG_NODE_KIND` (a dedicated code distinct from `UNKNOWN_DU_CASE`, because the AI-emission eval surface pattern-matches specifically on "AI emitted something other than a valid node kind"):

> **This table is generated** from [`idl.json`](idl.json) (§13) and must not be hand-edited — see
> [§12.2](#122-generated-tables-in-this-document). Field names are listed in the canonical wire key
> order (Ordinal), spelled `field` when required, `field?` when optional, `field?=X` when
> omitted-at-default `X` (§3.6 carries the full default table). A host-only slot (`Button.tooltip`,
> §10.1) is typed host surface, not wire vocabulary — never emitted, never decoded — so it is not
> listed. (Until Phase 1962 it was, as `tooltip*`, against a legend reading `*` as "carries
> `"<closure>"` on the wire", which no encoder ever did.)

<!-- fuaran:spec-kinds -->
| `kind.$type` | Recovered category | Fields (hoisted under `$type`) | Notes |
|---|---|---|---|
| `Box` | _Layout_ | `breakBefore?=false`, `children`, `heading?`, `keepTogether?=false`, `layout`, `role` | `layout` names how children arrange, `role` what the container means (element, ARIA landmark, chrome). See "The `Box` container" below. |
| `Disclosure` | _Layout_ | `children`, `defaultOpen`, `heading`, `onToggle?`, `open` |  |
| `Modal` | _Layout_ | `anchor?`, `children`, `dismissable?=true`, `heading?`, `modality?=Modal`, `onDismiss?`, `open` |  |
| `ScrollArea` | _Layout_ | `children`, `maxHeight?`, `maxWidth?`, `orientation` |  |
| `SplitPanel` | _Layout_ | `children`, `weight` |  |
| `Stepper` | _Layout_ | `activeStep?=Static{value=0}`, `children`, `onSelect?` |  |
| `SummaryList` | _Layout_ | `children`, `heading?` |  |
| `Tabs` | _Layout_ | `activeIndex?=Static{value=0}`, `activeTag?`, `children`, `onSelect?`, `onSelectTag?`, `orientation?=Horizontal`, `tabHeaders?`, `tabTags?` |  |
| `Badge` | _Display_ | `label`, `variant?=Neutral` |  |
| `Callout` | _Display_ | `body`, `dismissable?=false`, `heading?`, `icon?`, `tone?=Default` |  |
| `CodeBlock` | _Display_ | `code`, `copyable?=true`, `highlightLines?=[]`, `language`, `lineNumbers?=false` | The parity-checked render is a deterministic `<pre><code>`; for an F* or F# `language` the reference renderers also emit a deterministic highlighting tier (class-only `tok-*` spans, optional for other hosts — see `render-fidelity.json`); any richer highlighting is a client-only post-hydration enhancement, outside the cross-host byte-diff. |
| `Drawing` | _Display_ | `description?`, `shapes`, `style`, `title?`, `viewBox` |  |
| `Embed` | _Display_ | `aspectRatio?=Natural`, `permissions?=[]`, `src`, `title` |  |
| `Fact` | _Display_ | `emphasis?=false`, `help?`, `icon?`, `label`, `reference?`, `tone?=Default`, `value` |  |
| `Heading` | _Display_ | `level`, `text`, `variant?=Standard` |  |
| `Icon` | _Display_ | `icon`, `label?`, `size?=Medium`, `tone?=Default` |  |
| `Image` | _Display_ | `alt`, `aspectRatio?=Natural`, `caption?`, `expandable?=false`, `fit?=Natural`, `loading?=Eager`, `src`, `srcSet?=[]`, `variant?=Default` | `src` is a `Binding<string>` the renderer routes through the §19 URL-scheme floor: sanitisation is a render-time obligation, so a URL that fails the floor is still a valid wire document. `alt` is mandatory. |
| `LabelValueRow` | _Display_ | `emphasis?=false`, `format?=None`, `help?`, `label`, `value` |  |
| `Link` | _Display_ | `download?=false`, `href`, `label`, `protection?`, `rel?`, `target?` | `protection` names an anti-scraper render STRATEGY, never a content constraint — the wire carries the real `mailto:` href and a decoder MUST NOT alter it. See "Link protection" below. |
| `List` | _Display_ | `items`, `ordered?=false` |  |
| `Markdown` | _Display_ | `citations?=[]`, `text` |  |
| `Math` | _Display_ | `display`, `source` | The parity-checked render is a deterministic escaped-source fallback; KaTeX is a client-only post-hydration enhancement, outside the byte-diff. |
| `Media` | _Display_ | `controls?=true`, `kind`, `label`, `loop?=false`, `src`, `tracks?=[]`, `transcript?` | One kind, two variants: `kind` selects `Video` (carrying `autoplay` and an optional `poster`) or `Audio` (carrying neither). `src` and `poster` are both routed through the §19 URL-scheme floor at render time, and `label` is mandatory — a transport is never decorative. `autoplay` is a wire DECLARATION whose rendering is constrained: see §3.6.6 for the obligations, none of which the bytes can carry. `tracks` carries the timed-text tracks and `transcript` the text alternative (Phase 1110); a track's `src` is routed through the same §19 floor, and both slots are render-obligation-bearing in the way `autoplay` is — authored track order preserved, at most one `default` per kind, and the transcript rendered as a disclosure BESIDE the transport, none of which the bytes can carry. |
| `Metric` | _Display_ | `comparisons?=[]`, `emphasis?=Normal`, `format?=None`, `icon?`, `label`, `subtext?`, `tone?=Default`, `trend?`, `trendFormat?`, `trendPolarity?=HigherIsBetter`, `value`, `weight?=Standard` |  |
| `Progress` | _Display_ | `caveat?`, `fraction`, `indeterminate?=false`, `label?`, `tone?=Default` |  |
| `Skeleton` | _Display_ | `rows` |  |
| `Sparkline` | _Display_ | `source` |  |
| `Text` | _Display_ | `text` | Running text with no parse: the parity-checked render is the resolved words, HTML-escaped, in one inline `<span>` (§3.6.38). The tag also names the text-input form field, read in a `Form`'s `fields[]` (§11.4). |
| `Toast` | _Display_ | `dismissable?=true`, `message`, `open`, `tone?=Default` |  |
| `Tree` | _Display_ | `expandedStateKey?`, `items`, `onSelect?`, `selectionStateKey?` | Rows are `TreeItem` records, not `Node`s, and `children` is a list of the SAME record — the format's first self-referential shape. `items` is required; a leaf omits `children` entirely. Both reader-driven behaviours are named State keys and there is no `expandable` boolean: the key IS the affordance. The slot shapes are fixed — `expandedStateKey` holds an array of row ids, `selectionStateKey` a bare row id — see §3.6.12, which also carries the render obligations (the full ARIA tree pattern, the roving tabindex and the six key bindings), none of which the bytes can carry. Item nesting is bounded on its own axis, per §21.5. |
| `Button` | _Input_ | `affordance?`, `disabled?`, `icon?`, `label`, `onClick`, `variant?=Secondary` |  |
| `FileUpload` | _Input_ | `accept`, `acceptPaste?=false`, `capture?`, `destination?`, `disabled?`, `dropTarget?=false`, `label`, `maxBytes?`, `maxFiles?`, `multiple?=false`, `onSelect?` |  |
| `Filters` | _Input_ | `items` |  |
| `Form` | _Input_ | `disabled?`, `fields`, `onSubmit`, `submitLabel` |  |
| `Select` | _Input_ | `affordance?`, `disabled?`, `groups?=[]`, `label`, `multiple?=false`, `onChange?`, `onChangeMulti?`, `placeholder?`, `source`, `value?`, `values?` | `value` is required when `multiple` is not `true` and absent when it is — a multi-select carries its selection in `values` (§3.2, Phase 1962). The IDL cannot state that relation per field, so `value` reads optional here; the decoder enforces it, and drops a `value` on a multi-select as a §16 lenient accept. |
| `Chart` | _Visualisation_ | `annotations?`, `dataLabels?`, `interval?`, `kind`, `legendPosition?`, `onPointClick?`, `pathField?`, `scale?`, `sizeField?`, `sortBy?`, `source`, `stacked?=false`, `subtitle?`, `title?`, `valueFormat?`, `withheldField?`, `xField`, `xScale?`, `xTitle?`, `yFields`, `yTitle?` | `yFields` may be empty only over a `Query` source; the series are then every numeric column of the rows but `xField`, Ordinal-ordered and named by column (§3.6.29, Phase 2568). |
| `DataGrid` | _Visualisation_ | `columns`, `defaultSort?`, `editOpKey?`, `editStateKey?`, `editable?=false`, `exportable?=false`, `keepRowsTogether?=false`, `onRowClick?`, `pageSize?`, `pageStateKey?`, `reorderable?=false`, `repeatHeader?=false`, `rowKey?`, `rowKeyField?`, `rowTotal?`, `sortStateKey?`, `source`, `staticRows?`, `transferInKey?`, `transferOutKey?`, `windowStateKey?` | The wire discriminator is `DataGrid`; the F# display tag is `Grid`. The former `Grid` collision with the CSS-grid container is resolved — that container is a `Box`. |
| `Map` | _Visualisation_ | `centreLatitude`, `centreLongitude`, `onMarkerClick?`, `source`, `zoom` |  |
| `Custom` | _Meta_ | `componentId`, `contentHash?`, `exposedNodeIds?`, `moduleId`, `props` | The host-registered escape hatch. `props` is opaque to the wire; the host renderer is a trust boundary. |
| `ErrorBoundary` | _Meta_ | `child`, `fallback` |  |
| `FragmentDecl` | _Meta_ | `body`, `effect?={determinism=Deterministic, hostEffect=Pure}`, `holes?=[]`, `name` | NOT an isolation boundary — its `body` is walked, so id uniqueness there is pre-expansion. |
| `FragmentRef` | _Meta_ | `args?`, `name` | An isolation boundary (§8.1): the referenced body is not part of the referring tree. Interior ids are namespaced by the referring node at render time. |
| `Mount` | _Meta_ | `capabilities`, `channel`, `inputs?`, `onBubble?`, `scopeId` | An isolation boundary (§8.1): the guest interior is a separate id scope, produced host-side by the guest loader and never inlined into the host document. |
| `Switch` | _Meta_ | `autoAdvanceMs?`, `cases`, `default`, `on?`, `stateKey?` | The declarative branch — `cases` are matched against `on`, `default` is taken when none matches. A `Switch` is resolved on the decoded tree, not by host code. |
<!-- /fuaran:spec-kinds -->

Every `kind.$type` is unique among the node kinds. The former `Grid` collision (a Layout grid and a Visualisation data-grid both once named `Grid`) is fully resolved: the CSS-grid container is now a **`Box`** with `layout: {"$type":"Grid",…}` (Phase 390 – see below), and the data-bound grid is **`DataGrid`** (payload `GridSpec`). This uniqueness is what lets the wire be flat – a single discriminator unambiguously selects both the primitive and its category. It is uniqueness WITHIN the family, not across families: a `$type` is read in the family its position names (§11.4), so a node kind may share its tag with a member of another family. `Text` is the instance (Phase 2536, §3.6.38): at a node position it is the running-text node, inside a `Form`'s `fields[]` or a `Filters`' `items[]` the text-input form field, and in a `DataGrid` column's `kind` the plain cell.

A primitive's spec fields are emitted **directly under `$type`**, with no `spec` wrapper (e.g. `Markdown` → `{"$type":"Markdown","text":…}`; `Box` → `{"$type":"Box","children":[…],"layout":…,"role":…}`). `Filters` carries an `"items"` array. The corpus is the exhaustive reference for each spec's field set – read `nodes/<id>.json` for the canonical shape of each.

#### The `Box` container (Phase 390 / 459)

The four container near-synonyms (`Stack` / `GridLayout` / `Dashboard` / `Card`) are unified into a single **`Box`** kind, whose **`layout`** names how children arrange and whose **`role`** names what the container means (driving the HTML element, ARIA landmark, and `fuaran-*` chrome). `BoxSpec` carries `children` (required), `layout` (required), `role` (required), and an optional `heading` (emitted only when `Some` – the `Card` heading), plus the two Phase 1473 print-break booleans `keepTogether` / `breakBefore`, each omitted at `false` (see "Print break control" below):

```json
{"$type":"Box","breakBefore":<bool?>,"children":[…],"heading":<TextSource?>,"keepTogether":<bool?>,"layout":{…},"role":"Group"|"Card"|"Dashboard"|"Separator"}
```

`layout` is a discriminated object:

- `{"$type":"Flex","direction":"Vertical"|"Horizontal","gap":<int?>,"wrap":<bool>}` – `gap` omitted when `None`. (`direction` + `wrap` required.)
- `{"$type":"Grid","cols":<int>,"gap":<int?>,"templateColumns":<string?>}` – `gap` / `templateColumns` omitted when `None`. (`cols` required; a `Some templateColumns` supersedes `cols`.) Fills by ROW.
- `{"$type":"Masonry","cols":<int>,"gap":<int?>}` – `gap` omitted when `None`. (`cols` required and POSITIVE; there is no `templateColumns` twin.) Fills by COLUMN — see §3.6.7, which makes the realising CSS normative.
- `{"$type":"Auto"}` – responsive auto-tile (the retired `Dashboard`'s renderer-owned behaviour; no author column count).

The four canonical corners (byte-exact): `stack` → `{layout:{$type:Flex,direction,wrap},role:"Group"}`; `gridLayout` → `{layout:{$type:Grid,cols},role:"Group"}`; `dashboard` → `{layout:{$type:Auto},role:"Dashboard"}`; `card` → `{layout:{$type:Flex,Vertical,false},heading,role:"Card"}`. See `nodes/stack-1.json`, `nodes/glayout-1.json`, `nodes/dash-empty.json`, `nodes/card-1.json`.

**Retired container tags are rejected, as are `Spacer` / `Divider`.** The four superseded container `$type` tags (`Stack` / `GridLayout` / `Dashboard` / `Card`) and the superseded `Table` tag are **hard-retired (Phase 673)**: a bare `"$type":"Stack"` is a decode error, not an upgrade. They briefly decode-upgraded to `Box` / `DataGrid` for permalink and op-stream compatibility; that seam was removed once measurement showed nothing depended on it (no persisted artefact carried the tags, and across 6,561 eval runs no model emitted one without being taught it). This restores §1.1's stated 0.2.0 posture — *retired vocabulary is a hard decode error, not a deprecation* — which the upgrade seam had quietly contradicted. The two leaf display primitives `Spacer` and `Divider` were **hard-retired (Phase 459) with no legacy seam**: `Spacer` → the container `gap`; `Divider` → a childless `Box` with `role:"Separator"` (`<hr>`/`role="separator"`; `DividerSpec.Orientation` → the box's `layout` axis, `DividerSpec.Label` → the box's `heading`). A bare `"$type":"Spacer"` / `"Divider"` is rejected (`UNKNOWN_DU_CASE`), and the corpus carries no Spacer/Divider fixtures.

#### Selecting a case — `match` and `when` (Phases 392, 768, 1535)

A `SwitchCase` is `{"child": <Node>, "match": <string>?, "when": <Binding<bool>>?}`. **Exactly one of
`match` and `when` is present.** Both together and neither at all are decode errors
(`reject/reject-switch-case-match-and-when`, `reject/reject-switch-case-neither`) — this is the same
shape, and the same reasoning, as `SetState`'s `value` / `valueFrom` pair (§3.4).

- **`match`** compares the switch's resolved selector — `on`, or the compact `stateKey` spelling of
  it — against a literal string.
- **`when`** (Phase 1535) evaluates a `Binding<bool>` and takes the case on a resolved `true`. It
  consults no selector at all, so a switch whose cases are ALL predicates needs no `on` and has no
  state key for anything to write.

The two interleave freely in one ordered `cases` array, and **first-match-wins is unchanged and runs
over the array in authored order**: a host MUST evaluate case *n* fully — comparing its `match`, or
resolving its `when` — before considering case *n+1*, and MUST NOT batch all the matches ahead of all
the predicates or the reverse. `nodes/switch-predicate.json` mixes the two forms in one switch for
exactly this reason.

**Normative selection obligations.** A conformant rendering host:

1. MUST resolve the switch's selector through the SCALAR path (§3.6) — the same path any other
   `Binding<string>` slot takes. This matters because a computed selector is the whole point of the
   feature: a `Transform` yielding one cell, or an `Expr` (§3.3.2), is how a document says "count
   > 3 ⇒ `busy`". Before Phase 1535 the reference host resolved this slot through the row-shaped
   path and such a switch silently rendered its `default`; `nodes/switch-on-transform-scalar.json`
   pins the corrected behaviour.
2. MUST take a `when` case on a **resolved `true`** only. A resolved `false`, an unresolved binding
   and an errored one all fall through to the next case, and ultimately to `default`.
3. MUST NOT treat a non-boolean cell as a predicate. There is no truthiness rule here: `0`, `""` and
   `"false"` are refused by the coercion, not read as `false`, because every language that has
   guessed at this has guessed differently and five hosts agreeing on a rendering is the point of the
   corpus. The vocabulary already carries the total spellings (`isNull`, `=`, `not`).
4. MUST NOT advance a predicate case on the timed carousel (`autoAdvanceMs`, below). Advancing writes
   a string into the switch's own selector key, which a predicate case does not consult; the rotation
   is over the `match` values alone, and a when-only switch does not advance.

**Why "neither" is refused rather than skipped.** A case that names no condition is not a case that
never matches — it is a document whose author meant something the wire cannot say, and no rendering
of it could be right. A host that silently skipped it would render the `default` and report nothing,
which is exactly the class of silence this feature was added to remove. **Why "both" is refused
rather than resolved by precedence:** a precedence rule would have to be specified, agreed on every
host and remembered by every author, for a document nobody meant to write.

#### Timed advance — the carousel behaviour on `Switch` (Phase 1122)

**One optional integer on `SwitchSpec`, omitted at absence, that says this switch is meant to MOVE
ON ITS OWN and how often.** A document that does not declare it is byte-identical to what it was
before this member existed, and behaves identically on every host.

```json
{"$type":"Switch","autoAdvanceMs":5000,"cases":[…],"default":{…},"stateKey":"slide"}
```

| Member | Says |
|---|---|
| `autoAdvanceMs` | advance to the next case every this-many milliseconds |

**It declares the one fact a host cannot recover from the tree.** Every other half of a carousel is
already composable and was before this phase: the stage is a `Box`, the panels are the `cases`, the
position is the bound key, and the arrows and dots are ordinary controls writing that key. Nothing
in any arrangement of those says a timer exists. It is the `sortStateKey` shape — a behaviour the
host performs, keyed by something only the document can name.

**A duration, never a flag.** "Advances" with no interval is not renderable: a host would have to
invent a period, and two hosts inventing different ones is exactly the divergence this corpus
exists to prevent.

**Non-positive is REFUSED, not canonicalised** (`reject/reject-switch-autoadvance-zero.json`,
`…-negative.json`, `…-fractional.json`). `0` is what an emitter reaches for to mean "off", and the
language already HAS a spelling for off — an absent key. Rewriting a zero to absence would make two
document shapes mean one thing and tell the emitter nothing about its misreading; decoding it to a
live zero-millisecond timer would be a re-render loop. This is the `Masonry.cols` ruling
(§3.3) at a second slot, and the code is the same: `WRONG_TYPE`, a number outside the slot's value
space, with a bound rather than a legal set to name back. A FRACTIONAL value is refused for a
different reason worth stating separately: the slot is an integer count, and a decoder truncating
where another rounded would leave two hosts disagreeing about a document neither refused.

**What advances, and what a conformant client owes the reader.** The advance writes the switch's
OWN selector key, so it is meaningful only where that selector is the compact `stateKey` (or the
`State` form of `on`). A switch selecting on a `Selection` / `Filter` / `Query` binding is driven by
another node, has no key of its own to move, and the declaration is inert there; the reference
host's pre-emit validator reports that shape as **FUARAN128 (Warning)**, alongside a switch carrying
fewer than two cases.

Where it IS live, a client tier that honours the interval **MUST** also, per WCAG 2.2.2
(Pause, Stop, Hide):

  1. **pause** the advance while the reader hovers the stage, holds a touch on it, or holds focus
     anywhere inside it — and resume when they let go;
  2. **stop it permanently** for the life of the mount as soon as the reader interacts with the
     stage at all. There is deliberately no resume path and no timeout back to running: a carousel
     that restarts itself drags the reader off whatever they chose to look at;
  3. **never start it** when the reader's environment reports `prefers-reduced-motion: reduce`. This
     obligation is stated here rather than left to a stylesheet because a stylesheet can suppress a
     TRANSITION and cannot suppress an ADVANCE — the content would still change under the reader,
     silently, which is the harm the preference is about.

**These are recorded normatively rather than left per-host**, and none of them is a wire member. No
gesture, threshold, event name, pause policy or resume rule appears in the vocabulary: a document
says WHAT the switch does and never HOW the reader takes it over. Swipe and the arrow keys are the
same affordance in two input modalities and are likewise renderer-owned.

**The static floor is the bound case, rendered once, with no timer.** A no-script host resolves the
selector from seeded state, renders the matching case (else the `default`), and stops. That is the
conforming answer rather than a gap: advancing means writing a state key on an interval, and a
static document has neither. Nothing about the emitted markup differs from a switch with no
interval, which is also what keeps hydration mismatch-free.

**The two transition tokens are NOT here, and that is the ruling rather than an omission.**
`Motion.CrossFade` and `Motion.SlideBetween` (Phase 1122) name what a renderer does when a `Switch`
replaces the child standing in its stage. They join the `Motion` vocabulary (§9's host-only
enumeration, listed in the enum table above) and therefore **never reach the wire at all**: motion
is consumer-authored, not AI-authored, so a between-children transition is a look the host chooses
and not a fact the document carries. The consequence for this section is exact — no fixture in this
corpus can carry either token, and neither case costs any host a codec change.

#### Print break control — subtree cohesion across a page boundary (Phase 1473)

_(How a reader REACHES a paged rendering is a separate question with a separate answer: `Action.Print`,
§3.6.14. The two are deliberately independent — these members hold whether the print was raised from a
document's own control or from the browser's menu, and a page must be correct on paper with no action
ever having fired.)_

**Four booleans, all omitted at `false`, that say which subtree must stay together when the
rendering is PAGED.** `BoxSpec` carries `keepTogether` and `breakBefore`; `DataGridSpec` carries
`keepRowsTogether` and `repeatHeader`. A document that declares none of them is byte-identical to
what it was before this vocabulary existed.

```json
{"$type":"Box","children":[…],"heading":"Totals","keepTogether":true,"layout":{…},"role":"Card"}
{"$type":"DataGrid","columns":[…],"repeatHeader":true,"rowKeyField":"line","source":{…}}
```

| Member | On | Says |
|---|---|---|
| `keepTogether` | `BoxSpec` | this container and its whole subtree stay on one page |
| `breakBefore` | `BoxSpec` | this container starts at the top of a fresh page |
| `keepRowsTogether` | `DataGridSpec` | no row of this grid is split across a page boundary |
| `repeatHeader` | `DataGridSpec` | the column headers repeat at the top of every page the grid continues onto |

**Each declares the one fact a host cannot recover from a rendering.** A formatter laying out pages
sees boxes; nothing in the rendering carries back that the three lines of a totals block are ONE
THING that reads wrong when halved, and nothing outside a grid knows where a row ends or which row
group is the header. It is the `sortStateKey` shape — a behaviour the host performs, keyed by
something only the document can name.

**No medium vocabulary is here, and none is implied.** Nothing names a page size, a margin, a sheet
number, a running header or footer, or the medium itself: the paged medium is host chrome, and a
host that has no printer at all is unaffected because every one of these is a conditional statement
about a paged rendering that may never happen. Nor is there any screen-only / print-only member —
medium-conditional content is a `Switch` over a host-supplied binding, and a medium is exactly the
kind of fact a host supplies.

**Where each member lives is a decision, not a convenience, and a host should not expect the
missing twins.** There is no `keepTogether` on `SplitPanel`, `Disclosure`, `Tabs`, `SummaryList` or
`ScrollArea`, and none on `DataGrid`: a container that must stay whole is reachable by wrapping it
in a `Box`, so those members would say something already sayable. There is likewise **no
break-AFTER member anywhere** — a break after this container is a break before the next one — and
no `breakBefore` on `DataGrid`, for the same wrapper reason. What survives on `DataGrid` is
precisely what no arrangement of existing kinds reaches.

**Omit-at-`false`, and ABSENT is the only spelling of "not declared".** For a declaration of this
shape "not stated" and "explicitly off" are the same state, so there is no third value and an
encoder MUST omit a member at `false`. **A present member of the wrong JSON kind MUST be REFUSED,
never coerced** (`WRONG_TYPE`): a document that meant `true` and wrote `"true"` would otherwise
render with its declaration silently dropped, which is exactly the split-block the member exists to
prevent. The refusals are pinned on both decoder arms the vocabulary reaches — `BoxSpec`'s and
`DataGridSpec`'s — because they are separate branches in every host and a vector on one proves
nothing about the other.

**Normative render obligations.** A conformant rendering host, given a node declaring one of these:

1. MUST scope the resulting behaviour to the **paged medium**, so a continuous (screen) rendering is
   unchanged. On an HTML surface this is a `@media print` block; on another surface, its equivalent.
   A host MUST NOT apply a repeated header group, or any other of these, to a continuous rendering.
2. MUST realise `keepTogether` as an instruction that this element's box is not fragmented
   (`break-inside: avoid`), and `breakBefore` as one that a page boundary precedes it
   (`break-before: page`).
3. MUST realise `keepRowsTogether` as the same non-fragmentation instruction applied to the grid's
   ROWS, not to the grid as a whole, and `repeatHeader` by projecting the grid's header row group as
   a repeating one (`display: table-header-group`, or the surface's equivalent).
4. MUST satisfy 1–3 **without script**. Every one of them is a formatter instruction, so a
   server-rendered page with no hydration carries the same paged behaviour as a fully interactive
   one. This is stated normatively rather than left implied because the obligation is otherwise easy
   to read as a behavioural tier a static host may defer, and there is no such tier here.
5. MUST NOT derive any other behaviour from them: not a page size, not a margin, not a running
   header, not a pagination affordance the reader can operate, and not a change to a screen
   rendering.

A host whose receiving surface has no paged medium at all satisfies 1–5 vacuously and MUST simply
carry the declarations through decode unchanged.

**Host adoption.** The reference host (`fuaran`) emits, decodes and renders all four members; every
other codec host in the §11.0 roster is **pending** until its own change-set lands, on the §11
step-5 terms. A pending host is not exempt: a document that declares none of these is unaffected,
but one that declares any decodes on a pending host with the member dropped, which is silently the
pre-1473 paged rendering.

#### Vocabulary-completion primitives (Phases 287–293)

The Wave-43 "last-10%" primitives, canonical shapes pinned by the named fixtures:

- **`Image`** (Display) – `{"$type":"Image","alt":<TextSource>,"aspectRatio"?:<ImageAspect>,"caption"?:<TextSource>,"expandable"?:<bool>,"fit"?:<ImageFit>,"loading"?:<ImageLoading>,"src":<Binding>,"srcSet"?:[<SrcSetEntry>,…],"variant":"Default"|"Avatar"|"Rounded"}`. `src` is a `Binding<string>`; the renderer routes it through the §19 URL-scheme floor – sanitisation is a render-time obligation, not a wire constraint, so a URL that fails the floor is still a valid wire document. `alt` is mandatory. Phase 1077 added the three presentation slots, each omitted-when-default on both boundaries – see §3.6.2 for their rules. Phase 1078 added `caption`, which is optional content rather than a presentation token and is omitted when absent (rule 4) – see §3.6.3. Phase 1080 added `srcSet`, a list of alternate renditions omitted when EMPTY – see §3.6.4. Phase 1079 added `expandable`, a bool omitted when `false` that declares the full asset is reachable from the rendered image – see §3.6.5 for the anchor a host MUST emit for it. See `nodes/image-1.json` (none of the five, the pre-phase shape), `nodes/image-presentation-1.json` (all three presentation slots off-default), `nodes/image-caption-1.json` / `nodes/image-caption-i18n-1.json` (the caption, `Literal` and `I18n`), and `nodes/image-srcset-1.json` (three candidates), `nodes/image-expandable-1.json` (the expansion declaration) and `nodes/image-expandable-figure-1.json` (expandable + caption + srcSet on one node).
- **`List`** (Display) – `{"$type":"List","items":[<TextSource>,…],"ordered":<bool>}`. See `nodes/list-1.json`.
- **`Divider`** – **retired (Phase 459)** into a childless `Box` with `role:"Separator"` (see "The `Box` container" above). A bare `"$type":"Divider"` is rejected (`UNKNOWN_DU_CASE`); there is no `divider-1.json` fixture.
- **`Toast`** (Display) – `{"$type":"Toast","dismissable"?:<bool>,"message":<TextSource>,"open":<Binding>,"tone"?:<ToneVariant>}`. 0.2.0: `dismissable` is omitted-when-**TRUE** (a toast is dismissable unless said otherwise – the one inverted default in §3.6's table). See `nodes/toast-1.json`.
- **`Modal`** (Layout) – `{"$type":"Modal","anchor"?:<string>,"children":[<Node>,…],"dismissable":<bool>,"heading"?:<TextSource>,"modality"?:"Modal"|"Popover","onDismiss"?:<Action>,"open":<Binding>}`. `onDismiss` is a **wire-survivable `Action`** (like `FormSpec.onSubmit` – encoded as the action value, not a `<closure>` sentinel), OPTIONAL since Phase 426: omitted, a dismissable modal falls to the write-back default (dismiss writes `false` to a writable `open` slot). `heading` omitted when `None`. `modality` selects WHICH overlay the node is and is **omitted at `"Modal"`** (Phase 1119, §3.6.11), so every document written before that release is byte-unchanged; `anchor` is a NodeId meaningful for `"Popover"` only. See `nodes/modal-1.json`, `nodes/popover-anchored-1.json` and `nodes/popover-open-1.json`.
- **`ScrollArea`** (Layout) – `{"$type":"ScrollArea","children":[<Node>,…],"orientation":"Vertical"|"Horizontal"|"Both","maxHeight"?:<int>,"maxWidth"?:<int>}`. The pixel bounds omit when `None`. See `nodes/scroll-1.json`.
- **`CodeBlock`** (Display, Phase 290) – `{"$type":"CodeBlock","code":<string>,"copyable":<bool>,"highlightLines":[<int>,…],"language":<string>,"lineNumbers":<bool>}`. All five always present (`highlightLines` is an int array, possibly empty). The parity-checked render is a **deterministic `<pre><code>`** (HTML-escaped, no markdown library) identical across all hosts + SSR. **Phase 1854:** for a `language` with a grammar (F*: `fstar` / `fst`; F#: `fsharp` / `fs` / `f#`) the reference renderers emit a **deterministic highlighting tier** inside that `<code>` — class-only `tok-kw` / `tok-com` / `tok-str` / `tok-num` / `tok-op` / `tok-ty` spans around the escaped text, no span crossing a line break, the `<code>` marked `data-highlighted="deterministic"` — byte-exact per the reference implementation's fixture table, and inside the parity output. The tier is **optional** for every other host: one that implements it matches the fixture table byte for byte, and one that does not keeps the plain escaped `<code>` and is conformant (the `CodeBlock` row of `render-fidelity.json` says so). **Any richer syntax highlighting is a client-only post-hydration enhancement** that targets the `language-{x}` class – explicitly OUTSIDE the cross-host / SSR↔CSR byte-diff – and may skip or replace a `data-highlighted` element. See `nodes/code-1.json`.
- **`Text`** (Display, Phase 2536) – `{"$type":"Text","text":<TextSource>}`. Running text with no parse: the parity-checked render is the resolved words, HTML-escaped, in one inline `<span>` inside the node wrapper, identical across all hosts + SSR, and no host reads `*`, `_`, `[`, `<` or `&` in them as markup. `Markdown` is the kind for text that carries formatting. See `nodes/text-1.json`, and §3.6.38.
- **`Math`** (Display, Phase 293) – `{"$type":"Math","display":"Inline"|"Block","source":<string>}`. `source` is the LaTeX string. The parity-checked render is a **deterministic escaped-source fallback** in a known container; **KaTeX is a client-only post-hydration enhancement** (targets `.fuaran-math-source`), OUTSIDE the byte-diff – the no-JS / SSR reader sees the source, the JS reader sees rendered math. Inline `$…$` math in prose is a separate client-only pass over rendered markdown (soft-coordinated with the deterministic GFM markdown renderer), same pattern. **Mermaid is NOT a node** – a host registers it via the existing `Custom` escape (heavy JS-only library, non-deterministic SVG); promote to a first-class `Diagram` node only if demand warrants. See `nodes/math-1.json`.

#### Link protection (Phase 812)

**`Link`** (Display) – `{"$type":"Link","download":<bool>,"href":<Binding>,"label":<TextSource>,"protection"?:"email","rel"?:<string>,"target"?:<string>}`.
`rel` / `target` / `protection` omit when absent. **`protection`** is an optional closed
enumeration naming an anti-scraper **render strategy** for the link; the only case is `"email"`,
which marks a `mailto:` link whose address must not appear in plaintext in emitted markup. It is a
render-strategy concern, not a content constraint: the wire carries the real `mailto:` href, and a
decoder MUST NOT alter or validate it (the §19 floor still applies at render time). Any other
`protection` value is rejected – `UNKNOWN_DU_CASE` at `$.kind.protection` (see
`reject/reject-unknown-link-protection.json`). **Render-strategy note:** a server-side /
static-markup renderer honouring `"email"` emits the sanitised href AND the label entity-encoded
per character (a working no-JS `mailto:` anchor with no plaintext address in the document source,
wrapped in the protected-link container class pair); a client renderer emits the same structure
with the decoded href – the two DOMs are identical after entity decoding. A renderer that has no
protected strategy MUST still render the link (protection is advisory to the emission strategy,
never to validity). See `nodes/link-1.json` (unprotected) and `nodes/link-protected-1.json`.

#### Drawing primitive (Phase 524)

**`Drawing`** (Display) – a bounded, typed vector-graphics primitive: the shared render target every
`Chart` lowers to and the reusable substrate for maps/diagrams. `DrawingSpec` hoists under `$type`:
`{"$type":"Drawing","shapes":[<Shape>,…],"style":<DrawStyle>,"viewBox":<ViewBox>,"title"?:<TextSource>,"description"?:<TextSource>}`.
`title`/`description` omit when `None` (the accessible name / long description the renderer emits as
`role="img"` + `<title>`/`<desc>`, Phase 525). See `nodes/drawing-1.json` (all shapes) and
`nodes/drawing-empty.json` (the degenerate empty drawing).

- **`ViewBox`** – `{"height":<number>,"minX":<number>,"minY":<number>,"width":<number>}`, the
  user-space coordinate box (SVG `viewBox` semantics). All four required, plain numbers – a `Drawing`
  is a *resolved* geometric artefact (a chart lowers to concrete coordinates), so geometry is static;
  only `DrawStyle` carries `Binding`s.
- **`DrawStyle`** – `{"fill"?:<Binding>,"opacity"?:<Binding>,"stroke"?:<Binding>,"strokeWidth"?:<Binding>,`
  `"textAnchor"?,"fontSize"?,"emphasis"?,"fontFamily"?,"rotation"?,"markId"?,"tip"?:<TextSource>}`,
  every field OPTIONAL and omitted when `None` (an all-default style is `{}`). `fill`/`stroke` are
  `Binding<string>` (colour tokens/literals); `strokeWidth`/`opacity` are `Binding<float>`. Present on
  every shape (as `style`) and on the drawing root (as `style`).
  `textAnchor`/`fontSize`/`emphasis`/`fontFamily`/`rotation` apply only to `Label` and are ignored on
  every other shape. **`tip` is the exception that applies to EVERY shape**: it is the mark's
  hover-readable text, and a renderer emits it as an SVG `<title>` element that is the FIRST CHILD of
  that shape's own element — the native browser tooltip and the element's accessible name, with no
  script, so a statically-served page carries it. A tipped shape therefore cannot be emitted
  self-closing (`<rect …><title>…</title></rect>`); an absent `tip` leaves the emitted bytes
  unchanged, self-closing tags included. An explicitly EMPTY `tip` is a present value and a distinct
  wire shape from an absent one — a host must not omit it on re-encode.
- **`DrawPoint`** – `{"x":<number>,"y":<number>}`.
- **`Shape`** – a closed, `$type`-discriminated DU. There is **no `Path` shape and no raw SVG `d`
  string** (the typed-surface guard – §5): a curve is a typed command list.
  - `{"$type":"Group","children":[<Shape>,…],"style":<DrawStyle>}` (nests shapes under a shared style)
  - `{"$type":"Rectangle","x","y","width","height","cornerRadius"?,"style"}` (`cornerRadius` omitted when `None`)
  - `{"$type":"Line","x1","y1","x2","y2","style"}`
  - `{"$type":"Polyline","points":[<DrawPoint>,…],"style"}` · `{"$type":"Polygon","points":[…],"style"}`
  - `{"$type":"Curve","commands":[<CurveCommand>,…],"style"}`
  - `{"$type":"Circle","cx","cy","r","style"}` · `{"$type":"Ellipse","cx","cy","rx","ry","style"}`
  - `{"$type":"Label","x","y","text":<TextSource>,"style"}`
- **`CurveCommand`** – a closed, typed DU (the `Path`/`d`-string replacement):
  `{"$type":"MoveTo","to":<DrawPoint>}` · `{"$type":"LineTo","to":<DrawPoint>}` ·
  `{"$type":"CubicTo","control1":<DrawPoint>,"control2":<DrawPoint>,"to":<DrawPoint>}` ·
  `{"$type":"QuadraticTo","control":<DrawPoint>,"to":<DrawPoint>}` · `{"$type":"Close"}`.
- **Default-deny by shape.** An unrecognised `Shape` or `CurveCommand` `$type` is `UNKNOWN_DU_CASE`
  (a typed defect, not a pass-through) – see `reject/reject-unknown-drawing-shape.json` and
  `reject/reject-unknown-drawing-curve-command.json`.

**`Select` multi-select (Phase 291; the `value` rule, Phase 1962).** `SelectSpec` carries two OPTIONAL multi-select fields: `"multiple":true` and `"values":<Binding>` (the multi-select value binding, a `Binding<string list>`). **Single-select carries `value`; multi-select carries `values` instead** — literally: a `Select` with `"multiple":true` carries `values` and **no `value`**, and one without `multiple` carries `value` (a `Binding<string>`; "no selection" is the empty `{"$type":"Static"}`) and no `values`. `multiple` is omit-at-default with the declared default `false` (§3.6 rule 1, Phase 2413), like every other defaulted boolean: a single-select omits it (every single-select fixture is byte-identical to the pre-multi-select wire), and an explicit `"multiple":false` decodes as single-select and re-encodes **without** the member — a §16 lenient accept, pinned by `lenient/lenient-2413-select-multiple-false.json`. (Phase 1962 had made it an ordinary optional field emitted as authored, the one boolean outside the canonical rule; the vector that pinned that moved to the lenient family.) The two change handlers are separate wire keys, both optional closure sentinels (§4, Phase 426): `"onChange":"<closure>"` is the single-select handler and `"onChangeMulti":"<closure>"` the multi-select one; an omitted handler arms the write-back default against `value` / `values` respectively.

**The `affordance` member (Phase 2517).** `Select`, `Button` and every `Form` field carry an optional `affordance` object — the set / read phrasings, spoken aliases, description, `clearable` and `neverControllable` an agent-initiated instruction may use over and above what the node already says. Absent at `None`, every member omit-at-default; its slot rule and the derivation it feeds are §31.

**The `groups` member (Phase 2571).** `Select` carries an optional `groups` list — named groups that gather the select's options by `value`, so a long choice list reads as categories without the category being spelled into every label. Omit-at-default (absent and `[]` are one fact), its order, rendering and two decode refusals are §3.6.30.

The decoder enforces the `value` rule, because it is a relation between two sibling keys that the per-field optionality of [`idl.json`](idl.json) cannot state (the IDL marks `value` optional; [`schema.json`](schema.json) states the relation as `if`/`else`): a single-select without `value` is `MISSING_FIELD` at `value` (`reject/reject-1962-select-missing-value.json`). A multi-select that still carries a `value` is a **§16 lenient accept**: the `value` is decoded (so a malformed one refuses exactly as any malformed binding does) and then **dropped**, normalising the document to the clean form — whether it is the empty-`Static` placeholder every multi-select carried before Phase 1962 (`{"$type":"Static"}`, or `{"$type":"Static","value":null}`) or a real binding a model wrote beside its `values`. A multi-select never reads `value`, so dropping it changes nothing a reader can observe, and every stored document still reads (`lenient/lenient-1962-multiselect-value-dropped.json`, all three spellings). Refusing a non-placeholder `value` instead was considered and rejected on measurement: of the 16 stored model emissions carrying both keys, 14 carry a real binding (typically a `State` "primary" selection), so a refusal would have stopped 14 documents that decode today from reading. A reference-host pre-emit validator names a constructed multi-select that still carries one (`FUARAN164`, Warning). Until Phase 1962 the type model required `value` on every `Select`, so the canonical multi-select fixtures carried the meaningless placeholder beside the real `values` binding and every decoder refused the `values`-only shape models emit when they follow this paragraph. The change is one coordinated revision across every host in the §11.0 roster (operator ruling, 2026-10-01), on the Phase 1811 vehicle (§15.4): the profile does not step. A **behind** reader that still requires `value` refuses a new multi-select with `MISSING_FIELD`; nothing it wrote stops reading. See `nodes/multiselect-1.json` (multi) vs the byte-unchanged `nodes/select-1.json` (single). A searchable `Combobox`/autocomplete is noted as a future `Select` variant, deferred.

**Filter chips are `FormFieldKind` controls (0.2.0 filters-unification; superseding the Phase 423 `FilterKind` DU).** A `Filters` item is `{"kind":<FormFieldKind>,"label":<TextSource>,"name":<string>}` – one control vocabulary for forms and filter strips; the retired `FilterKind` discriminators (`TextFilter` / `ChoiceFilter` / `RangeFilter` / `SegmentedFilter`) are a hard `UNKNOWN_DU_CASE`. Two chip-specific rules: (a) **auto-binding** – a chip control with **no `value` key** decodes to `{"$type":"Filter","name":<the chip's own name>}` (the item's declared name IS the store key), and the encoder symmetrically **omits** a `value` that is exactly that auto binding, so the canonical minimal chip is `{"kind":{"$type":"Choice","options":…},"label":…,"name":"status"}`; (b) the Phase 423 handler mechanics carry over unchanged – an omitted `onChange` writes `$filters.<name>` through the host's filter seam, a present `"<closure>"` wins. Since **0.2.1** the synthesis is symmetric: in a **Form**, an absent `value` auto-binds `State(<field id>, <typed placeholder>)` (see the §1.1 addendum) – the context decides the store, never whether omission is legal. See `nodes/filters-1.json` / `nodes/filters-declarative.json` / `nodes/filters-segmented.json`.

**Control write-back default – optional event handlers over writable value bindings (Phase 426).** Every value-carrying event handler on the covered controls is an OPTIONAL wire field, generalising the Phase 423 filter-chip `onChange` mechanics: the `FormFieldKind` handler (`onChange` on every case — Phase 2177 retired the `onToggle` spelling Checkbox and Toggle carried, so a form field's change handler has one name), `SelectSpec.onChange` + `onChangeMulti`, `TabsSpec.onSelect` + `onSelectTag`, `DisclosureSpec.onToggle`, and `ModalSpec.onDismiss` (the one wire-survivable `Action` in the set – the rest are `"<closure>"` sentinels). A present handler encodes exactly as before (closure → sentinel; modal action → the action value) and **wins at run time**; an omitted handler – the shape an AI author emits, and the shape every decoded handler-free control takes – arms the **write-back default**: when the control's own value binding is *directly* `{"$type":"State"}` (→ the renderer's reactive StateStore) or `{"$type":"Filter"}` (→ the FilterStore, Phase 423), the renderer writes the typed change back to that slot – text/textarea/date → string, number/ranged → number, checkbox → bool, choice/segmented/select → the chosen option (a cleared choice clears the slot), multi-select → the value list (against `values`), tabs → the clicked index (against `activeIndex`; with a populated tag overlay, the clicked tag against `activeTag`), modal → `false` on dismiss (against `open`), disclosure → the new open bool (against `open`). Any other binding shape (`Static` / `Query` / `Local` / `Format` / …) means **no write** – the FUARAN069 inert-control check warns at validate time (`Binding.Local` is exempt only when it carries a commit destination — an `onCommit` closure or a declared `commitTo`, Section 3.3.3 — or re-syncs from a writable binding; one carrying none of the three buffers a value with nowhere to put it and warns like any other inert control). Every pre-426 fixture is byte-unchanged (`Some` handlers keep their sentinels; `onSelectTag` / `onToggle` / `onChangeMulti` were previously never encoded and only appear for closure-authored specs). Decoders restore `Some placeholder` from a present sentinel and `None` from an absent key; the `State` binding's `defaultValue` is now decoded through the typed static parser (previously discarded for a typed placeholder – a decoded field reads its own authored default). See `nodes/form-declarative.json` + `nodes/controls-declarative.json` (handler-free) and `nodes/controls-closure.json` (the new closure-authored sentinel keys) vs the byte-unchanged `nodes/form-1.json` / `nodes/tabs-1.json` / `nodes/select-1.json` / `nodes/modal-1.json`.

**One change-handler name per form field (Phase 2177, breaking on the drafts).** Every `FormFieldKind` case spells its change handler `onChange` — `Checkbox` and `Toggle` included, which spelled it `onToggle` before. The handler is the `"<closure>"` sentinel exactly as before, emitted only when a closure-authored field carries one; the `value` member is untouched on every case (same key, same JSON type, the same transparent `Static` posture on `Range` and `DateTimeRange`), so no value byte of any document moves. The retired spelling is NOT lenient-accepted: §16 admits a shorthand only on evidence that models emit it, never for backward compatibility, and a model does not author a closure sentinel. A decoder therefore does not read `onToggle` on a `Checkbox` / `Toggle` as a handler: it is a member the case does not declare, handled as any such member is, and the field decodes handler-free — the write-back default. `Disclosure.onToggle` and `CellKindErased.Checkbox.onToggle` are different slots on different specs and keep their names.

**`Toast` vs `Action.Notify` – the decided split (Phase 289).** Both ship; they are complementary, not redundant. `Toast` is the **declarative, in-tree, SSR-rendered** notification surface – a real node bound to an `open` `Binding<bool>` that hydrates cleanly and participates in the overlay render-fidelity contract (§ below / `docs/SSR.md`). `Action.Notify` (a wire-survivable `Action` that carries `{channel, payload}` with no rendered node) remains the **imperative** trigger a host maps to ephemeral chrome. Reach for `Toast` when the notification is model-driven and must survive SSR + replay; reach for `Action.Notify` for fire-and-forget host chrome. Adding `Toast` did **not** change `Action.Notify`.

**Overlay + overflow render-fidelity contract (Phase 289).** `Modal` / `Toast` / `ScrollArea` are render-fidelity-sensitive, so the renderers pin an explicit SSR↔CSR contract: overlays render **inline (no React portal)**, positioned + z-indexed purely by CSS, and a closed overlay stays in the DOM behind the native `[hidden]` attribute (never an absent node). The server and client therefore emit **byte-identical class + ARIA structure** (`role="dialog"`+`aria-modal` for Modal; `role="dialog"` and **no** `aria-modal` for a `Popover`-modality Modal, per §3.6.11; `role="status"`+`aria-live="polite"` for Toast; `role="region"`+`tabindex="0"` for ScrollArea), so React hydration finds the DOM it expects with no mismatch. Focus management is an additive client-only enhancement that does not alter the hydrated DOM — and so, for the same reason and under the same rule, is a popover's anchored placement: it is applied imperatively to the mounted element rather than rendered as a `style` attribute, so the hydrated DOM is the one the static host emitted. The contract is executable in the SSR-parity corpus (Phase 142). Full narrative: `docs/SSR.md`.

#### `DataGrid` static-table mode (`staticRows`, Phase 393)

`DataGrid` carries **two** surfaces under one discriminator: the ordinary **data-bound grid**, and a
**static read-only table** selected by the OPTIONAL `staticRows` field. This is where the retired
`Table` kind's surface went (§"The `Box` container" records the retirement; `"$type":"Table"` is a
hard decode error, not an upgrade) — one tabular kind now owns both the static and the data-bound
form, so a host implements one decoder and one renderer branch instead of two primitives.

```json
{"$type":"DataGrid","columns":[],"source":{"$type":"Static","value":[]},
 "staticRows":{"citations"?:[<TableCitation>,…],
               "defaultSort"?:{"column":<int ≥ 0>,"direction":"asc"|"desc"},
               "headers":[<TextSource>,…],"rows":[[<TextSource>,…],…],
               "sortable"?:<bool>}}
```

- **Shape.** `staticRows` is an object with exactly two REQUIRED fields: `headers`, an array of
  `TextSource`; and `rows`, an array of rows, each row an array of `TextSource` cells. A missing
  `headers` or `rows` is `MISSING_FIELD`; a non-array in either position is `TYPE_MISMATCH`. Both
  arrays may be empty. The wire does **not** constrain `rows[i]` to the length of `headers` — a
  ragged matrix decodes, and cell/header alignment is a renderer concern.
- **`TextSource` cells.** Headers and cells are full `TextSource` values, not bare strings by type —
  so the bare-string `Literal` (the canonical form since 0.2.0, §16 rule 1), `Bound`, and `I18n` all
  apply inside a static table. Localisation and binding substitution therefore reach table content;
  this is the reason the mode carries `TextSource` rather than `string`.
- **Optionality — omitted means data-bound.** `staticRows` is emitted **only when present**
  (rule 4). Every ordinary data-bound grid omits it, so the canonical bytes of a bound grid are
  exactly what they were before the mode existed. `nodes/grid-1.json` pins the omitted form;
  `nodes/table-1.json` pins the present form.
- **Mode semantics.** `staticRows` present ⇒ the node **is** a static read-only table: a conformant
  renderer emits semantic `<table>` markup from the headers and cells, and **ignores `source` and
  `columns`** entirely. The mode is **non-interactive** — no row-click surface, no editing, no cell
  kinds; a static table participates in no store write-back.
- **What `source` / `columns` carry canonically.** They remain REQUIRED fields of the spec (§13), so
  a static-mode grid still emits both, carrying the degenerate values the encoder produces for a
  table that has no data feed and no column model: `"columns":[]` and `"source"` an **empty** `Static`
  row feed, `{"$type":"Static","value":[]}` (§5 — an empty feed encodes `[]`, never `null`). Before
  Phase 665 this position carried the `"<opaque>"` sentinel instead; a decoder still accepts that
  form here, under the same indefinite read-compat rule (§5).
  An emitter authoring a static table SHOULD write exactly those two values; see
  `nodes/table-1.json`, which is the byte-exact canonical corner for the whole mode. A decoder MUST
  NOT read meaning into either field when `staticRows` is present.

##### Declared sort intent — `sortable` / `defaultSort` (Phase 801)

`citations` (Phase 2592) names the cells whose figures cite a Fact; §3.6.33 specifies it. `staticRows` carries two further fields, both **OPTIONAL** and both emitted only when present
(rule 4). A table declaring neither is byte-identical to the pre-801 form — `nodes/table-1.json`
is the anchor for that, and `nodes/table-sortable-1.json` is the canonical corner with both present.

- **`sortable`** (`bool`) — the table **invites** interactive column sorting.

  This is a declaration of INTENT, not a behaviour guarantee, and the distinction is the point of
  putting it on the wire rather than leaving sorting to host policy. A host with no sorting
  affordance is fully conformant: it renders the authored order, and a static table is complete and
  readable without any interaction at all. A host that HAS an affordance honours the declaration with
  whatever it has — a progressive-enhancement script over the rendered `<table>`, or a grid
  component's own sorting.

  `false` is the load-bearing value. A host that enables sorting broadly (every table on every page)
  is expressing a default; a table saying `"sortable": false` is expressing a decision about its own
  content — a running order, a stepwise procedure, a ranked list whose order IS the information. The
  decision beats the default: a host MUST NOT offer sorting on a table that declares `false`, and
  SHOULD suppress the affordance markers too, so the table never advertises an interaction it will
  not perform.

- **`defaultSort`** (`{"column": <int ≥ 0>, "direction": "asc" | "desc"}`) — the table's **initial**
  order. `column` indexes `headers`.

  This is **configuration**, not a data transform, and it is deliberately distinct from the transform
  pipeline's `sort` (§3.3), which re-orders the DATA a binding resolves. `defaultSort` states a
  presentation order over rows the emitter has already written, and the authored order remains
  meaningful — a host that offers a restore-to-authored state (as the reference enhancement's
  ascending → descending → authored cycle does) MUST keep the emitter's order reachable rather than
  treating the declared sort as a state outside the cycle.

  Declaring `defaultSort` does not imply `sortable`. The two are independent: a table may arrive
  ordered by a column and still decline interactive re-sorting.

- **Rejections.** `direction` is a closed two-value set: any other string is `UNKNOWN_DU_CASE` at
  `$…staticRows.defaultSort.direction`, naming both legal values
  (`reject/reject-unknown-static-sort-direction.json`). `column` is a NON-NEGATIVE integer: a
  negative value is `WRONG_TYPE` at `$…staticRows.defaultSort.column`
  (`reject/reject-wrongtype-static-sort-column.json`). Both are expressible in `schema.json`
  (`enum` and `minimum: 0` respectively), so the two artefacts agree. Within `defaultSort` both
  fields are REQUIRED — a `defaultSort` missing either is `MISSING_FIELD`.

- **What is NOT rejected.** A `column` at or past `headers.length` decodes successfully. It is a
  relation between two sibling values, which a per-object codec does not judge — the same reasoning
  that leaves a ragged `rows[i]` to the renderer above. A host that cannot resolve the declared
  column MUST fall back to the authored order rather than guessing at one.

#### `DataGrid` behaviour declarations — the state-key rule (Phase 860 charter)

A **data-bound** grid declares the behaviours a user drives by naming the State key that carries each
behaviour's position, under one rule:

> A grid behaviour the user drives is declared as a named State key that the grid both writes and
> reads, carrying a descriptor whose shape is fixed by this specification. The affordance belongs to
> the renderer.

That the affordance is renderer-owned is a conformance obligation, not an implementation note. A tree
never carries a pager, a sort button, or any other control for these behaviours, and a host MUST NOT
require one: the node that reads the state also draws what writes it, so a control and the grid it
means to drive cannot come apart. The failure this forecloses is a document that decodes, validates
and renders while doing nothing — a control writing state no grid reads.

Every field below is OPTIONAL and emitted only when present (rule 4), so a grid declaring none is
byte-identical to the pre-860 form.

##### Sort — `sortStateKey` / `defaultSort` / per-column `sortable` (Phases 818, 861)

Three fields, one behaviour, and the whole of how they compose is one page:

- **`sortStateKey`** (`string`, on the grid) — the State key carrying
  `{"column": <int ≥ 0>, "direction": "asc" | "desc"}`. Present since 0.23.0;
  `nodes/grid-sort-state-key.json` is the canonical corner. Its presence is what makes columns
  *interactively* sortable at all.

- **`defaultSort`** (`{"column": <int ≥ 0>, "direction": "asc" | "desc"}`, on the grid) — the
  **initial** order. This is the SAME record and the SAME field name the `staticRows` spelling
  carries above, deliberately: same behaviour, same spelling, and one encoder and one decoder serve
  both paths. A negative `column` is `WRONG_TYPE` at `$…defaultSort.column`
  (`reject/reject-wrongtype-grid-default-sort-column.json`), matching `minimum: 0` in `schema.json` —
  the same posture, same message, different path.

- **`sortable`** (`bool`, on a COLUMN) — narrowing, and narrowing only. Absent **inherits**: the
  column is sortable iff it has a `field` and the grid declares `sortStateKey`. `false` opts the
  column out. `true` is the inherited default made explicit and adds nothing; where the grid declares
  no `sortStateKey`, it is a pre-emit error (`FUARAN094`) rather than a silent no-op, because a
  column that tries to turn a behaviour ON is asking for something the charter's rule does not
  grant — a flag narrows, it never widens.

**How the three compose, stated once.** The grid's sort state key holds one of three things, and the
distinction between the second and third is load-bearing:

| The key… | Order shown |
|---|---|
| is **absent** — the user has not sorted | `defaultSort`, if declared; otherwise the authored order |
| holds a **usable descriptor** | that column and direction |
| holds an object that is **not** a usable descriptor | the **authored** order — the emitter's own row order |

The third row is how the authored order stays reachable. A conformant interactive host cycles a
header **ascending → descending → authored** (the `staticRows` cycle, applied to the bound path), and
the authored state MUST be written as a present-but-empty descriptor rather than by clearing the key:
a cleared key means "not yet sorted", which would re-apply `defaultSort`, so the user would ask for
the emitter's order and be handed the declared one instead. A malformed descriptor a host seeded
lands in the same row and reads the same way — validated rather than trusted, never an arbitrary
order.

**An ACTION column has no field (Phase 1909).** A column whose cell kind is `Button` or
`ButtonGroup` draws its own label and hands the whole row to its handler, so it never displays a
field, and it carries none: `nodes/grid-action-column-clean.json` is the canonical corner. A
pre-existing document that still declares a `field` on one keeps rendering exactly as before; every
reader of the field ignores it — no host offers a sort affordance on an action column, a sort
descriptor naming one leaves the authored order standing, and a host that exports the grid omits the
column. The declared field is a pre-emit warning (`FUARAN163`, "drop it"), never a grounding error.

A grid may declare `defaultSort` with **no** `sortStateKey`: an initial presentation order without
interactive re-sorting, exactly as a static table may. `nodes/grid-bound-sort.json` is the canonical
corner, and carries a column opting out.

**Relation to the `staticRows` spelling.** Same field names and same semantics wherever the behaviour
is the same — `sortable` and `defaultSort` mean on the bound path what they mean on the static one.
Two differences, both from the paths themselves rather than from the vocabulary: `staticRows.sortable`
is grid-wide (a static table has no per-column model to hang a flag on) whereas the bound path's
`sortable` is per-column, which is what census row #26 asked for; and `defaultSort.column` indexes
`headers` on the static path and `columns` on the bound one, which are the two paths' respective
column sets.

##### Declarative pagination — `pageStateKey` / `pageSize` (Phase 862)

- **`pageStateKey`** (`string`) — the State key carrying `{"page": <int ≥ 1>}`, the **1-based** page
  position. The descriptor is an object rather than a bare integer so a later page-size override is
  an additive field rather than a re-typing.

  A decoder MUST NOT trust the value it finds there. A descriptor that is absent, not an object, or
  carries a `page` that is not an integer ≥ 1 reads as **page 1** — the honest default. This mirrors
  `sortStateKey`, where a malformed descriptor reads as "no sort" so the authored order stands.

- **`pageSize`** (`int ≥ 1`) — how many rows one page holds.

  A page of zero or fewer rows names no page at all, so a `pageSize` below 1 is `WRONG_TYPE` at
  `$…pageSize` (`reject/reject-wrongtype-grid-page-size-zero.json`). The bound is expressible in
  `schema.json` as `minimum: 1`, so the two artefacts agree — the same posture as
  `staticRows.defaultSort.column`'s `minimum: 0`.

- **Who slices — the source shape decides, and there is no second declaration.** If the grid's
  `source` is a `Query` whose `dependsOn` (§3.3) names the `pageStateKey`, the **host** pages: the
  query re-runs on a page change and returns the page, and the grid MUST NOT slice again. For every
  other source shape the grid resolves the whole set and slices it client-side.

  A host-paged grid cannot know the row total from the page it holds, so it states a page count
  only when the document DECLARES the total through `rowTotal` (Phase 1892, below); without one its
  pager gives previous/next only.

- **A page past the end clamps to the last page**, rather than rendering empty. The row count can
  shrink under a filter while the position stays where the user left it; an empty grid there reads as
  data loss rather than as the end of the list. Page 1 of an empty grid is "page 1 of 1", never "of 0".

- **Static hosts.** A host that cannot honour a click still performs the **slice** — it is a data
  operation the seeded State determines — and emits the pager with its steps **inert**. Omitting the
  pager entirely would drop every row past the first page with nothing to say so; emitting a live one
  would advertise an interaction the host cannot perform. A disabled control states plainly that it is
  unavailable, and the page status still tells the reader where they are.

- **`pageSize` without `pageStateKey`** decodes successfully and is inert: nothing carries the
  position, so the grid renders every row. It is a relation between two sibling fields, which a
  per-object codec does not judge — the same reasoning that leaves an out-of-range
  `defaultSort.column` to the renderer. Pre-emit validation refuses it (`FUARAN093`), which is where
  a shape that decodes but cannot work belongs.

`nodes/grid-paged.json` is the canonical corner; `nodes/grid-paged-sorted.json` pins paging and
sorting composed on one grid, which is where the one-rule claim is cashed in.

##### Row window and declared total — `windowStateKey` / `rowTotal` (Phase 1892)

A virtualised grid presents a **window** of its rows — the slice the viewport can show — rather than
every row, so scrolling a 100,000-row grid costs one window and not the table. It is the fourth
instance of the state-key rule above: the grid names a State key, the renderer writes the window
into it as the viewport moves, and the grid reads it back. A document never carries a scroll
position, a row height or a viewport size.

- **`windowStateKey`** (`string`) — the State key carrying
  `{"offset": <int ≥ 0>, "count": <int ≥ 1>}`: the 0-based index of the first row of the window and
  how many rows it holds. An object rather than a pair of keys for the page descriptor's reason — a
  later member is an additive field rather than a re-typing.

  A decoder MUST NOT trust the value it finds there. A descriptor is **usable** only when it is an
  object whose `offset` is an integer ≥ 0 and whose `count` is an integer ≥ 1 (a number with no
  fractional part — `2.0` is `2`); any other value — absent, not an object, a member missing, of the
  wrong type, negative or fractional — is **no window**, and the grid presents every row it would
  have presented without the field. That is the honest default: a static host that never writes the
  key renders exactly what it rendered before 1892, and no malformed value can hide a row.

- **`rowTotal`** (`Binding` resolving to an integer ≥ 0) — the **declared** size of the whole result
  set, for a grid whose host slices it. It is the answer to "a host-paged grid has no total": a host
  that returns one page, or one window, knows how many rows its query matched, and this is where it
  says so — typically a `Query` it populates beside the rows
  (`{"$type":"Query","name":"orders.total"}`), or a `State` key it writes. A value that does not
  resolve to an integer ≥ 0 is **no declared total**: the total is unknown, never guessed.

  A grid that holds its whole set neither needs nor reads one: its total is the number of rows it
  resolved, which is exact, and a declared figure that disagreed with it could only be wrong. So
  `rowTotal` is read when, and only when, the host slices — the grid's `source` is a `Query` whose
  `dependsOn` names the `windowStateKey` or the `pageStateKey`. For a host-paged grid a declared total
  is what lets the pager state a page count (`⌈rowTotal / pageSize⌉`, at least 1) and clamp a page
  past the end, exactly as a client-paged grid does from its own row count.

**Who slices — the page rule, extended by one key.** The source shape decides, with no second
declaration. A `dependsOn` entry naming the grid's OWN `pageStateKey` or `windowStateKey` is that
re-run edge rather than a filter reference, so the dangling-filter rule (FUARAN075) does not fire on
it — an entry naming any other undeclared name still does:

| The grid's `source`… | The host returns | The grid slices | The window's range, and its total |
|---|---|---|---|
| is a `Query` whose `dependsOn` names the `windowStateKey` | the window itself | nothing — neither a page nor a window | the whole result set; total = `rowTotal`, else unknown |
| is a `Query` whose `dependsOn` names the `pageStateKey` (and not the window key) | the page | the window, within the page | the page it returned; total = that page's row count |
| is anything else | the whole set | the page (if paged), then the window | the rows it presents; total = their count |

The order a client-sliced grid applies is fixed: **sort** (the effective order of `sortStateKey` /
`defaultSort` above, over the resolved rows — any filter has already run in the binding, as a
`Transform`'s `filter` step or a `Query`'s host predicate), then **page**, then **window**. The window
therefore indexes the SORTED, FILTERED set the reader sees, never the source's authored positions: a
window at offset 20 is "the 21st row in the order shown", whatever row that is.

A host that windows a `Query` MUST apply the same order before it slices, so a window it returns is
the window the grid would have cut from the whole set. A host whose query evaluates a Core `Transform`
pipeline meets this by appending `limit` (`n` = the window's `count`, `offset` = its `offset`) after
the pipeline's `filter` and `sort` steps: filter and sort produce a selection over the shared columns
and `limit` takes the visible slice of that selection, so only the window's rows are materialised.

**The window a client-sliced grid presents** — over a range of `n` rows, with a usable descriptor
`(offset, count)`:

- the offset **clamps** to `min(offset, max(0, n − count))`, and the rows presented are the range's
  rows from the clamped offset, at most `count` of them;
- a window **past the total** — an offset at or beyond `n`, which a filter that shrinks the set under
  a scrolled viewport produces — therefore presents the **last full window** rather than an empty
  grid, exactly as a page past the end clamps to the last page. A window that overlaps the end
  presents the last full window too: the range's final `count` rows. An empty range presents nothing,
  at offset 0;
- a host-windowed grid performs no clamp — the rows are the host's — and reports the descriptor's
  offset as the window's position.

**What the renderer does with it.** A conformant interactive host writes the descriptor as the
viewport moves — on mount, and whenever the first visible row or the number of visible rows changes —
and SHOULD keep the scroll extent of the whole range (the rows before and after the window stand in as
space) so the scrollbar describes the set rather than the window. Where a window is in effect the
grid's table SHOULD carry `aria-rowcount` (the total plus the header row, or `-1` where the total is
unknown) and each presented row its `aria-rowindex` (its 0-based index in the range plus 2, the header
being row 1), which is how assistive technology learns that the rows it can reach are a slice. A
static host performs the slice the seeded State determines and writes nothing.

**The window a viewport writes.** A host's viewport measures, on each scroll, resize and render, its
scroll offset, the table head's height (`0` where there is none), a rendered row's height and its own
height, all in CSS pixels. A row or viewport height that is not measurable — no row rendered yet, a
container with no layout — is taken as `32` and `480` respectively (a viewport that measured a row
earlier MAY carry that height forward instead), `480` also being the viewport's height bound. The
window it shows is then

- **offset** = `max(0, floor((scrollOffset − headHeight) / rowHeight))` — the first row whose top edge
  is at or above the scroll offset below the head, never negative;
- **count** = `max(1, ceil(viewportHeight / rowHeight))` — rounded up, so a partly visible last row is
  in the window.

The viewport writes that window unless it equals the window it last wrote, or the window State
already holds (read through the usable-descriptor test above); an unchanged window is never written,
so a write that re-renders the grid cannot loop. A grid declaring no `windowStateKey` never writes.
This pure step — a measurement and the two windows in, a write or none out — is pinned by the
self-enumerated [`grid-window-writer/`](./grid-window-writer/) vector family: scripted sequences of
measurements with the expected write at every step, including the steps that write nothing.

**Composition.** `windowStateKey` composes with `pageStateKey` / `pageSize` (the window ranges over
the page), with `sortStateKey` / `defaultSort` (it ranges over the sorted rows), and with
`editStateKey`, where the window's offset is added to a presented row's index exactly as the page
offset is, so an edit commits to the row the reader saw. A grid declaring neither field is
byte-identical to the pre-1892 form (rule 4), and a grid declaring `windowStateKey` with no usable
descriptor in State presents what it presented before.

`nodes/grid-windowed.json` is the canonical corner — a host-windowed `Query` with its declared total —
and `nodes/grid-windowed-sorted.json` the client-sliced one under a sort. The behaviour, which rows a
window presents, is pinned by the self-enumerated [`grid-window/`](./grid-window/) vector family
(start, middle, end, past the total, under a sort over a filtered set, a malformed descriptor, within a
page, and both host-sliced shapes), which every host with a grid renderer runs through its own window
function.

**Host adoption (the `grid-window/` family).** Recorded on the §11.0 convention:

| Host | Adoption |
|---|---|
| `fuaran` (F#) | **adopted** — codec, the window function (`BindingResolver.presentWindow`), the declared-total page count, the client renderer's slice and ARIA annotations, and (Phase 1911) its viewport-driven window requests, whose writer (`BindingResolver.stepWindowWriter`) runs the `grid-window-writer/` family; its server renderer emits a grid as a hydration placeholder and holds no rows to window |
| `fuaran-ts` | **adopted** — codec, the window function, and the client renderer's viewport-driven window requests, whose writer (`stepWindowWriter`) runs the `grid-window-writer/` family |
| `fuaran-py` | **adopted** — codec and the window function; its rendering tier is the static floor, which slices by the seeded State |
| `fuaran-go` | codec only — the window function is pending |
| `fuaran-rs` | codec only — the window function is pending |

A pending host is not exempt: it owes the behaviour and has simply not made its answer visible.

**Host adoption (the `grid-window-writer/` family).** The writer family is self-enumerated (§27.7,
Phase 2500): its directory's `manifest.json` names the vectors file, `corpus-producers.json` names
`generate.mjs` beside it as the producer, and every codec host declares it:

| Host | Adoption |
|---|---|
| `fuaran` (F#) | **covered** — `BindingResolver.stepWindowWriter`, run over every vector |
| `fuaran-ts` | **covered** — `stepWindowWriter`, run over every vector |
| `fuaran-py` | **not applicable** — this host renders a grid as static HTML and has no grid viewport, so nothing it runs measures a viewport or writes a window descriptor |
| `fuaran-go` | **not applicable** — the same: static HTML, no grid viewport |
| `fuaran-rs` | **not applicable** — this host renders a grid as inert HTML and leaves event-to-store wiring to the app, so no viewport of its, server or `wasm32` client, writes a window descriptor |

##### Editing — `editStateKey` / per-column `editable` (Phase 863)

The write side, and the one member of the family whose key is a **destination** rather than a
descriptor. Sort and page each need a small piece of view state that has nowhere else to live; an
edit's state is the data itself, which the grid already reads through `source`.

- **`editStateKey`** (`string`, on the grid) — the State key an edited cell's **whole updated rows
  value** is committed to.

  Absent, the shipped behaviour stands unchanged: the grid writes back to its own `source` when that
  source is a direct `State` binding, and is display-only otherwise. Present, it names the
  destination explicitly. That is the whole of what this field adds, and why it was needed: a
  *decoded* editable grid previously could not say where its edits land, because the only spelling
  was a host closure, which crosses the wire as `"<closure>"` and carries no destination at all.

- **`editable`** (`bool`, on a COLUMN) — narrowing, exactly as `sortable` is. Absent **inherits** the
  grid-level `editable`. `false` makes the column read-only under a grid-level `true`, which is the
  declaration that read-only-by-omission could not make. `true` under a non-editable grid is a
  pre-emit error (`FUARAN095`), the write-side twin of `FUARAN094`'s widening refusal.

- **`editOpKey`** (`string`, on the grid, optional, Phase 2750) — the State key to which each
  committed cell edit is written as its **edit record**, the `GridEdit` payload of the next section.
  The record is written **beside** the whole-rows write, which is unchanged: a reader of the edit
  destination sees exactly what it sees without the member. The record is written **only where the
  edit destination is the grid's own `State` source** — no `editStateKey`, or one naming that same
  key — because its op addresses the table the destination holds, and only a grid that reads what
  it writes holds that table. Absent, nothing is written and the grid is byte-for-byte what it was.
  The key carries no `-StateKey` suffix: the grid writes it and never reads it for its own
  presentation (the `transferInKey` convention). Two relations a per-object codec does not judge are
  pre-emit defects instead: `editOpKey` naming the edit destination itself is `FUARAN176` (Error —
  the record would replace the rows), and `editOpKey` on a grid with no destination, or whose
  destination is not its own `State` source, is `FUARAN177` (Warning — no record is written). A
  non-string `editOpKey` is `WRONG_TYPE` (`reject/reject-wrongtype-grid-edit-op-key.json`);
  `nodes/grid-edit-record.json` is the canonical corner.

- **The closure still wins.** A column whose cell kind carries a host edit closure keeps it, and the
  declared destination does not override it — the same precedence the `value` / `field` pair has
  carried since field-named columns landed. An existing closure-authored grid is byte-for-byte and
  behaviourally unchanged.

- **Rejections.** An editable column with no reachable destination — no `editStateKey`, and a
  `source` that is not a direct `State` binding — decodes successfully and is refused pre-emit
  (`FUARAN095`). It is a relation across three fields, which a per-object codec does not judge.

`nodes/grid-declared-edit.json` is the canonical corner: an editable grid with a declared
destination, a `Query` source that could not otherwise receive a write, and a third column
explicitly read-only.

##### Edits as column ops — `GridEdit` (Phase 1891)

`editStateKey` says where an edit lands; the whole-rows write says nothing about what the edit WAS,
so a reader of the key had to rediscover it by comparing tables. A host that keeps an edit history
may carry the edit as the columnar op it is instead — beside the whole-rows write, which is
unchanged and remains what every renderer emits. A grid that declares `editOpKey` (Phase 2750) asks
its renderer to write this payload itself, as its **edit record**:

```json
{"$type":"GridEdit","key":"orders","op":{"$type":"setCell","col":"qty","row":1,"value":{"$type":"Int","v":21}},"rowKeyField":"id"}
```

- **`key`** (`string`, required, non-empty) — the State key the edit commits to: the grid's
  `editStateKey`, or its direct `State` source where it declares none.
- **`op`** (required) — the edit in the columnar op codec's own form: `setCell`, `setColumn`,
  `insertColumn`, `removeColumn`, `appendRows` or `applyTransform`, with tables, columns and cells in
  the canonical column codec's form.
- **`rowKeyField`** (`string`, optional, non-empty) — the grid's own `rowKeyField`, carried so a
  receiver can name the rows the op touched without the tree. No second identity vocabulary is
  minted. **Absence means no identity is declared**, never "the same as before".

The payload is **strict**: a member outside these four, an empty `key` or `rowKeyField`, or an op
the codec does not know is refused, because an edit a receiver would apply differently from the one
sent is worse than one it refuses. Encoding follows the canonical rules of §2 — sorted keys, the
cross-host number layout — so two hosts encode one edit to the same bytes.

**What a receiver derives from it.** Applying `op` to the table the key holds yields the edited
table, or a refusal (the op's refusal classes: `rowOutOfRange`, `cellTypeMismatch`, `noSuchColumn`,
`duplicateColumn`, `columnLengthMismatch`, `rowShapeUnknownColumn`, `transformRejected`). Under the
declared `rowKeyField` the op also yields the **row delta** it induces — a value edit names its one
row by key, an edit to the key column removes the old key and adds the new one, appended rows are
added by key, and an op that moves the schema or the whole table is the top delta — so a reader of
the key can refresh from the edit rather than by comparison. With **no** `rowKeyField` the delta is
the top element and the receiver says it took the reference path (`noRowIdentityDeclared`); the
answer is the same, only the saving is lost.

**The edit record (Phase 2750).** For a grid declaring `editOpKey`, a renderer that commits a typed
cell edit writes the payload above to that key, as a state write (the route a tree-originated
`Action.SetState` takes, so it reaches a server-driven session as every state write does), and then
the whole-rows write. Its rules, which every renderer that writes it MUST follow:

- **`op` is `setCell`**, `key` the edit destination and `rowKeyField` the grid's own.
- **`row` addresses the table the destination holds**: the edited row's index in the grid's
  resolved rows, in source order — never its index in the sorted, paged or windowed display. A host
  closure that finds the row by `rowKeyField` in the same table names the same index.
- **`value` is typed by the column it lands in**: an integral number in an `int` column is an
  `Int`, any other number a `Float`, text a `Str`.
- **One gesture, one verdict.** The op is applied to that table first. A non-finite number, or a
  cell the column's type does not admit (`cellTypeMismatch`), makes **neither** write, so the key and
  any history built from the records cannot disagree.
- **Only typed cell edits write a record.** A block paste, a reorder and a transfer end write their
  whole rows and no record; a receiver accounts each as a write no record describes, which ends its
  undo history there, as a non-invertible op already does.

**Undo is not a second payload.** An undo is the `GridEdit` whose `op` is the inverse of the edit it
undoes, read from the table that edit was applied to: `setCell` restores the old cell, `setColumn`
the old column, `insertColumn` and `removeColumn` invert each other. `appendRows` and
`applyTransform` have no inverse; a history that applies one cannot be undone past it. A redo is the
original op again. A host's history MAY be bounded; past its bound an undo is refused
(`nothingToUndo`), never approximated.

The behaviour — the edited table, the delta, the inverse and the table it restores, for every op
kind and refusal class, and three scripted undo/redo histories — is pinned by the
[`grid-edit/`](./grid-edit/) vectors, a **self-enumerated family** (§27.7, Phase 2500): the directory's
own `manifest.json` names the vectors file, so every codec host's `corpusFamilies` declares
`grid-edit`, and `corpus-producers.json` names the reference host as its producer (§27.8). A host
runs the codec over every vector's `edit`, applies, inverts and restores each one through its own
implementation, and replays the three histories through its own edit history.

**Host adoption (the `grid-edit/` vectors).** Recorded on the §11.0 convention:

| Host | Adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the codec, an edit history (apply, undo, redo, a bounded hash-chained record that replays to the live table) and the refresh of every live `Transform` over the edited key from the op's own delta, in its server-driven tier, which takes a declared grid's edit record without diffing (Phase 2750, `LiveTransform.applyRecord`); its client renderer writes that record; it emits the vectors |
| `fuaran-ts` | **adopted** (Phase 2500) — the codec, the op's apply and inverse, the row delta and an edit history (apply, undo, redo) in `@fuaran-ui/ops`; its client grid commits the whole-rows write, and from Phase 2750 writes the edit record beside it for a grid declaring `editOpKey` |
| `fuaran-py` | **adopted** (Phase 2500) — the codec, the op's apply and inverse, the row delta and an edit history in `fuaran_ui.dataframe.grid_edit`; its rendering tier remains the static floor, which edits nothing |
| `fuaran-go` | **adopted** (Phase 2500) — the codec, the op's apply and inverse, the row delta and an edit history in its `dataframe` package, as pure library functions holding no session state |
| `fuaran-rs` | **adopted** (Phase 2500) — the codec, the op's apply and inverse, the row delta and an edit history in `wire::grid_edit` |

Every host runs the family; no row is pending.

##### Near-miss names are refused, not ignored (Phase 863)

Rule 2's tolerance of unknown keys has one **enumerated** exception, on `DataGrid` and its columns.
These names decode to an error naming the canonical field:

| On | Name | Canonical form |
|---|---|---|
| grid | `currentPage`, `page`, `pageIndex` | `pageStateKey` — the position lives in State as `{"page": N}` |
| grid | `sortable` | `sortStateKey` + per-column `sortable` (grid-wide `sortable` is the `staticRows` spelling) |
| grid | `onEdit` | `editStateKey` |
| grid | `behaviour`, `behavior` | the sibling behaviour fields; grid behaviour is not a nested record |
| grid | `export`, `exportable_csv`, `downloadable` | `exportable` (§3.6.15) — a boolean naming the affordance only; the file format is the renderer's (Phase 1125, every host from Phase 2902) |
| column | `readOnly` | `editable: false` |

**Why these are refused rather than tolerated.** Tolerance is right for a field a future profile may
add; it is wrong for a name that is a near miss of one that exists, because the tree then decodes,
validates and renders while the declaration does nothing — the same fake-affordance failure the
behaviour rule exists to foreclose, arriving through a spelling mistake instead of a missing
vocabulary. A tolerated near miss is indistinguishable, from the emitter's side, from a declaration
that worked.

**Why they are refused rather than aliased.** Elsewhere this specification aliases an unambiguous
synonym (`header`/`title` for a column's `label`). These are not synonyms. `currentPage` carries a
literal page number, which the vocabulary cannot express at all — the position must be addressable by
a control. `readOnly` is the *inverse* of `editable`, and an alias that inverts a boolean makes a
read-only column editable when it guesses wrong. Refusing names the canonical form without guessing.

The set is closed and small by design: a name is admitted only where accepting it would require a
guess, or where it is a spelling this specification deliberately rejected. `schema.json` forbids each
with `not: { required: [...] }`, so the two artefacts agree, and the `reject/reject-nearmiss-*`
fixtures pin them.

#### Parameterised fragments (`holes` / `effect` / `args`)

A `FragmentDecl`/`FragmentRef` is an **artifact-function**: the decl declares typed **holes**, a ref **applies** it by binding **args**. These fields are **additive** – a zero-hole, pure-deterministic decl omits `holes`+`effect` and a zero-arg ref omits `args`, so a fixed-body fragment is byte-identical to the pre-parameterisation shape (the degenerate case).

**Those omissions are NORMALISATIONS, not permissions (Phase 1670).** A conformant emitter MUST omit `holes` when the declaration has none and MUST omit `effect` when the declared class is pure-deterministic – the redundant `"holes":[]` and `"effect":{"determinism":"Deterministic","hostEffect":"Pure"}` are **not** a second canonical spelling. Both remain **decode-accepted**, and a decoder that meets either re-encodes without it; `lenient/lenient-1670-fragment-decl-redundant-defaults` is the vector that pins exactly that, and it is the one a corpus needs, because a round-trip fixture emitted by a normalising host cannot discriminate the two semantics – it writes the canonical bytes either way. Stated as a MUST because the alternative was reached for and cost: the reference host modelled both slots as optional and encoded whatever it was handed, so one value round-tripped to two different documents on two conformant hosts, and the reference host's own round-trip gate could not see it (it compares `encode(decode(bytes))` against bytes the same host produced). `args` is the third member of this class and is **NOT** stated as a MUST here, because no host normalises it yet: the reference host's generated codec cannot express a map's identity default, so `"args":{}` is still emittable there. Saying MUST of a rule the reference host breaks would make this paragraph the thing that is wrong, which is how a specification stops being read — so it is recorded as OPEN: a zero-arg ref SHOULD omit `args`, every host MUST decode it either way, and the rule is promoted to a MUST with a `lenient-accept` vector beside its two siblings once a host can hold it.

- **`holes`** – an ordered array of `HoleDecl`, each `$type`-discriminated:
  - `{"$type":"Value","name":<string>,"space":<HoleValueSpace>,"default"?:<Scalar>}`
  - `{"$type":"Slot","name":<string>,"kindConstraint"?:<string>}`
  - `{"$type":"Repeat","name":<string>,"countSpace":<HoleValueSpace>}` – `countSpace` MUST be a bounded `IntRange` (totality).
- **`HoleValueSpace`** – `{"$type":"IntRange","min","max"}` | `{"$type":"FloatRange","min","max"}` | `{"$type":"StringLen","minLen","maxLen"}` | `{"$type":"Enum","choices":[…]}` | `{"$type":"AnyString"}`.
- **`Scalar`** (a value default or value arg) – self-describing: `{"$type":"Int","value":<int>}` | `{"$type":"Float","value":<number>}` | `{"$type":"Bool","value":<bool>}` | `{"$type":"Str","value":<string>}`.
- **`effect`** – `{"hostEffect": "Pure"|"ReadsHost"|"WritesHost", "determinism": "Deterministic"|"Clock"|"Random"|"Network"}`. Omitted when pure-deterministic – a MUST on encode, decode-accepted and normalised away on the way back out (above).
- **`args`** – an object keyed by hole name; each value is a `FragmentArg`: a `Scalar` branch (`Int`/`Float`/`Bool`/`Str`) for a value arg, or `{"$type":"SlotArg","tree":<Node>}` for a slot subtree.

See `nodes/frag-decl-param.json` + `nodes/frag-ref-args.json` for the canonical shapes; `nodes/frag-decl-1.json` + `nodes/frag-ref-1.json` remain the degenerate fixed-body fixtures.

#### Fragment scope (normative, Phase 2285)

A `FragmentDecl` is registered wherever it sits in **fragment scope**: a container's ordered children, a `FragmentDecl` body, both `ErrorBoundary` arms, every `Switch` case child and its default, and the node envelope's `state.onLoading` and `state.onEmpty`, which render in place of their node and so can declare, reference and render fragments too. A `FragmentDecl` under the envelope `fallback`, inside a `FragmentRef` slot argument, or inside a `Mount` guest is **not** registered in the referring document's fragment table: a slot argument belongs to the scope it is passed into, and a `Mount` guest is a separate scope with its own table (§8.1).

What "the scope it is passed into" governs is **fragment** scope alone: the fragment table a declaration inside the argument registers in, and the reach expansion namespacing walks (below). It does not govern ids or pre-emit validation. A slot argument's tree is part of the document that carries it, so its ids are unique across that whole document and every pre-emit rule applies inside it (§8.1, Phase 2858).

Expansion namespacing walks **exactly the same reach**, so a declaration is registered exactly where an expansion namespaces it, and the state alternatives of an expanded body carry `<refId>.<id>` like every other interior id (§8.1). On a repeated name the last declaration in pre-order wins; validators refuse duplicate names, so this decides only already-invalid documents.

### 3.3 Nested DU positions

`$type`-dispatched objects also appear at every nested DU: `TextSource` (`Literal`/`Bound`/`I18n`), `Binding<'T>` (`Static`/`Query`/`Filter`/`Selection`/`State`/`Computed`/`Now`/`I18n`/`Local`/`Format`/`Transform`/`Expr`/`Invoke`), `Action<'Msg>` (`Dispatch`/`Call`/`Notify`/`Navigate`/`SetState`/`AiTool`/`Chain`/`CommitLocal`/`WriteToClipboard`/`ReadFileBody`/`Invoke`/`Print`), `CellFormat`, `ColumnWidth`, `Format`, `LocaleSource`, `FormFieldKind`, `CellKindErased`, `LocalFlushTrigger`. Each renders `{"$type":"<CaseName>", …fields}`, with two 0.2.0 exceptions: `TextSource.Literal`'s canonical form is the **bare JSON string** (the `{"$type":"Literal","text":…}` envelope stays decode-accepted and normalises down, §16), and `Action.Dispatch` renders the bare `{"$type":"Dispatch"}` (no `msg` sentinel, §4). `Action.Print` renders `{"$type":"Print"}` and is not an exception at all — it is the general rule with an empty field set, and a member beside the discriminator is refused there rather than dropped (§3.6.14). Field names and presence are pinned by the corpus.

`Binding.Transform` (Phase 282) is the declarative-compute case – a serialisable dataframe transform evaluated client-side **as data**: `{"$type":"Transform","pipeline":<array>,"source":<object>}`. `source` is a columnar data source (an embedded `{schema, columns}` table – column-oriented, a `values` array + a `validity` mask per column – or a `{schema, ref}` host-resolved named source); `pipeline` is an ordered array of `$type`-discriminated transform steps (`filter` / `project` / `derive` / `groupBy` / `join` / `window` / `pivot` / `unpivot` / `sort` / `distinct` / `limit` / `union`, each over a scalar `ColExpr` algebra). Both sub-trees are `Fuaran.Core` values serialised in **this same canonical discipline** (§2), so they splice in byte-stably; their detailed per-step shape is owned and conformance-certified by `Fuaran.Core`'s own codec, and the schema (§13) describes them structurally (array / object) rather than re-deriving the full algebra – the same "don't constrain content the host doesn't decompose" posture as an opaque `Static.value` (§5). The case is constrained to the **row-feed** binding at a data-bearing node (`DataGrid` / `Chart` / `Metric`): the host evaluates the pipeline and the result rows resolve as the node's source, in the same row shape §5 defines for a literal feed. See `nodes/grid-transform.json` for the canonical shape.

**`Binding.Transform` params (Phase 424).** The Transform binding gains an OPTIONAL `params` field: `"params":[{"from":<Binding>,"name":<string>},…]`, each entry binding a `ColExpr.param` name the pipeline references (a `{"$type":"param","name":…}` scalar expression, `fuaran-core#77`) to a scalar `Binding` source (`Filter` / `State` / `Static` / `Selection`). **Omitted when empty**, so a param-free Transform is byte-identical to the Phase 282 wire. The host resolves each param to a `Cell`, prunes any `filter` step whose params are unbound (an unset choice filter ⇒ no constraint – the one lenient UI rule), and evaluates the pipeline in that env – so a `filter` step comparing a `col` to a `param` scopes the rows by a live filter/state value, the declarative-data twin of `Query.dependsOn`. The filter→consumer edge is *derived* from the pipeline's params, never separately declared. See `nodes/grid-transform-param.json` (a filter param from a chip) vs the byte-unchanged `nodes/grid-transform.json`.

**UNDECLARED param names, and why they are not pruned (normative, Phase 1674).** The prune above is
keyed off the set of params the `params` array DECLARES and that have not RESOLVED — "this chip is
unset, so it constrains nothing". A name that appears in no `params` entry at all is not in that set,
and the reading is deliberate rather than incidental: a `filter` step naming `{"$type":"param","name":
"ghost"}` with nothing called `ghost` declared anywhere is a document defect, and a defective document
must not quietly return every row as though the author had written no filter. The step therefore
SURVIVES the prune and reaches the strict unbound-param error, loudly.

The alternative reading — prune every param not present in the resolved evaluation env — is
indistinguishable from this one on every well-formed document, and produces the opposite verdict on
this one. Two hosts held it for months without anyone noticing, because the corpus contained only
well-formed transforms and so could not ask the question. `nodes/grid-transform-undeclared-param.json`
is the document that asks it: perfectly legal wire, byte-identical on round trip, and a strict error
to evaluate. A host that returns rows for it has the other reading.

**UNDECLARED CHIP names, the same question one level out (normative, Phase 1784).** The paragraph
above is about a param the `params` array does not declare. This one is about a `params` entry that
IS declared and whose `from` names a **filter chip no `Filters` node declares** — and the two are
distinct, because the first defect is inside the transform and the second is in the document's
wiring. The rule is the same in shape and for the same reason: a declared filter edge naming a chip
nothing declares is a document defect, and a defective document must not quietly behave as though
the author had written no filter.

An **UNSET** chip and an **UNDECLARED** chip are not the same thing, and only the first one is
lenient. A chip that exists and holds no value constrains nothing — that is the one lenient UI rule,
and it is what makes an empty selection show the unfiltered table. A chip that does not exist at all
is a name that can never be set, so the edge it declares can never fire; treating it as merely unset
means a typo silently widens the result set for the life of the document. A conformant host's
pre-emit validation MUST therefore refuse it, at ERROR severity, as `DanglingFilterReference` — the
defect the `validator/defect-vocabulary.json` entry names. The obligation attaches to the two
**declared edges** (`Query.dependsOn`, and a `params` entry whose `from` is a `Binding.Filter`) and
NOT to a plain `Binding.Filter` value read, which a host may legitimately feed itself without any
chip declaring the name.

`nodes/filters-param-source-undeclared.json` is the document that asks it, and
`nodes/filters-param-source-declared.json` is its control — the same document with the missing chip
present, so the pair isolates exactly one variable. Both are perfectly legal wire and both round-trip
byte-identically; what separates them is only what a host DOES. The sharp part is that **resolution
alone cannot tell them apart**: the undeclared name resolves to nothing, the lenient prune above drops
the dependent `filter` step, and the unfiltered rows come back — from both documents, identically. A
host that reports nothing for the negative has not implemented the reading; it has implemented the
absence of one, and until this pair landed no fixture in this corpus could say so. Eight documents
carried a `Filters` node, six carried a declared filter edge, and exactly one carried both, with every
edge resolving.

**LIST-valued `Binding.Transform` params (Phase 610).** A `params` entry is not restricted to a scalar source. Where the pipeline reads the name through the membership test's `param` form – `{"$type":"in","expr":<ColExpr>,"param":"<name>"}`, the `in` spelling that carries `param` in place of `items` – the entry is a **list param**, and its `from` binding resolves to a JSON **array** of scalars. A list param resolves by **substitution**, not through the evaluation env: the host rewrites each `in`/`param` occurrence to the literal `in`/`items` form before evaluating, exactly as `fuaran-core#91` specifies, so a pipeline reaching the evaluator with an `in`/`param` still in it names an unbound param and is a strict error rather than a silent pass. An **EMPTY selection is UNBOUND**, never `items: []`: the dependent `filter` step prunes under the same lenient "unset ⇒ no constraint" rule an unset scalar chip already gets, so deselecting everything shows the **unfiltered** table rather than an empty one. One rule covers both param kinds because a substituted step names no param at all, while an unsubstituted one still names its own – the prune is derived from the pipeline's params either way, and the reactivity edge with it. The canonical chip wiring is a `Select` with `"multiple":true` whose `values` binding names a filter and whose `onChangeMulti` is omitted (the write-back stores the selection there), with the param's `from` naming that same filter: the shared name is the whole wiring. See `nodes/multiselect-chip-list-param.json`.

**Host adoption of the list-param wiring.** Recorded here rather than inferred, on the §11.0 convention: the wire form is decoded by every codec host that decodes `ColExpr` (it is Core vocabulary, not a new node kind), but *resolving* a list param — substitution, the empty-selection prune, and the reactivity edge — is host-side and adopted per host. A host that has not adopted is **not thereby exempt**; it owes the behaviour and has simply not made its answer visible.

| Host | List-param resolution |
|---|---|
| `fuaran` (F#) | **adopted** – substitution + empty-selection prune in the shared Transform frame, on both the .NET and Fable pipelines |
| `fuaran-ts` | **adopted** – the same two rules in the renderer's binding resolver, mirrored from the same specification rather than ported from the F# source |
| `fuaran-py` | **adopted** – substitution + the empty-selection prune in the compute-layer host resolver, carried through the server-HTML renderer and the reactive loop; mirrored from this specification rather than ported from another host's source |
| `fuaran-go` | **adopted** – substitution + the empty-selection prune in the static-emission path, resolved at render time; the reactivity edge is not this host's (it holds no UI session state) |
| `fuaran-rs` | **adopted** – the same two rules in the shared Transform frame seam, on both the server and `wasm32`-client paths (one evaluator, certified on both targets by execution against the same fixture) |
| `fuaran-swift` | **inherited** – a decode-only render projection over the `fuaran-rs` core, which resolves the pipeline and hands back rows; it drives none itself, so it has nothing of its own to adopt. Were it ever to drive one, the obligation would be its own |
| `fuaran-kt` | **inherited** – as above |

A pending host is **unchanged, not broken**: a tree carrying no list param behaves exactly as before, and a tree carrying one reports an unbound param loudly. What such a host cannot say is that it has adopted. An **inherited** host makes a claim about the host it inherits from: it obtains resolved rows from that host and drives no pipeline of its own, so its conformance is that host's. Were it ever to drive one, the obligation would become its own.

**`Binding.Query` dependency edge (Phase 421).** The Query binding gains an OPTIONAL `dependsOn` field: `"dependsOn":["status","date-range"]`, a string array naming the **filters** that scope this host-computed consumer. **Omitted when empty**; the degenerate canonical `Query` is `{"$type":"Query","name":…}` (0.2.0 – the `accessor` sentinel is off the wire, §4). The tree owns the dependency *edge* (so the AI can author it, the validator sees it, the op-stream replays it – restoring symmetry with `Binding.Selection`); the host accessor closure still owns *how* it filters – **no predicate language enters the tree** (that is `Transform.params`, Phase 424, for declarative data). On a filter-store change, a renderer re-resolves every `Query` whose `dependsOn` names the changed filter. Note the paired **decoded-accessor fix**: a decoded `Query` accessor is now an identity projection (F# `unbox`, TS `(raw) => raw`), so a host-populated `queryResults.<name>` value flows through decoded trees (previously it was discarded). See `nodes/query-dependson.json`.

**`Action.Call` result target (Phase 428).** The `Call` action's `onResult` closure is OPTIONAL on the wire (present → the `"<closure>"` sentinel, byte-identical to before; the closure wins at run time), and the case gains an optional declarative **result target**: `"into":{"$type":"State","key":…}` (the response lands in the reactive `$state.<key>` slot – `Binding.State` readers re-render) or `{"$type":"Query","name":…}` (the response lands in the `queryResults` slot `<name>` – `Binding.Query` readers re-render, data-preserving per the Phase 421 identity accessor). Both omitted is a fire-and-forget command call (FUARAN073 warns). A failed / undecodable call never reaches the target – the host's `Call` implementation surfaces it (the default browser host warns) and the slot stays unwritten, so readers keep their `onLoading` surface. The endpoint set + the default-deny dispatch gate are unchanged – `into` adds no new capability, only a destination. Canonical shape: `{"$type":"Call","endpoint":…,"into"?:…,"onResult"?:"<closure>"}`. See `nodes/call-into.json` (closure / into-State / into-Query side by side).

`Binding.Invoke` / `Action.Invoke` (Phase 283) are the invocable-capability cases – the binding dispatches a host-registered compute capability for a value, the action for an effect: `{"$type":"Invoke","args":[{"addr":<string>,"value":<string>}…],"capabilityId":<string>}`. `capabilityId` references a capability the host registry enumerates (the compute analogue of node-introspection); `args` are scalar `(addr, value)` pairs the host validates against the capability's signature before dispatch (default-deny by shape). **The body is never on the wire** – only the typed declaration + this invocation. A `Binding.Invoke`'s value is async (a `Deferred`) and renders through the existing `StateBehaviour` surface (`onLoading` until ready, `onError` on failure) – no new node concept, no `Deferred` wire DU. A non-deterministic invocation's realized value is journaled through the determinism-capture seam for exact replay.

`FormFieldKind.DateTime` (Phase 288; **`Date` until Phase 1811**, renamed so the name says what the field already accepts — a date, a time of day, or both) is the date/time field case: `{"$type":"DateTime","onChange"?:"<closure>","value":<Binding>,"variant":"Date"|"Time"|"DateTime","min"?:<string>,"max"?:<string>,"step"?:<number>}` (`onChange` optional per Phase 426). The pre-rename `$type` `Date` and the invented `Time` are §16 decode aliases (the temporal-alias table there); the canonical encoder emits `DateTime` only. `value` is a `Binding<string>` carrying an ISO-8601 string (`YYYY-MM-DD` / `HH:MM` / `YYYY-MM-DDTHH:MM` per `variant`); `min` / `max` are ISO strings and `step` is in seconds – all three optional, omitted when `None` (rule 4), mirroring `RangedNumber`. See `nodes/form-date.json`.

**`Binding.Filter.defaultValue` (0.2.0).** The Filter binding gains an OPTIONAL `defaultValue`: `{"$type":"Filter","defaultValue"?:<typed static>,"name":<string>}`. It is the value the resolver yields – and the renderer seeds the filter store with – **before the filter is first written** (the pre-selected-filter gap: "default to the last 30 days"). The payload is typed via the slot's own static encoding (the same seam as `State.defaultValue`, Phase 429); omitted, behaviour is exactly pre-0.2.0 (`NotResolved` until written). A chip's auto binding (see the filters-unification note above) is `Filter(name)` with **no** default – a chip whose control carries an explicit `value` binding with a `defaultValue` keeps that `value` on the wire (the omission rule keys on the exact auto shape).

**`FormFieldKind.Range` (0.2.0)** is the dual-thumb numeric range control (absorbing the retired `FilterKind.RangeFilter`): `{"$type":"Range","onChange"?:"<closure>","value":<Binding<float*float>>,"min"?:<number>,"max"?:<number>,"step"?:<number>}`. A `Static` pair rides as the **bare** `{"max":<number>,"min":<number>}` object – no `Static` envelope (the Phase 423 range shape, kept as the canonical bytes); a decoder also accepts the `[min,max]` two-element array leniently (the §3.6 bare-array coercion) and the enveloped form. In a filter context the `value` may be omitted per the auto-binding rule. `min`/`max`/`step` bounds are omitted when absent (rule 4).

**`FormFieldKind.DateTimeRange` (0.7.0; `DateRange` until Phase 1811)** is the single-control date-time range – `Range`'s pair mechanics with `DateTime`'s value conventions: `{"$type":"DateTimeRange","onChange"?:"<closure>","value":<Binding<string*string>>,"variant":"Date"|"Time"|"DateTime","min"?:<string>,"max"?:<string>,"step"?:<number>}`. The pair is `(from, to)`, each an ISO-8601 string in the `variant`'s shape (`YYYY-MM-DD` / `HH:MM` / `YYYY-MM-DDTHH:MM`), and it is **ordered**: a *literal* pair whose `from` sorts after its `to` is a decode error (`WRONG_TYPE` at the `value` path, with a message naming the rule – see `reject/reject-daterange-unordered.json`). Same-variant ISO-8601 strings compare lexicographically in chronological order, so the check is an ordinal string compare – no date parsing, no locale, total for every variant. A bound pair is not checked; its ordering is a runtime concern.

A `Static` pair rides as the **bare** `{"from":<iso>,"to":<iso>}` object – no `Static` envelope, exactly the `Range` posture above; a decoder also accepts the `[from,to]` two-element array leniently (the §3.6 bare-array coercion, `lenient/lenient-daterange-bare-array.json`) and the enveloped form (`lenient/lenient-daterange-static-envelope.json`). `variant` is always emitted; `min` / `max` (ISO strings) and `step` (seconds) bound **both** ends and are omitted when absent (rule 4), mirroring `RangedNumber`. In a filter context the `value` may be omitted per the auto-binding rule, and the pair then binds **one** filter param, not two – the reason the case exists rather than two coordinated `Date` fields. See `nodes/form-date-range.json` (all three variants + bound combinations) and `nodes/filters-date-range.json` (the auto-bound chip).

**`FormField.rule` (Phase 864)** is a field's declared constraint — the **accepted set**, where `FormFieldKind` names the **control**. It is an OPTIONAL field on the `FormField` spec record, not a case in any discriminator family, so a form authored before it encodes byte-identically and a host that has never met it decodes the rest of the field unchanged: `{"id":…,"kind":…,"label":…,"required":…,"help"?:…,"rule"?:<FieldRule>}`. `FieldRule` is `{"compare"?:<CompareRule>,"format"?:"email"|"url"|"tel","maxLength"?:<int>,"message"?:<TextSource>,"minLength"?:<int>,"pattern"?:<string>}`, every slot optional; `CompareRule` is `{"against":<Binding>,"op":"eq"|"neq"|"lt"|"lte"|"gt"|"gte"}`, both required. `pattern` carries ECMA-262 source with HTML `pattern` semantics — implicitly anchored to the whole value — so the browser, a static projection and a native surface agree without a second definition.

**The rule slot carries NO numeric or temporal bound, deliberately.** `RangedNumber` already carries `min`/`max` and `DateTime`/`DateTimeRange` already carry theirs; a rule never duplicates a bound its control already holds, because two sources for one bound are free to disagree. `compare` does not duplicate them either, and the reason is exactly that its operand is a **`Binding`** where theirs is a literal — which is the whole cross-field mechanism rather than an accident of typing. Any read slot may take a `Binding`, and a form field with no `value` already auto-binds `State(<its own id>)`, so `{"$type":"State","key":"<sibling field id>"}` reads a sibling with no addressing vocabulary of its own. Six operators, one operand, and deliberately nothing else: no boolean combinators, no arithmetic, no nesting, no expression language. Ordering is borrowed wholesale from `DateRange` above — same-variant ISO-8601 strings compare lexicographically in chronological order, so a date comparison is an ordinal string compare with no parsing and no locale; numbers compare numerically. **A comparison between values of different shapes is UNMET, not an error**: a half-filled form is a normal state.

Three shapes are **decode errors**, each a relation between slots rather than a shape, which is why none is expressible in the structural schema. A `rule` present with every constraint slot absent is `WRONG_TYPE` at the `…rule` path — a rule that constrains nothing is a defect and not a no-op, and `message` alone does not rescue it, since a message is the prose shown when some *other* slot is unmet (`reject/reject-fieldrule-empty.json`). A `minLength` above its `maxLength` is `WRONG_TYPE` at the same path — the `DateTimeRange` ordered-pair rule applied to a length pair, where an inverted bound admits no value at all (`reject/reject-fieldrule-length-unordered.json`). And `validation` / `constraints` / `validate` on a `FormField` are refused **by name** at `…<key>`, pointing at `rule` — the enumerated near-miss narrowing of rule 2, which is right for a field a future profile may add and wrong for a near miss of one that exists, because the tree would otherwise decode and render while the constraint did nothing (`reject/reject-formfield-near-miss-validation.json`). See `nodes/form-field-rules.json` for the round trip.

**What a declared rule OBLIGES (normative, and split by host class).** Stated as a semantic invariant rather than DOM or byte parity, on the §22 pattern and for the §22.2 reason: two hosts marking an invalid field differently is not a conformance failure, and two hosts disagreeing about whether the form *submits* is.

| Host class | Obligation |
|---|---|
| **Codec host** | MUST round-trip the rule byte-identically. Always, and this is the only unconditional one. |
| **Rendering host** — any host drawing a form's submit affordance | MUST NOT submit that form while a declared rule is unmet, and MUST make visible which field is unmet. |
| **Static / SSR emitter** | MUST project the rule into the platform's own constraint attributes (`type`, `pattern`, `minlength`, `maxlength`) so the platform enforces it. Where the platform has no equivalent — `compare` has none in HTML — the emitter MUST record it as a known limit rather than implying coverage. |

**This is not a security boundary, and the specification says so out loud.** Client enforcement is an affordance, not a gate: a hostile client bypasses HTML5 validation trivially, and a host that accepts submissions MUST re-check every declared constraint server-side. Nothing above claims otherwise, and a host that reads it as a trust floor has read it wrong.

**Three PRE-EMIT refusals name this slot, and they are named here for the reason the grid sub-sections name theirs.** The three decode errors above are relations between slots *within* one field; these three are relations between a rule and the rest of the tree, which no decoder can see and no structural schema can express — so an emitter that only round-trips will pass every check above and still emit a field that reads as constrained and is not. They belong to the pre-emit tier, alongside `FUARAN094`/`FUARAN095`, and a host declaring the pre-emit tier declares them in its `validator/` coverage.

- **`FUARAN099`** (Error) — a `compare` whose `against` reads a state key **no field in the form owns and nothing in the tree writes**. The predicate can then be neither met nor unmet, only absent, so the field is decorated with a constraint that can never fire. Point `against` at a sibling field's id — a form field's value lives in `State` under its own id — or give the key a writer.
- **`FUARAN100`** (Warning) — a rule slot **the control cannot honour**: a `pattern` or `format` on a `Checkbox`, a length bound on a control with no text. The constraint is carried and never applied. Warning rather than Error because "cannot honour" is a statement about the reference control set, and a host with a richer control may honour it.
- **`FUARAN101`** (Warning) — a `compare` against a **literal** duplicating a bound the control already declares. This is the "no numeric or temporal bound" rule two paragraphs up, made checkable: two sources for one bound, free to disagree, with nothing deciding which wins.

The vocabulary of record is `validator/defect-vocabulary.json`; this section names the three because a reader arriving at `rule` from the form side would otherwise meet only the decode errors and conclude the slot is fully specified by them.

`Binding.Format` (Phase 102) is the locale-aware formatted-value case: `{"$type":"Format","format":<Format>,"locale":<LocaleSource>,"source":<Binding>}`. `source` is always a numeric `Binding<float>`; the case produces a display string (constrained to `Binding<string>` use). `Format` is a `$type`-DU – `Number` (optional `decimals` integer), `Currency` (`isoCode` string, optional `decimals` integer — Phase 2499), `Percent` (optional `decimals` integer), `DateTime` (`Date` until Phase 1811 — an honest name once 1810 made it render a time; OPTIONAL `dateStyle` bare-enum + OPTIONAL `timeStyle` bare-enum — Phase 1810: `dateStyle` alone is a date, `timeStyle` alone a time of day, both a date-time, each at its own breadth; alphabetical field order; NEITHER present decodes structurally and is refused by the validator as `FUARAN155`, never by the codec), `RelativeTime` (`unit` bare-enum), `Duration` (`style` + `unit` bare-enums), `Since` (OPTIONAL `unit` bare-enum — §3.3.1). `LocaleSource` is a `$type`-DU – `Ambient` (no fields; defers to the host locale) or `Explicit` (`tag` BCP-47 string). `Number` / `Currency` / `Percent` omit `decimals` when `None` (rule 4).

#### 3.3.1 The host instant — `Binding.Now`, its grain, and `Format.Since`

**`Binding.Now` names the current instant; it never carries one.** The wire form is
`{"$type":"Now"}` plus, since Phase 1533, an OPTIONAL `grain`:
`{"$type":"Now","grain"?:<TimeGrain>}`. There is no other member, and in particular no timestamp:
the instant is furnished by the HOST, once per render pass, and read from the host's own binding
sources at resolution time.

**That is a normative determinism rule and not an implementation note.** A conforming host:

1. MUST NOT read a clock at DECODE. Decoding is a pure function of the bytes; two decodes of the
   same document produce the same tree.
2. MUST NOT place an instant ON THE WIRE for a `Now`. Encoding a resolved instant into the binding
   would make the document's identity — and therefore its content hash — a function of when it was
   encoded.
3. MUST resolve the instant ONCE per render pass and hold it for the whole pass. Two `Now` slots in
   one tree that disagree are a defect, not a race: a document that says "today" twice says it once.
4. MUST NOT let the op-stream capture it. A `TreeOp` recorded against a rendered tree carries no
   instant, so **a replayed op-stream reproduces its ORIGINAL render** rather than drifting to
   replay-time "now". This is the property the whole replay model rests on, and it is why the clock
   is a host input rather than a binding that reads one.
5. An SSR render hands ITS instant to the client's first render, so hydration compares like with
   like; a client that later re-seeds does so on the grain tick, as a new pass with a new instant,
   never mid-pass.
6. A host that furnishes NO instant leaves the slot unresolved — the node shows its loading or
   placeholder surface. It MUST NOT substitute one. A plausible wrong date is worse than a visible
   gap, and inventing one would make rules 3 and 4 unfalsifiable.

**`grain` declares the RESOLUTION the document wants, and the host truncates BEFORE the value is
read.** `TimeGrain` is `"Second"` / `"Minute"` / `"Hour"` / `"Day"`; `Second` is the default and is
OMITTED at its default (rule 4), so every document authored before this field is byte-identical after
it. Truncation is defined on the canonical instant form `YYYY-MM-DDTHH:MM:SS[.fff]Z` as a PREFIX
operation and nothing else — no calendar arithmetic, no locale, no timezone:

| `grain` | Result | Example, from `2026-08-02T06:59:24Z` |
|---|---|---|
| `Second` (default, omitted) | the host's instant VERBATIM | `2026-08-02T06:59:24Z` |
| `Minute` | first 16 characters + `:00Z` | `2026-08-02T06:59:00Z` |
| `Hour` | first 13 characters + `:00:00Z` | `2026-08-02T06:00:00Z` |
| `Day` | first 10 characters | `2026-08-02` |

An instant too short to slice is passed through VERBATIM rather than padded or refused: this is a
host-furnished value, not wire data, and a renderer is the wrong place to adjudicate a host's clock
format. Truncation happens BEFORE any projection the slot applies, which is the point of the field
rather than an ordering detail — a `Transform` param projecting a `Day`-grain `Now` yields the bare
`YYYY-MM-DD` that `dateDiffDays` reads, so "days overdue" needs no host-side truncation that nobody
specified. See `nodes/now-environment-binding.json` (no grain) and `nodes/now-grain.json` (three
grains plus the `Day`-grain `Transform` param).

**`TimeGrain` is a strict SUBSET of `RelativeTimeUnit`, deliberately.** `Week`, `Month` and `Year`
are REFUSED — `UNKNOWN_DU_CASE` at the `…grain` path (`reject/reject-now-grain-invalid.json`) — and
not clamped to `Day`: a truncation to a week has no definition five hosts agree on (which weekday
starts it), and a document that asked for a resolution the language does not have must be told so
rather than rendered at a neighbouring one in silence. For the same reason a `grain` that is present
and unreadable is a refusal, never a fallback to the default.

**`Format.Since` reads its source as an INSTANT.** `Format.RelativeTime`'s numeric source is a signed
COUNT of its unit, already computed by whoever produced it. `Since`'s source is an instant in whole
Unix-epoch seconds — `Format.DateTime`'s convention — and the count is the delta the host takes against
its own furnished instant, so a timestamp column reads "3 hours ago" with no `Transform` and no
arithmetic on the wire. The two are separate cases on purpose: widening `RelativeTime` to mean either
would silently re-interpret every document that already uses it.

The delta is `source − hostInstant`, so the sign follows the relative-time convention already in use:
negative is the past. The host instant is read through the SAME rules 1–6 above, and an unset or
unreadable one leaves the slot unresolved rather than rendering against an invented now.

`unit` is OPTIONAL, and its absence is **not** a default — it is the auto-selection request. The
`(unit, count)` reduction is NORMATIVE and identical on every host:

| Condition on \|delta\| (seconds) | Unit |
|---|---|
| `< 60` | `Second` |
| `< 3600` | `Minute` |
| `< 86400` | `Hour` |
| `< 604800` | `Day` |
| `< 2629746` | `Week` |
| `< 31556952` | `Month` |
| otherwise | `Year` |

`count = trunc(delta / secondsPerUnit(unit))`, truncating toward ZERO — and a zero count is ZERO,
not negative zero: IEEE truncation of a small negative quotient yields `-0` on hosts with IEEE
semantics, which renders identically and compares distinctly, so a host whose truncation produces it
normalises before returning the pair. `secondsPerUnit` is
`Second` 1, `Minute` 60, `Hour` 3600, `Day` 86400, `Week` 604800, `Month` 2629746, `Year` 31556952.
The month and year lengths are the mean Gregorian ones (365.2425 days ÷ 12, and 365.2425 days) rather
than calendar arithmetic, because "2 months ago" is a rounded human phrase and a calendar-exact
answer would make one delta read differently depending on which months it spanned. Truncation rather
than rounding, because the ladder and the count then agree at every boundary: 3599 seconds is
"59 minutes" and never "1 hour", which is exactly where a reader checks. A DECLARED `unit` skips the
ladder and uses the same `count` formula.

**What is normative here is the reduction, not the phrasing.** Turning `(unit, count)` into words is
locale-aware rendering, and §13 already places `Binding.Format` in the fidelity tier where a host
with a platform locale engine and a host without produce different text. `Since` inherits
`RelativeTime`'s tier exactly: a host on `Intl.RelativeTimeFormat` says "3 hours ago", a stdlib-only
host says so through its own documented invariant fallback. Two hosts differing there is not a
conformance failure; two hosts computing a different `(unit, count)` from the same delta is. See
`nodes/format-since.json` for both spellings of `unit`.

**A host with no instant of its own.** A codec host MUST round-trip `grain` and `Since`
byte-identically — that is unconditional. A RENDERING host whose binding sources cannot carry an
instant renders neither: a `Now` is unresolved by rule 6, and a `Since` slot renders its host's
unresolved surface. It MUST NOT render the raw epoch number, which reads as data rather than as an
absence.

#### 3.3.2 Scalar logic — `Binding.Expr`

`Binding.Expr` evaluates ONE scalar expression to ONE value:

```json
{"$type":"Expr","expr":{"$type":"binary","op":"mul","left":{"$type":"param","name":"unitPrice"},"right":{"$type":"param","name":"quantity"}},"params":[{"from":{"$type":"Query","name":"catalogue.unitPrice"},"name":"unitPrice"},{"from":{"$type":"State","key":"form.quantity"},"name":"quantity"}]}
```

`expr` is a `ColExpr` — the SAME algebra `Binding.Transform`'s pipeline steps carry, in the same
encoding, owned and conformance-certified by `Fuaran.Core`'s own codec (§2). This case introduces **no
operator and no expression language of its own**: `binary` (arithmetic, comparison, `and` / `or`),
`not`, `coalesce`, `case`, `cast`, `apply` (`concat`, `length`, `lower`, `substr`, `dateDiffDays`, …),
`in` (both the literal-`items` and the `param` spellings), `isNull`, `lit` and `param` are all
already the pipeline's vocabulary. An expression therefore means here exactly what it means inside a
`derive`, and there is one algebra to specify, certify and teach rather than two that drift apart.

`params` is the SAME slot `Binding.Transform` carries and follows the same rules (§3.3 above): each
entry binds a `param` name to a scalar `Binding` source (`State` / `Selection` / `Query` / `Filter` /
`Static` / `Now`), a source resolving to a JSON array is a LIST param resolved by substitution into
the `in` / `items` form, and the slot is **omitted when empty**. Its reactive edge is the params: a
write to any param's source re-evaluates the expression and re-renders every reader.

**The evaluation rule.** A host resolves each param to a `Cell`, substitutes the list params, and
evaluates `expr` in that environment. The result is one `Cell`, coerced by the slot: a text slot takes
`str`, a numeric slot takes `int` / `float`, a boolean slot takes `bool`. There is **no truthiness
rule** — a number, a string or a null is not a boolean, and a host MUST refuse rather than guess,
because the vocabulary already carries the total spellings (`isNull` for presence, `=` for a value,
`not` for negation) and every language that has guessed at this has guessed differently.

**Two refusals, both at DECODE, both because an `Expr` has no row.** A host MUST refuse:

1. **a `col` reference anywhere in `expr`** — `WRONG_TYPE`, at the path of the `expr` member. An
   `Expr` evaluates against its params alone and has no frame for a column name to read, so the
   reference can never resolve. The remedy is a different BINDING, not a different spelling, and a
   host's message SHOULD say so: `Binding.Transform` is the case that supplies the frame.
2. **a `param` the binding's own `params` list does not bind** — `WRONG_TYPE`, same path. This is
   decidable statically here where it is NOT for `Binding.Transform`, whose unbound filter params are
   PRUNED under the deliberate "unset chip ⇒ no constraint" leniency (§3.3). An `Expr` has no step to
   prune and no rows to fall back on, so an unbound reference has no value it could ever take.

Both are decode-time and unconditional: left admitted, each would decode to an expression whose
evaluation could only ever fail, once per render, on every host.

**At RESOLUTION time there are two outcomes and they are DIFFERENT.** A declared param whose source
produces no value at all — a `Filter` with nothing written and no declared `defaultValue`, an
unresolved `Query` — leaves the name UNBOUND, and evaluation is an ERROR: the expression is not
evaluated against a guessed value, because a wrong number rendered confidently is worse than a slot
that says it could not be computed. A param whose source resolves to a value that is ABSENT — the
`Binding.State` rule, where a key nothing has written yields the slot's default representation —
binds a NULL cell, and null then propagates through the expression by the algebra's own rules; the
slot renders its empty state. The distinction is not `Expr`'s to make: each source case's
already-specified resolution decides which of the two it is. A host MUST NOT collapse them, because a
form field the reader has not filled in is not an error, and an error surface on an untouched form is
a worse rendering than an empty one.

**A null result is ABSENCE, not an error.** An expression yielding `null` — for any reason, including
the paragraph above — resolves as the slot's empty state, exactly as a null cell out of a scalar
`Transform` does.

**Bounds.** `expr` is subject to `MaxExprNodes` (§21.8) — `LIMIT_EXCEEDED` at decode. So is a
`ColExpr` inside a `Transform` PIPELINE (a `derive`'s expression, a `filter`'s predicate): the same
budget, counted per expression, at the path of that step's member. This paragraph excluded the
pipeline surface until §21.8 was amended, which is what made the bound bypassable by wrapping an
expression in a Transform; see §21.8 for the amendment and for what it does to a document a host
previously accepted.

See `nodes/expr-scalar.json` (the param-free constant-fold form) and
`nodes/expr-params-state-selection.json` (params from `State` / `Selection` / `Query` / `Filter` /
`Now`, including an `in` / `param` membership test), with `reject/reject-expr-col-reference.json` and
`reject/reject-expr-unbound-param.json` for the two refusals.

#### 3.3.3 The edit buffer — `Binding.Local`, its codec and its commit target

`Binding.Local` is a controlled input's buffer: a value re-synced from `initialFrom`, held locally
while the reader types, and flushed at the boundary `flushOn` names. Three of its slots are
functions — `format` (value -> the text shown), `parse` (the text typed -> a value) and `onCommit`
(what the flush runs) — so all three encode as `"<closure>"` and none of them arrives at a decoding
host. `flushOn` and `initialFrom` ride the wire in full.

**A decoded `Local` uses the IDENTITY codec.** `format` restores to the value's own text rendition
and `parse` to reading that text back at the slot's type: a string slot takes the string verbatim, a
numeric slot takes the number the text denotes (the JSON number grammar, ASCII whitespace trimmed;
no leading `+`, no bare `.5`, no grouping separator), a boolean slot takes `true` / `false`. Text a
host cannot read back at the slot's type is a parse failure the control surfaces, exactly as an
authored `parse` returning `Error` is.

This is normative, and it is a **change of behaviour** from 0.2.x, where `format` restored to a
function returning `""` and `parse` to one that always returned an error. Those were not
conservative defaults; they were broken ones — a wire-authored debounced input rendered empty and
could never commit a keystroke. Every fixture's BYTES are unchanged; what changed is what a
conforming host does with them.

```json
{"$type":"Local","codec":{"$type":"Number","decimals":2},"commitTo":"order.unitPrice","flushOn":{"$type":"OnBlur"},"format":"<closure>","initialFrom":{"$type":"State","defaultValue":0,"key":"order.unitPrice"},"parse":"<closure>"}
```

**`codec` (optional) declares the buffer's own codec.** It is a `Format` value, and it REPLACES the
identity on both sides: `format` renders through it, `parse` inverts it.

It is **not a display formatter, and the difference is the whole of its design.** `Binding.Format`
carries a `LocaleSource` because it renders for READING — a grouping separator, a locale decimal
mark, a currency symbol. A `Local` codec carries none, because whatever it renders it must also
parse back from what the reader typed, and a buffer that writes `1,234.5` where the reader types
`1.234,5` is precisely the round-trip hole the case exists to close. So the admitted set is the
`Format` cases with a **total, locale-independent inverse**, and today that is `Number` alone:

- `{"$type":"Number"}` — the canonical number rendition (Section 5), read back by the JSON number
  grammar.
- `{"$type":"Number","decimals":d}` — sign, integer part and EXACTLY `d` fraction digits, `.` as the
  point, no grouping; rounding is half-away-from-zero on the absolute value. `-0` is not written: a
  negative that rounds to zero renders as zero.

Every other case is a **decode refusal** (`WRONG_TYPE` at the `codec` path), and each for a stated
reason rather than by omission. `Currency` prepends a locale-chosen symbol. `DateTime`'s four
`DateStyle` cases are all locale renditions with no parse, and its four `TimeStyle` cases (Phase
1810) are the same at the time-of-day half. `RelativeTime`, `Since` and `Duration`
render a phrase, not a number. `Percent` is refused for a narrower reason worth recording, since it
looks admissible: its inverse needs a x100 / /100 scale whose IEEE round-trip is not exact
(`0.42 * 100` is `42.000000000000004`), so specifying it would mean specifying a rounding to the bit
on every host — a durable specification liability bought for one formatting convenience.

The declared codec is total on the TEXT it produced (`parse` after `format` is the identity on any
text this codec wrote), not on VALUES: `Number` with `decimals: 2` renders `3.14159` as `3.14`, and
re-seeding the buffer after a commit therefore shows the rounded text. That is a display decision the
document made, and it is stated here so it is not discovered as a defect.

**`commitTo` (optional) declares where the flush WRITES.** It is a State key, and the flush writes
the parsed value to it through the same path `Action.SetState` and the write-back default use — so it
inherits their scope routing and their refusal of host-reserved keys. It is the wire-carried
alternative to the `onCommit` closure, on the `SetState` `value` / `valueFrom` model.

**`onCommit` and `commitTo` are mutually exclusive**, and carrying both is a decode refusal
(`WRONG_TYPE` at the `commitTo` path) rather than a precedence rule. The wire cannot carry the
closure — it is `"<closure>"` and nothing more — so a host honouring `onCommit` and a host honouring
`commitTo` would write to different places from identical bytes.

A `Local` that declares NEITHER, over an `initialFrom` that is not itself writable, buffers a value
and has nowhere to put it. That is the FUARAN069 inert-control condition and it warns at validate
time (see the declarative floor); it is not a decode refusal, because a tree may legitimately carry a
read-only buffer that a host closure will attach to in process.

**A host-authored closure still wins.** `codec` and `commitTo` are what a DECODING host uses; a tree
built in process keeps whatever functions its author supplied, which is the Phase 426 posture applied
to the buffer.

See `nodes/form-local-declared.json` (codec + commitTo, no closure) beside the byte-unchanged
`nodes/form-local-debounce.json` and `nodes/form-local-1.json` (the closure-authored shape), with
`reject/reject-local-codec-no-inverse.json` and `reject/reject-local-oncommit-and-committo.json` for
the two refusals.

### 3.4 `TreeOp` discriminators (top-level `$type`)

For `decodeOp`, the document's own `$type` is the op kind: `EditNode`, `UpdateProp`, `ReplaceBinding`, `UpdateStyle`, `PatchStyle`, `UpdateState`, `UpdateAccessibility`, `UpdateTooltip`, `InsertChild`, `RemoveNode`, `MoveNode`, `ReorderChildren`, `ReplaceRoot`, `Batch`. See `ops/*.json` for each shape. `ReplaceRoot` carries `"node": <Node>` – the whole new tree; it is the only op that legally changes the root node id (a whole-app swap, vs. a `Batch` of remove/insert). `Batch` carries `"ops": [ <TreeOp>, … ]` (recursive).


**Membership and order are separate ops (0.4.0).** `InsertChild` and `MoveNode` change which children
a parent has, and **both append**; `ReorderChildren` states the order by naming ids. Placing a node
anywhere but last is `Batch [InsertChild …, ReorderChildren …]`.

```jsonc
{"$type":"InsertChild","child":{…},"parentId":"grid"}   // appends
{"$type":"MoveNode","newParentId":"grid","target":"card"} // appends under the new parent
```

These two ops previously carried an integer `position` / `newPosition`. **The rule that removed it:
where a collection's members have identity, they are addressed by it.** Every node has an id, every
other op addresses by one, and `ReorderChildren` already stated order that way — so the ordinal was
the one place the structural surface departed from the tree's own identity model. It also named
something the tree does not store: children are a list, so order is structural and no index exists in
the state. An index is therefore a projection over that list, meaningful only against one snapshot of
it and silently wrong after any preceding or concurrent edit, where a wrong id fails loudly.

**This does not apply to contained data.** `Columns[i]`, `Fields[i]`, `TabHeaders[i]`, `YFields[i]`
and the like stay positional: those are bounded payload collections inside one node, not tree
structure, and their items have no identity to address. An ordinal is legitimate exactly where
identity is absent.

**The field is GONE, not deprecated.** A conformant decoder MUST REFUSE `position` on `InsertChild`
and `newPosition` on `MoveNode`, naming the field: `WRONG_TYPE` at `$.position` / `$.newPosition`.
The refusal is BY NAME and is the enumerated-near-miss narrowing of §2 rule 2 — a genuinely unknown
key is still tolerated, because a slot a future profile may add must stay addable. See
`reject/reject-op-insertchild-retired-position.json` and
`reject/reject-op-movenode-retired-newposition.json`.

There was a **migration window**, and how it closed is worth stating because it is not the obvious
thing. While it stood, a decoder accepted and ignored the field so a stored v1 emission still applied
— as an append — and the hosts could adopt independently. But *silence was the whole mechanism*:
these decoders read named fields and ignore the rest, so **not reading it** was the tolerance. There
was never a read to delete, and a host that merely stopped mentioning the field would have gone on
accepting it forever, indistinguishably from one that had never adopted. Closing the window is
therefore an act of ADDING a refusal, not removing an acceptance.

That asymmetry is the reason the window was gated on evidence rather than on a date, and the reason
the refusal must name the field rather than fall through to a generic unknown-key error. An ordinal
that is ignored does not fail — the op decodes, applies, and puts the node somewhere other than where
the author asked. A wrong id fails loudly; a stale index succeeds quietly. Refusing by name is what
converts the second into the first.

#### `UpdateProp` writes through the decoder's field rules (Phase 1925)

`UpdateProp` is the second way a value enters a tree's field, and it is held to **exactly the rules the
first way is**. Applied, the op's `value` is read by the field's own decode rule, not by a parallel
coercion, and the applied tree is one a decode could have produced:

- **The slot rule (§7.1).** A typed integer field admits a finite integral number inside the signed
  32-bit range and nothing else. `2.5` at `Level` is REFUSED (`KindMismatch`), never truncated to `2`;
  `3.0` is the integer `3`, exactly as a decode reads it; a number outside the 32-bit range is refused,
  never wrapped or narrowed.
- **The field's bound (§21).** A value the slot can hold but a §21 bound refuses is refused with the
  shared `LimitExceeded` code: `Rows` past `MaxSkeletonRows` (§21.9). **The slot rule decides first**,
  as it does at decode, so `Rows` at `10^15` is a `KindMismatch` and never a limit breach.
- **Omission at a declared default (§3.6).** A field set to its declared default is stored AS the
  default, so the applied tree encodes with the member absent: `UpdateProp Tone "Default"` and a tree
  that never set the tone are byte-identical. A host that stores the token it was handed emits
  `"tone":"Default"`, bytes no decode produces, and `encode(apply(op))` stops being a canonical fixed point.

The vectors are `apply/update-prop-apply.json` (the `updatePropApply` family, self-enumerated in
`apply/manifest.json`).

#### `PatchStyle` – the field-level style edit (Phase 2291)

`UpdateStyle` writes the WHOLE `SemanticStyle` record: under the §3.6 omitted-when-default rule an
absent member means *the default*, so even the one-member payload `{"style":{"tone":"Brand"}}` resets
the node's other five style fields. Applied, that record replaces the target's style, and a record
equal to the default is stored as the ABSENT slot (§3.1), so the target encodes with no `style` member,
never `"style":{}` (Phase 2313; `apply/style-normalise-apply.json`). `PatchStyle` is the edit of SOME fields:

```jsonc
{"$type":"PatchStyle","style":{"tone":"Success","voice":"Display"},"target":"metric-1"}
```

**Members, in the pinned order:** `$type`, `style`, `target` – the `UpdateStyle` shape exactly. The
`style` object is a **`StyleDelta`**: the same six members as `SemanticStyle`, with the same closed
token sets (§3.5; `direction`'s lower-case tokens included), emitted in the same alphabetical order –
`direction`, `emphasis`, `role`, `tone`, `voice`, `weight` – and each OPTIONAL.

**What absence means is the one difference, and it is normative.** In a `StyleDelta` an absent member
means *leave this field as it is*; a present member SETS the field, **a default token included**. So
`{"tone":"Default"}` is a real edit – it sets the tone back to `Default` whatever it was – and an
encoder MUST emit every member the delta sets, never omitting one because its value is the field's
default (§3.6's rule does not apply inside a delta). See
`ops/op-patchstyle (phase 2291 tone=default is an edit, not an omission).json`.

**A delta naming no field is not an edit.** A conformant decoder MUST REFUSE `"style":{}`:
`WRONG_TYPE` at `$.style`, the `reject-fieldrule-empty` precedent (a record that declares nothing).
The schema states the same rule as `minProperties: 1`. A token outside a member's closed set is
`UNKNOWN_DU_CASE` at `$.style.<member>`; a non-string token is `WRONG_TYPE` there. See
`reject/reject-op-patchstyle-*.json`.

**Apply semantics.** The patch is applied over the target's CURRENT style – an absent `style` slot
is the default record – setting exactly the fields the delta names and carrying every other field
through. A result equal to the default record is stored as the absent slot, exactly as `UpdateStyle`
normalises. An unknown `target` is `NodeNotFound`.

**Which op a producer emits.** A tree diff that observes a style change emits `PatchStyle` naming the
fields that moved, and the whole-record `UpdateStyle` only when every field moved. The two are
different claims about the edit, and the difference is what a concurrency footprint reads: two
`PatchStyle`s naming different fields of one node are independent edits, where two `UpdateStyle`s on
one node always overlap. `UpdateStyle` remains the op for an author who means to REPLACE a style.

#### `UpdateAccessibility` and `UpdateTooltip` – the trait edits (Phase 2527)

A node's envelope carries two traits beside `state` and `style` (§3.1). Each has an op, with the shape of
`UpdateStyle`: the op addresses a node and replaces the slot.

```jsonc
{"$type":"UpdateAccessibility","accessibility":{"describedBy":"help-1","role":"status"},"target":"metric-1"}
{"$type":"UpdateTooltip","target":"metric-1","tooltip":"Updated nightly."}
{"$type":"UpdateTooltip","target":"metric-1"}                     // clears the tooltip
```

**Members, in the pinned order:** `$type`, `accessibility`, `target`, and `$type`, `target`, `tooltip`. Each
payload is the node envelope's own slot and decodes through that slot's decoder, near-miss refusals included:
`accessibility` is an `Accessibility` record (§3.1) and `tooltip` a `TextSource`, whose literal form is the bare
string. `accessibility` is REQUIRED; `tooltip` is OPTIONAL, and it is the one optional member of any op. See
`ops/op-updateaccessibility*.json`, `ops/op-updatetooltip*.json` and `reject/reject-op-update{accessibility,tooltip}-*.json`.

**Apply semantics.** `UpdateAccessibility` writes the WHOLE record: a member the payload leaves absent is cleared.
A record setting no member (`"accessibility":{}`) is stored as the ABSENT slot, so the target encodes with no
`accessibility` member; that is how the trait is removed, and it mirrors `UpdateStyle` over a default record.
`UpdateTooltip` sets the slot to its payload, and an absent `tooltip` member clears it. An unknown `target` is
`NodeNotFound` on both. Neither op writes any other slot.

**Which op a producer emits.** A tree diff that observes a trait change on a matched node emits the trait's op, the
accessibility op first, after any `EditNode`, field edit, state or style edit of that node. An absent accessibility
and an empty record are the same trait, so a diff between them emits nothing. See `diff/goldens.json`.

#### `UpdateProp.path` grammar – nested addressing (Phase 364)

`UpdateProp` carries `"path"` as a plain JSON string at codec level – the codec does **not** validate
the grammar (any string decodes; grammar violations surface at **apply** time as structured
`ApplyError`s, never at decode time). The grammar every conformant *apply engine* implements:

```
path     := segment ( "." segment )*
segment  := field ( "[" index "]" )?
field    := [A-Za-z_][A-Za-z0-9_]*        ; a spec-record field name (PascalCase, the §4b vocabulary)
index    := "0" | [1-9][0-9]*             ; 0-based decimal, no sign, no leading zeros
```

Semantics: segments resolve left-to-right against the target node's spec record through **per-kind
typed traversal** (no reflection – each kind's dispatch table declares its nested legs). `field[i]`
indexes a list-typed field; an indexed segment may itself be the leaf when the list's elements are
scalars (`YFields[1]` sets the second y-field string). The applied value gets the same type-checking
a top-level path gets.

**List addressing is positional-only (`[i]`) – decided.** The sub-node lists this grammar exists for
(`Columns`, `TabHeaders`, `Fields`, `YFields`) carry no element identity, and the only
identity-bearing lists (`Children`-like lists of `Node`) are already addressable directly: a child
node is targeted by its own `NodeId` via any node-targeted op, so id-keyed list addressing would add
no reach. An id-keyed form (e.g. `Children[#some-id]`) is **reserved syntax** – a `#` in an index
position is `PathInvalid` today and MUST NOT be given another meaning by a host.

**The v1 nested surface** (typed-traversal legs; everything else that is grammatically valid but
untraversable surfaces `PathNotSupportedYet` with the kind's supported paths in the hint):

| Kind | Nested path | Leaf type (value shape) |
|---|---|---|
| `DataGrid` | `Columns[i].Label` | string |
| `DataGrid` | `Columns[i].Field` | string – Phase 425, the row property projected to the cell; optional, sibling of the `value` closure (closure wins when both present) |
| `DataGrid` | `RowKeyField` | string – Phase 425, the row property for stable row identity; optional, sibling of the `rowKey` closure |
| `DataGrid` | `Columns[i].Format` | `CellFormat` (`$type` object) |
| `DataGrid` | `Columns[i].Width` | `ColumnWidth` (`$type` object) |
| `Chart` | `YFields[i]` | string (indexed scalar leaf) |
| `Tabs` | `TabHeaders[i].Label` | `TextSource` (`$type` object) |
| `Tabs` | `TabHeaders[i].Disabled` | `Binding<bool>` (`$type` object; installs `Some`) |
| `Tabs` | `TabHeaders[i].Icon` | `IconSource` (raw string; installs `Some`) |
| `Form` | `Fields[i].Label` | `TextSource` (`$type` object) |
| `Form` | `Fields[i].Required` | bool |
| `Form` | `Fields[i].Help` | `TextSource` (`$type` object; installs `Some`) |

Closure-bearing sub-fields (`Columns[i].Value`, `Columns[i].Kind`, `Fields[i].Kind`, …) are not
addressable – same posture as every closure slot (§4). `Children`-list edits stay with the
structural ops (`InsertChild` / `RemoveNode` / `MoveNode` / `ReorderChildren`); `Children[i]…` paths
are deliberately not traversed.

**Apply-time error mapping** (codes per `ERROR_CODES.md`; every hint enumerates the alternatives at
the failing segment so an AI consumer recovers in one turn):

| Failure | Code | Hint carries |
|---|---|---|
| malformed syntax (empty segment, bad index literal, missing `]`, reserved `#`) | `PathInvalid` | the grammar + the kind's nested-path patterns |
| list segment without an index (`Columns.Label`) | `PathInvalid` | the indexed form (`Columns[i].…`) + valid index range |
| unknown root / leaf field at any segment | `FieldNotFound` | the available fields / sub-paths **at that segment** |
| index outside `0 ≤ i < list.Length` | `PositionOutOfRange` | the valid index range |
| grammatically valid but no typed-traversal leg | `PathNotSupportedYet` | the kind's supported top-level fields + nested patterns |
| value doesn't coerce to the leaf's type | `KindMismatch` | the expected-type detail |

**Codec round-trip note.** This grammar changes no wire shape (the `path` was always a string), so
the profile stays `core@1.0` (§15). The op's `value` payload is a **structured JSON position**
(rule 12): an object-valued `UpdateProp` value (a `$type` object such as a `CellFormat`) decodes
structurally, *applies* correctly, and re-encodes **byte-identically** – object-valued nested ops
round-trip like every other fixture. (Historical note: pre-`PropValue` the F# encoder collapsed
object values to `"<opaque>"` on re-encode; that defect is closed, and object-valued round-trip
fixtures now pin the faithful behaviour.)

### 3.5 Bare-string enums

These DUs encode as a **bare JSON string** (not a `$type` object), matching the renderer's emission.
Each is a **closed** vocabulary: the list below is exhaustive, and an unrecognised string is
`UNKNOWN_DU_CASE` at that path (e.g. `tone: "Magenta"`).

> **This list is generated** from [`idl.json`](idl.json) (§13) and must not be hand-edited — see
> [§12.2](#122-generated-tables-in-this-document).

<!-- fuaran:spec-enums -->
- `BadgeVariant`: `"Neutral"` / `"Brand"` / `"Success"` / `"Warning"` / `"Critical"` / `"Info"`
- `BoxRole`: `"Dashboard"` / `"Card"` / `"Group"` / `"Separator"`
- `ButtonVariant`: `"Primary"` / `"Secondary"` / `"Tertiary"` / `"Destructive"`
- `CaptureSource`: `"Camera"` / `"Microphone"`
- `ChannelDirection`: `"OutOnly"` / `"TwoWay"`
- `ChartDataLabels`: `"Off"` / `"Ends"`
- `ChartKind`: `"Line"` / `"Bar"` / `"Area"` / `"Pie"` / `"Scatter"` / `"Heatmap"`
- `ChartLegendPosition`: `"Top"` / `"Right"` / `"Bottom"` / `"None"`
- `ChartXScale`: `"Category"` / `"Temporal"`
- `CompareOp`: `"eq"` / `"neq"` / `"lt"` / `"lte"` / `"gt"` / `"gte"`
- `DateStyle` (inside `Format.DateTime.dateStyle` — OPTIONAL since Phase 1810, so that `timeStyle` can stand alone; the case was `Format.Date` until Phase 1811, and `DateStyle` itself did NOT move — it still styles only the date part): `"Short"` / `"Medium"` / `"Long"` / `"Full"`
- `DateTimeVariant`: `"Date"` / `"Time"` / `"DateTime"`
- `DeterminismSource`: `"Deterministic"` / `"Clock"` / `"Random"` / `"Network"`
- `DurationStyle`: `"Compact"` / `"Clock"` / `"Long"`
- `DurationUnit`: `"Seconds"` / `"Minutes"` / `"Hours"`
- `EmbedPermission`: `"AllowScripts"` / `"AllowSameOrigin"` / `"AllowForms"` / `"AllowFullscreen"`
- `Emphasis`: `"Quiet"` / `"Normal"` / `"Loud"`
- `FileReadEncoding` (inside `Action.ReadFileBody.encoding`): `"Text"` / `"Base64"` / `"DataUrl"`
- `FontVoice`: `"Default"` / `"Display"` / `"Structural"`
- `HashStrictness` (inside `Custom.contentHash.strictness`): `"StrictReplay"` / `"AdvisoryWarning"` / `"Enforced"`
- `HeadingVariant`: `"Standard"` / `"Eyebrow"` / `"Caption"` / `"Lead"`
- `HostEffect`: `"Pure"` / `"ReadsHost"` / `"WritesHost"`
- `IconSize`: `"Small"` / `"Medium"` / `"Large"`
- `ImageAspect`: `"Natural"` / `"Square"` / `"FourThree"` / `"ThreeTwo"` / `"SixteenNine"`
- `ImageFit`: `"Natural"` / `"Cover"` / `"Contain"`
- `ImageLoading`: `"Eager"` / `"Lazy"`
- `ImageVariant`: `"Default"` / `"Avatar"` / `"Rounded"`
- `LinkProtection`: `"email"`
- `LiveRegionKind`: `"polite"` / `"assertive"` / `"off"`
- `MathDisplay`: `"Inline"` / `"Block"`
- `ModalityKind`: `"Modal"` / `"Popover"`
- `Motion` (a closed vocabulary that never reaches the wire — `Node.motion` is host-only, §9): `"None"` / `"PulseDuringLoad"` / `"FadeInOnMount"` / `"SlideInFromBelow"` / `"ShakeOnError"` / `"RotateOnRefresh"` / `"SlideInFromRight"` / `"ExpandCollapse"` / `"CrossFade"` / `"SlideBetween"`
- `NavigateTarget`: `"Self"` / `"Blank"`
- `Orientation`: `"Vertical"` / `"Horizontal"`
- `RelativeTimeUnit` (inside `Format.RelativeTime.unit` and the optional `Format.Since.unit`): `"Second"` / `"Minute"` / `"Hour"` / `"Day"` / `"Week"` / `"Month"` / `"Year"`
- `ScrollOrientation`: `"Vertical"` / `"Horizontal"` / `"Both"`
- `SortDirection`: `"asc"` / `"desc"`
- `StyleRole`: `"None"` / `"Eyebrow"` / `"Data"` / `"Lede"` / `"Caption"`
- `StyleWeight`: `"Compact"` / `"Standard"` / `"Spacious"`
- `TextAnchor`: `"Start"` / `"Middle"` / `"End"`
- `TextDirection`: `"auto"` / `"ltr"` / `"rtl"`
- `TextFormat`: `"email"` / `"url"` / `"tel"`
- `TimeGrain` (inside `Binding.Now.grain`, §3.3.1 — a strict SUBSET of `RelativeTimeUnit`, because a calendar instant has no truncation to a week, a month or a year that every host agrees on): `"Second"` / `"Minute"` / `"Hour"` / `"Day"`
- `TimeStyle` (inside `Format.DateTime.timeStyle` (Phase 1810) — alone, a time of day; with `dateStyle`, a date-time): `"Short"` / `"Medium"` / `"Long"` / `"Full"`
- `ToneVariant`: `"Default"` / `"Subdued"` / `"Brand"` / `"Success"` / `"Warning"` / `"Critical"` / `"Info"`
- `TrackKind`: `"Subtitles"` / `"Captions"` / `"Descriptions"` / `"Chapters"`
- `TrendPolarity`: `"HigherIsBetter"` / `"LowerIsBetter"`
<!-- /fuaran:spec-enums -->

One bare-string slot is deliberately **absent** from that list, because it is not a closed
vocabulary and the IDL does not model it as one: **`AriaRole`** encodes the raw ARIA string
(`"button"`, `"link"`, `"dialog"`, …; `AriaRole.Custom raw` emits `raw`), so no enumeration of it
could be exhaustive and none is attempted here.

### 3.6 Stylistic fields – omitted-when-default + lenient-ingest (Phase 460)

The stylistic slots on the spec decoders – `format` (`CellFormat`), `tone` (`ToneVariant`),
`weight` (`StyleWeight`), `emphasis` (`Emphasis`), and `width` (`ColumnWidth`) – are
**omitted-when-default on the decode boundary**: an absent field restores its identity default,
exactly as `role`/`voice` do inside `SemanticStyle` (Phase 147). This is the required-vs-omittable
seam of the Phase 426/430 declarative-floor doctrine, applied to *style* instead of behaviour: an
emission carrying only the semantic fields (`label`, `value`, `kind`) is a complete, valid tree.

**The declared-default rule (Phase 2300, rule 1; the operator ruling of 2026-10-01 recorded under
Phase 1963).** The canonical form is a rule the generator and the reference encoder apply to every row
of the vocabulary, never a per-kind list of exceptions, and it is stated once, here: **a field with a
declared default is ABSENT from the canonical form when it holds that default, on every kind, record,
union case and op; a present explicit default decodes to the same value and re-encodes without the
member.** The declaration is the field's `omitDefault` class in [`idl.json`](idl.json) (§13), the
table below is rendered from it, and every host's generated encoder and decoder apply it without a
hand site. Fifteen fields that were `required` until Phase 2300 now declare their default — the Phase
1963 list: `Flex.wrap`, `Link.download`, `List.ordered`, `CodeBlock.lineNumbers`,
`CodeBlock.highlightLines`, `FormField.required`, `FileUpload.multiple` (`false` / `[]`),
`CodeBlock.copyable` and `Modal.dismissable` (`true`), `Heading.variant` (`Standard`), `Image.variant`
(`Default`), `Badge.variant` (`Neutral`), `Button.variant` (`Secondary`), `SegmentedChoice.orientation`
(`Horizontal`) and `Stepper.activeStep` (`Static{value=0}`). **The declared default is the authoring
default** — the value the reference host's `Defaults` record carries — so a default-authored node and
an absent member mean the same thing, and the lenient half of the rule (an explicit default decodes to
that same value) repairs nothing a reader could observe. That is also why the two booleans that omit
when TRUE do: a code block is copyable unless it says otherwise and an overlay is dismissable unless it
says otherwise (`Toast.dismissable` had the same polarity since 0.2.0; `Tokens.allowFreeText` omits at
`true` for the same reason), and flipping either would re-read every stored document that omits the
key. A variant's declared default is likewise its authoring default and not its corpus frequency: how
often a case appears in the corpus is a prior, not a default. A kind that deviates from the rule does so
through a declared exception the table names with its reason; an undeclared deviation is a defect of
the generator, not a property of the kind. Two further canonical-form rules — absent when meaningless
(Phase 1964) and one name, one shape, one polarity per concept (Phase 1965) — want per-field
declarations the IDL's field model carries but the code generator cannot yet emit for every target (a presence condition; an alias list).
They are Phase 2340, which was announced for the 0.105.0 cut and moved out of it (§15.7); this section states rule 1 alone until then.

**Identity-default table** (absent ⇒ this value; a present explicit-default value keeps decoding,
read-compat):

> **This table is generated** from [`idl.json`](idl.json) (§13) and must not be hand-edited — see
> [§12.2](#122-generated-tables-in-this-document). It is the **exhaustive** set of omitted-when-default
> fields across every kind, record, union case and op: a field with an identity default that is not
> listed here does not exist.

<!-- fuaran:spec-omit-defaults -->
| Field | Type | Identity default | Sites | Notes |
|---|---|---|---|---|
| `acceptPaste` | `bool` | `false` | `FileUploadSpec` |  |
| `activeIndex` | `Binding<int>` | `Static{value=0}` | `TabsSpec` |  |
| `activeStep` | `Binding<int>` | `Static{value=0}` | `StepperSpec` |  |
| `aliases` | `AffordanceAlias[]` | `[]` | `Affordance` |  |
| `allowFreeText` | `bool` | `false` | `FormFieldKind.Combobox` |  |
| `allowFreeText` | `bool` | `true` | `FormFieldKind.Tokens` |  |
| `allowHalf` | `bool` | `false` | `FormFieldKind.Rating` |  |
| `aspectRatio` | `ImageAspect` | `Natural` | `EmbedSpec`, `ImageSpec` |  |
| `autoplay` | `bool` | `false` | `MediaKind.Video` |  |
| `breakBefore` | `bool` | `false` | `BoxSpec` |  |
| `children` | `TreeItem[]` | `[]` | `TreeItem` |  |
| `citations` | `MarkdownCitation[]` | `[]` | `MarkdownSpec` |  |
| `citations` | `TableCitation[]` | `[]` | `StaticRows` |  |
| `clearable` | `bool` | `false` | `Affordance` |  |
| `comparisons` | `MetricComparison[]` | `[]` | `MetricSpec` |  |
| `controls` | `bool` | `true` | `MediaSpec` | Omit-when-TRUE. A media element without a transport cannot be paused, seeked or muted, so the accessible setting is what a document gets for free and taking it away is what costs a key. |
| `copyable` | `bool` | `true` | `CodeBlockSpec` | Omit-when-TRUE: a code block is copyable unless said otherwise (the authoring default, `Defaults.codeBlock`); §3.6 rule 1 declares the default as the authoring default, which is what gives this field its polarity. |
| `default` | `ToneVariant` | `Default` | `CellKindErased.TonedPill` | The tone for a value the `map` does not mention. |
| `default` | `bool` | `false` | `TrackEntry` |  |
| `direction` | `TextDirection` | `auto` | `SemanticStyle` |  |
| `dismissable` | `bool` | `false` | `CalloutSpec` |  |
| `dismissable` | `bool` | `true` | `ModalSpec`, `ToastSpec` | Omit-when-TRUE: an overlay is dismissable unless said otherwise — `Toast` (0.2.0) and, since Phase 2300, `Modal` (every corpus modal carried `true`). The polarity is the FIELD's, not the type's: `Callout.dismissable` is the same name and the same type omitted at FALSE; §3.6 rule 1 names the overlay pair as a declared exception to the boolean `false` default. |
| `download` | `bool` | `false` | `LinkSpec` |  |
| `dropTarget` | `bool` | `false` | `FileUploadSpec` |  |
| `editable` | `bool` | `false` | `DataGridSpec` |  |
| `effect` | `EffectClass` | `{determinism=Deterministic, hostEffect=Pure}` | `FragmentDeclSpec` |  |
| `emphasis` | `Emphasis` | `Normal` | `MetricSpec`, `SemanticStyle` |  |
| `emphasis` | `bool` | `false` | `FactSpec`, `LabelValueRowSpec` | The behavioural bool, not the `Emphasis` style DU — a different field that shares a name. |
| `expandable` | `bool` | `false` | `ImageSpec` |  |
| `exportable` | `bool` | `false` | `DataGridSpec` |  |
| `fit` | `ImageFit` | `Natural` | `ImageSpec` |  |
| `format` | `CellFormat` | `None` | `ColumnErased`, `LabelValueRowSpec`, `MetricComparison`, `MetricSpec` |  |
| `groups` | `SelectOptionGroup[]` | `[]` | `SelectSpec` |  |
| `highlightLines` | `int[]` | `[]` | `CodeBlockSpec` |  |
| `holes` | `HoleDecl[]` | `[]` | `FragmentDeclSpec` |  |
| `indeterminate` | `bool` | `false` | `ProgressSpec` |  |
| `keepRowsTogether` | `bool` | `false` | `DataGridSpec` |  |
| `keepTogether` | `bool` | `false` | `BoxSpec` |  |
| `lineNumbers` | `bool` | `false` | `CodeBlockSpec` |  |
| `loading` | `ImageLoading` | `Eager` | `ImageSpec` |  |
| `loop` | `bool` | `false` | `MediaSpec` |  |
| `modality` | `ModalityKind` | `Modal` | `ModalSpec` |  |
| `multiple` | `bool` | `false` | `FileUploadSpec`, `SelectSpec` |  |
| `neverControllable` | `bool` | `false` | `Affordance` |  |
| `ordered` | `bool` | `false` | `ListSpec` |  |
| `orientation` | `Orientation` | `Horizontal` | `FormFieldKind.SegmentedChoice`, `TabsSpec` | `TabsSpec` and, since Phase 2300, `FormFieldKind.SegmentedChoice` — whose decoder restored `Horizontal` on absence since Phase 460 while the encoder still emitted it; rule 1 declares the default, so the encoder now omits it too. `Flex.direction` is NOT in this table: a flex axis has no identity (a corpus prior is not a default). |
| `patterns` | `string[]` | `[]` | `Affordance` |  |
| `permissions` | `EmbedPermission[]` | `[]` | `EmbedSpec` |  |
| `polarity` | `TrendPolarity` | `HigherIsBetter` | `MetricComparison` |  |
| `readPatterns` | `string[]` | `[]` | `Affordance` |  |
| `reorderable` | `bool` | `false` | `DataGridSpec` |  |
| `repeatHeader` | `bool` | `false` | `DataGridSpec` |  |
| `required` | `bool` | `false` | `FormField` |  |
| `role` | `StyleRole` | `None` | `SemanticStyle` |  |
| `size` | `IconSize` | `Medium` | `IconSpec` |  |
| `srcSet` | `SrcSetEntry[]` | `[]` | `ImageSpec` |  |
| `stacked` | `bool` | `false` | `ChartSpec` |  |
| `target` | `NavigateTarget` | `Self` | `Action.Navigate` |  |
| `tone` | `ToneVariant` | `Default` | `CalloutSpec`, `FactSpec`, `IconSpec`, `MetricSpec`, `ProgressSpec`, `SemanticStyle`, `ToastSpec` |  |
| `tracks` | `TrackEntry[]` | `[]` | `MediaSpec` |  |
| `trendPolarity` | `TrendPolarity` | `HigherIsBetter` | `MetricSpec` |  |
| `variant` | `ImageVariant` | `Default` | `ImageSpec` |  |
| `variant` | `BadgeVariant` | `Neutral` | `BadgeSpec` | The authoring default (`Defaults.badge`), declared under §3.6 rule 1: a default-authored badge and an absent `variant` mean the same thing. Corpus frequency is a prior, not a default. |
| `variant` | `ButtonVariant` | `Secondary` | `ButtonSpec` | The authoring default (`Defaults.button`), declared under §3.6 rule 1 for the same reason as `Badge.variant`. |
| `variant` | `HeadingVariant` | `Standard` | `HeadingSpec` |  |
| `voice` | `FontVoice` | `Default` | `SemanticStyle` |  |
| `weight` | `StyleWeight` | `Standard` | `MetricSpec`, `SemanticStyle` |  |
| `width` | `ColumnWidth` | `Auto` | `ColumnErased` |  |
| `wrap` | `bool` | `false` | `BoxLayout.Flex` |  |
<!-- /fuaran:spec-omit-defaults -->

**`CellFormat.DateTime` ruling (Phase 1810 — the open question carried from requirement
`adaptive-card-borrowings`'s elicitation; the case was `CellFormat.Date` until Phase 1811, and the
ruling is unchanged by the rename).** When `Binding.Format`'s `Date` (now `DateTime`) gained the
`dateStyle` / `timeStyle` pair, the question was whether the grid cell's `CellFormat.Date` should take
the same pair or keep its `format`. **It keeps `format`, a pattern string, and gains no `timeStyle`.**
The two cases already differ in kind — the binding's case names a locale-database RENDITION by
breadth, the cell's names a host-formatter PATTERN (`"yyyy-MM-dd"`, `"HH:mm"`, `"dd MMM yyyy HH:mm"`)
— and a pattern string already expresses a time of day, so a style pair beside it would be two ways
to say one thing on one case, which is the confusion the charter's variant-vs-kind rule refuses. A
time in a grid cell is `{"$type":"DateTime","format":"HH:mm"}`; a date-time is a pattern carrying both.
The distinction the two vocabularies were built on (`code` vs `isoCode`, `format` vs `dateStyle`)
therefore stands, and this paragraph is where a later reader finds that it was decided rather than
overlooked.

**A figure's `locale` (Phase 2490).** `CellFormat`'s three figure cases – `Number`, `Currency` and
`Percent` – carry an **optional** `locale` (a `LocaleSource`, the member `Binding.Format` carries):
`{"$type":"Currency","code":"GBP","locale":{"$type":"Explicit","tag":"en-GB"}}`. **Absent**, the figure
is the locale-free projection the `formatting` family pins (§ "formatting" below), byte for byte on
every host, so no existing document, fixture or golden moves. **Present**, the figure renders through
the SAME locale formatter a `Binding.Format` slot renders through for the matching `Format` case
(`Number(decimals)`, `Currency(code, decimals)` as `isoCode`, `Percent(decimals)`) under the resolved tag –
`Explicit` names it, `Ambient` reads the host's ambient locale exactly as `Binding.Format` does – and
it takes that route's cross-host caveat and no new one: the browser's `Intl` is the visual source of
truth, the reference host's server pipeline is its documented `System.Globalization` fallback, and
each script host renders through its own `Format` implementation (a host with no locale database
renders its declared locale-free fallback). Its text is therefore **not** byte-compared across hosts,
as no locale-database rendition is. An exact decimal cell keeps its digits up to that formatter, which
takes a double on every pipeline: the canonical text converts once, at that boundary. The other cases
take no `locale`: `SignificantDigits` has no `Format` twin to route to, `Duration` is locale-independent
by design, and `DateTime` / `RelativeTime` are not figures.

**A figure's `decimals` (Phase 2499).** Every figure case carries an **optional** `decimals`:
`Number` and `Percent` always did, and `Currency` gains it on both vocabularies, `CellFormat.Currency`
(`{"$type":"Currency","code":"GBP","decimals":0,"locale":{"$type":"Explicit","tag":"en-GB"}}`) and
`Format.Currency` (`{"$type":"Currency","decimals":0,"isoCode":"GBP"}`), so a currency figure can be
whole pounds (`£412,380`). **Absent**, every host and every path renders exactly as before: two places
on the locale-free projection, and the currency's own digits (on the reference host's fallback, the
locale's) through a locale formatter. **Present without a locale**, it is the fixed digit count of the
locale-free projection, `code + " " + x.toFixed(d)`, as `Number` and `Percent` already are (the
`formatting` family pins it); an exact decimal keeps its exactness there, rounding half up at the
declared digit from its own digits. **Present with a locale** (or on `Format.Currency`), the formatter
receives it as both its minimum and maximum fraction digits, overriding the currency's and the
locale's defaults, exactly as a present `decimals` on `Number` and `Percent` does on every host whose
locale route renders them.

**Where a located figure renders.** A `Metric` / `LabelValueRow` value, a `Metric` trend and each
`MetricComparison` render it on every tier that renders the figure. A **grid column**'s figure is a
CELL, so it renders wherever the host renders bound cells: the reference host's server tier serves a
bound grid as its hydration placeholder (§3.2's `DataGrid` fallback) and the client grid formats each
cell through the browser's locale formatter; a host whose server tier renders bound cells renders
them through its own locale formatter, and hydration replaces that text with the browser's exactly as
it replaces a `Binding.Format` text slot's. A `staticRows` table's cells are authored text and are
never formatted.

`CellFormat`'s own per-case payloads (`Currency.code`, `DateTime.format`, `SignificantDigits.digits`)
stay **required** – only the parent *field* is omittable, never a DU payload. Note the table carries
`emphasis` **twice**, at two different types: the `Emphasis` style DU (`MetricSpec`, `SemanticStyle`)
and a behavioural **bool** on `FactSpec` / `LabelValueRowSpec`. Both are omitted-when-default; they are
different fields that share a name, which is why the generated table keys on the field *and* its
default rather than on the name alone.

> **Scope note (symmetric omit-when-default).** The seam is symmetric on both boundaries: a
> conformant **decoder** restores the identity default when the field is absent, and a conformant
> **encoder** omits the field at its identity default – a default-styled tree round-trips minimal,
> and the corpus fixtures pin the omitted form as the canonical bytes. Input carrying an explicit
> identity default still decodes (read-compat) but re-encodes to the omitted form, so it is a
> lenient-accept normalisation case (§16), never a round-trip fixture. `SchemaGen` marks these
> fields optional.

**Lenient-ingest aliases (decode-only; never encoded).** A curated set of common synonyms decode to
the canonical case (a re-encode always normalises back to the canonical name, and `SchemaGen` stays
strict-canonical – aliases never appear in the schema or the conformance corpus):

| DU | Alias in | Canonical |
|---|---|---|
| `ToneVariant` | `Positive` | `Success` |
| `ToneVariant` | `Danger`, `Negative` | `Critical` |
| `ToneVariant` | `Neutral` | `Default` |
| `Emphasis` | `Strong`, `Bold` | `Loud` |
| `Emphasis` | `Subtle`, `Muted` | `Quiet` |

`StyleWeight` is **deliberately not aliased**: `Bold`/`Heavy` is font-weight intent, but the language's
`Compact | Standard | Spacious` means layout **density** – any mapping would silently misread the
author. With `weight` omitted-when-default and the vocabulary documented, a model that doesn't know
the cases simply omits the field (the correct outcome); an unknown case still fails loudly with the
`UNKNOWN_DU_CASE` expected-case list.

**2026-07-17 additions** (same law; observed authoring data from the Kimi/GPT smokes):

| DU | Alias in | Canonical |
|---|---|---|
| `HeadingVariant` | `Default` | `Standard` |
| `BadgeVariant` | `Default` | `Neutral` |
| `BadgeVariant` | `Danger` | `Critical` |
| `ButtonVariant` | `Danger` | `Destructive` |
| `Orientation` | `Row`, `row` | `Horizontal` |
| `Orientation` | `Column`, `column` | `Vertical` |

`HeadingVariant`'s other observed guesses (`Title`, `Page`, `Section`) stay rejects – their mapping
is ambiguous (`Standard`? `Lead`?), so an alias would guess the author's intent.

**Lenient-ingest FIELD-NAME aliases (decode-only; 2026-07-17).** The same law extended from enum
values to field names, driven by observed authoring data (a model emitting `Navigate` wrote the
destination under `href` – the dominant web name for the concept – twice, identically). An alias is
admitted only when the foreign name denotes the **same concept at the same semantics**; a name that
betrays a *different* concept is refused (`Progress.value`/`percent` vs `fraction`: the 0–100 prior
would silently mis-scale by 100×). The canonical name wins when both are present; re-encode always
normalises to the canonical name. Pinned cross-host by the `lenient/lenient-alias-*` fixtures:

| Site | Alias in | Canonical |
|---|---|---|
| `Action.Navigate` | `href`, `url`, `to` | `route` |
| `Action.Call` | `url` | `endpoint` |
| `Binding.Query` | `deps`, `dependencies` | `dependsOn` |
| `Binding.State` | `initialValue`, `default` | `defaultValue` |
| `MetricSpec` / `LabelValueRowSpec` | `data` | `value` – 0.2.0 rename law (scalar=`value`, collection=`source`); the retired `source` name is a hard error, NOT an alias (pre-launch clean break) |
| `SparklineSpec` / `ChartSpec` | `data` | `source` |
| `SelectSpec` | `options`, `data` | `source` |
| `GridSpec` (DataGrid) | `data`, `rows` | `source` |
| `MapSpec` | `data`, `markers` | `source` |
| `Grid` layout | `columns` | `cols` |
| `ColumnErased` | `type` | `kind` |
| `ColumnErased` | `header`, `title` | `label` |
| form field | `name` | `id` |
| `Box` / `Modal` / `Disclosure` / `SummaryList` / `Callout` | `title` | `heading` |
| `CellKindErased.TonedPill` | `toneMap`, `tones` | `map` – 2026-07-30 (Phase 750); `map` is the shortest honest name for a value→tone dictionary and the least descriptive |

(`title` is scoped: `Chart.title` and `Drawing.title` are *real canonical fields* and take no alias.)

**The column-naming members of a `Binding.Transform` pipeline (0.28.0).** A wire member of the
dataframe algebra whose only honest name is "the column" or "the columns" is **spelled out in full** —
`column` for one, `columns` for a list — and never abbreviated; every other member is named for the
ROLE its columns play in the step, which is why `groupBy.keys`, `sort.by`, `window.of` / `partitionBy`
/ `as`, an aggregate's `of` / `name`, `derive.name`, `join.on`, `pivot.index` / `on` / `values` and
`unpivot.idVars` / `valueVars` are untouched by it. Two members moved, and a host MUST accept both
spellings of each:

| Site | Alias in (decode-only) | Canonical |
|---|---|---|
| `project` step — the rename list | `cols` | `columns` |
| a `sort` key, and a `window`'s `orderBy` entry | `col` | `column` |

Three things about this pair differ from every other row in the table above, and each is easy to get
wrong:

- **The alias direction is the REVERSE of `Grid` layout's**, three rows up. A `Grid` / `Masonry`
  container's `cols` is a column COUNT on a LAYOUT, is canonical, and does **not** move; its `columns`
  is the alias. The two members share a spelling and nothing else, so a host that renames both has
  read the rule as being about the string rather than about what the member names.
- **The `col` EXPRESSION's `$type` tag is NOT a member name and does not move.**
  `{"$type":"col","name":"amount"}` is unchanged everywhere it appears, a `sort` key's own `column`
  included.
- **Both spellings present is REFUSED as ambiguous** (`WRONG_TYPE` at the pipeline slot), never
  resolved to one — the two could carry different columns and no reading of the document says which
  the author meant. This is the refusal every other aliased member of this algebra already makes;
  it is what the `reject/reject-transform-project-columns-and-cols` and
  `reject/reject-transform-sort-key-column-and-col` fixtures pin. Note this differs from the
  "canonical name wins when both are present" rule stated for the table above, which governs the
  UI-local field aliases and not the dataframe codec's.

These two are **decode aliases kept for documents written before the rename**, and they are therefore
not admitted on §16's own ground — §16 admits a shorthand only on evidence that models emit it, and
rules out backward compatibility as an admission ground. They are listed here because a conformant
host MUST implement them and the corpus pins them (`lenient/lenient-transform-column-member-legacy`),
and because the decision is the shared dataframe codec's rather than this profile's: the per-step
shape of a `Transform` pipeline is owned and conformance-certified there (§5), so this table records
what that codec decided rather than extending §16. Each alias is kept until a major version says
otherwise, is accepted on decode, and is **never emitted** — a pre-0.28.0 document decodes to the same
tree and normalises to the spelled-out name the first time it is re-encoded.

**The temporal `$type` aliases (Phase 1811).** The temporal family was renamed so the names say what
the controls already do — see §15.4's ruling record and the reference host's `docs/DECISIONS.md` D8 —
and six `$type` spellings decode to the new names under the lenient profile. A host MUST accept each;
the canonical encoder emits only the right-hand column:

| Position | Alias in (decode-only) | Canonical | Ground |
|---|---|---|---|
| a form field's `kind.$type` | `Date` | `DateTime` | pre-rename spelling, kept by the D8 ruling |
| a form field's `kind.$type` | `DateRange` | `DateTimeRange` | pre-rename spelling, kept by the D8 ruling |
| a form field's `kind.$type` | `Time` | `DateTime`, `variant` **supplied** as `Time` when absent | §16's own — the spelling a model reaches for when it wants a time input |
| a form field's `kind.$type` | `TimeRange` | `DateTimeRange`, `variant` **supplied** as `Time` when absent | §16's own — as `Time` |
| a `Binding.Format`'s `format.$type` | `Date` | `DateTime` | pre-rename spelling, kept by the D8 ruling |
| a `CellFormat` position's `$type` | `Date` | `DateTime` | pre-rename spelling, kept by the D8 ruling |

Three rules, each pinned by the corpus (`lenient/lenient-1811-*`, `reject/reject-1811-*`):

- **The two grounds are different, and the classification table records which is which.** `Time` and
  `TimeRange` are admitted on §16's own ground — closing that discoverability gap (`Date{variant:"Time"}`
  was a spelling nobody finds by looking for it) is what the rename is for. The four pre-rename
  spellings are NOT admitted on that ground: §16 rules out backward compatibility, and they are kept
  by the operator's ruling on the versioning vehicle, on the same footing as the 0.28.0 column-member
  aliases above — accepted on decode, never emitted, never taught.
- **The time aliases fix the variant, and a disagreeing member beside them is REFUSED, never
  resolved.** `{"$type":"Time"}` with no `variant` decodes as `DateTime{variant:"Time"}`; with
  `"variant":"Time"` beside it the member is redundant and accepted; with any other `variant` the
  document is refused (`WRONG_TYPE` at the `variant` path — `reject/reject-1811-time-alias-variant-disagrees`),
  because the two members disagree about which control this is and no reading says which the author
  meant. Under `DateTime`, `Date`, `DateTimeRange` and `DateRange`, `variant` stays **required** exactly
  as before — the legacy aliases change the tag and nothing else.
- **`CellKind`'s `Date` (a data-cell kind) and `ChartAnnotationX`'s `Date` (an ISO address) are
  different families and do NOT move**; neither takes an alias. A host that renames every `"Date"`
  string it can find has read the rule as being about the string rather than about the case.

**Producer-support shims (Phase 2451, §15.6).** A third admission ground, beside §16's own and the
ruled pre-rename spellings above: an alias kept because a declared emitter-profile revision (§11.4)
writes the old spelling. Such a shim is admitted under §15.6, lands with a `lenient-accept` vector
named in that revision's `vectors`, and is kept for the period §15.6 rule 3 states rather than until a
major version says otherwise. The form-field `Date` alias above is the first: it serves the D8 ruling
and the `panel@1.0` revision (`lenient/lenient-2451-*`), so a major step that drops it advances that
lineage's `oldestAccepted` record in the same change-set.

The **enum-value** aliases above apply inside a `TonedPill`'s `map` values and its `default` exactly
as they do at a `tone` field (`Danger`→`Critical`, `Positive`→`Success`, `Neutral`→`Default`) – the map
values are an ordinary `ToneVariant` position, and a host that read them through a second, private
tone reader would diverge. Pinned by `lenient/lenient-tonedpill-tone-aliases`.

**Lenient-ingest SHAPE coercions (decode-only; 2026-07-17).** The same admission law extended from
*names* to *structure*, driven by observed authoring data (two independent models emitted a choice
chip's options as a bare string array, omitting both the `Binding` envelope and the option
objects). A shape is coerced only when the foreign shape can denote **exactly one** canonical value:

| Site | Coerced shape | Canonical |
|---|---|---|
| any `Binding<'T>` slot | bare JSON **array** | `{"$type":"Static","value": <array>}` – every Binding case is a `$type`-discriminated object, so an array can only mean `Static` (covers `options: ["A","B"]`, the HTML select prior, and `data: [1,2,3]`, the Chart.js prior) |
| any `Binding<'T>` slot | bare JSON **scalar** (string / number / bool) | `{"$type":"Static","value": <scalar>}` – same unambiguity as the array rule (extended 2026-07-17 second wave on launch-eval evidence: `fraction: 0.9`, `activeStep: 1`) |
| plain-value field (`Progress.indeterminate`) | `{"$type":"Static","value": v}` **envelope** | the bare value `v` – the INVERSE confusion (models wrap plain fields); unwrap is unambiguous |
| `SelectOption` element | bare JSON **string** `"A"` | `{"label":"A","value":"A"}` (the HTML `<select>` prior). The option's `label` is a `TextSource` (§5, *The option and marker labels*); the coerced string is its `Literal` arm, which is why it canonicalises as the 0.2.0 bare string rather than as a `{"$type":"Literal",…}` object |
| `Transform.params` | name→binding **map** `{"status": <Binding>}` | `[{"name":"status","from": <Binding>}]` – params are a NAME-KEYED SET (`ColExpr.Param` lookup), so object key order carries no meaning; also `value` aliases `from` at the element |
| `Grid` layout with **no** `cols`/`columns`/`templateColumns` | `{"$type":"Grid"}` | `{"$type":"Auto"}` – the CSS auto-grid prior maps to the language's existing responsive auto-tile layout (accept-and-canonicalise) |
| embedded `Transform` source with **no** `schema` | `{"columns":{…}}` | the explicit-schema form – column types INFER deterministically from the cells (all-int→int, any fractional→float, all-bool→bool, all-string→string; NEVER date/timestamp, in any timestamp unit (§3.6.25); empty/mixed → didactic reject). Authority: the Fuaran.Core columnar codec (fuaran-core#88); 2026-07-18 |
| embedded `Transform` source column as a bare **array** | `"amount": [100, 200]` | `{"values":[…],"validity":[true,…]}` – the just-the-data prior; the wire has no JSON null, so a bare array can only mean all-present. Same authority; 2026-07-18 |
| embedded `Transform` **source slot** carrying a `State`/`Static`/`Bound` binding **envelope** | `{"$type":"State","defaultValue":[…],"key":…}` | the wrapped data itself – the envelope unwraps to its `defaultValue` (else `value`) BEFORE the columnar decode (initial-snapshot semantics; a LIVE state-sourced Transform is deliberately future charter work, not this). **A wrapper carrying NEITHER payload member is ACCEPTED since fuaran#1085**: `{"$type":"State","key":k}` in a Transform's source slot is a LIVE source over the EMPTY initial snapshot, exactly as a `Selection` / `Query` source already was. It used to refuse downstream (`reject/reject-transform-source-empty-wrapper`, retired), which was correct while nothing else could fill the slot; under §24.4 a SIBLING reader's declaration fills it, so the refusal was rejecting the most direct spelling of "I read this key and carry no data of my own" — the spelling `FUARAN106`'s own remedy text tells an author to write, and the one the shared-data-source charter's pair was written in. A default-less source that nothing seeds and nothing writes therefore derives over an empty table; that silent zero is named at authoring time by `FUARAN105`, where the key and the remedy can be named, and not at render time where neither can. **An EMPTY array payload (`"defaultValue": []`) is the EMPTY TABLE, not a malformed one** — an initially-empty live collection ("count the requests in an empty log") is a complete intent with zero rows and no columns to infer, and it is the spelling a live source used for "I read this key and carry no data of my own" while the bare wrapper was still refused. The two spellings are ONE dialect now and decode to the same live source; each still re-encodes to its own bytes, so neither is normalised into the other. Since §24.4 that spelling is what lets a Transform derive over a slot a SIBLING reader seeds; it declares nothing itself. Read this way by the reference host since 0.23.1, unspecified until fuaran#1075 and therefore refused by a second conformant host for a year — the divergence a rule stated on one implementation and not in the format always eventually produces. Pinned by `nodes/shared-source-seeded-pair`, which keeps the `[]` spelling deliberately: the corpus is a shared gate and the bare form's polyglot adoption is later work, so respelling it here would redden a host that decodes it today. Observed cross-family in the Tier-D pilot (claude, gemini, kimi). Pinned by `lenient/lenient-transform-source-state-rows`. fuaran#815; 2026-08-13; empty-payload rule fuaran#1075, 2026-08-27 |
| embedded `Transform` source as **row-major** rows | `[{"dept":"ops","amount":100},…]` | the canonical columnar `{"columns":{…}}` – transposed with the FIRST row's key set (sorted), absent cells null; ragged / mixed-type rows still refuse didactically downstream. Pinned by `lenient/lenient-transform-source-rowmajor`. fuaran#815; 2026-08-13 |
| grid column `kind` tagged `{"$type":"Pill"}` **carrying** `map` / `toneMap` / `tones` | `{"$type":"Pill","field":"status","map":{…}}` | `{"$type":"TonedPill","field":"status","map":{…}}` – "pill" is the word for the thing, so the declarative tone rule arrives under the closure case's tag. Unambiguous: a closure `Pill` carries only `labelFn`/`toneFn` and can never carry a tone map. **This coercion prevents silent data loss**, not merely a parse failure: before Phase 750 the extra keys were accepted and DISCARDED, so the author's whole intent vanished with no error at any host. 2026-07-30 |

Refused, per the law: the value→label **map** form (`"options": {"A":"Alpha"}`) – JSON object key
order IS meaningful for a displayed option list (contrast `params`, a keyed set, where the map is
admitted); a bare **object without `$type`** in a Binding slot – more plausibly a mistyped binding
than a `Static` value; and `null` in a Binding slot (ambiguous with absent). Pinned cross-host by
`lenient/lenient-shape-*` fixtures.

This table is a decoder obligation – it says what is **accepted**, not which form to write. For which
of these forms an *author* should emit, see §16.1 (Emitter preference).

**The `Fact` kind (same date).** The complementary kind the same evidence demanded: a labeled
TEXT fact (`{"$type":"Fact","label":…,"value":…}` – "Patient: Alice Smith"). `Metric` stays
numeric-only by design (widening it would leave `trend`/`format` semantically dead for text);
`Fact.value` is a `TextSource`, so static / `Bound` / `I18n` values ride the label vocabulary.
New-kind wire posture: only `label` + `value` required; `tone`/`emphasis` omitted-when-default on
BOTH boundaries; optional `help`/`icon`. Pinned by `nodes/fact-1` + `lenient-fact-explicit-defaults`.

**Didactic type errors (same date).** A decode error at a type boundary models systematically
cross now NAMES the right kind: a text value in `Metric.value` appends "a labeled TEXT fact
belongs in `Fact`". Rationale: the launch eval's repair-pass showed one-turn repairs convert at
70–80% when the error signal is actionable, and 38/115 Metric-string failures were repair-proof
against the bare "expected JSON number" – the error channel is part of the language's teaching
surface, not just its rejection surface.

Same date, the omitted-when-default posture (the identity-default table above) extended to the
segmented `orientation` field on **`SegmentedChoice`** (forms and, post-unification, filter chips):
absent ⇒ `Horizontal` (the language default and the universal segmented-control prior; observed
omitted in eval emission data). **Until Phase 2300 this one was asymmetric:** the DECODER restored
`Horizontal` when the field was absent, but the ENCODER always emitted it on `SegmentedChoice`, so the
omitted form was a §16 lenient-ingest accept there and not the canonical bytes, and `Tabs` alone
appeared in the identity-default table. (This paragraph claimed the symmetry for both until the
generated table disagreed with it — Phase 699.) The declared-default rule closed the asymmetry: the
IDL declares `SegmentedChoice.orientation` omit-at-default `Horizontal`, the encoder omits it, the
table above lists both sites, and `lenient/lenient-shape-segmented-orientation-omitted.expected.json`
carries no `orientation`. `Flex.direction` stays required (no default is neutral there: vertical and
horizontal layouts are both common, and a corpus prior is not a default).

### 3.6.1 `tone` and `trendPolarity` — the composition rule (Phase 867)

`Metric` carries two slots that both look like judgements about a number, and the whole reason
`trendPolarity` exists is that they are not the same judgement. Stated once, normatively:

> **`tone` says how the reading STANDS. `trendPolarity` says which way the quantity IMPROVES. They
> are never the same statement, and a host never derives one from the other.**
>
> 1. `tone` colours the **metric tile**, exactly as it did before this field existed. Nothing about
>    `trendPolarity` reaches it.
> 2. A host computes the trend's **sentiment** from the resolved trend and the declared polarity
>    alone: `sentiment = sign(trend) × polarity`, where `HigherIsBetter` is `+1` and `LowerIsBetter`
>    is `−1`. A positive product is an improvement, a negative product a regression, a zero trend
>    neither.
> 3. The sentiment is rendered on the **trend element only**, through its own hook. The numeric text
>    — including its sign — is **unchanged** by polarity: a −7.34% trend prints −7.34% under either
>    declaration. Polarity changes how the number READS, never what it SAYS.
> 4. An absent `trendPolarity` is `HigherIsBetter`. An absent `trend` makes the slot inert — a
>    `Metric` with no `trend` that declares a polarity is legal, and says nothing.
> 5. **`Neutral` is RESERVED, not admitted.** The vocabulary is exactly
>    `HigherIsBetter | LowerIsBetter`; a document naming `"Neutral"` is a decode error —
>    `UNKNOWN_DU_CASE` at the `trendPolarity` slot (a bare enum, so the path carries no `.$type`
>    suffix; §6) — refused exactly like a name nobody has ever proposed. The reservation is **not**
>    distinguished at the wire, and a host MUST NOT alias it onto a canonical case or read it as the
>    default: a silent `HigherIsBetter` would give a document a reading its author did not write, and
>    a hint that advertised `Neutral` would tell an author to emit a spelling the format refuses.
>    Admitting the case later must be an ADDITION, never a re-meaning of shipped bytes.

Three consequences, each ruling out a spelling someone will otherwise propose.

**It never negates the value.** The cheap trick — let the emitter flip the sign so up is always good
— is refused by clause 3. A −7.34% error rate printed as +7.34% is a false statement about the world,
and the format would be manufacturing it.

**It never writes to `tone`.** A host that inferred "trend is an improvement ⇒ tile is `Success`"
would re-create in the render the exact conflation the slot was added to remove, and would override
an emitter's deliberate `Critical` on a metric improving from a bad place. `nodes/metric-inverted-polarity.json`
pins that pair on one node: `"tone":"Warning"` with a falling trend under `"trendPolarity":"LowerIsBetter"`,
which is the case a single `tone` slot could never express.

**It is total and it is local.** Sentiment is a function of two things the host already has at render
time. It needs no second binding, no cross-node coordination, and no state.

Sentiment carried by **colour alone fails WCAG 1.4.1**, so a rendering host owes a non-colour channel
for it. That obligation is a §22-class semantic invariant rather than a byte contract — the reference
renderers discharge it with a sentiment glyph carrying an `aria-label`, and a native surface may
discharge it differently — but discharging it somehow is not optional.

**Further comparisons — `comparisons` (Phase 2472).** A figure compared against more than one period
at once (yesterday against the same day last week AND last year) carries each further comparison as a
`MetricComparison` in `comparisons`: `label` and `value` required, `format` omitted at `None`,
`polarity` omitted at `HigherIsBetter`; the list itself is omitted when empty, so every earlier
document keeps its bytes. `trend` is untouched and stays the primary comparison. Each entry composes
exactly as `trend` does under the rule above, with **its own** `polarity` in place of
`trendPolarity` — the clauses apply per entry, and no entry's sentiment reads another's. A rendering
host draws each as one more trend line after the primary one, in authored order, the label after the
formatted figure; an entry whose value does not resolve states no sentiment. The two vectors are
`nodes/metric-two-comparisons.json` and `nodes/metric-comparison-inverted.json`, and on the latter
every server renderer in the conformance roster emits the same bytes.

### 3.6.2 `Image` presentation — `fit`, `aspectRatio` and `loading` (Phase 1077)

`Image` carries three presentation slots beside `variant`. All three are omitted-when-default on
**both** boundaries (they are in §3.6's identity-default table), so a document written before they
existed decodes to today's behaviour and re-encodes to the bytes it already had — the untouched
`nodes/image-1.json` fixture is that claim's proof rather than a restatement of it.

| Slot | Vocabulary | Absent means | What it declares |
|---|---|---|---|
| `fit` | `Natural` / `Cover` / `Contain` | `Natural` | how the decoded pixels fill the box the layout gives the element |
| `aspectRatio` | `Natural` / `Square` / `FourThree` / `ThreeTwo` / `SixteenNine` | `Natural` | the box the element reserves **before** the image arrives |
| `loading` | `Eager` / `Lazy` | `Eager` | whether the browser fetches during initial load or defers until the element nears the viewport |

Four rules, each ruling out a spelling someone will otherwise propose.

**They are TOKENS, never CSS values.** `aspectRatio` names one of four ratios; it does not carry a
number, a pair, or the stylesheet spelling (`"16 / 9"`, `"16:9"`, `1.7778`). A rendering host maps
each token to a class it owns — the reference renderers emit
`fuaran-image-aspect-{square|four-three|three-two|sixteen-nine}` and
`fuaran-image-fit-{cover|contain}`, and emit **no** class for `Natural` on either axis. Admitting
an arbitrary ratio would put an author-supplied value in a style attribute, which is the free-form
escape this format does not have and which the `ImageVariant` precedent already refused. The
`reject/reject-unknown-image-aspect` fixture pins the refusal, at the bare slot with no `.$type`
suffix (§6).

**`aspectRatio` is a LAYOUT reservation, not a crop.** Declaring it says only how much space the
box occupies before the bytes land; what happens to pixels that do not match the box is `fit`'s
statement, and a host derives neither from the other. The two read as a pair in practice and are
independently declarable in the format, because a host stylesheet may size the element some other
way.

**The reservation is a CSS-only obligation.** A conformant rendering host must hold the space
without script and therefore without hydration — which is what makes the declaration worth anything
in server-rendered output, where the layout settles once and nothing below the image moves when it
loads. It is a §22-class semantic invariant rather than a byte contract: a native surface may
reserve the box its own way.

**`Eager` is the default deliberately, and it is not the "unoptimised" value.** Deferring an
above-the-fold image is a regression — it delays the largest contentful paint rather than helping
it — and only the author knows where the image sits. So the format declines to guess: `Eager` emits
no attribute at all and leaves the browser's own default in place, while `Lazy` is a positive
declaration (the reference renderers emit `loading="lazy"`). A host MUST NOT infer laziness from
position, viewport, or anything else the tree does not say.

### 3.6.3 `Image.caption` — the figure binding (Phase 1078)

`Image` carries a fourth optional slot, `caption`, and it sits in this section for adjacency rather
than membership: it is **not** an identity default and is **not** in §3.6's table. A caption is
CONTENT. There is no default caption the way there is a default fit, so the field takes the ordinary
optional-field posture — omitted from the wire when absent (rule 4), present when authored.

```json
{"id":"image-caption-1","kind":{"$type":"Image","alt":"Fishing boats moored at first light","caption":"The harbour at dawn, 1908. Oil on canvas.","src":{"$type":"Static","value":"/harbour.jpg"},"variant":"Default"}}
```

Three rules.

**It is a `TextSource`, not a string.** Every case of the DU rides the slot, so a caption is
i18n-capable on exactly the terms `alt`, a heading, or any other authored text is — there is no
caption-specific resolution path and no caption-specific shorthand. This is the rule a second host
is most likely to break, because a caption reads like a string and narrowing the slot costs nothing
until somebody needs a locale. `nodes/image-caption-i18n-1.json` carries an `I18n` caption with a
populated arg bag, and `lenient/lenient-image-caption-envelope.json` pins the enveloped
`{"$type":"Literal","text":…}` input canonicalising to the bare string, both on this slot
specifically.

**Present, it means `<figure>` / `<figcaption>` — and that is a §22-class semantic invariant, not a
byte contract.** The claim a rendering host must honour is the BINDING: the caption is presented as
the image's caption, so an assistive technology announces the two together rather than reading the
text as the next paragraph — which is precisely what an ad-hoc sibling text node could never say.
On an HTML host that is `<figure>` wrapping the `<img>` with the resolved text in a `<figcaption>`
(the reference renderers add `fuaran-image-figure` and `fuaran-image-figure-caption`); a native
surface expresses the same binding its own way. Nothing else moves: the accessibility projection,
the sanitised `src` and any egress marker stay on the element they describe.

**Absent, there is no wrapper at all.** Not an empty `<figure>`, not a wrapper with an empty
caption — the emission is the bare `<img>` a pre-1078 document always produced, byte for byte.
`nodes/image-1.json` carries no `caption` and was not touched by the phase, which is that claim's
proof on the wire side.

Why a slot on `ImageSpec` rather than a `Figure` node kind: a captioned image is one thing an author
declares, not two things an author must remember to associate, and the association is exactly what
was missing. A wrapper kind would also admit captioned *anything*, which is a strictly larger
vocabulary question than the one this slot answers — if that demand arrives, it arrives as its own
proposal against §3's kind-admission bar, not as this field widened.

### 3.6.4 `Image.srcSet` — responsive candidate sources (Phase 1080)

`Image` carries a fifth optional slot, `srcSet`: a list of alternate renditions of the SAME picture
at declared intrinsic pixel widths, from which a client picks one. Unlike `caption` it **is** an
omit-at-default field and **is** in §3.6's table — but its identity is the **empty list**, not a
token:

```json
{"id":"image-srcset-1","kind":{"$type":"Image","alt":"Fishing boats moored at first light","src":{"$type":"Static","value":"/harbour.jpg"},"srcSet":[{"src":{"$type":"Static","value":"/harbour-1600.jpg"},"width":1600},{"src":{"$type":"Static","value":"/harbour-800.jpg"},"width":800},{"src":{"$type":"Static","value":"/harbour-400.jpg"},"width":400}],"variant":"Default"}}
```

Each entry is a `SrcSetEntry` — `{"src":<Binding<string>>,"width":<positive integer>}` — with both
members required *within* the entry.

Five rules.

**Absent MEANS the empty list, and `null` is refused.** This is the missing-list-field decode class,
and it is stated here rather than left to each host's reading because it is the single most likely
cross-host divergence in this slot: a decoder that answers `null`, `undefined`, or `None` for an
absent `srcSet` has produced a value its own encoder cannot round-trip. An absent slot and an empty
one denote the SAME document, so a host MUST decode absence to the empty list and MUST omit an empty
list on encode. A present `"srcSet":null` is a REJECT (`WRONG_TYPE` at `$.kind.srcSet`): absence
already has a spelling, and admitting a second would let two conformant hosts emit different
canonical bytes for one document. `lenient/lenient-image-empty-srcset.json` pins the encode
direction (an explicit `[]` canonicalising to the omitted form) and
`reject/reject-image-srcset-null.json` the refusal.

**`width` is a POSITIVE integer, and the floor is a decode rule.** It is the `w` descriptor a client
selects on. Zero and negative values are a REJECT (`WRONG_TYPE` at `$.kind.srcSet[<i>].width`, naming
the entry by index), and zero is refused as firmly as a negative on purpose: a `0w` candidate is not
a small image, it is one a client can never select, so admitting it would let the wire state a
rendition no host can render. The published `schema.json` says the same thing as `minimum: 1`.
`reject/reject-image-srcset-nonpositive-width.json` puts a well-formed entry first so the error path
has to identify the second.

**The ARRAY ORDER is the author's, and a codec MUST NOT re-sort it.** A JSON array is ordered data;
canonicalisation sorts object KEYS (§2) and never array elements. A host that sorted on encode would
emit bytes differing from what it decoded, breaking round-trip identity for every document whose
author did not happen to write the entries in that order. `nodes/image-srcset-1.json` is authored
DESCENDING by width precisely so a re-sorting codec fails it.

**Presentation order is the RENDERER's, and it is ascending by width.** The wire preserves authored
order; a rendering host that emits an HTML `srcset` attribute orders the candidates ascending by
width so its output is canonical for a given tree. The two rules are not in tension — they answer
different questions, and putting the sort in the renderer is what lets both be true.

**Every entry's `src` passes the §19 URL-scheme floor exactly as the primary `src` does.** A srcset
candidate is a URL a client fetches with no user act — the same class as the primary source, and
therefore the same obligation; a slot that skipped the floor would be a documented way around it. A
candidate that fails the floor is **dropped from the emitted candidate list** rather than emitted in
neutered form: the primary `src` must exist so it collapses to the blank/refusal URL, but a candidate
has no such obligation, and offering a client a rendition guaranteed to fail is worse than offering
it one fewer. The primary `src` remains the fallback the whole mechanism rests on. As with the
primary source this is a RENDER-time obligation and not a wire constraint — a document carrying a
candidate that fails the floor is still a valid wire document.

A host that ignores `srcSet` entirely is still conformant as a RENDERER: `src` is the rendition every
host can serve, and the slot names an optimisation. It is not optional as a CODEC — the round-trip,
the reject vectors and the absent-means-empty rule bind every conformant host.

Why widths and not device-pixel-ratio descriptors or per-entry media conditions: those are
alternative candidate-selection algebras, and a list mixing them is one a browser refuses outright,
so admitting either alongside `w` would let the wire state a document no host can render. A media
condition would additionally put a free-form CSS string on the wire, which is the escape §3.6.2's
token vocabularies exist to close. The `sizes` attribute an HTML host emits is therefore bounded and
host-chosen, never author-supplied.

### 3.6.5 `Image.expandable` — the declared expansion (Phase 1079)

`Image` carries a sixth optional slot, `expandable`: a plain bool, `false` by default and omitted
from the wire at that default. It is the only slot on the record that declares an INTERACTION rather
than a picture.

```json
{"id":"image-expandable-1","kind":{"$type":"Image","alt":"Fishing boats moored at first light","expandable":true,"src":{"$type":"Static","value":"/harbour.jpg"},"variant":"Default"}}
```

What it declares is that **the full-size asset is reachable from the rendered image** — not that a
lightbox appears. The distinction is the whole of the design, and the rules follow from it.

**The rendered baseline is a REAL LINK, and this is a normative render obligation.** A rendering host
that honours `expandable` MUST wrap the image element in an ordinary anchor whose target is the
resolved primary `src`, and MUST mark that anchor so an enhancement tier can find it. On an HTML host
that is:

```html
<a class="fuaran-image-expand" href="{the sanitised src}" data-fuaran-expandable>
  <img class="fuaran-image" src="{the sanitised src}" alt="…">
</a>
```

The marker attribute is VALUELESS, because the slot is a bool whose `false` is the absence of the
attribute — there is no second value for it to carry. A host that emitted a scripted control instead
of a link, or a marked-up element with no navigable target, would be conformant to nothing: the
declaration would render as a dead affordance for every reader without JavaScript, which is a crawler,
a text browser, a locked-down client, and every reader whose hydration has not finished yet. The
overlay is a REFINEMENT of a working link, never the mechanism.

**A `src` the render-time URL floor refused emits NO anchor.** This is §3.6.4's dropped-candidate rule
turned on the affordance. The `<img>`'s `src` must exist, so a refused URL collapses to the blank /
refusal substitute; an anchor has no such obligation, and a link to `about:blank` is exactly the dead
control the rule above forbids. The image still renders, carrying its refusal marker, and the reader
is simply not offered an expansion that could not work. As with `src` and the `srcSet` candidates this
is a RENDER-time obligation and not a wire constraint — a document declaring `expandable` over a URL
that fails the floor is still a valid wire document.

**Nothing crosses the dispatch gate.** `expandable` declares no `Action`, adds no handler slot and
reaches no closure-bearing position (§4). It is presentation: the wire says the asset is reachable,
the anchor makes it reachable, and where the picture opens is a rendering choice. That is why the slot
is a bool and not, say, an `Action` — an `Action` would make every expandable image a dispatch site
and put a host's interaction policy in the path of looking at a photograph.

**The overlay, where a host provides one, is a DIALOG.** A host that upgrades the anchor in place owes
the reader the same contract a declarative `Modal` node owes: `role="dialog"` + `aria-modal="true"`,
a focus trap, `Escape` to dismiss, and focus restored to the element that opened it. The upgrade is
CLIENT-ONLY and sits outside every parity comparison — no renderer emits it, exactly as no renderer
emits syntax highlighting or KaTeX output (§3.2 `CodeBlock` / `Math`). A host that ships no
enhancement is fully conformant; its readers get the link.

**Composition with the other five slots**, because this is the slot most likely to be read in
isolation:

- With `caption` (§3.6.3): the `<figure>` wraps the ANCHOR, so the emission nests
  `figure > a > img` with the `<figcaption>` as the anchor's sibling. The caption is deliberately
  OUTSIDE the link target — it is prose a reader selects, quotes and reads, not a second click
  surface, and putting interactive content inside the element whose job is to LABEL the image
  inverts the relationship `<figure>`/`<figcaption>` exists to express.
- With `srcSet` (§3.6.4): the candidates are renditions of the THUMBNAIL, sized for the layout box,
  and stay on the `<img>`. The anchor's target is the primary `src` — the full asset. A host that put
  a candidate behind the link would satisfy every structural check and defeat the feature: the reader
  would click a thumbnail and be shown a thumbnail.
- With `fit` / `aspectRatio` / `loading` (§3.6.2): orthogonal. They describe the thumbnail's box and
  are unchanged by the anchor around it.

`nodes/image-expandable-1.json` pins the declaration alone;
`nodes/image-expandable-figure-1.json` pins the three-slot composition (the gallery thumbnail);
`lenient/lenient-image-explicit-expandable-false.json` pins that an explicit `false` canonicalises
away; and `reject/reject-image-expandable-nonbool.json` refuses the stringified boolean
(`WRONG_TYPE` at `$.kind.expandable`) rather than coercing it — a truthiness rule would have to rule
on `"false"` and `""` as well, and two hosts ruling differently would disagree about whether a
document declares an affordance at all.

---

### 3.6.6 `Media` — the playback surface (Phase 1076)

`Media` is a Display kind carrying a mandatory accessible label, a source, two shared declarations,
and a `MediaKind` variant that says which surface it is:

```json
{"id":"media-video-1","kind":{"$type":"Media","kind":{"$type":"Video"},"label":"Studio walkthrough","src":{"$type":"Static","value":"/walkthrough.mp4"}}}
{"id":"media-audio-1","kind":{"$type":"Media","kind":{"$type":"Audio"},"label":"Curator's commentary","src":{"$type":"Static","value":"/commentary.mp3"}}}
```

**ONE kind, two variants — never two kinds.** Everything a video surface and an audio surface share
is stated once on the record: the source, the accessible name, whether the transport is shown,
whether playback repeats. Only the slots that genuinely differ live in the variant, and there are two
of them, both on `Video`. Minting a second kind would have duplicated four slots, two decoders, two
schema entries and one entry in every host's kind dispatch, in exchange for nothing a `$type` inside
`kind` does not already say.

**`label` is REQUIRED, and this is the one place the media contract differs from `Image`'s.** An
image can honestly be decorative and say so with an empty `alt`; a media element is a TRANSPORT — a
control a reader focuses, plays, pauses and seeks — so it is never decorative. A `<video>` with no
accessible name is announced as "video" and nothing more, which tells the reader that a player exists
and nothing about what it plays. A host emits the resolved label as the element's accessible name
(on an HTML host, `aria-label`), always. A document omitting `label` is refused —
`reject/reject-media-missing-label.json`, `MISSING_FIELD` at `$.kind.label` — because there is no
value to default to that would not be a fabricated name for someone else's recording.

**`controls` is omitted at TRUE.** It is the second such slot in the vocabulary (`Toast.dismissable`
is the first) and the polarity is deliberate: a media element without a transport cannot be paused,
seeked or muted by a keyboard user at all, so the accessible setting is what a document gets for
free, and taking it away is the deviation that costs a key. `loop` takes the ordinary polarity,
omitted at `false`.

**`autoplay` (Video only) is a DECLARATION whose rendering is constrained, and the constraint is
normative.** A host that honours `autoplay` MUST emit it together with a muted attribute:

```html
<video class="fuaran-media fuaran-media-video" src="…" aria-label="…" autoplay muted>
```

There is deliberately **no separate `muted` slot** on the wire, and its absence is the design rather
than an omission. A muted slot would be a second knob free to disagree with the first, and the only
combination it would add is the one no host may render. The pairing is not a default a caller
overrides; it is what the declaration MEANS. It is also the honest rendering: every mainstream
browser blocks unmuted autoplay, so a host emitting `autoplay` alone produces a video that silently
never starts — the document's declaration would mean nothing and the failure would be invisible. The
converse holds too: a host MUST NOT emit a muted attribute where `autoplay` is absent, because muting
a video the reader pressed play on is a defect of the same family in the other direction.

**`Audio` has NO autoplay pathway — in the type, on the wire, or in the emission.** The case declares
no such slot, so there is nothing for a host to read and nothing for a renderer to branch on. This is
stronger than a default of `false`: a slot that defaults to off is one a document can switch on, and
there is no document this format wants to be able to state in which a page begins making sound
unbidden. A document carrying `{"$type":"Audio","autoplay":true}` decodes to an audio surface that
does not autoplay, because the value has nowhere to land.

**`poster` (Video only) is a second URL through the §19 floor, and a refused one is DROPPED.** A
poster frame is fetched by the browser with no user act, exactly as `src` is, so it carries the same
render-time obligation. The two differ in what a refusal means, and the rule is §3.6.4's
dropped-candidate rule applied to a single slot: an element must have a source, so a refused `src`
collapses to the refusal substitute and carries its marker, while an anchorless `poster` simply
leaves. A `<video>` with no poster shows its first frame, which is a working rendering; a poster
pointing at the refusal URL is a broken image painted over the player. As everywhere else in §19,
this is a RENDER-time obligation and not a wire constraint — a document naming a URL that fails the
floor is still a valid wire document.

**The variant is `$type`-discriminated, so an unknown case reports at `$.kind.kind.$type`** — the
`Binding` / `TextSource` position, not the bare-enum one (§6). The set is closed at `Video | Audio`;
`reject/reject-unknown-media-kind.json` refuses `"Stream"` exactly as it would refuse a name nobody
has proposed, so admitting a third surface later is an ADDITION rather than a re-meaning of shipped
bytes.

#### Text tracks and the transcript (Phase 1110)

`tracks` carries the element's timed-text tracks and `transcript` its text alternative. Both live on
the SPEC rather than on `MediaKind.Video`, and the second placement is the one worth explaining: a
transcript is the accessibility affordance an AUDIO surface needs most, because a recording with no
visual channel has nowhere else to put its words, where a video can usually be served by captions
riding the timeline it already has.

```json
{"id":"media-video-captions-1","kind":{"$type":"Media","kind":{"$type":"Video"},"label":"Studio walkthrough","src":{"$type":"Static","value":"/walkthrough.mp4"},"tracks":[{"default":true,"kind":"Captions","label":"English captions","src":{"$type":"Static","value":"/walkthrough.en.vtt"},"srcLang":"en"}]}}
{"id":"media-audio-transcript-1","kind":{"$type":"Media","kind":{"$type":"Audio"},"label":"Curator's commentary","src":{"$type":"Static","value":"/commentary.mp3"},"transcript":"The harbour was rebuilt twice: once after the storm of 1908, and again in 1953."}}
```

A `TrackEntry` carries `kind` (a bare `TrackKind` enum — `Subtitles`, `Captions`, `Descriptions`,
`Chapters`), `src` (a `Binding<string>`), `srcLang`, `label` (a `TextSource`), and `default`. Four of
the five are REQUIRED, which makes it the strictest record on the wire; `default` is the one
omitted-at-`false` slot. `tracks` itself is omitted when EMPTY — an absent list and an empty one
denote the same document — so a decoder restores `[]`, never a null. `transcript` is an ordinary
optional: absent means the document offers no transcript, which is a different statement from
offering an empty one.

**`srcLang` is REQUIRED on every kind**, where HTML makes `srclang` mandatory only on a subtitles
track. The extra strictness costs an author one value and buys a menu a user agent can order, a
speech engine can pronounce, and a reader can tell apart; a track with no language is one nothing
downstream can route, and there is no value to default to that would not be an invented claim about
someone else's recording. A document omitting it is refused —
`reject/reject-media-track-missing-srclang.json`, `MISSING_FIELD` at `$.kind.tracks[0].srcLang`, the
path carrying the array index so a document with four tracks names the one at fault.

**`label` is REQUIRED for the reason `MediaSpec.label` is.** It is the entry a user agent puts in its
track menu and the only thing distinguishing one track from another there, so an unlabelled track is
offered as its kind alone — and a reader choosing between a plain and a verbose captions cut is shown
two identical choices. The wire requires the member; an authoring-side gate refuses the empty value
that satisfies the requirement while meaning nothing.

**`metadata` is NOT a track kind, and its absence is the design.** Its cues are rendered by no user
agent and read only by script, so a declarative document naming it would state an intent no
conformant host could honour without leaving the vocabulary. The set is closed at four; a fifth is an
addition, not a spelling a decoder may guess at.

**RENDER OBLIGATIONS.** Four, none of which the bytes can carry, all of them normative:

1. **Emission.** A host emits each track as a `<track kind srclang label>` child of the media
   element, with `default` where the entry elects it:

   ```html
   <video class="fuaran-media fuaran-media-video" src="…" aria-label="…">
     <track kind="captions" src="…" srclang="en" label="English captions" default>
   </video>
   ```

   The `kind` attribute carries the lower-case HTML token (`subtitles` / `captions` / `descriptions`
   / `chapters`) for the wire's `TrackKind` case, and `srclang` the lower-case HTML spelling of the
   wire's `srcLang`.

2. **Authored order is PRESERVED.** The tracks are emitted in the order the array carries them,
   never re-sorted. This is the OPPOSITE of §3.6.4's `srcSet` rule and the difference is not an
   inconsistency: a browser picks ONE candidate from a srcset by an algorithm, so ordering it is
   canonicalisation, while a reader picks a track from a menu the user agent builds in DOCUMENT
   order, so ordering it would be rewriting someone else's menu. `nodes/media-video-tracks-2.json`
   is authored in an order no sort produces, which is what makes the two rules separately testable.

3. **At most one `default` per KIND, first election wins.** A document electing two default captions
   tracks is legal bytes — the decoder does not refuse it, because a lenient host would render it
   anyway and HTML leaves the case undefined — so the host resolves it, and every host resolves it
   the same way: the FIRST election of a kind is honoured and a later one is emitted WITHOUT the
   attribute. The track is still emitted; only its claim on the menu is dropped. The election is
   per kind, so a captions default and a subtitles default coexist.

4. **A refused track source DROPS the track.** A track file is fetched by the browser with no user
   act, so it carries the same §19 render-time obligation `src` and `poster` do. It takes the
   POSTER's disposition rather than the source's: an element must have a source, but it need not
   have this track, and a `<track>` pointing at the refusal URL is a menu entry that opens onto
   nothing.

**The `transcript` renders as a disclosure BESIDE the transport, never inside it.** `<video>` and
`<audio>` admit only source-ish children, so a transcript placed there would be fallback content a
browser never shows — which is why a present transcript is the one case where the emission gains a
wrapper. The disclosure carries the MEDIA's resolved label as its own accessible name, so a reader
meeting it out of context is told which recording it transcribes. The reference emission is a
`<details class="fuaran-media-transcript">` with a `<summary>` inside a
`<div class="fuaran-media-group">`; absent, the emission is the bare element it would otherwise be.

Fixtures: `nodes/media-video-1.json` (the minimum — both bool defaults omitted and the payload the
bare discriminator), `nodes/media-video-poster-1.json` (the poster inside the case object rather than
beside it), `nodes/media-video-autoplay-1.json` (all three bools off their defaults at once, which is
where an encoder built as a chain of `if`s gets the canonical key order wrong),
`nodes/media-audio-1.json` (the variant whose payload is the discriminator alone),
`nodes/media-video-captions-1.json` (one elected captions track — the whole `TrackEntry` key order in
one line), `nodes/media-video-tracks-2.json` (three tracks in an unsortable authored order, two of
them electing the same kind as default), `nodes/media-audio-transcript-1.json` (the optional
`TextSource` on the spec), `reject/reject-media-missing-label.json`,
`reject/reject-unknown-media-kind.json`, `reject/reject-media-autoplay-nonbool.json` (`WRONG_TYPE` at
`$.kind.kind.autoplay` — the stringified boolean refused rather than coerced, on the slot where a
truthiness rule would make one host start playing a video another host leaves still),
`reject/reject-media-track-missing-srclang.json`, and
`reject/reject-media-track-default-nonbool.json` (`WRONG_TYPE` at `$.kind.tracks[0].default` — the
same stringified boolean one level further in, at the position a host decoding array elements with a
looser walker than its records would get wrong).

---

### 3.6.7 `Masonry` — the column-fill layout mode (Phase 1082)

`BoxLayout` carries a fourth case beside `Flex`, `Grid` and `Auto`. It names a FILL DIRECTION, which
is the one thing `Grid` structurally cannot say:

```json
{"id":"masonry-1","kind":{"$type":"Box","children":[…],"layout":{"$type":"Masonry","cols":3},"role":"Group"}}
{"id":"masonry-gap","kind":{"$type":"Box","children":[…],"layout":{"$type":"Masonry","cols":4,"gap":16},"role":"Group"}}
```

`cols` is REQUIRED; `gap` is an optional pixel spacing omitted at absence (rule 4), exactly as on
`Flex` and `Grid`.

**`Grid` fills by ROW, `Masonry` fills by COLUMN, and no value of any `Grid` field changes that.**
`Grid` carries `cols` and a `templateColumns` sizing function — both statements about how many
columns there are and how wide each is, neither a statement about the order children occupy them. So
a grid of children with unequal intrinsic heights leaves each row as tall as its tallest member, with
whitespace beneath the shorter ones. That is a legitimate look and is often the better one for
similarly-proportioned children; it is not masonry, and it is not reachable from masonry either.
This is why the mode is a fourth CASE and not a fifth field on `Grid`: a fill direction is not a
refinement of a track model.

**The realising CSS is NORMATIVE, and it is the multi-column family.** A rendering host that honours
`Masonry` MUST realise it with CSS multi-column layout — `column-count` carrying the declared `cols`,
and the declared `gap` reaching `column-gap`. On an HTML host that is:

```html
<div class="fuaran-layout-masonry" style="column-count:3">…</div>
```

Naming the mechanism rather than the intent is deliberate, and it follows §3.6.5's lesson: a slot
that declares a BEHAVIOUR and leaves the rendering to each host produces surfaces that agree on the
bytes and disagree on the page. Two mechanisms could plausibly serve here and they do not behave
alike, so the specification picks one.

**`grid-template-rows: masonry` is explicitly NOT the mechanism**, and a host MUST NOT substitute it.
It is the more natural-looking spelling and it is rejected on availability: it is not
deterministically supported across engines, so a document rendered through it would lay out as a
masonry on some readers' browsers and as an ordinary grid on others'. A layout mode whose rendered
result depends on which engine reads it is not a wire contract. Multi-column is chosen because every
engine implements it and because its behaviour is fully determined by the two properties the wire
carries.

**Children MUST NOT be split across a column boundary.** Multi-column layout fragments its content by
default, so a host that emits only `column-count` will cut a card, a picture or a paragraph block in
half down the page. A conformant host applies the break-avoidance rule to the container's direct
children (`break-inside: avoid`); the reference stylesheet does this on `.fuaran-layout-masonry > *`.
This is a render obligation, not a wire constraint — the bytes cannot carry it — but a host that
omits it has not rendered the declared layout.

**Reading order runs DOWN each column, not across the page, and that is a consequence authors must
weigh.** Multi-column fills the first column to the container's height before starting the second, so
document order and visual order agree column-wise and disagree row-wise. For a picture wall, where
each child stands alone, this is invisible. For content meant to be read in sequence it is not, and
`Grid` is the correct mode there. The specification states this rather than leaving it to be
discovered because it is the one respect in which `Masonry` is not a drop-in substitute for `Grid`.

**`cols` MUST be a positive integer.** Zero and negatives are a `WRONG_TYPE` at
`$.kind.layout.cols`, which is also what the published schema's `minimum: 1` says, so the two
expressions of the contract agree (the §3.6.4 `srcSet` width precedent). Zero is refused as firmly as
a negative and is the interesting half: `column-count: 0` is invalid CSS, so a container declaring it
would fall back to whatever the host's own stylesheet last said, and the wire would be carrying a
layout whose rendered result is host-defined.

**There is deliberately NO auto-column leniency here, unlike `Grid`.** §16 canonicalises a `Grid`
carrying no column spec to `{"$type":"Auto"}`, because the language already owns the concept the
author meant — the responsive auto-tile. A `Masonry` with no `cols` has no such case to be rewritten
into: `Auto` is a row-fill mode, so canonicalising to it would silently discard the author's entire
intent rather than recover it. The absence is a `MISSING_FIELD`, and a non-positive value is refused
rather than repaired.

**`Masonry` carries no `templateColumns`.** That field is a verbatim `grid-template-columns` sizing
function, and the multi-column model has no track list for it to name. The omission is what keeps
this case BOUNDED: every property a `Masonry` container can cause a host to emit is fixed by this
section, so the case opens no route for arbitrary CSS to enter the stack and adds no entry to the
escape-hatch inventory. `Grid`'s own `templateColumns` escape is unchanged and unaffected.

**Kind-class hook.** A `Group`-role box in this mode takes `fuaran-kind-masonry`, not
`fuaran-kind-grid-layout`. The two modes fill differently, so a host styling "the grid container"
must not catch both.

Fixtures: `nodes/masonry-1.json` (the minimum — `gap` omitted at absence), `nodes/masonry-gap.json`
(the gap slot present, which is otherwise unreachable on the wire), and
`reject/reject-box-masonry-nonpositive-cols.json` (`WRONG_TYPE` at `$.kind.layout.cols` — the zero
column count refused rather than canonicalised).

---

### 3.6.8 `Embed` — the sandboxed third-party embed (Phase 1111)

`Embed` is a Display kind carrying a document URL, a mandatory accessible title, an optional declared
aspect ratio, and a closed list of sandbox relaxations that is EMPTY by default:

```json
{"id":"embed-1","kind":{"$type":"Embed","src":{"$type":"Static","value":"https://player.example/embed/harbour"},"title":"Harbour restoration, part two"}}
{"id":"embed-permissions-1","kind":{"$type":"Embed","permissions":["AllowFullscreen"],"src":{"$type":"Static","value":"https://player.example/embed/harbour"},"title":"Harbour restoration, part two"}}
```

**A KIND, not a `Mount` variant — and the vocabulary charter's row for it said otherwise until this
phase.** `Mount` (§4o) composes a COOPERATING guest: a scope id, a declared message channel, a
capability request list, a host-side loader that produced the guest tree. A third-party page has none
of those and cannot acquire them, and widening `Mount` to admit an uncooperative third party would
weaken every guarantee `Mount` currently makes — so the two contracts, bidirectional cooperation and
default-deny isolation, take two kinds. It is equally not a `Media` variant: `Media` fetches an asset
and DISPLAYS it, decoded by the user agent's own codec into no scripting context, where an embed
fetches a document and lets it EXECUTE. That difference is why the source takes its own egress class
(§19.1) rather than reusing `Media`'s.

**`title` is REQUIRED, on `MediaSpec.label`'s argument one kind over.** A frame is a focus container a
reader tabs INTO, so there is no decorative embed the way there is a decorative image; a frame with no
accessible name is announced as "frame" and nothing else, telling a reader that something is embedded
and nothing about what. A host emits the resolved title as the element's `title` attribute, always. A
document omitting it is refused — `reject/reject-embed-missing-title.json`, `MISSING_FIELD` at
`$.kind.title` — because an invented title is a claim about somebody else's document.

**`permissions` is omitted at the EMPTY list, and empty means TOTAL DENIAL.** That polarity is the
design rather than a consequence of the omit rule: the wire-cheapest document is also the most
locked-down one, so the default a careless emitter produces is the safe one. `EmbedPermission` is a
BARE enum (§3.5), closed at `AllowScripts` / `AllowSameOrigin` / `AllowForms` / `AllowFullscreen`, so
an unrecognised token reports at the ELEMENT's own path with no `$type` suffix —
`reject/reject-embed-unknown-permission.json`, `UNKNOWN_DU_CASE` at `$.kind.permissions[0]`. A decoder
MUST NOT silently drop an unrecognised permission: that would turn a document asking for something
this vocabulary has no name for into a document asking for LESS, which reads as success.

**Two relaxations are excluded from the vocabulary rather than defaulted off, and are not reserved
either.** A top-level-navigation relaxation would let a framed document navigate the page that framed
it — the drive-by redirect — and a downloads relaxation would put a file-save prompt in a third
party's hands; neither is admitted and neither is a name a later phase should take. Popups, modals,
pointer lock, presentation and orientation lock have no recorded demand and ARE reserved as names a
later addition would use, which is the whole reason this is an enum rather than a set of booleans: a
fifth case is then a bare-string addition rather than a type replacement.

**`aspectRatio` REUSES `ImageAspect`.** The cases are pure layout ratios with nothing image-specific
in them, and the wire carries bare strings, so the type name reaches no document; minting a parallel
enum with identical cases would create two closed sets that must be kept in step, which is the defect
a separate type would be introducing rather than avoiding. It omits at `Natural` rather than being
optional, for the reason every other omit-at-default slot does: an option over an enum that already
contains `Natural` would give one fact two spellings.

**RENDER OBLIGATIONS.** Four, none of which the bytes can carry, all of them normative:

1. **The sandbox declaration is emitted ALWAYS, and EMPTY when nothing is granted.** Omitting the
   attribute on a permissionless embed produces the same markup as an unsandboxed frame, so the
   emission is unconditional rather than derived from the list being non-empty:

   ```html
   <iframe class="fuaran-embed" title="…" sandbox="" loading="lazy"
           referrerpolicy="strict-origin-when-cross-origin" src="https://…"></iframe>
   ```

2. **The tokens are emitted in the vocabulary's DECLARATION order, de-duplicated.** The wire preserves
   whatever order the document authored — the `tracks` rule (§3.6.6), not `srcSet`'s: a JSON array is
   ordered data and this format does not re-sort a document's own list. The determinism the emitted
   markup needs is established at RENDER time instead, so two documents naming the same set produce
   byte-identical markup. `AllowFullscreen` is NOT a sandbox token — it is a permissions-policy
   directive and rides `allow="fullscreen"`, emitted only where declared, because an empty `allow` is
   not the same statement as an absent one.

3. **`loading="lazy"` and a conservative `referrerpolicy` are unconditional.** There is deliberately no
   slot for either. The referrer policy is `strict-origin-when-cross-origin` and deliberately NOT
   `no-referrer`: several ubiquitous providers restrict playback by referring domain, so stripping the
   header outright breaks a legitimate embed, while sending the origin alone leaks no path and no
   query.

4. **A refused source OMITS the source attribute entirely.** This is the one place a refusal does not
   take §19 rule 6's substitute-`about:blank` route, and the reason is the element: an `<iframe>`
   pointed at a refusal URL RENDERS that page, where one with no source is a well-defined empty
   browsing context that fetches nothing. The refusal is still recorded, as the egress-refusal data
   attribute, so "nothing was declared" and "this was refused" stay different facts.

A declared `aspectRatio` is a CLASS on the frame (`fuaran-embed-aspect-sixteen-nine`, and the three
siblings); no value from the tree reaches a style attribute, which is the `Image` presentation rule
(§3.6.2) applied unchanged.

Fixtures: `nodes/embed-1.json` (the minimum — both optional slots at their identity, so neither
appears, and a host emitting `"permissions":[]` differs here and nowhere else),
`nodes/embed-aspect-1.json` (the declared ratio, which is what pins the `ImageAspect` REUSE: a host
that minted a parallel enum with the same case names round-trips its own emission perfectly and
diverges from the schema, where the slot `$ref`s `ImageAspect`), `nodes/embed-permissions-1.json` (one
permission, deliberately the one that does NOT ride the sandbox attribute, so a host that mapped the
whole enum onto sandbox tokens passes every other fixture and fails its render obligation on this
one), `reject/reject-embed-missing-title.json`, `reject/reject-embed-unknown-permission.json` (the
HTML token `"allow-top-navigation"` an author reaches for from memory — refused, because it names a
relaxation this vocabulary deliberately does not admit), and
`reject/reject-embed-permission-nonstring.json` (`WRONG_TYPE` at `$.kind.permissions[0]` — a bare
`true` refused rather than read as a present-and-enabled flag, since a host that coerced it would have
to invent WHICH permission it names).

---

### 3.6.9 `Combobox` — the typeahead / autocomplete field (Phase 1113)

`FormFieldKind.Combobox` is the searchable form of `Choice`. **The line a host and an emitter both
have to hold is one sentence:** a BOUNDED KNOWN set the reader scans is `Choice`; a LARGE, SEARCHABLE
or ASYNCHRONOUS set — or one that admits a value not on the list — is `Combobox`. The failure this
distinction exists to prevent is not an invalid document but a valid one: a `Choice` over two hundred
options parses, validates and renders on every host, and is unusable.

```json
{"$type":"Combobox",
 "allowFreeText":true,
 "onChange":"<closure>",
 "options":{"$type":"Static","value":[{"label":"France","value":"fra"}]},
 "value":{"$type":"Static","value":"fra"}}
```

**Members.** `options` is a `Binding<SelectOption list>` and is the case's only REQUIRED member — a
combobox with no option source is not a control. `value` is a `Binding<string>` whose absent `Static`
payload is "no selection", and `onChange` carries `string option`: **both are `Choice`'s, deliberately
and normatively.** The constrained combobox IS a searchable select, so a document that migrates
between the two changes its `$type` and nothing else, and a host that implemented a different value
contract here would break exactly that migration. With free text admitted, an empty entry is genuinely
no value, so it is `null`/absent rather than `""` — one fact, one spelling.

**`allowFreeText` omits at `false`, and the polarity is load-bearing.** The SHORTEST combobox document
is the CONSTRAINED one: an emitter that says nothing gets the shape a `Select` would have had, and
admitting values outside the option set is the thing it has to ask for. A host MUST read an absent
`allowFreeText` as `false`; a present member of any type other than boolean is `WRONG_TYPE` and MUST
NOT be coerced — the slot decides whether off-list values are admitted, and a lenient truthiness read
would widen the field on `"no"` and `"false"` alike.

**An asynchronous suggestion source needs no vocabulary of its own.** A `Binding.Query` in the
ordinary `options` slot IS the async feed, resolved by the same machinery every other query-bound slot
uses; `dependsOn` gives it the dependency edge. Nothing in this case names a request, a debounce or a
minimum query length.

**Render obligations (normative, both tiers).**

1. **Nothing on the wire names a keystroke.** Arrow / Enter / Escape / Home / End, the popup, the
   highlight and the option-to-value mapping are the RENDERER's affordance under the affordance→op
   rule. A host MUST NOT expect a document to configure them and MUST NOT add wire vocabulary for
   them.
2. **A client-tier host implements the WAI-ARIA combobox pattern**: `role="combobox"` on the text
   input with `aria-expanded`, `aria-controls` naming the listbox, `aria-autocomplete="list"`, and
   `aria-activedescendant` naming the ACTIVE option (absent when none is). **Focus stays on the
   input** — the listbox and its options are not focus stops, which is what lets a reader hear the
   highlighted option while still typing.
3. **A static (no-script) host MUST still produce a working control.** The floor is a native
   `<input type="text" list="…">` bound to a `<datalist>` of the resolved options; that pair is a
   combobox to the user agent, which supplies the popup, the filtering, the keyboard interaction and
   the accessibility semantics itself. A static host **MUST NOT** emit hand-written
   `role="combobox"` / `aria-expanded` on that input: a static `aria-expanded="false"` that can never
   become `true` replaces the user agent's correct semantics with a claim inert markup cannot keep.
4. **`allowFreeText = false` is not enforceable by any static host, and MUST NOT be claimed as if it
   were.** A `<datalist>` is a suggestion list; HTML has no native membership constraint for one. A
   client tier restoring the committed value on an unmatched entry is an AFFORDANCE. Per §22's
   standing posture, client validation is not a trust boundary: **a host that accepts submissions
   MUST re-check membership server-side** for a combobox that declared `allowFreeText = false` over a
   resolvable option set, exactly as it re-checks every other declared constraint.

Fixtures: `nodes/form-combobox-static.json` (a static option source with `allowFreeText` OMITTED —
which is what pins the default's polarity: a host reading absence as "free text admitted" round-trips
these bytes perfectly and is wrong about what the document permits),
`nodes/form-combobox-query.json` (the `Query`-bound suggestion source, declarative — no `onChange` —
and with the `value` slot omitted so the field auto-binds `State("city")` exactly as a `Choice`
would), `nodes/form-combobox-freetext.json` (`allowFreeText` true, carrying a value that matches NO
option, which is the state a constrained combobox can never be in), and
`reject/reject-combobox-allowfreetext-nonbool.json` (`WRONG_TYPE` at
`$.kind.fields[0].kind.allowFreeText` — a string refused rather than coerced).

---

### 3.6.10 `FileUpload` — drop target and paste ingestion (Phase 1115)

`FileUploadSpec.dropTarget` and `.acceptPaste` name two additional INGRESS ROUTES onto a control that
already has one. **Neither names a gesture.** Under the affordance→op rule the wire names a capability
on the node that hosts the gesture and consumes its effect; the drag-over, the drop, the paste, the
visible drop state and the drag image are the RENDERER's, and nothing here names an event, a MIME
negotiation or a keystroke.

```json
{"$type":"FileUpload",
 "accept":[".csv","text/csv"],
 "dropTarget":true,
 "label":"Drop a spreadsheet",
 "multiple":true,
 "onSelect":"<closure>"}
```

**Both members omit at `false`, and the polarity is load-bearing.** The SHORTEST upload document is
the plain picker — which is exactly what every document written before this revision says — and each
route is something an emitter has to ask for. A host MUST read an absent member as `false`; a present
member of any type other than boolean is `WRONG_TYPE` and MUST NOT be coerced. The slot decides
whether a whole ingress route exists, absence already spells the safe answer, and a lenient truthiness
read would open a drop target on `"no"` and `"false"` alike.

**The two routes resolve through the EXISTING selection path.** A dropped or pasted file is the same
selection a picked one is: it reaches `onSelect` with the same `FileSelection` shape, and no new
handler slot, no new `Action` case and no new server-driven event name is introduced. `accept`
filtering applies to all three routes identically — the user agent applies it to the picker before the
reader chooses, and a host applies it itself on the two routes the picker is not on. `multiple` bounds
all three: a control that did not declare it takes ONE file however the file arrived.

**Render obligations (normative, both tiers).**

1. **A declared route is ADDITIONAL, never a replacement.** The `<input type="file">` and its label are
   emitted whatever the document declares. A host that replaced the picker with a drop zone would ship
   a pointer-only control — there is no keyboard equivalent of a drag, and none is invented here
   because the picker already is one.
2. **A client-tier host writes ingested files into the control's own file input** and lets that input's
   ordinary `change` fire, rather than calling the selection handler directly. This is what makes the
   three routes one path: the user agent renders the accepted filenames in its own file-input chrome,
   so a reader sees a dropped file exactly as they see a picked one; and any host mechanism that reads
   the selection off the element — a server-driven tier performing a file-body read, for instance —
   sees an ingested file with no changes of its own.
3. **A file `accept` refuses is not silently swallowed.** On the picker the user agent filters before
   the reader commits, so a refused file never appears; on these routes the reader has already
   committed the gesture, so a host MUST surface the refusal in the control — the reference tier emits
   a `role="status"` line naming how many files were turned away. A host MUST also consume the gesture
   even when every file was refused, so the browser's own default action (navigating to the dropped
   file) does not fire.
4. **A paste is consumed only when it CARRIES FILES.** A text paste keeps its default action, so an
   editable descendant is unaffected.
5. **A static (no-script) host renders the PLAIN PICKER, and that is the conforming answer.** Both
   routes require an event listener, and no CSS observes a drag, so there is no inert markup that could
   honour them; emitting a drop zone a no-script host cannot wire would be an invitation the document
   cannot honour. The floor is therefore the control every host already rendered — a fully working
   upload — and a static host MAY record each declared route in a data attribute (the reference tier
   emits `data-fuaran-upload-drop` / `data-fuaran-upload-paste`) so the declaration is visibly read
   rather than dropped. That marker is **not** coverage and no host may treat it as such.

Fixtures: `nodes/upload-1.json` (both members OMITTED — the plain picker, and what pins the polarity:
a host reading either absence as "route admitted" round-trips these bytes perfectly and is wrong about
what the document permits), `nodes/upload-drop-1.json` (`dropTarget` with `acceptPaste` omitted, over a
populated `accept`), `nodes/upload-paste-1.json` (`acceptPaste` with `dropTarget` omitted, over
`image/*` — the wildcard-MIME arm of the filter), and
`reject/reject-upload-droptarget-nonbool.json` / `reject/reject-upload-acceptpaste-nonbool.json`
(`WRONG_TYPE` at `$.kind.dropTarget` and `$.kind.acceptPaste`; a string and a number refused rather
than coerced, vectored separately because they are separate decoder arms).

### 3.6.11 `Modal` — the modality, and the anchored `Popover` (Phase 1119)

`ModalSpec.modality` names WHICH overlay the node is. The axis is whether the surface **blocks the
page**, and it has exactly two answers, so the enum has exactly two cases:

| `modality` | What it is |
|---|---|
| `"Modal"` (the default, **omitted** on the wire) | A **blocking task surface**. It sits over a scrim, it claims the rest of the page is inert, and the reader finishes it or abandons it before the page continues. |
| `"Popover"` | A **transient anchored surface**. No scrim, no focus trap, no inertness claim; it belongs to the node named by `anchor`, and an ordinary interaction elsewhere dismisses it. |

`anchor` is a **NodeId** — the id of the node the popover is positioned against. It is meaningful for
`"Popover"` only.

```json
{"$type":"Modal",
 "anchor":"swatch",
 "children":[{"id":"picker","kind":{"$type":"Markdown","text":"Pick one"}}],
 "heading":"Choose a colour",
 "modality":"Popover",
 "open":{"$type":"State","key":"swatchOpen","defaultValue":false}}
```

**Nothing here names a pixel.** There is no placement token, no offset, no delay, no flip strategy,
no keystroke and no event name. Where the surface is put, which way it flips when the viewport runs
out, how far it sits off its anchor and which gestures close it are all the RENDERER's, under the
affordance→op rule: a document says WHAT the surface is and WHICH node it belongs to, never how it
is placed.

**Normative rules.**

1. **`modality` is omitted at `"Modal"`.** An emitter MUST omit the member for a blocking dialog, and
   a decoder MUST restore `"Modal"` on absence. This is what makes every pre-1119 modal document
   byte-unchanged and behaviour-unchanged.
2. **A `modality` outside the pair is `UNKNOWN_DU_CASE`; a non-string `modality` is `WRONG_TYPE`.**
   Neither is coerced and neither falls back. Absence already spells the safe answer, so a decoder
   that recovered from an unreadable value would turn an intended popover into a page-blocking dialog
   — the worst available outcome, and a silent one.
3. **`aria-modal="true"` is emitted for `"Modal"` and for nothing else.** The attribute asserts that
   the rest of the page is INERT; on a non-blocking surface that assertion is false, and a false
   inertness claim is worse than none. It is **omitted entirely** rather than emitted as `"false"`:
   `false` is already the ARIA default, so writing it adds no information and invites a reader to
   think a claim was made and denied. **Both modalities carry `role="dialog"`** — what changes is the
   claim, not the kind of thing the surface is. This obligation is the render-fidelity claim
   `aria-modal-only-when-blocking`.
4. **A `"Popover"` emits no scrim element**, and a host MUST NOT make the page behind it inert,
   because it is not.
5. **A `"Popover"` traps no focus.** A host MUST leave the reader free to `Tab` out. A transient
   surface that captured the keyboard would be a keyboard trap (WCAG 2.1.2) in every case where the
   reader did not want it.
6. **Light dismiss.** Where a `"Popover"` is `dismissable`, a host that runs script MUST dismiss it
   on `Escape` and on a pointer interaction outside both the surface and its anchor, through the same
   path `onDismiss` / the `open` write-back default already takes — never a second dismiss route. The
   ANCHOR is excluded deliberately: it is normally the control that opened the surface, and a dismiss
   on its own pointer-down would race the open it is about to perform.
7. **The static floor is the surface IN FLOW at the node's own document position.** A no-script host
   cannot measure an anchor, so it cannot place a surface against one; what it emits is the popover
   where the node sits, with no positioning of any kind, no scrim, and a closed one held behind
   `[hidden]` exactly as a closed modal is. **An emitter that wants the static render to read
   correctly places the popover node immediately after its anchor** — that is the whole of the
   authoring contract, and it is why the floor is honest rather than a gap. A host MAY record the
   declared anchor in a data attribute (the reference tier emits `data-fuaran-popover-anchor`) so the
   declaration is visibly read rather than dropped; that marker is **not** coverage and no host may
   treat it as such.
8. **An `anchor` that names no node in the tree is a VALIDATOR concern, not a decode failure**, and
   so is a `"Popover"` that declares none. The wire admits any string, because whether an id resolves
   is a fact about the WHOLE tree and no per-node decoder can answer it; the reference validator
   reports both as one Warning (FUARAN122), and an `anchor` on a `"Modal"` — a dead declaration
   nothing reads — as another (FUARAN123). Refusing either at decode would make a well-formed
   document unreadable in order to say something a validator says better.

**Choosing between the three transient surfaces.** `Tooltip` (§3.6, the node-level trait),
`Popover` and `Modal` are chosen at emission time and are easy to confuse, so the boundary is stated
in one sentence: **a hint about something already on screen is the `Tooltip` trait; an anchored
interactive surface, opened from something the reader pointed at, is a `Popover`; a blocking task
that must be finished or abandoned before the page continues is a `Modal`.** The error directions
are not symmetric — a `Modal` where a `Popover` was meant blocks the page and traps focus, which a
reader can at least see is wrong; a `Popover` where a `Modal` was meant lets the reader wander off
mid-task with nothing to stop them, and nothing reports it.

Fixtures: `nodes/modal-1.json` (both members OMITTED — the pre-1119 document, byte-unchanged, and
what pins the polarity), `nodes/popover-anchored-1.json` (the interactive shape — `modality` present,
an `anchor`, a state-bound `open`), `nodes/popover-open-1.json` (the SSR floor — a statically-open
popover, the executable form of rule 7), and `reject/reject-modal-modality-unknown.json` /
`reject/reject-modal-modality-nonstring.json` (`UNKNOWN_DU_CASE` and `WRONG_TYPE` at
`$.kind.modality`, vectored separately because they are separate decoder arms).

---

### 3.6.12 `Tree` — recursive disclosure with tree semantics (Phase 1120)

`Tree` is a Display kind carrying a hierarchy of ROWS and, optionally, the names of the two State
slots through which a reader opens rows and selects one. Its rows are `TreeItem` records — not
`Node`s — and `TreeItem.children` is a list of the same record, which makes this the format's first
**self-referential** shape.

```json
{"id":"tree-1","kind":{"$type":"Tree","items":[{"children":[{"id":"cocoa","label":"Cocoa"},{"id":"yarn","label":"Yarn"}],"id":"goods","label":"Goods"},{"id":"ledger","label":"Ledger"}]}}
{"id":"tree-expanded-1","kind":{"$type":"Tree","expandedStateKey":"openRows","items":[{"children":[{"children":[{"id":"manifest","label":"Manifest"}],"id":"1823","label":"1823"}],"icon":"folder","id":"archive","label":"Archive"}]}}
```

**`TreeItem`.** `id` and `label` are required; `children` omits at the EMPTY LIST and `icon` when
absent. A leaf therefore carries two keys and nothing else, which is most of a real hierarchy — a
host emitting `"children":[]` on a leaf produces different bytes for most of a file listing.

`id` is required because it is what the two State slots NAME. `label` is a `TextSource` because it
is content — authored, translated, bindable.

**The two State slots, and what they hold.** This kind carries no `expandable` and no `selectable`
boolean, and none is coming: a behaviour the reader drives is declared as a named State key that the
host both writes and reads, and a flag with no key behind it is a decorative control writing state
nothing reads. The slot shapes are fixed HERE, because a host reading them must not have to guess:

| Slot | The State value it names | Absent means |
|---|---|---|
| `expandedStateKey` | a JSON **array of row ids** — the rows currently open | the tree renders FULLY EXPANDED and does not toggle |
| `selectionStateKey` | a bare **row-id string** — the selected row | the tree does not select, and emits no `aria-selected` |

An array rather than a map of booleans, because the question a host asks is set membership and a set
has one spelling where a map has two for "closed". A value of any other shape reads as *empty* /
*none* rather than as an error: this is a host's own state slot, not a wire document, so there is
nothing here to refuse, and refusing would blank a tree over a value the reader never authored.

**A tree naming no `expandedStateKey` renders fully expanded**, which is the same reading that lets
a grid honour a declared initial order while offering no interactive sorting: an initial
presentation without a reader-driven affordance is a legitimate shape, and it is the only reading
under which such a tree shows its content at all.

**Row ids MUST be unique within one tree — and that is an EMIT-side obligation, not a decode
refusal.** It is §8.1's position for `NodeId`, and it transfers for §8.1's own reason: duplicate
detection is a whole-tree property, a decoder streaming a document is not required to carry the id
set, and there is no error code for it. A repeat makes both State slots ambiguous — expanding one
row opens two, and a restored selection lands on whichever the host reached first — so the
obligation sits with the emitter and with the whole-tree gates that see a document entire. The
reference host reports it as `FUARAN126` at pre-emit validation. A decoder MAY refuse a duplicate
where its shape makes detection free; a decoder that accepts one is still conformant.

**Item nesting is bounded on its OWN axis** (§21.5): a whole hierarchy lives inside one node, so it
consumes no node depth at all, and at roughly two JSON levels per row it is nowhere near the
syntactic bound either. The `MaxDepth` figure applies to item nesting counted separately, on the
`TreeOp.Batch` precedent. Fixtures: `nodes/limit-tree-item-depth-at-max.json` and
`reject/reject-limit-tree-item-depth.json`.

#### Render obligations (normative; none of them expressible in bytes)

A conformant rendering host MUST:

1. **Emit the ARIA tree pattern.** A container with `role="tree"`, rows with `role="treeitem"`, and
   a nested `role="group"` for each open row's children. Every row carries `aria-level`,
   `aria-setsize` and `aria-posinset`.
2. **Emit `aria-expanded` on rows that HAVE children, and on no others.** On a leaf the attribute
   asserts a collapsed subtree that does not exist, and assistive technology announces such a row as
   closed — a reader told there is more when there is not.
3. **Emit `aria-selected` only where `selectionStateKey` is named.** A tree that never selects must
   not declare a selectable widget with nothing selected.
4. **Give the widget ONE tab stop.** Exactly one visible row carries `tabindex="0"` and every other
   carries `tabindex="-1"`; the arrow keys move focus WITHIN the widget. This is the obligation the
   kind exists for — a composition of independently focusable containers is N tab stops, and no
   arrangement of them produces one. The focusable row is the selected row when it is visible, else
   the first visible row, so a server rendering and a client's first frame agree.
5. **State the accessible name rather than leaving it to be computed.** A `treeitem` owns its child
   group, so a name computed from contents reads the whole branch out as the row's own name. The
   stated name MUST be the row's own visible label.
6. **Bind all six keys on an interactive host**: `Down`/`Up` move to the next/previous visible row;
   `Right` on a CLOSED parent opens it and stays put, and on an open parent moves to its first
   child; `Left` on an open row closes it and otherwise moves to its parent; `Home`/`End` move to
   the first/last visible row. The two-press `Right` is deliberate — the reader sees what they
   revealed before being moved into it.
7. **Reach the whole hierarchy without script.** A server rendering emits the same elements, the
   same ARIA and the same roving tabindex, with `aria-expanded` reflecting the statically-resolvable
   expanded state. Movement is the interactive host's addition over that identical DOM, never a
   precondition for the document being readable.
8. **Derive nothing else from a row.** A host MUST NOT infer expandability from anything but the
   presence of children, and MUST NOT keep a per-row expansion state of its own beside the named
   key — a shadow copy is free to disagree with the slot every other row is drawn from.

**Host adoption.** The reference host (`fuaran`) emits, decodes and renders the kind and enforces
the item-depth bound; every other codec host in the §11.0 roster is **pending** until its own
change-set lands, on the §11 step-5 terms. A pending host is not exempt, and the failure mode here
is louder than for a field addition: a document carrying no `Tree` is unaffected, but one that
carries a `Tree` meets `WRONG_NODE_KIND` on a pending host — refused outright rather than silently
degraded, which is the correct behaviour for an unknown KIND and is why a kind's adoption cost is
the one §11.2 vocabulary attestation exists to make visible.

Fixtures: `nodes/tree-1.json` (two levels, no State key — static and fully expanded, and what pins
the leaf omission), `nodes/tree-expanded-1.json` (three levels, the expansion key named, one `icon`),
`nodes/tree-selection-1.json` (the selection key AND the handler sentinel, both declared), and
`reject/reject-tree-item-missing-label.json` / `reject/reject-tree-item-missing-id.json` /
`reject/reject-tree-nested-item-missing-id.json` (`MISSING_FIELD`, the third one level DOWN, because
a host whose child walker is looser than its root walker passes the other two).

### 3.6.13 `DataGrid` — cross-container transfer (Phase 1123)

`DataGridSpec.transferOutKey` and `.transferInKey` are the two sides of ONE shared State key, and
between them they say exactly one thing: **these grids exchange rows.** A grid declaring
`transferOutKey` K may RELEASE rows onto K; a grid declaring `transferInKey` K ACCEPTS rows arriving
on it; a grid declaring both with one K does each. Nothing else is named — not the drag, not the drop,
not the drag image, not the keyboard route, not the visible drop state.

This is the first pair in the format whose subject is a RELATION BETWEEN TWO NODES rather than one
node's own behaviour, and the affordance→op rule is extended for it in exactly one clause: where a
gesture spans two nodes, the wire names the capability on BOTH ENDS as a shared key each declares its
own side of, and the effect is one record written to that key. Every other node-local rule is unchanged.

```json
{"$type":"DataGrid",
 "columns":[{"field":"card","kind":{"$type":"Text"},"label":"Card"}],
 "rowKeyField":"card",
 "source":{"$type":"State","key":"board-todo"},
 "transferInKey":"board",
 "transferOutKey":"board"}
```

**Both members are optional and emitted only when present (rule 4)**, so a grid declaring neither is
byte-identical to every grid written before this revision. A present member of any type other than
string is `WRONG_TYPE` and MUST NOT be coerced: the slot names a STATE KEY, so an ordinal or a boolean
names no key, and a grid identified by position could not be paired with by any other grid.

**TWO members and not one symmetric key**, because the one-way ends are ordinary: an archive column
that accepts and never releases, a Done column that releases nothing back. A single key would make
every declaration bidirectional and those documents inexpressible. Neither carries the `-StateKey`
suffix the sibling behaviour fields do (`sortStateKey`, `pageStateKey`, `editStateKey`), and that is
deliberate: that suffix marks a key a grid both writes AND READS to change its own presentation, and
neither end reads this one for its own presentation.

#### The transfer record

A drop writes ONE object to the shared key. Its shape is fixed here, exactly as the sort descriptor's
is, so two hosts cannot disagree about what a transfer said:

```json
{"itemId": "<row identity>", "from": "<source node id>", "to": "<target node id>", "index": 0}
```

All four members are ALWAYS present. `itemId` is the moved row's identity, projected through the
`rowKeyField` contract the grid already carries. `from` and `to` are **NodeIds** — identity within the
tree, never store addresses. `index` is the **0-based** position the row took in the receiving grid's
full row set, and it is written even when it is `0`: a record that omitted it at the top of a list
would be indistinguishable from one that failed to state a position at all.

A host MUST NOT trust a value it finds at the key. A descriptor that is absent, not an object, or
missing any member is not a transfer and MUST be ignored — the same posture `sortStateKey` and
`pageStateKey` already take, where a malformed descriptor reads as the honest default rather than as
an arbitrary action.

**Row identity is `rowKeyField`, and no second identity vocabulary is minted.** The closure form
`rowKey` crosses the wire as `"<closure>"` and carries no projection, so a decoded transfer end
naming only a closure has nothing to put in `itemId`. That decodes successfully — a per-object codec
judges no relation between siblings — and is refused pre-emit (`FUARAN130`), which is where a shape
that decodes but cannot describe what it did belongs.

**Render obligations (normative, both tiers).**

1. **The record is written on EVERY transfer, whatever either end's source shape is.** It is the one
   part of a transfer that is promised unconditionally, and it is what makes the capability reach the
   case it exists for: the canonical board's columns are filtered views over one collection, which
   have no writable slot at either end, so on those documents the record IS the whole outcome and the
   application applies it.
2. **A host that CAN apply a half MUST apply it.** Each end commits through the destination that end
   already declares — a declared `editStateKey`, else the grid's own `source` when that source is a
   direct `State` binding — so the source loses the row and the target gains it with no application
   wiring at all. **No second write path is introduced**: a transfer is a write of each end's whole
   rows value, exactly as a reorder and an edit are. An end with no writable destination is simply
   not applied; the record still names what the reader asked for.
3. **A grid never transfers to ITSELF.** A two-way column declares both ends of one key, so a drop on
   the grid the drag began in satisfies the key on both sides — and that gesture is a REORDER, which
   `reorderable` already owns. A host MUST route it there, and MUST NOT write a transfer record for it.
4. **The gesture has a keyboard equivalent, and it is not optional.** A drag has no keyboard analogue
   and none is invented; what a host MUST provide is a SECOND ROUTE to the same effect. The reference
   tier lifts a row with `Control+X` on its row handle, places it with the receiving grid's own place
   control, and positions it from there with `reorderable`'s arrow keys — two affordances that between
   them reach every position the pointer reaches. A host MAY choose a different route; a host that
   provides none has shipped a pointer-only capability.
5. **The route is announced and advertised.** The chord is named on the handle (`aria-keyshortcuts`)
   and every transition — lifted, placed, cancelled, and refused-because-nothing-is-lifted — is
   announced through a live region. An undiscoverable shortcut is a fake affordance, and a lift with
   no announcement is a mode change a screen-reader user cannot detect.
6. **A static (no-script) host renders the grid EXACTLY as it renders one declaring neither member,
   and that is the conforming answer.** A transfer is a gesture plus state writes, and a static
   document has neither; emitting an inert handle or an inert place control would advertise a move the
   page cannot perform. The declaration still rides the wire to a tier that can act on it.

**A declared end whose counterpart is absent from the tree is a dead pairing** and is refused pre-emit
(`FUARAN129`), from either side: an accepting grid nothing releases to is a drop zone no drag can
reach, and a releasing grid nothing accepts from is a handle with nowhere to go. It cannot be a decoder
rule — whether ANY OTHER grid names the key is a whole-tree question and a per-object codec sees one
grid — which is the same split `pageSize`-without-`pageStateKey` already carries.

Fixtures: `nodes/transfer-board.json` (the canonical corner — two two-way columns and a one-way
`archive` that declares `transferInKey` ALONE, which is also what pins the omission polarity: the
archive's bytes carry no `transferOutKey` key at all), and
`reject/reject-wrongtype-grid-transfer-in-key.json` /
`reject/reject-wrongtype-grid-transfer-out-key.json` (`WRONG_TYPE` at `$.kind.transferInKey` and
`$.kind.transferOutKey`, vectored separately because they are separate decoder arms).

**Host adoption.** Recorded here on the §11.0 convention: the reference F# host implements the codec,
the pre-emit rules and every render obligation above. Every other codec host in the §11.0 roster is
**pending** until its own change-set lands, on the §11 step-5 terms. A pending host is not thereby
exempt — it owes the behaviour and has simply not made its answer visible.

---

### 3.6.14 `Action.Print` — the payload-free action (Phase 1124)

`Action.Print` says one thing and takes nothing to say it: **open the reader's own print dialogue.**

```json
{"$type":"Print"}
```

That is the complete encoding. It is the format's first **payload-free `Action` case**, and the
emptiness is the specification rather than an omission in it. Printing has parameters — page size,
margins, orientation, sheet range, copies, which printer — and every one of them belongs either to the
host's page setup or to the dialogue the reader is looking at when the action fires. A document may
therefore ask for the dialogue and may say nothing about what happens in it.

**A member beside `$type` is `WRONG_TYPE` and MUST NOT be ignored**, at the path of the offending
member. This is the one `Action` arm that is strict about unrecognised members, and the asymmetry is
deliberate: everywhere else in this format an unknown member is one the reading host has not learned
yet, and keeping it on re-encode while ignoring it on decode is the forward-compatible answer (§15.8).
Here there is nothing to learn. A host that
accepted `{"$type":"Print","pageRange":"1-3"}` and printed everything would leave the emitter believing
it had constrained a printing it had not constrained, and no error anywhere would say otherwise. Vector:
`reject/reject-action-print-with-payload.json`.

**Wire survivability: survivable, trivially** (§5.1) — there is no slot for a closure to hide in, so the
decode of an encode is the value itself on every host.

**It composes like any other action.** `Chain` carries it, and the corpus fixture
(`nodes/button-print.json`) places it inside one deliberately: a bare `Print` exercises the case, where
a `Print` beside a sibling exercises what a memberless object can actually break — an encoder that
emits `{}` for a case with no fields, or a decoder that requires at least one member, fails differently
in a list than alone.

**What this case does NOT do, and what carries those obligations instead.** It does not describe the
paged rendering: which subtrees stay whole, which start a fresh page, and whether a grid repeats its
header are `BoxSpec.keepTogether` / `.breakBefore` / `DataGridSpec.keepRowsTogether` / `.repeatHeader`
(the "Print break control" members, Phase 1473), and they apply whether the reader printed through this action or
through the browser's own menu — which is the point: a printed page must be correct without any action
having been raised at all. It does not select medium-conditional content either; a document showing one
thing on screen and another on paper is a `Switch` over a host-supplied binding, not vocabulary here.
And it names no target: `Print` prints the page, never a subtree of it, because a subtree is something
the host already holds and can select for itself.

**Host obligation.** A host performs `Action.Print` by asking its own platform to print the rendered
document — on a browser host, `window.print()`. Three properties are normative:

1. **It is user-visible and user-cancellable.** The obligation is to raise the platform's own dialogue,
   never to print silently. A host with no interactive print path performs nothing.
2. **Nothing is reported back.** The action yields no value, no callback and no event: a host MUST NOT
   tell the tree whether the reader printed, cancelled, or what they chose. A server-driven host
   therefore ships the effect one way and receives no response to it.
3. **A host that cannot print performs nothing, and refuses nothing.** Printing is an act of the
   machine the document is being READ on. A server rendering the document has no printer, but the
   reader's browser does, so a server-driven host **lowers** the effect to its client rather than
   treating it as unserviceable; a host with no display at all simply does nothing, exactly as it does
   with any other affordance it cannot present.

**Host adoption.** Recorded here on the §11.0 convention: the reference F# host implements the codec,
the strict-member refusal and the render obligations above. Every other codec host in the §11.0 roster
is **pending** until its own change-set lands, on the §11 step-5 terms. A pending host is not thereby
exempt — it owes the behaviour and has simply not made its answer visible. Note the failure mode a
pending host presents here is unusually quiet: `{"$type":"Print"}` is the shape a lenient decoder is
most likely to accept and then do nothing with, so the §11.2 vocabulary attestation is what makes an
unimplemented case visible rather than the reject leg.

---

### 3.6.15 `DataGrid` — the export affordance (Phase 1125)

`DataGridSpec.exportable` is a `bool`, omitted at `false`, and it says exactly one thing: **this
grid's rows are the reader's to take.** Nothing else is named — not the file format, not the file
name, not the control, not the gesture that reaches it, and not which rows.

```json
{"id":"grid-exportable-1","kind":{"$type":"DataGrid","columns":[…],"exportable":true,"rowKeyField":"reference","source":{"$type":"Query","name":"settlements"}}}
```

It is the grid-behaviour rule (§3.6.9) reached by a node that writes no state. Every other member of
that family — `sortStateKey`, `pageStateKey`, `editStateKey` — names a State key because the behaviour
it declares WRITES something the grid then reads back, which is why a bare `sortable` / `pageable`
boolean is refused there. An export writes nothing: it produces a file and returns nothing to the
tree, so there is no key it could name, no descriptor whose shape this specification would have to
fix, and no reader of that key to disappoint. The boolean is the whole declaration.

**Host obligation.** A host that admits this member and can present a control performs three things.
Each is normative, and the third is the one a host is most likely to get wrong in a way that looks
right.

1. **The control is the GRID's.** A host draws the export affordance as part of the grid, and a
   conforming host does not require the document to supply a button. This is the same rule the pager
   follows and for the same reason: the control that serialises the rows and the grid that holds them
   must not be able to come apart.
2. **What it exports is what the HOST HOLDS FOR THAT GRID, as the reader is seeing it** — the grid's
   resolved rows in their current order, projected through the columns the document declared, in the
   order it declared them. A host that has sorted the rows for the reader exports them sorted. A host
   that has PAGED them exports the whole resolved set and not the page on screen.
3. **A host that holds only part of the data says so, and exports only what it holds.** Where the row
   source is host-paged — a `Query` whose `dependsOn` names the page key, §3.6.9 — the client holds one
   page, and a control that offered *export* without qualification would promise a dataset it cannot
   deliver. The obligation is to name the scope in the control's accessible name. **A full-dataset
   export over a paged source is host chrome and is deliberately outside this format:** the tree cannot
   substantiate data it does not hold, and a member asking a host to fetch every page would be asking
   the document to describe a fetch rather than a rendering.

**Cell text.** A cell is exported as the text the reader is looking at: the column's own value
projection, rendered through the column's own declared `format`. This is stated normatively because
the alternative is defensible and would produce different bytes — exporting the underlying number or
timestamp would hand back a file matching neither what the reader sees nor what the source would
serve, and a host that chose it would diverge from every other host with nothing in the corpus to
catch it. The consequence is accepted rather than hidden: a currency-formatted column exports as text
a spreadsheet will not sum.

**No new delivery instruction.** Handing the file over uses whatever mechanism the host already has
for a download — on a browser host, a url and a suggested name. Nothing is added to the
client-effect vocabulary for this member.

**Nothing is reported back.** The export yields no value, no callback and no event: a host MUST NOT
tell the tree whether the reader kept the file. It is therefore, like `Action.Print`, an effect the
tree cannot use to observe the reader.

**A host that cannot export draws nothing.** A rendering with no scripting and no way to make a file
— a static server rendering, an email projection — emits the grid exactly as it emits a grid that
declares nothing, and specifically **does not** emit an inert control. An export button that cannot
export is worse than an absent one: it reads as a broken page rather than a degraded one. The
declaration still rides the wire to whatever tier can act on it.

Pre-emit: a host's authoring tier SHOULD report an `exportable` grid that names no row source, and one
that declares no columns (the columns are the file's fields, so with none the file has none). A grid
whose source merely RESOLVES to no rows is NOT a defect — the export of an empty grid is a header
record, which is a true statement about the data.

Fixtures: `nodes/grid-exportable-1.json` (the canonical shape — one new member and nothing else, so a
decoder that dropped it could not round-trip), and
`reject/reject-wrongtype-grid-exportable.json` / `reject/reject-wrongtype-grid-exportable-number.json`
(`WRONG_TYPE` at `$.kind.exportable`, two shapes because a decoder can refuse one non-boolean and
accept another). Omission polarity is pinned by every other grid fixture in the corpus, whose bytes
carry no `exportable` key at all.

**Host adoption.** Recorded here on the §11.0 convention: the reference F# host implements the codec,
the pre-emit rule and every render obligation above. Every other codec host in the §11.0 roster is
**pending** until its own change-set lands, on the §11 step-5 terms. A pending host is not thereby
exempt — it owes the behaviour and has simply not made its answer visible. The failure mode a pending
host presents here is a quiet one, as with `Action.Print`: a lenient decoder accepts the boolean and
draws nothing, so a reader is silently denied their data and no leg goes red — the §11.2 attestations
and this row, not the reject leg, are what make an unimplemented member visible.

---

### 3.6.16 `Action.WriteToClipboard` — the payload is a `TextSource` (Phase 1126)

`Action.WriteToClipboard`'s `text` member is a **`TextSource`**, not a bare string. The reader may
therefore be given a value the tree computed — a figure in the grid in front of them, a link the
session holds — and not only a literal the author typed at authoring time.

```json
{"$type":"WriteToClipboard","text":"https://example.com/share/abc123"}
{"$type":"WriteToClipboard","text":{"$type":"Bound","binding":{"$type":"State","key":"shareUrl"}}}
```

**Both of those are canonical, and the first one is not a legacy spelling.** `TextSource.Literal`'s
canonical form is the bare JSON string (§3.6's first 0.2.0 exception), so every document written
before this member widened carries bytes the encoder still emits and the decoder still reads — the
widening is source-breaking for a host's own construction sites and **wire-neutral**. What is new is
the second shape. The explicit `{"$type":"Literal","text":…}` envelope normalises down to the bare
string here exactly as it does at every other text slot (§16;
`lenient/lenient-1126-clipboard-literal-envelope.json`).

**A `text` that is neither a string nor a `$type`-tagged `TextSource` is `WRONG_TYPE`** at
`$.…​.text`, and a host MUST NOT coerce it. Vector:
`reject/reject-wrongtype-clipboard-payload.json`. The refusal carries more weight at this slot than
at an ordinary label: a host that read the widening as "this member is now open" would put a JSON
literal on the reader's clipboard, and a clipboard is a channel the reader later pastes somewhere
with authority.

**Host obligation — resolution happens at DISPATCH time.** A bound payload is resolved when the
reader raises the action, through the same binding resolution the host renders text slots with, so
what is copied is what the reader was looking at. Resolving at decode time would freeze the value at
the moment the document arrived, which for the shapes this widening exists for is the wrong value.
An unresolvable binding resolves to the empty string, as it does at every text slot; a missing i18n
key resolves the same way it does in a label. A host that cannot resolve at all in a given path
(a zero-JS resume interpreter holding no binding sources, say) MUST NOT write the declaration
itself — it either hydrates first or performs nothing.

**A server-driven host resolves BEFORE it lowers.** The client shim that performs the write holds no
resolver, no store and no catalogue, so the effect that crosses to it carries resolved text. This is
the division `Action.Navigate` already draws: the server decides what crosses, the shim performs it.

**Wire survivability: survivable** (§5.1) — a `TextSource` is data in all three arms.

**There is deliberately NO clipboard READ, and this is a decline rather than an omission.** A tree
that could read the clipboard without a paste gesture is a keylogger-adjacent capability: the
clipboard routinely holds a password, a one-time code or an address the reader copied for somewhere
else entirely, and a document that samples it at will has taken that without asking. Paste is
user-initiated by construction — the reader chooses the moment and the target — and that gesture,
not a vocabulary member, is the consent. Structured paste into an editable grid (below) is inside
that boundary for exactly this reason: it happens because the reader pasted.

**Structured paste into an editable grid is a HOST AFFORDANCE and reaches no member.** A grid that
declares `editable` and an edit destination (`editStateKey`, or a directly-`State`-sourced feed) has
already said that its cells are the reader's to change; whether they change one by typing or twenty
by pasting a tab- or comma-separated block is a property of that affordance, not a second capability
to declare. A host offering it MUST write through the same destination a typed edit uses, and MUST
NOT grow the grid: a block taller or wider than the space below and right of the anchor loses its
surplus, because the format has no row-insert and no column-add, and a `Query`-sourced grid's rows
are the host's to begin with. A host that offers nothing here is conformant — the grid still edits
cell by cell.

**Host adoption.** Recorded here on the §11.0 convention: the reference F# host implements the codec,
the dispatch-time resolution, the server-driven lowering and the paste affordance. Every other codec
host in the §11.0 roster is **pending** until its own change-set lands, on the §11 step-5 terms. A
pending host is not thereby exempt. Note what a pending host owes and what it does not: the
**legacy-accept obligation is already discharged by construction** — a host that decoded the bare
string before this phase decodes it still, because those bytes did not change — so what is pending is
the BOUND payload, which a host typing this member as `string` will refuse outright rather than
mis-handle. That is the loud failure mode, and it is the one to prefer.

---

### 3.6.17 `Rating` and `Color` — the score and the swatch (Phase 1130)

Two `FormFieldKind` cases, specified together because their one shared property is the one a host is
most likely to get wrong: **each carries a rule that is checked in more than one place, and neither
rule is a coercion anywhere.**

```json
{"$type":"Rating","allowHalf":true,"max":5,"onChange":"<closure>","value":{"$type":"Static","value":3.5}}
{"$type":"Color","value":{"$type":"Static","value":"#FFAA00"}}
```

#### `Rating`

**The line an emitter has to hold is one sentence:** a SUBJECTIVE SCORE on a small ordinal scale is
`Rating`; a NUMERIC QUANTITY the reader types or drags is `RangedNumber`. The test is who the number
belongs to — a rating is a judgement a person GIVES, a ranged number is a measurement they REPORT.
Both carry a floating-point value and a ceiling, which is exactly why the sentence is written down
rather than left to be inferred from the shapes.

**Members.** `max` is an `int` and is the case's only REQUIRED member: it is the scale, it is what the
control announces as `aria-valuemax`, and a rating with no declared ceiling is not a scale. **A `max`
of less than 1 is `WRONG_TYPE` and MUST be refused, not clamped** — a scale with no positions has
nothing to draw, nothing to announce and no keystroke that could change anything, so the document
names a control that cannot exist. `value` is a `Binding<float>` whose absent form is the ordinary
auto-bind; `onChange` carries `float`.

**The value is a float even where nothing can type a fraction, and this is normative rather than
incidental.** The commonest rating a reader sees is an AVERAGE — 4.3 of 5 over three hundred reviews,
arriving through a `Query` binding — and an integer slot could not carry it. A host **MUST** render a
fractional value as a partial position rather than rounding it: rounding would show the reader a
figure the document did not state.

**`allowHalf` omits at `false`, and the polarity is load-bearing.** The SHORTEST rating document is
the WHOLE-STAR one; halves are what an emitter has to ask for. A host MUST read an absent `allowHalf`
as `false`; a present member of any other type is `WRONG_TYPE` and MUST NOT be coerced.

**`allowHalf` governs ENTRY, never DISPLAY.** It is the granularity of a keystroke and of a pointer
commit; it says nothing about what a bound value may be. A host **MUST NOT** quantise a resolved
value to the granularity — a 4.3 average on a whole-star control is a correct document, and a host
that snapped it to 4 would be answering a question the author did not ask.

**It is a bool and not a `step`, deliberately.** A `step` slot would admit `0.3`, which is a valid
document naming an interaction no rating control has ever had, so the decoder would owe a refusal
enumerating exactly `{1, 0.5}` — at which point the float is a boolean wearing a wider type. It would
also give `Rating` and `RangedNumber` a third member in common, widening the very confusion pair the
sentence above exists to keep apart.

**Where the VALUE's bounds are checked, and where they are not.** The scale is refused at decode; a
value outside `0 .. max` is **not**, and the asymmetry is the design. A bound value is invisible to a
decoder, and a rule enforced only on literals would be two rules wearing one name. A host therefore
owes the value rule at the two places the value becomes visible: an authoring-time check over a
`Static` literal (the reference host's `FUARAN132`, a warning — the render path clamps, so the
document still renders), and a **server-side re-check on submission**, which is the only one that is a
trust boundary.

**Render obligations (normative, both tiers).**
1. **Nothing on the wire names a keystroke or a role.** Arrow / Home / End, the glyph, the partial
   fill and the announcement are the RENDERER's affordance under the affordance→op rule.
2. **An adjustable rating is `role="slider"`, not `role="radiogroup"`.** It carries
   `aria-valuemin="0"`, `aria-valuemax` from `max`, `aria-valuenow`, and an `aria-valuetext` giving
   the whole reading ("3.5 out of 5") — `aria-valuetext` being the only ARIA member that can announce
   a fraction at all. It is ONE tab stop; Arrow Right/Up and Left/Down move by the granularity and
   STOP at both ends (they MUST NOT wrap: a slider's ends are ends, and wrapping turns "one more
   star" into "none"), Home is 0 and End is `max`. A radiogroup is wrong for three reasons and they
   are worth stating: a rating is a magnitude and not a set of named options; a radiogroup cannot
   announce a fraction; and with `allowHalf` it would need `2·max` radios for one continuous quantity.
3. **A rating nothing can write is `role="img"`, carrying the whole reading as its accessible name,
   and takes no focus.** That is the bound-average display case. A slider a reader can focus and can
   never move is a fake affordance, and the honest markup for a picture of a score is a picture.
4. **A static (no-script) host that renders an ADJUSTABLE rating MUST still produce a working
   control**, and the floor is native radios — one per enterable position, grouped by the field's
   name. Zero-JS, a `role="slider"` element can be neither adjusted nor submitted; radios are
   keyboard-adjustable and submit with the form, and the user agent supplies the group semantics
   itself. A static host **MUST NOT** emit hand-written `role="slider"` / `aria-valuenow` on that
   markup, for §3.6.9's reason: a static value that can never change replaces the user agent's correct
   semantics with a claim inert markup cannot keep. The floor and the hydrated control differ because
   what each medium can HONOUR differs; a display-only rating has no interaction to floor, so both
   tiers emit the identical `role="img"` star row.
5. **A static host's radio floor may check nothing when the current value is a fraction that lands on
   no enterable position.** That is a recorded limit rather than a defect: the floor shows the
   positions a reader can choose, not the average.

#### `Color`

`FormFieldKind.Color` is the platform's own colour picker. Note what it is NOT: it is a CONTROL, and
not a `rule.format` — a `format` constrains the text a reader types into a text box, where this case
is a swatch that opens the operating system's colour picker, which no `format` on a `Text` field can
produce. The two do not overlap, and admitting this case leaves any decision about a `color` rule
format exactly where it was.

**Members.** Both optional: `value` is a `Binding<string>` and `onChange` carries `string`. The case
has no required member, so `{"$type":"Color"}` is a complete, auto-bound colour field.

**The value is `#rrggbb` and nothing else.** Six hexadecimal digits after a `#`, either case. That is
the one form a native colour input can hold or return, so it is the wire form too rather than a wider
colour syntax the control would silently narrow. **A `Static` literal outside that shape is
`WRONG_TYPE` and MUST be refused, not coerced**: `#fff`, `rebeccapurple`, `rgb(0 0 0)` and an alpha
channel are all documents naming a colour this control could never carry, and a host that narrowed one
would show a colour the document did not choose.

**Only the `Static` case is judged at decode, and the split is recorded rather than hidden.** A
`State` / `Query` / `Selection` binding carries its text from outside the document, where a decoder
cannot see it. A host owes the same rule at the two other places the value becomes visible: an
authoring-time check over a literal (the reference host's `FUARAN133`, an **error** — a tree carrying
a non-hex literal encodes to a document no conformant host will read back), and a **server-side
re-check on submission**. One rule, checked wherever the value becomes visible; a coercion at none of
the three.

**Case is PRESERVED, never normalised.** `#FFAA00` is a hex colour and round-trips byte-identically;
a codec that lower-cased it would fail the round-trip this corpus exists to pin. Browsers normalise at
the DOM, which is their business and not the wire's.

**Render obligations (normative, both tiers).** A host renders the platform's native colour input;
there is no ARIA to hand-write and no keyboard model to invent, because the element carries both. A
value that resolves to something the element cannot hold **MUST** fall back to the unset default
rather than being passed through — a native colour input substitutes its own default silently, so
handing it a bad literal would show a colour the document did not choose while the tree still said
otherwise.

#### Corpus

`nodes/form-rating.json` (whole stars, `allowHalf` omitted, a static value on a position),
`nodes/form-rating-halves.json` (`allowHalf` entry beside a ten-scale average whose value slot is
omitted entirely — the auto-bind), `nodes/form-color.json` (UPPER-CASE hex, preserved not normalised),
`nodes/filters-rating-colour.json` (both controls as declarative filter chips — a chip carries the
same control as a field since the 0.2.0 unification, and a corpus covering only the field route would
leave half the vocabulary unpinned), `reject/reject-rating-max-zero.json` (`WRONG_TYPE` at
`$.kind.fields[0].kind.max`) and `reject/reject-color-value-not-hex.json` (`WRONG_TYPE` at
`$.kind.fields[0].kind.value`).

### 3.6.18 `FileUpload` — the capture device (Phase 1116)

`FileUploadSpec.capture` names WHICH of the reader's own recording devices the platform should open
in place of the file browser. It is the **third** ingress route onto the control §3.6.10 gave the
other two, and the only one that PRODUCES a file rather than moving one that already exists.

| `capture` | What it asks for |
|---|---|
| absent (the default) | The ordinary file browser. Every document written before this revision says this. |
| `"Camera"` | The platform camera — a still or a short clip. |
| `"Microphone"` | The platform audio recorder. |

```json
{"$type":"FileUpload",
 "accept":["image/*"],
 "capture":"Camera",
 "label":"Photograph the receipt",
 "onSelect":"<closure>"}
```

**It is a REQUEST, and its scope is exactly the file picker's.** A host asks the platform; the
platform decides. Nothing here opens a stream, previews one, records continuously, or acquires a
standing permission: the reader performs one gesture, the platform returns one file, and the control
is the same control it was. There is no display-capture case and there will not be one by widening
this member — a screen capture reaches every window the reader has open rather than one device
behind the picker, so it is a different class of thing and not a third spelling of this one.

**The member is OPTIONAL, not omit-at-default, and the distinction is real.** "Say nothing" is a
state of its own here: an upload naming no device is asking for the file browser, which is not one of
the two devices wearing a default. A host MUST read an absent member as *the ordinary picker*; a
present value outside `Camera | Microphone` is `UNKNOWN_DU_CASE` at `$.…capture` — a **bare** enum,
so the path carries no `.$type` suffix (§6) — and MUST NOT fall back to either device.

**`capture` and `accept` are ONE statement, and a host emits both exactly as declared.** The capture
request asks the platform for a recording device; WHICH device it opens is decided by `accept`. So a
document declaring `"Microphone"` under `accept:["image/*"]` opens a camera, and one declaring a
device under no filter at all gets whichever the user agent guesses. A host MUST NOT synthesise an
`accept` from the declared device: that would put a filter in the document's mouth that nobody wrote,
make emitted markup depend on renderer defaults, and — the half that settles it — silently repair the
one case most worth reporting. An authoring surface SHOULD report the incoherent pair instead (the
reference tier's FUARAN134, a Warning); the wire carries what was written.

**Render obligations (normative, both tiers).**

1. **The projection is the two HTML attributes and nothing else.** A host emits the file input's
   `accept` from `accept` and its `capture` from this member. `capture`'s value is an enumerated
   HTML attribute whose keywords name a camera FACING, so the projection is `Camera` →
   `environment` and `Microphone` → `user`: both are conforming keywords, the facing constrains only
   a camera, and a host MUST NOT emit the device name itself, which is not a keyword and is
   non-conforming markup.
2. **A device the platform does not have degrades to the picker, and that is the whole desktop
   story.** The user agent ignores an unsatisfiable `capture`; the control remains a fully working
   upload. A host owes NO code for this case and MUST NOT hide, disable or relabel the control on a
   platform it believes has no such device — a control removed on a guess is worse than a request
   the platform declined.
3. **A captured file is the same selection a picked one is.** It reaches the selection handler with
   the same shape, is bounded by `multiple` identically, and is filtered by `accept` identically. No
   new handler slot, no new `Action` case and no new event name is introduced — which is precisely
   what lets a capture reach every mechanism a pick already reaches.
4. **A static (no-script) host emits BOTH attributes, and this floor FULLY holds.** Unlike the two
   routes in §3.6.10 there is nothing to degrade: `capture` needs no listener, the user agent reads
   it off the markup, and a zero-JS document opens the camera exactly as a hydrated one does. A host
   that emitted the keyword without the filter would have a floor that held only by accident.

Fixtures: `nodes/upload-capture-camera-1.json` and `nodes/upload-capture-microphone-1.json` (the two
devices, each over the filter that selects it — a corpus carrying only the keyword would say nothing
about the half that makes it work, and a host reading the device off `accept` alone would decode both
correctly while being wrong about what either document says), `nodes/upload-1.json` unchanged (the
member OMITTED, which is what pins the polarity: every upload written before this revision is
byte-identical), and `reject/reject-unknown-capture-source.json` (`UNKNOWN_DU_CASE` at
`$.kind.capture` on `"Screen"` — the near miss an emitter will actually write, refused rather than
reserved).

---

### 3.6.19 `Tokens` — the multi-token input (Phase 1121)

`FormFieldKind.Tokens` is SEVERAL values accumulated as removable chips, over a suggestion set that
may be open, searchable, asynchronous, or absent entirely. Recipients, labels, skills.

```json
{"$type":"Tokens"}

{"$type":"Tokens",
 "allowFreeText":false,
 "onChange":"<closure>",
 "suggestions":{"$type":"Static","value":[{"label":"France","value":"fra"}]},
 "value":{"$type":"Static","value":["deu","fra"]}}
```

#### THE TRIANGLE — the line an emitter has to hold

**A CLOSED set small enough for a reader to scan is a `Select` with `multiple`; ONE value from a
large, searchable or asynchronous set is a `Combobox`; SEVERAL values — over a set that is open, or
that the document does not enumerate at all — is `Tokens`.** Two axes decide it: *how many values*,
and *whether the set is closed*.

The failure this exists to prevent is not an invalid document but a valid one, and there are two of
them. A multi-`Select` over a closed set parses, validates and renders — and cannot admit a value
nobody listed in advance, which is the whole of what a labels box is for. And **a `Combobox` PER
ITEM is not a smaller version of this control**: it is `N` single-value fields with `N` ids, no
gesture that removes the third entry, no way to say how many there may be, and a submission shaped
like `tag1`, `tag2`, `tag3` rather than one list. That second mistake is the one to watch, because it
is the one an emitter reaches for when it knows `Combobox` and has not met this case.

#### Members

Every member is OPTIONAL, so `{"$type":"Tokens"}` is a complete, useful document — the plain open
token box, which is the commonest shape this control takes.

`value` is a `Binding<string list>`, the SAME slot type the multi-select `values` has carried since
§`Select` multi-select. **The list is ORDERED and the order is the reader's**: chips appear where they
were added. A host **MUST NOT** sort or de-duplicate the decoded list — both would rewrite a fact the
reader can see, and de-duplication would silently repair a document this specification says is wrong
(see *Duplicates*, below). `onChange` carries `string list`: the WHOLE list on every add and every
remove, never a delta, which is what lets the declarative write-back rewrite the slot and keep the
order with no host code.

`suggestions` is a `Binding<SelectOption list>` and is **optional**, which is the difference from
`Combobox.options` and the reason the next paragraph reads the way it does. **An asynchronous
suggestion source needs no vocabulary of its own**: a `Binding.Query` in this slot IS the async feed,
resolved by the same machinery every other query-bound slot uses, with `dependsOn` giving it the
dependency edge. Nothing in this case names a request, a debounce or a minimum query length.

**An ABSENT `suggestions` and an EMPTY one are different facts**, and a host must keep them apart: an
absent source means the control has no candidate set at all, and a resolved-empty one means it has a
set that is currently empty — which is also every asynchronous source's first frame. The render
obligations below turn on that distinction.

#### `allowFreeText` omits at `true`, and the polarity is the OPPOSITE of `Combobox`'s

This is the one thing about this case a host is most likely to get wrong, so it is stated normatively:
**a host MUST read an absent `allowFreeText` as `true` on `Tokens`, and as `false` on `Combobox`.** A
present member of any other type is `WRONG_TYPE` and MUST NOT be coerced.

The two differ because their sets differ. `Combobox.options` is REQUIRED, so a combobox always has a
candidate set and "constrained" is its resting state; `Tokens.suggestions` is optional, so a token box
with nothing to suggest is the commonest shape rather than a degenerate one, and "open" is its resting
state. **The default follows the required-ness of the set** — one rule, not two habits — and it is what
makes the shortest document of each case the useful one.

#### The one decode refusal, and the two rules that are deliberately not refusals

**`allowFreeText: false` with NO `suggestions` member is `WRONG_TYPE` and MUST be refused.** No
gesture could put a token into that field: it admits nothing typed and offers nothing to pick, so the
document names a control that cannot exist rather than a control with a bad value in it. Under the
polarity above it is reachable only DELIBERATELY, which is what makes refusing it right rather than
hostile.

Two rules are **not** decode refusals, and the asymmetry is the design:

- **DUPLICATES.** A token list is a set the reader sees as chips, and two identical chips are one fact
  drawn twice with two remove buttons that do different things. A duplicate is nonetheless **not**
  refused at decode, because duplication is a property of the VALUE and a bound value is invisible to
  a decoder — a rule enforced only on literals would be two rules wearing one name. A host owes it at
  the two places the value becomes visible: an authoring-time check over a `Static` literal (the
  reference host's `FUARAN136`, a warning) and a **server-side re-check on submission**.
- **MEMBERSHIP.** Likewise: whether a token is in the suggestion set is a question about a resolved
  set, which a decoder does not have. A closed field over a `Static` and EMPTY suggestion list is the
  remaining unusable shape and is reported at authoring time (the reference host's `FUARAN135`, a
  warning — the document decodes and renders; what is wrong is that no reader can use it).

#### Render obligations (normative, both tiers)

1. **Nothing on the wire names a keystroke.** Enter, Backspace, Delete, the arrow walk, the chip row
   and the suggestion popup are the RENDERER's affordance under the affordance→op rule. A host MUST
   NOT expect a document to configure them and MUST NOT add wire vocabulary for them.
2. **A client-tier host renders the chips as a `role="list"` of `role="listitem"`, each carrying a
   real `<button>` that removes it.** NOT a `role="listbox"` of `role="option"`, and the three reasons
   are worth stating because the listbox reading is the one a writer reaches for first. A listbox is
   for CHOOSING from candidates, and these are not candidates — they are the value, already chosen,
   and the candidates live in the suggestion popup, which IS a listbox. `aria-selected` has no honest
   value on a chip: every chip is selected, and none can be deselected. And the gesture a chip offers
   is REMOVAL, which is a button — a real one carries the platform's own name, role, focus ring and
   activation, none of which `role="option"` does. **Each remove control's accessible name MUST name
   the token it removes**; a row of buttons all reading "Remove" is a row a screen-reader user cannot
   tell apart.
3. **The entry input carries `role="combobox"` ONLY where a suggestion source was declared** (with
   `aria-expanded`, `aria-controls` naming the popup, `aria-autocomplete="list"` and
   `aria-activedescendant` naming the active suggestion — §3.6.9's pattern exactly, because it is the
   same affordance). With no suggestion source it is a plain text input and a host **MUST NOT** emit
   combobox ARIA: a `role="combobox"` with nothing to expand is the same overclaim §3.6.9 forbids a
   static host to make.
4. **A `allowFreeText = false` refusal MUST be announced, not swallowed.** A control that ignores a
   keystroke without saying why reads as broken. The refusal is an AFFORDANCE and never a gate: per
   §22's standing posture, client validation is not a trust boundary, so **a host that accepts
   submissions MUST re-check membership and uniqueness server-side**, exactly as it re-checks every
   other declared constraint.
5. **A static (no-script) host's floor is ONE TEXT INPUT carrying the tokens comma-and-space
   separated.** A chip row is BUILT by a keystroke handler; zero-JS there is no gesture that adds a
   chip, none that removes one, and a row of static chips with dead remove buttons would be an
   affordance inert markup cannot honour. A `<datalist>` of the resolved suggestions MAY accompany it,
   on §3.6.9's trade. Two limits are **recorded rather than claimed as coverage**: a token CONTAINING
   A COMMA does not survive the projection (it re-parses as two — escaping it would put a quoting
   grammar into a medium no reader can see, trading a visible limit for an invisible one), and
   `allowFreeText = false` is not enforceable, since a text input has no native membership constraint.
   The declaration rides as `data-fuaran-tokens-constrained` so a reader can see it was not silently
   dropped; nothing in the platform reads that attribute.

#### Corpus

`nodes/form-tokens-freetext.json` (the SHORTEST spelling — `allowFreeText` omitted, no suggestion
source, value auto-bound; the omission is what pins the polarity, since a host reading absence as
`false` would refuse these bytes as a control that admits nothing),
`nodes/form-tokens-suggested.json` (the constrained shape over a static source, carrying
`["deu","fra"]` — deliberately not alphabetical, so a host that sorted the list fails the byte
round-trip), `nodes/form-tokens-query.json` (the `Query`-bound suggestion feed with `dependsOn`,
declarative and auto-bound), `nodes/filters-tokens.json` (the same control as a filter chip — a chip
carries the same control as a field, and a corpus covering only the field route would leave half the
vocabulary unpinned), `reject/reject-tokens-value-not-list.json` (`WRONG_TYPE` at
`$.kind.fields[0].kind.value` — a bare string refused rather than lifted into a one-element list) and
`reject/reject-tokens-closed-without-suggestions.json` (`WRONG_TYPE` at
`$.kind.fields[0].kind.allowFreeText` — the one cross-member refusal).

---

### 3.6.20 `FileUpload` — the streamed destination (Phase 1117)

`FileUploadSpec.destination` names the **host-registered destination** an upload streams its selected
files to. It is the fourth thing §3.6.10 and §3.6.18 have added to this control and the only one that
is about what happens AFTER the selection: the other three are ingress routes, this is egress.

```json
{"$type":"FileUpload",
 "accept":["video/*"],
 "destination":"session-recordings",
 "label":"Upload your recordings",
 "multiple":true,
 "onSelect":"<closure>"}
```

**It is a NAME, and it is a name because it must never be an address.** The string is an id the host
has registered with its own upload sink. A host resolves it against that sink's declared set and
refuses an id the set does not contain. It is not a URL, not a path, not a template, and nothing on
this member is ever fetched, joined to a base, or otherwise turned into one — which is the whole
point of the member existing in this shape. A wire document comes from an arbitrary emitter; a URL
here would let that emitter choose where a reader's file goes, and no host-side check on the string
could recover the guarantee that a registered name gives for free.

**What comes back is a REFERENCE and never the bytes.** A completed upload yields four values — a
sink-assigned id, a content digest, the size the sink accepted, and the type it recorded — and it is
those that reach the document's state, the host's telemetry, and any durable authoring record the
host keeps. This is the member's reason for existing: `Action.ReadFileBody` reads a whole body into a
string and hands it to the message loop, where under `Base64` or `DataUrl` it is a third larger than
the file and lands, on a host that persists its authoring channel, in a hash-chained record that
replays forever. `ReadFileBody` remains the correct answer for a small payload a handler needs in
hand. It is the wrong answer for a video, and the two are not deprecating each other.

**The member is OPTIONAL, and the empty string is REFUSED rather than read as absence.** Absent — the
default — is the pre-1117 control: the selection reaches the handler and nothing leaves the client,
so every upload document written before this revision is byte-identical and means what it always
meant. `""` is a name no host registers, so a document carrying it describes an upload that can never
stream: `WRONG_TYPE` at `$.…destination`, on the same line as a `Rating` whose `max` is below one.
Reading it as absence is the coercion this rule exists to refuse — it silently turns an upload the
author meant to stream into a client-only one, and every visible thing about the control still works.

**An UNREGISTERED non-empty id is NOT a decode refusal, and that division is deliberate.** Whether an
id is registered is a fact about the host, not about the document: the same bytes name a live
destination on one deployment and nothing on another. A decoder that judged it would make one
document's validity depend on who was reading it. The refusal belongs at dispatch, where the registry
is — and it is a refusal, loudly, never a fallback.

**Render obligations (normative, both tiers).**

1. **Two refusals stand in front of a transfer, in this order, and a host owes both.** First, the
   host's own dispatch policy decides whether this tree may cause an upload to this destination at
   all — the same gate a host applies to a call, a navigation or an export, and a host that denies by
   default denies this. Second, the host's upload sink is asked whether it serves the named
   destination. **There is NO FALLBACK at the second step**: the id is not tried as a path, as a URL,
   or against a default destination, because a fallback makes registration advisory, which is
   indistinguishable from not having it. A host with no upload sink at all refuses every declared
   destination.
2. **Every refusal is ANNOUNCED, never swallowed.** A reader who selected a file and got nothing must
   be told that nothing was saved, in a live region, whether the cause was policy, an unregistered
   destination, a size limit, a type limit or a transport failure. "Nothing happened" and "this was
   refused" are different facts and only one of them is actionable. A host MAY tell the reader less
   than it tells its operator — the reader is owed the outcome, not the host's configuration.
3. **Progress is surfaced, and an unknown total is an honest state.** A transfer at the size this
   member exists for is not instantaneous, so a host reports it as it goes. Where the sink cannot say
   how many bytes it expects, the host says that a transfer is running rather than inventing a
   proportion.
4. **The selection path is UNCHANGED.** `onSelect` fires exactly as it did before this member
   existed, with exactly the selection it always received. The transfer is a SECOND FACT about one
   gesture, not a second spelling of the first, and a host MUST NOT fold the reference into that
   handler: doing so means either firing it twice for one gesture or delaying it until the transfer
   finishes, which makes every existing upload handler asynchronous the day a destination is
   declared. Where the reference reaches the document, it reaches it by a host write.
5. **A declared destination and a body read are MUTUALLY EXCLUSIVE.** A host MUST refuse an
   `Action.ReadFileBody` against an upload that declares a destination. The document has said its
   bytes go to a sink and only a reference comes back; the body route contradicts that statement, and
   on a server-driven host it is the exact path by which a forged inbound event would put a reader's
   file into a durable record. The refusal is a refusal on both sides of any policy gate — a
   permissive host is refused as a denying one is, or the discipline is merely a preference.
6. **A static (no-script) host emits the plain control, and this floor DOES degrade.** Unlike
   `capture` in §3.6.18, a transfer needs a listener and a sink, so there is nothing a zero-JS
   document can do with the declaration. The control it renders is the fully working picker it was
   before this member existed. A host MAY record that the declaration was READ — the §3.6.10
   read-marker shape — and if it does, it records only THAT a destination was declared and never
   WHICH: the id is the host's registry key and a static document is readable by anyone.

Fixtures: `nodes/upload-destination-1.json` (the streaming upload, carried at the large-file shape
the member exists for — `video/*` and `multiple` — and deliberately WITHOUT `capture`, next to the
two §3.6.18 vectors that carry `capture` without a destination, so no host can read either member as
implying the other), `nodes/upload-1.json` unchanged (the member OMITTED, which pins the polarity),
and `reject/reject-upload-destination-empty.json` (`WRONG_TYPE` at `$.kind.destination` on `""` — the
coercion refused rather than the near miss).

---

### 3.6.21 `Action.Navigate` — the route is a `TextSource`, and the target is closed (Phase 1536)

`Action.Navigate`'s `route` member is a **`TextSource`**, not a bare string, and the case carries an
optional **`target`** naming the browsing context. A tree can therefore say *open the selected order*
— a destination computed from what the reader is looking at — where before it could only name a
route the author typed.

```json
{"$type":"Navigate","route":"/orders/42"}
{"$type":"Navigate","route":{"$type":"Bound","binding":{"$type":"Selection","field":"id","nodeId":"orders-grid"}}}
{"$type":"Navigate","route":"/docs/orders","target":"Blank"}
```

**All three are canonical, and the first is not a legacy spelling.** `TextSource.Literal`'s canonical
form is the bare JSON string (§3.6's first 0.2.0 exception), so every document written before this
member widened carries bytes the encoder still emits and the decoder still reads — the widening is
source-breaking for a host's own construction sites and **wire-neutral**. The §16 field aliases
(`href` / `url` / `to` → `route`) are resolved before the value is decoded and are unaffected, so
there is still exactly one canonical field a router can be reached through. The explicit
`{"$type":"Literal","route":…}` envelope normalises down to the bare string here as at every other
text slot (§16).

**`target` is `Self` | `Blank`, omitted at `Self`.** A document that says nothing says `Self`, which
is the pre-1536 behaviour, so the member appears on the wire only when it means something; an
explicit `"Self"` is accepted and normalises away (§16;
`lenient/lenient-navigate-target-self.json`). An unrecognised token is `UNKNOWN_DU_CASE` at
`$.…​.target` and a host MUST NOT coerce it. Vector:
`reject/reject-navigate-target-invalid.json`, which carries `"_blank"` — the single likeliest wrong
guess, because it is HTML's token for this exact concept.

**Why that token is refused rather than aliased**, when §16 aliases the web-prior spelling elsewhere:
the vocabulary it comes from also contains `_parent` and `_top`, which are frame-busting gestures a
hosted tree must not be able to ask for, and named frames, which are an addressing scheme this format
does not have. Accepting the two harmless HTML tokens would teach an emitter that the HTML vocabulary
is the one in force here, and the next guess would be one of the other three. This is also why
`target` is a closed enum where `Link.target` is a free string — the two members look alike and are
not.

**Host obligation — RESOLVE, THEN GATE, in that order.** A bound route is resolved when the reader
raises the action, through the same binding resolution the host renders text slots with; the
renderer URL-scheme floor (§19) and any host destination policy are then applied to the **resolved**
string, and only then is the navigation performed. Checking the declaration would consult the policy
about a template nobody navigates to while the string the router actually receives went unexamined —
which is not a weaker check but a check of the wrong subject.

**An unresolved route performs NO navigation**, and this is where the obligation differs from
§3.6.16's. At an ordinary text slot an unresolvable binding resolves to the empty string and a
missing i18n key to the loud `[i18n:<key>]` sentinel; both are wrong here, because `""` is a real
navigation — the current document with its query and fragment stripped — and `[i18n:route]` is a
relative path a permissive policy would fetch. A host MUST report the failure on whatever diagnostic
channel it has and navigate nowhere.

**A `Blank` target MUST be opened with `noopener` and `noreferrer`.** Without the first, the opened
document holds a live handle back into the host page through `window.opener`; without the second, the
destination is told where the reader came from. This is a normative obligation on the RENDERER rather
than on a host-supplied navigation seam, because a property that every host must remember to apply is
owned by nobody — and because a seam wired to an SPA router or `location.hash` cannot open a second
context at all, so delegating a `Blank` to it would silently navigate in place.

**A server-driven host resolves BEFORE it lowers**, exactly as §3.6.16 requires for the clipboard,
and for the same reason: the client shim holds no resolver. The effect that crosses carries the
resolved, floor-checked route, and carries `target` only when it is `Blank`.

**A zero-JS resume interpreter holding no binding sources MUST NOT navigate a non-literal route.** It
cannot resolve, and a coerced declaration is not a destination; the node's disposition should have
routed it to hydration, so reaching that path with a bound route means the envelope and the
interpreter disagree, and the honest response is a diagnostic and nothing else.

**What this does NOT do.** It does not make a row-click declarative: a grid's `onRowClick` remains a
host closure, and the wire spelling of *open the selected order* is a `Navigate` on a control whose
route binds the grid's selection — which is what `nodes/action-navigate-bound.json` shows. A
per-row action slot is a separate admission, not something to reach by stretching this one.

**Wire survivability: survivable** (§5.1) — a `TextSource` is data in all three arms, and `target` is
an enum.

**Host adoption.** Recorded here on the §11.0 convention. Note what a pending host owes and what it
does not: the **legacy-accept obligation is discharged by construction** — a host that decoded the
bare string before this phase decodes it still, because those bytes did not change — so what is
pending is the bound route and the `target` member, which a host typing `route` as `string` will
refuse outright rather than mis-handle. That is the loud failure mode, and it is the one to prefer.

Fixtures: `nodes/action-navigate-bound.json` (the bound route), `nodes/action-navigate-target.json`
(the `Blank` target over a literal route — the two members exercised apart, so a host that
implemented one and not the other is distinguishable), `lenient/lenient-navigate-target-self.json`
(the explicit default normalising away) and `reject/reject-navigate-target-invalid.json`.

---

### 3.6.22 `Action.Confirm` and `Action.Focus` — the question and the caret (Phase 1537)

Two additive `Action` cases. **`Confirm`** asks the reader a question and dispatches one of two
actions depending on the answer; **`Focus`** moves keyboard focus to an addressed node.

```json
{"$type":"Confirm","onConfirm":{"$type":"Call","endpoint":"/orders/delete"},"prompt":"Delete this order?"}
{"$type":"Confirm","onCancel":{"$type":"SetState","key":"banner","value":"Kept."},"onConfirm":{"$type":"Print"},"prompt":{"$type":"Bound","binding":{"$type":"State","key":"question"}}}
{"$type":"Focus","nodeId":"search-field"}
```

**`Confirm` members.** `prompt` is a **`TextSource`** — so the question may name what the reader has
selected, and a literal prompt is the bare JSON string exactly as at every other text slot (§3.6,
§16). `onConfirm` is a **required** nested `Action`. `onCancel` is an **optional** nested `Action`,
omitted when absent; an absent cancel branch means *nothing happens*, which is what the language
already spells by having no action, so a host MUST NOT substitute one. A `Confirm` with no
`onConfirm` is `MISSING_FIELD` at the action's own path
(`reject/reject-confirm-missing-onconfirm.json`).

**`Confirm` is the second RECURSIVE case in this union.** `Chain` is the first, and it recurses
into a LIST; this one recurses into two NAMED members, which is the shape a host that special-cased
`ops` will not have. Both fixtures below exercise it.

**Confirmation is bounded at ONE question (normative).** A `Confirm` reachable from either
continuation MUST be refused at decode with `WRONG_TYPE` at the nested action's own path, and the
check MUST walk the **decoded** continuation rather than only its immediate `$type` — a `Chain` is
otherwise a hiding place. Vector: `reject/reject-confirm-nested.json`, which nests through a chain
for exactly that reason. A dialogue that answers a dialogue is a modal stack a reader cannot escape,
and it expresses no intent a single question does not. The JSON Schema does **not** carry this bound:
both continuations are `$ref`s back to `Action` there, and the decoder is the authority — the same
relationship §16's field aliases already have with the schema, read the other way round.

**Host obligation — ONE dispatch path, gated TWICE (normative).** `Confirm` itself is a gated
action: a host rendering untrusted trees MUST be able to refuse an unbidden dialogue, on §3.6.14's
reasoning for `Print`, because a modal question steals focus and blocks the page. On acceptance the
continuation MUST re-enter the host's ORDINARY action dispatch entry — the same one a top-level
action enters — so a `Navigate` inside it meets the §19 scheme floor and the destination policy, a
`SetState` meets whatever key guard the host applies, and a `Call` meets its own check. A host MUST
NOT perform a continuation's effect directly from the confirm branch. A refusal of the confirm itself
performs NEITHER branch: the reader was never asked, so neither answer happened.

**What a confirmation is NOT (normative, and the thing most likely to be assumed).** It is a courtesy
to the reader and never an authorisation. The answer comes from the client; a hostile client answers
yes without showing anyone a dialogue, and a server-driven host cannot tell the difference. Anything
that must not happen without permission is refused by the dispatch gate, never by the question.

**Server-driven hosts resolve before they lower, and MUST NOT ship the continuations.** The prompt is
resolved server-side (§3.6.16's rule — the shim holds no resolver), and the instruction that crosses
carries the resolved prompt and an opaque token naming which confirm is being asked. The branches
stay on the server: a shim told what a yes will do is a shim that can do it. The answer returns as
the originating event re-delivered with the token and a boolean, is re-validated in full exactly as
the first delivery was, and the continuation then meets the gate described above. A host that runs
actions on the **bounded path** runs the same round trip and also CORRELATES the answer — it admits
only an answer to a question it asked and has not seen answered or withdrawn (§30.1). An unresolved
prompt lowers to no instruction at all — a yes/no with no subject is not a question.

**A zero-JS resume interpreter MUST NOT show a non-literal prompt.** It holds no binding sources, so
it would put the declaration on screen as the question and then act on the answer; the node's
disposition should have routed it to hydration.

**`Focus` carries a bare `nodeId` string, never a `TextSource`** — it addresses a node in this
document, which the author wrote, so there is nothing here for the tree to compute. It is gated on
the same reasoning: moving the reader's caret, and on most engines scrolling the element into view,
is host-observable. A node id that addresses nothing MUST report on the host's diagnostic channel
and move nothing; it is not an error, because a `Switch` branch may legitimately have removed the
target from the flow. On a server-driven host it lowers to the client-focus instruction that channel
has carried since Phase 152.

**What `Focus` does NOT claim.** Nothing about scrolling — a host may scroll as a consequence of
focusing, and this member neither asks it to nor prevents it. Nothing about selection — focus is not
a caret position, a text range, or a grid cell selection. And nothing about WHICH node: *focus the
first invalid field* is this case naming a node the author chose, and choosing the first invalid one
is a renderer-owned affordance under the form-validation contract, not an argument here.

**A static, script-free host renders neither.** There is no question to ask without a dialogue and no
caret to move without a document that responds; both are silently absent, which is the same answer
`Print` gets there.

**Wire survivability: survivable** (§5.1) for both — a `TextSource` is data in all three arms, a node
id is a string, and a continuation is as survivable as its own case, which its own row states.

**Host adoption.** Recorded here on the §11.0 convention. A pending host is unchanged: both cases are
new discriminators, so a host without them refuses the two documents outright rather than
mis-handling them, which is the loud failure mode this section prefers.

Fixtures: `nodes/action-confirm.json` (a bound prompt, no cancel branch), `nodes/action-confirm-cancel.json`
(a literal prompt and both branches — the two axes exercised apart, so a host that implemented one
and not the other is distinguishable), `nodes/action-focus.json`,
`reject/reject-confirm-missing-onconfirm.json` and `reject/reject-confirm-nested.json`.

---

### 3.6.23 `FileUpload` — the declared ceilings (Phase 1548)

`FileUploadSpec.maxBytes` and `.maxFiles` declare **how large a file, and how many of them, this
control accepts**. They are the fifth and sixth things §3.6.10, §3.6.18 and §3.6.20 have added to
this control, and the first two that constrain the SELECTION rather than routing it.

```json
{"$type":"FileUpload",
 "accept":["application/pdf"],
 "label":"Attach a scan",
 "maxBytes":5242880,
 "onSelect":"<closure>"}
```

**The limit is on the NODE because every deployment already has one, and nowhere else can see it.**
A host that accepts uploads bounds them — in its transport, its sink, its proxy — and none of that is
visible to the document, to the renderer that draws the control, or to any other host that reads the
tree. So the ceiling exists and cannot be enforced by the one tier that meets the selection first:
the server-driven gate has nothing to refuse a body read against, and a client renderer has nothing
to check a pick against at all. Declared here it travels with the document, and every host that reads
the tree enforces the same bound. That is the same move `destination` made for egress — default-deny
by shape, where it was default-deny by configuration.

**`maxBytes` is PER FILE, not per selection.** It bounds each file the reader picks, which is what
makes it the quantity the `file-read` route can be measured against — that route reads one file — and
what makes it meaningful on a single-file upload. A control that wants to bound a whole multiple
selection states both members; the total it declares is `maxBytes × maxFiles`. A per-selection sum
would be a different quantity wearing the same name, and a host that read it that way would refuse
picks this one admits.

**`maxFiles` is meaningful only alongside `multiple`.** A single-file upload admits one file by
construction, so a `maxFiles` beside `"multiple":false` is INERT — not refused, and deliberately not:
the bytes describe a control every host renders identically with or without the member, so there is
nothing for a decoder to be right about. It is stated here so an author is not misled into thinking
the pair does something, and so a host does not invent an interaction between them.

**Both are OPTIONAL, POSITIVE, and 32-bit.** Absent — the default — declares no ceiling, which is the
pre-1548 control exactly: every upload document written before this revision is byte-identical and
means what it always meant, and the only bound on it is whatever its host already enforced. A present
value must be a **positive integer**: `0` and below are `WRONG_TYPE` at `$.…maxBytes` / `$.…maxFiles`,
on the same line as an `SrcSetEntry` whose `width` is not positive and a `Rating` whose `max` is below
one — a ceiling of zero is not a small ceiling, it is a control that can accept nothing, so the
document describes a control that cannot exist. An author who means "no ceiling" omits the member; that
is how this wire spells it. The floor is a DECODE RULE rather than a type, because this format has no
refined-integer type, and it is mirrored by `minimum: 1` in the published JSON Schema so the two
expressions of the contract agree.

**The width is §7.1's, and it is a property of the FORMAT rather than of this member.** Every typed
integer slot this format declares is a signed 32-bit integer, so the largest declarable `maxBytes` is
`2147483647` — a little under 2 GiB — and a larger value is a `WRONG_TYPE` naming the slot's range,
never a number silently wrapped into one the author did not write. A ceiling above that is not
expressible today, and making it so would be a new slot width for the whole format, ratified against
§7.1 and §20; it is not a member on one node. A document needing a larger bound states none and leaves
the transport ceiling to the host, which is where a bound that large belongs anyway.

**Render obligations (normative, both tiers).**

1. **A client renderer applies the ceilings at SELECTION time, and REFUSES rather than truncating.**
   A pick outside a declared ceiling is refused whole: no handler runs, no body is read, nothing is
   streamed. A host MUST NOT take the first `maxFiles` files, or the ones under `maxBytes`, and
   proceed — the reader chose a set, and silently uploading a subset of it is a failure with no
   symptom, since the control accepts the pick and never says which half was dropped.
2. **A refusal is REPORTED.** The reader is told that the selection was refused and which ceiling it
   missed, on §3.6.20's reading: "nothing happened" and "this was refused" are different facts and
   only one of them is actionable. A host MAY tell the reader less than it tells its operator.
3. **A server-driven host refuses a body read outside the ceilings, before the continuation runs.**
   Where a `file-read` event carries the selected file's size and the selection's count, a host
   measures them against the declared ceilings and refuses the event as it refuses any other
   out-of-bounds payload — the body reaches no handler, no message loop and no durable record.
   **What that check claims is bounded, and stating the bound is part of the obligation**: the
   figures are the client's report, and a forged event may understate them. The gate makes the
   document's own bound enforceable at the boundary rather than left to the renderer's good
   behaviour; it does not make it verifiable. An event carrying NEITHER figure is not refused — a
   shim older than this revision sends neither, and refusing on absence would turn an additive
   declaration into a breaking one.
4. **A static (no-script) host emits the plain control.** This floor degrades entirely, as
   §3.6.20's does and for a plainer reason: HTML has no attribute for a byte ceiling, and `multiple`
   is a boolean rather than a count, so there is nothing a zero-JS document could enforce. A host MAY
   record that each declaration was READ — the §3.6.10 read-marker shape — and if it does, it records
   only THAT a ceiling was declared and never its value, because nothing on that path can act on the
   number and publishing it would invite a reader to believe otherwise.
5. **The ceilings do not replace the host's own bounds.** They are a floor the document can state, not
   a licence: a host remains free to enforce a stricter limit of its own, and MUST NOT relax an
   existing one because a document declared a larger ceiling. A declaration says what the control
   accepts at most, never what the host must accept.

**Host adoption.** Recorded on the §11.0 convention. A pending host is unchanged, not broken: both
members are optional, so a host that has not adopted them decodes every pre-1548 document exactly as
before and renders one carrying the keys as the unbounded control it was. What it cannot say is that
it enforces a declared ceiling.

Fixtures: `nodes/upload-max-bytes-1.json` (a per-file byte ceiling on a single-file upload, with
`maxFiles` OMITTED) and `nodes/upload-max-files-1.json` (a count ceiling on a `multiple` upload, with
`maxBytes` OMITTED) — the two carried apart, so no host can read either member as implying the other;
`nodes/upload-1.json` unchanged, which pins the polarity of both; and the four refusals
`reject/reject-upload-maxbytes-nonint.json`, `reject/reject-upload-maxbytes-nonpositive.json`,
`reject/reject-upload-maxfiles-nonint.json` and `reject/reject-upload-maxfiles-nonpositive.json`
(`WRONG_TYPE` at each member's own path — a wrong shape and a non-positive value for each, vectored
separately because they are four decoder arms).

---

### 3.6.24 `DataGrid` — the interactive-row class (Phase 1701)

`DataGridSpec.onRowClick` is a closure-bearing slot (§4), so it rides the wire as the
`"<closure>"` sentinel and carries exactly one fact a renderer can read: **this grid declares a row
action.** That fact is what decides whether a rendered row is interactive, and this section states
what a host emits on the strength of it.

```json
{"id":"grid-clickable","kind":{"$type":"DataGrid","columns":[…],"onRowClick":"<closure>","rowKeyField":"reference","source":{"$type":"Query","name":"settlements"}}}
```

**Host obligation.** A host that renders a grid's rows marks the rows that carry a declared row
action, and marks no others. In the reference class vocabulary the marker is
`fuaran-grid-row-interactive`, emitted beside `fuaran-grid-row`; on a surface with no class
vocabulary it is whatever that surface uses to say "this row can be activated". Three rules, and the
second and third are the ones a host is most likely to get wrong in a way that looks right.

1. **A bound row carries the marker if and only if the grid declares `onRowClick`.** A grid that
   declares none emits it on no row.
2. **A `staticRows` grid carries it on no row, whatever it declares.** The static mode honours no
   row action in any tier: its rows are `TextSource` cells rather than the row values a declared
   action is applied to, so there is nothing for a host to invoke. A host that emitted the marker
   there would be promising a click no tier can deliver — which is the defect this section exists
   to remove, not a smaller version of it.
3. **A host that renders the bound leg as a hydration placeholder emits no row, and so no marker.**
   The obligation is satisfied vacuously and honestly: there is no row to mislead a reader about.
   Such a host can still refute rule 2, and that is the half of the claim it answers for.

**Why the marker rather than the row class.** A pointer cursor is the web's ambient signal that
something can be activated. Keying it on *being a row* told every reader that every row was
clickable — a table of figures, a markdown table, a read-only export — when only a row whose grid
declares an action is. A promise the markup does not keep is the kind of thing a reader learns to
distrust rather than reports, and hosts were scoping their own neutralisations to undo it. Keying it
on the declaration makes the affordance mean what it says.

**What is NOT claimed.** The marker says the DOCUMENT declared a row action, not that a click will
reach one in the tier you are looking at: a no-script static rendering runs nothing, and a marked row
there is a seed for the hydrated grid rather than a live control — the same posture
`keepRowsTogether` takes on the placeholder, and the opposite of `exportable` (§3.6.15), which draws
no control where it cannot act. The difference is that an inert *button* reads as a broken page,
where a pointer on a row that is about to become clickable reads as the page it is about to be. Nor
does the marker claim anything about a host's own row behaviour: a host whose grid rows SELECT on
click regardless of the declaration (the reference client tier does) is unaffected — selection is
the host's fallback, not the document's declaration, and a class keyed on it could not be emitted by
a host that has no selection at all.

Pre-emit: nothing new. `onRowClick` is already governed by §4 and by the declarative-floor rule
below — a `staticRows` grid declaring one is not a decode defect, and this section says what it
renders as rather than refusing it.

Fixtures: none of this section's own. The claim is about EMITTED markup rather than about bytes on
the wire, so it is carried as a render-fidelity obligation on the `DataGrid` row
(`interactive-row-only-with-action`, §13) and asserted by each host against nodes it builds itself,
exactly as the §3.6.5 / §3.6.6 obligations are. `nodes/grid-1.json` pins the omission polarity:
its bytes carry no `onRowClick` key at all.

**Host adoption.** Recorded here on the §11.0 convention: every host that renders grid rows moved in
the Phase 1701 change-set. A host that renders the bound leg as a placeholder owes rules 2 and 3
only, and says so in its obligation report.


### 3.6.25 Embedded `Transform` source — the timestamp unit (Phase 2206)

A timestamp column declares the **resolution** it holds its instants at, as Arrow's
`Timestamp(unit)` does. The authority is the Fuaran.Core columnar codec (fuaran-core#422, its
`DECISIONS.md` D143); this section is the same rule stated for every host that decodes an embedded
`Transform` source. It is additive: `timestamp` keeps its tag and its bytes, and three tags join it.

| Tag | Unit | Fraction digits | A stored fraction lies in |
|---|---|---|---|
| `timestamp` | whole seconds | 0 | (none) |
| `timestamp_ms` | milliseconds | up to 3 | `[0, 10^3)` |
| `timestamp_us` | microseconds | up to 6 | `[0, 10^6)` |
| `timestamp_ns` | nanoseconds | up to 9 | `[0, 10^9)` |

The column type tags a host knows are `int`, `float`, `bool`, `string`, `date`, `timestamp`,
`timestamp_ms`, `timestamp_us`, `timestamp_ns`, in that order where an `UnknownType` refusal
enumerates them: the three sub-second tags come after `timestamp`, so the list keeps its earlier prefix
in its earlier order. Any other tag, `timestamp_ps` included, is an unknown column type. A host does not
read it as the nearest unit.

**The canonical instant text: one instant, one text, whatever the unit.** An instant is written
`YYYY-MM-DDThh:mm:ssZ` when its fraction is zero, and `YYYY-MM-DDThh:mm:ss.FZ` otherwise, where `F` is one
to nine digits with **no trailing zero**. The text is UTC (`Z`, never an offset). The year is four digits
from `0000` to `9999`, the day is one its month has in the proleptic Gregorian calendar, the hour is
`00`–`23`, and the minute and second are `00`–`59`, so there is no leap second. The text does **not**
depend on the column's unit. A whole-second instant reads the same in all four units and is the text a
`timestamp` column has always carried, so every existing column byte stands. Half a second is `.5`, never
`.500`, and fifty milliseconds is `.05`.

**Decode is strict on text.** A timestamp column of any unit reads a string only in that canonical form,
with a fraction **no finer than its unit**. Three things are refused:

- `…00.5Z` in a `timestamp` column, or `…00.1234Z` in a `timestamp_ms` column. A fraction finer than the
  unit is refused, never rounded or truncated, and the refusal names the coarsest unit that would hold it.
- `…00.500Z` in any unit. It is not canonical text, so it is refused rather than normalised; a lenient
  reading of padded fractions would be an additive change a later phase may make.
- Any other text that is not canonical: an offset, a missing `Z`, a day its month does not have, or more
  than nine fraction digits.

**A coarser unit widens into a finer one.** An instant of coarser precision in a finer column is read
and re-encoded unchanged: a whole second or a millisecond instant in a `timestamp_us` column, or anything
in a `timestamp_ns` column. The scaling is exact, so the retype is lossless. A finer unit is never a
widening of a coarser one. Because the text does not depend on the unit, widening a column rewrites no
cell.

**An epoch number is read in the column's unit.** A whole-valued JSON number with magnitude below
`9e15` is accepted in place of the text (the lenient-ingest posture, fuaran-core#94) and re-encodes as the
canonical text:

- In a `timestamp` column the reading is unchanged. A magnitude of `1e11` or more is milliseconds,
  **truncated toward zero** to the second (`-100000000001` is the second `-100000000`), and anything
  smaller is seconds.
- In a sub-second column the number is a count **in its own unit**, with no magnitude guess, because the
  declared unit is the statement the guess was guessing at. The second is the floor, so an instant before
  1970 has a negative second and a non-negative fraction (`-1` in a `timestamp_ms` column is
  `1969-12-31T23:59:59.999Z`). The fraction is then written as minimal text.

In every unit an instant outside `0000-01-01T00:00:00Z` … `9999-12-31T23:59:59Z` is refused. Most
nanosecond instants exceed the `9e15` bound and therefore travel as text.

**Encode** writes every present cell as its canonical text, never as an epoch number. An absent cell's
placeholder is `""`, as for `timestamp`.

**Inference never yields a timestamp, in any unit.** The rule in §3.6's lenient-ingest table holds for
all four tags: a source with no `schema` infers `int`, `float`, `bool` or `string` only. A timestamp
column of any unit must be declared in an explicit `schema` entry (§16.1's emitter preference).

**The refusal class.** Every refusal above is a defect in the Transform's columnar source. It surfaces
as `WRONG_TYPE` at the Transform's `.source` path, as every other columnar-codec defect does.

**Forward coupling.** A host that has not taken this section refuses a sub-second tag as an unknown
column type. So **no producer may emit `timestamp_ms`, `timestamp_us` or `timestamp_ns` until every
conformant host certifies against the vectors below.** Under §11 the tags, this text, the corpus and every
host codec move as one change-set.

**The vocabulary charter does not govern these tags.** It governs the `NodeKind` vocabulary and its
variants and spec-record fields. A column type tag is a value inside the columnar source, from the
scalar type set the Fuaran.Core codec owns, and it was admitted there (D143.2). Even so, each gate has an
answer:

- **Demand:** the ruling that gave the instant a resolution, carrying event logs, telemetry and scientific
  series at the precision they were recorded at.
- **Irreducibility:** a resolution cannot be composed from the seconds tag. Fractional text in a
  `timestamp` column is refused, and an epoch number in a `timestamp` column is guessed by magnitude.
- **Cost:** this section, the corpus vectors, and every host codec.
- **Confusion:** the delta is nil, because inference never yields a timestamp tag. An emitter meets the
  choice only where it already declares a `schema` entry by hand.

**Vectors.**
- Round-trips per unit, with the 0000 and 9999 boundaries, a whole-second instant and a minimal fraction
  with interior zeros: `nodes/grid-transform-timestamp-unit-{s,ms,us,ns}`.
- Widening: `nodes/grid-transform-timestamp-widening`.
- The epoch reading per unit: `lenient/lenient-transform-epoch-timestamp-units`.
- Refusals: `reject/reject-transform-timestamp-{ms-finer-fraction,us-finer-fraction,fractional-second,ms-padded-fraction,unknown-unit,ms-epoch-before-0000}`.

### 3.6.26 Embedded `Transform` source — field metadata (Phase 2207)

A schema entry says what a column IS (its `name` and `type`); since this section it can also say what
the column MEANS. An entry carries up to four optional metadata members: a `unit`, a `label`, a
`description` and an `ext` object. The authority is the Fuaran.Core columnar codec (fuaran-core#427,
its `Field`), whose unit text is the canonical text of Core's unit algebra (fuaran-core#426,
`Fuaran.Core.Unit`); this section is the same rule stated for every host that decodes an embedded
`Transform` source. It is additive: an entry that states no metadata is `{name, type}` and keeps its
bytes.

```json
{"description":"The mass carried, measured at departure.","ext":{"vendor.format":"0.00"},"label":"Payload mass","name":"mass","type":"float","unit":"kg"}
```

**The members.**

| Member | Value | Meaning |
|---|---|---|
| `unit` | a string, the text of a unit the algebra parses | what the column's values are measured in |
| `label` | a string | a short display name for the column |
| `description` | a string | a sentence saying what the column holds |
| `ext` | an object whose every member is a string | namespaced extension members (`vendor.key` by convention) |

**Absent when empty, and only then.** A member a field does not state is omitted, never written as
`null` or `""`. A STATED empty string is a statement: `"label":""` is kept and re-encoded, and differs
from no label. `ext` is the one exception: an empty `ext` object states nothing, so it is read as no
extension members and never written. The canonical encoding is the §2 discipline — members in key
order, so `description`, `ext`, `label`, `name`, `type`, `unit`, and `ext`'s own members sorted by key.

**The unit's text and its canonical form.** `unit` is read in UCUM's case-sensitive syntax over the
subset Core admits — the SI base units with mass at the gram, the twenty UCUM prefixes on metric atoms,
the SI coherent derived units, `L` (and its spelling `l`), `t`, `bar`, the time units `min` `h` `d` `wk`
`a`, the ratios `%` `[ppm]` `[ppb]`, the international customary `[in_i]` `[ft_i]` `[yd_i]` `[mi_i]`
`[lb_av]` `[oz_av]`, and an ISO 4217 code in brackets (`[GBP]`, prefixable: `c[GBP]`); products `.`,
left-associative quotients `/` with an optional leading `/`, parentheses, a signed integer exponent
written directly after an atom (`s-1`, `m+2`), and the factor `1`. The admitted atom table, the prefix
table and the refusal classes are Core's `docs/units.md`, which governs where this summary is silent.
A host reads the text to the unit and writes the unit back in its ONE canonical text:

1. factors ordered by atom symbol, then by prefix, ordinally; equal factors merged and zero exponents
   dropped (`m.m` is `m2`, `m/m` is `1`);
2. the positive-exponent factors joined by `.`, then each negative-exponent factor as `/` and the
   factor (`kg.m/s2`, `kg/m/s2`);
3. an exponent written as its magnitude, omitted where it is 1, never with a sign;
4. the dimensionless unit is `1`, and a unit with only negative exponents starts with `/` (`/min`);
5. a spelling alias is written as its canonical atom (`l` renders `L`).

So decode CANONICALISES the unit — `s-1.m` re-encodes `m/s`, `m/s/s` re-encodes `m/s2`, `l`
re-encodes `L` — and the bytes a host emits for an entry are the same whichever spelling it read. The
unit's identity is its product, not what it denotes: `km/h` and `m/s` are different units, and a host
writes back the one it read.

**A unit the algebra does not parse is refused, naming the column and the reason.** That covers an empty
text (the dimensionless unit is written `1`), a symbol outside the subset (`furlong`), an annotation
(`m{tall}`), an arbitrary unit (`[IU]`), a non-ratio unit (`Cel`, `[degF]`, `dB`), a prefix on a
non-metric atom (`kmin`), a numeric factor other than `1` (`10*3`), and any text that leaves the grammar
(`m^2`, `m.`, white space). A host never carries an unparseable unit through as text: a unit is either
one the algebra reads or a refusal, so two hosts can never disagree about what a column is measured in.

**The other refusals.** A `unit`, `label` or `description` that is not a string, an `ext` that is not an
object, and an `ext` member whose value is not a string are each refused, naming the column and the
member.

**`ext` is preserved verbatim.** A host interprets no extension member. It reads every one, keeps its
key and value exactly as written, and writes every one back — a key it has never seen included. An
extension member dropped on a round trip is metadata a producer can no longer rely on, so dropping one is
a conformance failure, not a simplification.

**A member the entry does not define is read past and not written back**:
`{"name":"c","type":"float","nullable":true}` decodes as the field `c` and re-encodes
`{"name":"c","type":"float"}`. This is §15.8's hosted-slot rule, not an oversight, and the hosted slot is the
whole `Transform` binding and every expression (ruled 2026-11-29): the columnar source, the schema, the pipeline
and every expression are decoded by the column codec that owns them, and that codec's own vectors
(`laws/fieldLaws`' `codecDecode`, emitted by Fuaran-Core per §27.8) pin the drop. A UI host does not decode the slot against `idl.json` and so has no undeclared member to keep in it;
keeping there is a change to the owning codec and its vectors, made by their producer.

**The refusal class.** Every refusal above is a defect in the Transform's columnar source. It surfaces as
`WRONG_TYPE` at the Transform's `.source` path, as every other columnar-codec defect does (§3.6.25); in a
law vector the reference names it `MalformedShape`.

**What the metadata moves beyond the entry.** The field is part of the schema's identity, and three
schema operations a host may carry read it exactly as the reference does — the `laws/fieldLaws` vectors
pin each one:

- the schema **fingerprint** (FNV-1a over the UTF-16 code units of the canonical field pre-image): a
  field that states metadata contributes, after its `name:type` element, one element encoding its
  members in order — the canonical unit text prefixed `u`, the label prefixed `l`, the description
  prefixed `d` (each only when stated), then each extension key and value in ordinal key order — so a
  schema without metadata keeps the fingerprint it had before this section, and metadata moves it;
- the schema **delta** gains `amended`, present only when a member moved: one entry per moved member of a
  column common to both schemas, in old column order and, within a column, the unit, the label, the
  description, then each extension key in ordinal order — `{"member":"unit"|"label"|"description",
  "name","from"?,"to"?}` or `{"member":"ext","key","name","from"?,"to"?}`, with `from` or `to` absent
  where that side stated none; replaying the delta over the old schema yields the target;
- the **compatibility** verdict for a consumer's depended-on columns: a depended-on column whose stated
  unit was REPLACED or WITHDRAWN is `breaking` (its values no longer mean what was read), a unit stated
  for the first time is compatible, a moved label or description is compatible, and a moved extension
  member is `unknown` (no host interprets one); `breaking` outranks `unknown`.

**Forward coupling.** A host that has not taken this section reads past the four members, so a round
trip through it DROPS them — the failure the preservation rule forbids. So **no producer may emit
`unit`, `label`, `description` or `ext` on a schema entry until every conformant host certifies the
`laws/fieldLaws` family.** Under §11 the members, this text, the corpus and every host codec move as one
change-set.

**The vocabulary charter does not govern these members.** They are members of a value inside the
columnar source, whose schema entry the Fuaran.Core codec owns, and they were admitted there
(fuaran-core#427). The gates have answers all the same: the demand is a column's unit and meaning
travelling between hosts; a unit cannot be composed from a label without losing the algebra that
refuses `kg` read as `[lb_av]`; the cost is this section, the law vectors and every host codec; and the
confusion delta is nil, because inference never states metadata — an emitter meets the members only
where it already declares a `schema` entry by hand.

**Vectors.** The `laws/fieldLaws` family (`laws/field-laws.json`, emitted by Fuaran-Core per §27.8):
`fieldEncode` (an entry's canonical bytes from its members: every member, an empty label, currencies,
derived and dimensionless units, sorted extension keys), `codecDecode` (a zero-row source's canonical
re-encoding: every member, the three canonicalising spellings, an empty `ext` dropped, an unknown member
read past, and the eight refusals), `fingerprint`, `delta` and `classify`.

### 3.6.27 Rendering a bound field's metadata — header, axis, value, accessible name (Phase 2209)

§3.6.26 puts a column's unit and label on the wire; this section is where a renderer shows them, so a reader
sees what a number measures without the author restating it. It is ONE rule for every renderer, stated here
once. It is additive: a document whose fields state no metadata renders byte-for-byte as it did before this
section, because every clause below fires only on a stated `label` or `unit`.

**The bound field.** A slot reads its value from a field only when its binding is a `Transform`, so only a
`Transform` has a bound field. For a ROWS slot — a `DataGrid`'s or a `Chart`'s `source` — the bound field of a
column is the result schema's entry whose `name` is that column's `field` (a chart's `xField`, or the first of
its `yFields`). For a SCALAR slot — a `Metric`'s `value`, an accessibility `label` — it is the one entry of the
1×1 result §24.8 reads. Every other binding case, and a name the result schema does not hold, has no bound field,
and the slot renders exactly as before.

**Three derived texts.** For a field `F`:

- its **unit text** is `F`'s canonical `unit` text (§3.6.26) when `F` states a unit other than the dimensionless
  `1`; otherwise there is none (a `1` says the value is a pure number, and `(1)` beside it tells a reader nothing);
- its **display name** is `F`'s `label` when stated and non-empty, else its `name`;
- its **column title** EXISTS only when `F` states a non-empty `label` or has a unit text, and is the display
  name followed, when there is a unit text, by a space and the unit text in parentheses.

| Field | Column title | Unit text |
|---|---|---|
| `{"label":"Payload mass","name":"mass","type":"float","unit":"kg"}` | `Payload mass (kg)` | `kg` |
| `{"name":"mass","type":"float","unit":"kg"}` | `mass (kg)` | `kg` |
| `{"label":"Payload mass","name":"mass","type":"float"}` | `Payload mass` | none |
| `{"label":"","name":"speed","type":"float","unit":"m/s"}` | `speed (m/s)` | `m/s` |
| `{"name":"ratio","type":"float","unit":"1"}` | none | none |
| `{"name":"mass","type":"float"}` | none | none |

**The read sites.** A tree that states the text itself always wins; the field supplies only what the tree left
unstated.

1. **A `DataGrid` column header.** A column with a `field` whose `label` is empty renders its bound field's column
   title as its header. A non-empty `label` is the explicit header and renders verbatim, unit and all — the field
   never appends to an author's header, which may already say `Mass (t)`.
2. **A `Chart` axis title.** An absent `xTitle` takes the x field's column title, and an absent `yTitle` takes the
   first y field's column title (the same field the capitalised fallback names, §3.2 `Chart`). A title taken from
   the field is a STATED title: it draws on a temporal x axis, whose suppression applies to the capitalised
   fallback alone. With no column title, the existing fallback and its suppression are unchanged. A declared
   `xTitle` / `yTitle`, whatever its arm, wins.
3. **A `Metric`.** Where the value resolves, its rendered figure is followed by a space and the bound field's unit
   text — when there is one and the metric's `format` is `None`, `Number` or `SignificantDigits`. The other formats
   state their own unit (`Currency`, `Percent`, `Duration`, `RelativeTime`, `DateTime`) or are the host's
   (`Custom`), and a second unit beside them would contradict or repeat it. The em-dash placeholder and the error
   sentinels take no unit: no value was read. Its caption is the explicit `label` when that resolves non-empty;
   when it resolves empty and the bound field has a column title, the caption is the field's display name.
4. **An accessible name.** A node's accessibility `label` whose binding is a `Transform` reads a value, so the
   resolved name is followed by a space and the bound field's unit text when there is one: a screen-reader user
   hears what the number measures. The empty-name rule is unchanged — an empty resolved name is still dropped,
   unit or not. The visible texts above are the accessible names of a header cell, an axis title and a metric, so
   they carry the unit without a second rule.

**What the rule never does.** It changes no cell text — a grid's header carries the unit once, so each cell does
not repeat it — no legend entry, no wire byte, and no decision a renderer takes before drawing (which slot shows,
which row sorts). It converts nothing: a unit is displayed as the producer stated it, never rescaled.

**Parity.** The table above and these cases are the fixture set every renderer that takes this section certifies
against, by these ids (each a `Transform` source over the fields in the table, one row):

| Id | Tree | Expected |
|---|---|---|
| `fm-header-derived` | grid column `{field:"mass", label:""}` over the first field | header `Payload mass (kg)` |
| `fm-header-explicit` | grid column `{field:"mass", label:"Mass (t)"}` over the first field | header `Mass (t)` |
| `fm-header-plain` | grid column `{field:"mass", label:""}` over the last field | header `` (unchanged) |
| `fm-axis-derived` | chart `xField:"mass"`, `yFields:["speed"]`, no titles, over the first and fourth fields | x title `Payload mass (kg)`, y title `speed (m/s)` |
| `fm-axis-explicit` | the same chart with `xTitle` `Mass` | x title `Mass` |
| `fm-axis-plain` | chart over the last field | x title `Mass` (the capitalised fallback, unchanged) |
| `fm-metric-unit` | metric, `format` `None`, value `12.5` in the first field | value `12.5 kg` |
| `fm-metric-percent` | metric, `format` `Percent`, over the first field | value without `kg` |
| `fm-metric-caption` | metric with an empty `label` over the first field | caption `Payload mass` |
| `fm-a11y-unit` | accessibility `label` bound to a `Transform` yielding `12.5` in the first field | `aria-label` `12.5 kg` |
| `fm-plain` | each site over `{"name":"mass","type":"float"}` | byte-identical to the render before this section |

**Which renderers apply it.** fuaran-dotnet's server and browser renderers and fuaran-ts's client and string
server renderers apply it from Phase 2209. A renderer that has not taken this section renders a metadata-bearing
document as it would the same document without metadata — conformant, only less informative — and §3.6.26's
emission hold stays the gate on producers either way.

**The vocabulary charter does not govern this section.** It adds no wire member and no `NodeKind`: it is a
rendering obligation over members §3.6.26 already admitted.

### 3.6.28 Embedded `Transform` source — an `int` column value is a signed 32-bit integer (Phase 2484)

An `int` column holds **signed 32-bit integers**, and a value in one is read under §7.1's integer-slot rule:
a present value is accepted when, and only when, it is a JSON number that is finite, has **no fractional
part**, and lies within `−2 147 483 648` … `2 147 483 647`. The authority is the Fuaran.Core columnar codec,
whose `int` column stores an int32 vector and reads only an integer within that range; this section states
the same rule for every host that decodes an embedded `Transform` source.

- **Whole values are read by value, not by spelling.** `2.0` in an `int` column is the integer `2`, and
  re-encodes as `2`, exactly as at a typed integer slot. A canonical writer never emits the point; a reader
  does not refuse it.
- **Everything else is refused.** `2.5` is refused, never truncated to `2`. `2147483648` and `−2147483649`,
  one past either end, are refused, never widened to a 64-bit cell, wrapped, or clamped. So are a string, a
  boolean and a §7 sentinel string, as before.
- **The refusal is a `WRONG_TYPE` at the Transform's `.source` path**, the code and path every other
  columnar-codec defect in an embedded source carries (§3.6.25's timestamp refusals included). The repair is
  a different value or a wider column type, not a different document shape, so a host attaches no
  shape hint.
- **A wider integer travels in a `decimal` or a `string` column.** A `decimal` column reads decimal text
  exactly (and an integer token exactly up to 2⁵³); a `string` column carries any digits as text. Neither
  is an `int` column whose bound a host may lift.

**Inference (the schema-less embedded source) classifies a number by the same rule.** A number is an *int*
for inference when it is whole-valued and inside the 32-bit range, and a *float* otherwise. So the
inference rule "all-int numerics ⇒ `int`, any non-int number ⇒ `float`" reads a column of whole values
holding one past the range as **`float`**: the value is accepted, as a float, and is never a refusal. A
column `[2.0, 3]` infers `int`, by the same reading of `2.0`. A writer that needs such a column to be an
integer column beyond 32 bits declares it `decimal`.

**Stability.** This is breaking for READERS only. The reference codec, and every host that decodes
through it, already refused these values; a host that accepted a 64-bit or arbitrary-precision integer, or
truncated a fraction, in an `int` column now refuses it. A canonical writer is unaffected: it never wrote
one.

**Vectors.** `grid-transform-int-bounds` (both boundary values round-trip),
`reject-transform-int-above-int32`, `reject-transform-int-below-int32`, `reject-transform-int-fractional`,
`lenient-transform-int-whole-float-token` (`2.0` reads as `2`) and
`lenient-transform-int-inferred-past-int32` (a whole value past the range infers `float`).

### 3.6.29 `Chart` — series read from the rows (Phase 2568)

A chart's `yFields` names its series, one per column. **It may be EMPTY over a `Query` source**, and then the
series are read from the rows the query resolves to:

- **Which columns.** Every column other than `xField` that at least one row carries as a number — a JSON number,
  or a decimal cell (§7) — and that no row carries as anything else. An absent cell or a `null` says nothing
  either way, so a sparse numeric column is still a series. A string, a boolean or a date cell disqualifies the
  column: a boolean is a flag and a date is an axis, and plotting either would draw a number the table never
  stated.
- **In what order.** Ordinal by column name (UTF-16 code units, the order §5's canonical writer gives an
  object's members). A row has no other order every host holds: a decoded row is a map, and its canonical
  bytes are already Ordinal. A comparison whose columns are ISO dates therefore reads chronologically.
- **Named by column.** Each series is named by its column, exactly as an authored series is, so the legend,
  the accessible summary and every mark id (`<field>|<category>`) carry the
  names the resolver wrote — the subjects of a trend, the dates of a comparison.
- **Under the series cap.** A table with more such columns than the lowering's series cap (32 by default) is
  the same typed refusal an authored list that long is — the refusal drawing, whose description names the
  count and the limit — never a chart of the first 32 columns. Derived series are counted only once the rows
  are read, so the point cap is applied first.

**The lowering is substitution and nothing else.** A host derives the list, then lowers exactly as it would the
chart whose `yFields` is that list: the two produce the same bytes. A chart with a non-empty `yFields` is
unchanged, byte for byte, whatever its rows hold. The wire is unchanged too: `yFields` was always a list, and an
empty one always decoded.

**Admission is the validator's.** An empty `yFields` over any other source is refused pre-emit as `FUARAN168`
(`validator/defect-vocabulary.json`), naming the binding found there: over inline rows, state or a transform the
columns are the tree's own and the author names them. A page document refuses such a source already (§32.6); a
derived chart on a page reads its request, and the demanded document (§32.4) records nothing it would not record
for the same request with its columns named. `FUARAN088`'s one-series rule for a `Pie` does not judge an empty
list pre-emit, since the count is known only at lowering, where a pie derived to other than one series draws
nothing.

**Vectors.** `chart-lowering/derived-series/`, a subfamily in the `themed/` shape: the top-level family's input
contract with `yFields` empty and the table's own cells, written in a non-Ordinal column order so the golden pins
the order a host reads. `derived-trend-subjects` (three subject columns), `derived-comparison-dates` (two dated
columns), `derived-mixed-columns` (a text and a boolean column beside two numeric ones, one with a `null`),
`derived-one-numeric`, `derived-no-numeric` (no series) and `derived-over-series-cap` (the refusal). Adoption is
recorded per host in §11.0. The page-document family carries `derived-series-page` (accepted) and
`chart-derived-inline-rows` (refused by §32.6).

### 3.6.30 `Select.groups` — option groups (Phase 2571)

A `Select` may gather its options into named groups, so a long choice list reads as categories rather than as
one list whose labels carry the category ("Trend: Revenue", "Breakdown: By region"). Structure carried in label
text is read back by an agent, a screen reader and the operability derivation (§31) as part of each option's
name; a group is structure the document states.

```json
{"$type":"Select","groups":[{"label":"Trend","values":["orders-trend","revenue-trend"]},
                            {"label":"Breakdown","values":["region-breakdown","channel-breakdown"]}],
 "label":"Chart","source":{"$type":"Static","value":[{"label":"Revenue","value":"revenue-trend"}, …]},
 "value":{"$type":"Static","value":"revenue-trend"}}
```

- **Shape.** `groups` is an array of `SelectOptionGroup` objects, `{"label":<string>,"values":[<string>,…]}`,
  both members required. Each entry of `values` names an option of the SAME `Select` by its `value`. The member
  sits on the `Select`, never on `SelectOption`: an option's own shape is unchanged, so every document and every
  host-language construction of an option is unchanged too.
- **Omit-at-default.** Absent and `[]` are one fact — no grouping — and encode identically: the canonical form
  omits the member, so a document without groups is byte-unchanged by this section. A decoder accepts an explicit
  `[]` and normalises it away (§16's declared-default rule).
- **Order.** Groups render in list order. Within a group, its options render in `source` order — the order of
  `values` is kept on the wire exactly as written (the round trip is byte-identical), and does not reorder the
  options. The options no group names — the ungrouped remainder — render after every group, in `source` order,
  under no heading. A group whose `values` is empty renders as an empty group.
- **Rendering.** A web host and a server renderer draw each group as an `<optgroup label="…">` holding that
  group's `<option>`s, the remainder as plain `<option>`s after the last `<optgroup>`. A native surface draws a
  non-selectable section header carrying the group's label above its options. A group label is never an option:
  it cannot be chosen, it is not a value, and the operability derivation (§31) resolves a spoken alias against
  options alone — a group label is not an alias for anything.
- **Two refusals, both decode-time `WRONG_TYPE` at the offending `values` element.**
  - **A value named more than once** — by two groups, or twice by one —
    (`reject/reject-2571-select-group-value-twice.json`, `$.kind.groups[1].values[1]`). An option belongs to at
    most one group: drawn twice it is two entries a reader cannot tell apart, and drawn once the document does
    not say which group holds it.
  - **Over STATIC options, a value naming no option** (`reject/reject-2571-select-group-value-unknown.json`,
    `$.kind.groups[0].values[1]`). A group gathers the select's own options and adds none, so a value it cannot
    find is a typo the document would otherwise drop in silence. A `Static` source with no options is static too:
    every value names no option. Over a BOUND source (`State`, `Query`, …) the options are not in the document, so
    the decoder cannot judge the value; a host that resolves the binding and finds a group value its rows do not
    hold draws that group without it and may report the miss at render — never at decode.

  Both are relations across the document that neither the IDL's per-field optionality nor `schema.json` can
  state, so the decoder enforces them; the schema carries the member's shape only.
- **Versioning.** An optional member §2 rule 2 lets a behind reader ignore (§15.4's optional-field exemption): a
  behind host decodes a grouped document and renders its options flat, which is the pre-2571 rendering of the same
  options. The profile does not step.

**Vectors.** `nodes/select-option-groups.json` (every option grouped, each group's `values` written in an order
other than `source`'s), `nodes/select-option-groups-remainder.json` (two grouped options and an ungrouped
remainder, over a `State`-bound value), and the two reject fixtures above.

### 3.6.31 `Fact.reference` — a figure cites the Fact behind it (Phase 2535)

A `Fact` may name the Fact its figure was drawn from, so the citation is part of the document: it survives the
canonical wire, an op stream, a stored page document and the embedded renderer. Before this member a citation could
only ride `extraAttributes`, which the wire omits (§9), so a cited figure lost its citation the moment it left the
process that built it.

```json
{"$type":"Fact","label":"Revenue","reference":"9f04f29b27c86926a1c3e5d7b8f0a2c4e6d8f0a1b3c5d7e9f1a3b5c7d9e1f3a5","value":"£412k"}
```

- **Shape.** `reference` is an optional string. Absent means the figure cites nothing, and a document without it is
  byte-unchanged by this section. A present value round-trips byte-identically, the empty string included.
- **The value is opaque to the language.** Its documented form is a **Fact id** as the Fact wire specification states
  it ([`FACT_WIRE.md`](https://github.com/Fuaran-Data/fuaran-fact-specification/blob/main/FACT_WIRE.md) §4): 64
  lower-case hex digits, the SHA-256 digest of the Fact's identity frame, with no prefix. A producer holding references
  of another shape (a narrative's own `fact:…` tokens, say) may carry them: no host parses, validates or resolves the
  value, so no decoder refuses one over its form. Resolving a reference to the Fact it names is the consuming
  application's act.
- **Rendering.** A host that renders HTML stamps the value as the attribute `data-fact` on the element drawing the
  cited figure — for `Fact`, the tile's root element — through its ordinary attribute encoder, as it does every other
  string attribute. A figure with no reference carries no such attribute. The attribute is what a page's own script
  reads to link a figure to its source; the visible text does not change. A native surface exposes the value on the
  element's semantic properties or ignores it, and never draws it.
- **Other kinds.** A kind that later gains a citation takes this member's name, value and `data-fact` attribute, and
  cites this section, so one rule governs every citation.
- **No as-of member.** A reference names a Fact; when that Fact was asserted is the Fact's own record. A consumer that
  needs a point-in-time citation can add an optional member beside `reference` then, additively.
- **Versioning.** An optional member §2 rule 2 lets a behind reader ignore (§15.4's optional-field exemption): a behind
  host decodes a cited `Fact` and renders it without the attribute. The profile does not step.

**Vector.** `nodes/fact-cited.json`.

---

### 3.6.32 `Markdown.citations` — a figure cited inside a sentence (Phase 2591)

A sentence that cites a number stays one text. `Markdown` gains an optional `citations` list, omitted when
empty, whose entries name figures the text places with an ordinary Markdown link:

```json
{"$type":"Markdown","citations":[{"label":"Online share of category spend","name":"share","reference":"9f04f29b27c86926a1c3e5d7b8f0a2c4e6d8f0a1b3c5d7e9f1a3b5c7d9e1f3a5"}],"text":"Online.com took [23%](cite:share) of the category."}
```

| Member | Type | Meaning |
|---|---|---|
| `name` | string, required | What the text's `cite:<name>` destination says. Letters, digits, `-` and `_`, at least one, unique in the list. |
| `reference` | string, required | The reference naming the Fact. The same member as `Fact.reference`, §3.6.31: its value is opaque here too, never parsed and never refused for its content. |
| `label` | `TextSource`, optional | What the figure is, for a screen reader. Never printed. |

The figure's display text is the link's own text, so it lives in the sentence and can be anything: it need not
equal any value the Fact holds.

**Decode refuses**, as `WRONG_TYPE`: an empty `citations` array, so that absent is the one spelling of none and a
document has one byte form; a `name` outside the grammar; a `name` already used in the list, with the path at the
later occurrence. A missing `name` or `reference` is the ordinary `MISSING_FIELD`.

**Decode does not read the text.** It may be bound or an i18n key, and §14 keeps Markdown out of decode, so an
undeclared name and an unused citation are facts of the render.

**Rendering (normative; pinned by [`markdown/corpus.json`](./markdown/corpus.json), whose fixtures may declare
`citations`).** A rendering host resolves each label to a string and hands the list to its Markdown renderer. A link
or a reference-style link whose resolved destination is exactly `cite:` followed by a declared `name` draws:

```html
<span class="fuaran-cited" data-fact="REFERENCE"><span class="fuaran-cited-label">LABEL </span>TEXT</span>
```

The label's span is absent when the label is absent or empty. A `title` on the link stays on the outer span, after
`data-fact`. The reference and the label go through the same encoders as any other attribute and text. No egress
policy is asked, because a citation has no destination. The reference stylesheet keeps `.fuaran-cited` in the line of
text and visually hides `.fuaran-cited-label`.

**Everything else is what it was.** An undeclared name, an uppercase scheme, an image and an autolink are not
citations and meet the §19 scheme floor as `about:blank`. A code span and a backslash escape stay literal. A
declared citation the text never places draws nothing. A figure inside a link is a span inside the anchor. So a host
that ignores this member still reads the number, as a dead link, which is why the display text is not a member of
the citation.

**A projection with no stylesheet** (an email) renders the figure with its reference and without its label, since
the label would be printed there and the sentence already says what the number is.

**Byte identity.** A `Markdown` with no citations encodes as it always has, and renders as it always has, even when
its text holds a `cite:` link.

**Versioning.** An optional member §2 rule 2 lets a behind reader ignore (§15.4's optional-field exemption). The
profile does not step.

**Forward coupling.** A later citing kind takes `reference` by this name, value and attribute; `staticRows.citations`
(§3.6.33) does so with coordinates in place of `name`. fuaran-kt and fuaran-swift pin an earlier corpus, and these
fixtures reach them through Phase 2574.

### 3.6.33 `DataGrid.staticRows.citations` — a table cell cites its figure (Phase 2592)

A report table whose numbers are cited stays a table. A static table's payload gains an optional `citations` list,
omitted when empty, whose entries name cells by their coordinates. Each cell's text stays in `rows`:

```json
{"citations":[{"column":1,"label":"Online spend","reference":"fact:online-spend","row":0}],"headers":["Channel","Spend"],"rows":[["Online","£412k"],["Retail","£1.2m"]]}
```

| Member | Type | Meaning |
|---|---|---|
| `row` | integer, required | The cited cell's zero-based index in `rows`. |
| `column` | integer, required | The cited cell's zero-based index in that row. |
| `reference` | string, required | The reference naming the Fact. The same member as `Fact.reference`, §3.6.31: its value is opaque here too, never parsed and never refused for its content. |
| `label` | `TextSource`, optional | What the figure is, for a screen reader. Never printed. |

**Decode refuses**, as `WRONG_TYPE`: an empty `citations` array, so that absent is the one spelling of none and a
document has one byte form; a negative or non-integer `row` or `column`; a `row` the table does not have; a `column`
the cited row does not have, read against that row, so a table with rows of different lengths is judged cell by cell;
a second entry for one cell, with the path at the later entry. A missing member is the ordinary `MISSING_FIELD`.

**Rendering (normative).** A rendering host draws the semantic table it always drew, and for a cited cell:

```html
<td class="fuaran-table-cell" data-fact="REFERENCE"><span class="fuaran-cited-label">LABEL </span>TEXT</td>
```

The label's span is absent when the label is absent or empty; it is the first child of the cell, and a cell's other
content, such as a toned column's pill, follows it. The reference and the label go through the same encoders as any
other attribute and text. No class is added: `.fuaran-table` applies as it does to any cell, and the reference
stylesheet visually hides `.fuaran-cited-label`.

**Coordinates address `rows` as authored.** A `defaultSort` or a reader's sort moves a citation with its row. A host's
sort keys on the cell's text without the label, and an export serialises `rows`, so neither a label nor a reference
reaches an exported file.

**A projection with no stylesheet** (an email) draws the cell with its reference and without its label, as §3.6.32.

**Byte identity.** A table with no citations encodes as it always has, and renders as it always has.

**A host that ignores this member** still reads the table, with every number in its cell and no reference. A cell
holding a link or an image is not expressible here. fuaran-kt and fuaran-swift pin an earlier corpus, and these
fixtures reach them through Phase 2574.

### 3.6.34 `Action.Choose` and `Action.Require` — selection and the guard (Phase 2107)

Two additive `Action` cases, and both are the bounded program core's own arms spelled with the
core's own names (§30): **`Choose`** runs one of two actions depending on a condition read at
dispatch time; **`Require`** halts the gesture unless a condition holds.

```json
{"$type":"Choose","condition":{"$type":"State","key":"order.express"},"whenTrue":{"$type":"SetState","key":"shipping","value":"express"}}
{"$type":"Choose","condition":{"$type":"State","key":"details.open"},"exit":{"$type":"State","key":"details.open"},"whenFalse":{"$type":"SetState","key":"details.open","value":true},"whenTrue":{"$type":"SetState","key":"details.open","value":false}}
{"$type":"Chain","ops":[{"$type":"Require","condition":{"$type":"State","key":"form.valid"}},{"$type":"Call","endpoint":"/orders/submit"}]}
```

**`Choose` members.** `condition` is a **required `Binding`**, resolved at DISPATCH time exactly as
`SetState.valueFrom` is (§3.3). `whenTrue` is a **required** nested `Action`. `whenFalse` is an
**optional** nested `Action`, omitted when absent; an absent false arm means *nothing happens* (the
`Confirm.onCancel` rule, §3.6.22), so a host MUST NOT substitute one. `exit` is an **optional
`Binding`**, omitted when absent: the core's exit assertion. A `Choose` with no `whenTrue` is
`MISSING_FIELD` at the member's path (`reject/reject-choose-missing-whentrue.json`).

**`Require` members.** `condition` is a **required `Binding`**, resolved at dispatch. There is no
default: a guard that holds when it is absent is a guard that is not there
(`reject/reject-require-missing-condition.json`).

**Semantics (normative) — the core's, not restated.** The condition selects by the boolean `true`:
`Choose` runs `whenTrue` when the condition resolves to `true` and `whenFalse` when it resolves to
any other value; `Require` holds on `true` and halts on anything else. A condition that does not
resolve, or errors, halts the gesture before either arm runs. A halted gesture runs nothing after the
point it halted and keeps what ran before it. `exit`, when present, is checked against the store the
arm left: it must resolve to `true` after `whenTrue` and to anything else after `whenFalse`, and a
violation halts after the arm. Each of these is the bounded core's `Choose` / `Require` as its own
specification states them; this section names the arms (§30.1) and adds nothing to their meaning.

**Control, never an effect.** Neither case is gated itself and neither adds a capability: every
effect an arm reaches is an existing case meeting its own gate, and a condition reads the store
through the same binding a `SetState.valueFrom` or a bound `Navigate` route already reads. A host's
demanded-effect projection of a `Choose` is the union of both arms' demands, because which arm runs
is the condition's value at dispatch, which no projection can see.

**Where they run (normative).** A host runs these cases **on the bounded path only** — the one
evaluator a host lowers actions onto (§30) — never through a second interpreter of its own. A host
that interprets actions without the bounded path MUST refuse a gesture that reaches either case
**whole** (anywhere under a `Chain`, a `Confirm` continuation or a `Choose` arm): it runs nothing of
that gesture and reports the refusal on its diagnostic channel. Refusing only the arm would run the
members after a guard, which is the guard failing open. A zero-JS resume interpreter routes such a
node to hydration, and a static or card projection treats both as client-only.

**`Choose` is the third RECURSIVE case**, after `Chain` and `Confirm`, and recurses into two named
members. The confirmation bound of §3.6.22 reaches through it: a `Confirm` inside a `Choose` arm
inside a confirmation's continuation is still a dialogue answering a dialogue, and is refused with
`WRONG_TYPE` at the nested confirm's path (`reject/reject-confirm-nested-in-choose.json`). A
`Confirm` inside a `Choose` arm at the top of a gesture is ordinary: on the bounded path its address
names the arm (`whenTrue` / `whenFalse`) as a continuation's address names the continuation (§30.1).

**There is no bounded-repeat case (ruled, Phase 2107).** The core's `Repeat` and `Each` have no UI
spelling. Nothing in the prompt corpus or the recorded emissions reaches for a loop inside a gesture,
and a list-shaped effect is already a binding's or a `Chain`'s. The question reopens on a recorded
emission of one.

**Wire survivability: survivable** (§5.1) for both — a condition is a wire `Binding`, and an arm is
as survivable as its own case, which its own row states.

**Host adoption.** Every codec host in the §11.0 roster decodes and encodes both cases. The bounded
hosts execute them through the core; the others refuse them as above.

Fixtures: `nodes/action-require.json` (a guarded chain, and a `Choose` with no `whenFalse` and no
`exit`), `nodes/action-choose.json` (every member), `reject/reject-choose-missing-whentrue.json`,
`reject/reject-require-missing-condition.json` and `reject/reject-confirm-nested-in-choose.json`.

### The declarative floor (Phase 430)

The design principle the 423–428 family enforces, stated once so the next spec author designs against it: **closures are overrides, never the floor.** Every interactive control's event surface has a declarative default (an omitted handler writes the change back to the control's own writable value binding – State/Filter/Selection store write-back); every data-display accessor has a declarative field-name form (`field` / `rowKeyField`); every result continuation has a declarative destination (`Call … into`); and — Phase 750, the same principle applied to *appearance* rather than behaviour or data — a cell's value-conditional **tone** has a declarative form (`CellKindErased.TonedPill`'s `field` + value→tone `map`) where the closure `Pill` erased the rule entirely. That last one is worth naming because it was the longest-standing hole in the floor and the least visible: `Pill` parsed, validated and rendered on a decoded tree, and rendered every row in the *same* tone, so the failure looked like a styling omission rather than an inexpressible intent. A slot that only works via a closure is dead on the decoded path – it parses, validates, renders, and does nothing. The machine-checked registry of every closure-bearing slot's posture (`WriteBack` / `FieldName` / `ResultTarget` / `HostOnly-by-design`) is `Fuaran.UI.SlotCapability` – a new closure-bearing spec field MUST add its row (the completeness test fails otherwise), and the dead-on-decode lint (`Fuaran.UI.DeadOnDecode.lint`, FUARAN080/081) flags sentinel slots on decoded trees with the declarative remedy. Relatedly, the **`queryResults` population contract**: `$queries.*` population is a host concern – the host feeds `BindingSources.QueryResults`, or a declarative `Call … into Query <name>` (Phase 428) writes it live; decoded trees own the *names and edges* (`Query.name`, `dependsOn`, `into`), never the fetch itself.

### 3.6.35 `Chart.scale` — a heatmap's declared colour scale, and the `Heatmap` lowering (Phase 2655)

A `Heatmap` plots a VALUE over two categorical axes. Its colour is a **declared scale**, never a per-cell colour.
The author states what the value means, and the host chooses and proves the colours. No colour crosses the wire.

```json
"scale": { "$type": "Diverging", "min": -1, "max": 1 }
```

- **The two kinds.** `Sequential { min?, max? }` runs light to dark. `min` defaults to the data minimum and `max`
  to the data maximum. `Diverging { midpoint?, min?, max? }` meets at a light neutral centre. `midpoint` defaults
  to zero and the bounds to the data's extent. The scale is symmetric about the midpoint, using the wider of the
  two excursions. Every bound is an ordinary float slot (§7). A non-finite bound is read as absent.
- **Absent means `Sequential` over the data's extent.** The member is optional and omits when absent, so every
  pre-2655 document is byte-unchanged.
- **Only a `Heatmap` reads it.** A `scale` on any other kind is refused pre-emit as `FUARAN169`
  (`validator/defect-vocabulary.json`) until a later phase admits it on a sized or coloured mark.
- **The fields.** `yFields` is exactly `[rowField, valueField]`, and any other count is `FUARAN170`. The columns
  are the distinct `xField` keys and the rows the distinct row-field keys, both in first-appearance order. A
  cell's value is the value field of the FIRST row carrying that pair.

**The lowering (normative for every host that lowers the subfamily below).**

1. **The bin.** `Sequential`: `t = (v − lo) / (hi − lo)`, clamped to `[0, 1]`, or `0` when `hi <= lo`. The stop is
   `floor(t · n)`. `Diverging`: `e = max(m − lo, hi − m)`; `t = (v − m) / e`, clamped to `[−1, 1]`, or `0` when
   `e <= 0`. The stop is `floor((t + 1) / 2 · n)`. Both clamp to `n − 1`. `n` is the ramp's stop count, so the
   ramp IS the declared bin count, and a host reproduces the bytes with IEEE arithmetic in this order.
2. **The ramps** are the host's `ChartStyle`, gated at install (`ChartPalette.validateRamp` on the reference
   host). Adjacent stops differ by an OKLab ΔE ×100 of at least 6 under full colour vision and under simulated
   protanopia and deuteranopia. Every stop clears 4.5:1 contrast against the label tone. A diverging ramp has an
   odd count. The shipped ramps are five sequential stops (`#e8f2f7` … `#2c92b9`) and seven diverging stops
   (`#2c92b9` … `#f2f2f0` … `#b47803`). The label tone is `#1a1a19`.
3. **An absent cell draws the surface, never a zero.** A pair no row carries, or a row whose value cell is empty,
   text or non-finite, emits a `Rectangle` with `fill: "none"` under a `currentColor` outline at the gridline
   opacity, and it carries no mark.
4. **The geometry.** Cells are drawn column-major, inset by half the cell gap. Row labels are right-aligned in a
   left margin autosized as the value axis's is. Column labels are centred under their column and truncated to
   it. The axis titles fall back to the capitalised x field and row field. The legend ramp is a right-hand column
   with one swatch per stop, the highest on top, labelled with the scale's ends and, when diverging, its midpoint.
   `legendPosition: "None"` drops it; any other position is the column. `dataLabels: "Ends"` writes each present
   cell's value at its centre in the label tone where it fits, and nothing where it does not. A present cell's
   mark is `<valueField>|<x>|<row>`.
5. **The cost.** The CELL GRID (columns × rows, present or not) is held to the lowering's point budget (10,000 by
   default), after the row cap. A grid over it is the refusal drawing, whose description names the cell count and
   the limit.

**Vectors.** `chart-lowering/heatmap/`, a subfamily in the `derived-series/` shape: the top-level input contract
with `kind: "Heatmap"`, `yFields` naming the row field and then the value field, and `scale` in canonical `$type`
JSON. The cases are `heatmap-sequential` (no scale, labelled), `heatmap-sequential-bounds` (declared 0 to 100),
`heatmap-diverging` (a correlation matrix, about zero), `heatmap-diverging-midpoint` (a declared midpoint of 50),
`heatmap-missing-cells` (absent pairs and an empty value cell) and `heatmap-refusal-cell-cap` (101 × 101 cells).
The three `heatmap-withheld-*` cases are §3.6.36 rule 8's (Phase 2810).
The vectors sit below the top level deliberately: a host that lowers or round-trips every top-level vector is not
reddened before it adopts the arm. Adoption is recorded per host in §11.0.

### 3.6.36 `Chart.withheldField` — a withheld value, and a missing value is a gap (Phase 2809)

A chart over governed data meets three kinds of value: a **released** one, an **absent** one, and a **withheld**
one, where a disclosure gate suppressed a value that does exist. The chart is told which rows are withheld by its
own spec, never by a sentinel in a value column.

```json
"withheldField": "suppressed"
```

- **The member.** `withheldField` is an optional string naming a column of the chart's rows. A row whose cell in
  that column is the boolean `true` is WITHHELD: every series value of that row is withheld, whatever its own value
  cells hold. Any other cell (`false`, `null`, absent, a text) leaves the row to its values. Absent means nothing is
  withheld, and the member omits, so every pre-2809 document is byte-unchanged.
- **Grounding.** A `withheldField` naming a column the source does not produce is `FUARAN086`; one naming a column
  of a decidable type other than boolean is `FUARAN171` (`validator/defect-vocabulary.json`).

**The lowering (normative for every host that lowers the series arms).**

1. **Present or missing.** A value cell is PRESENT when it is a finite number, an exact decimal the float range
   holds, or a boolean (read 1/0). Anything else — an absent key, `null`, a text, a date, a non-finite number — is
   MISSING. A withheld row's values are treated as missing by every reader below, and only rules 5 to 7 ask which
   of the two a value was.
2. **A missing value is a gap, never a zero.** No bar, no stack segment, no point, no wedge. A Line, an Area and a
   stacked Area draw each maximal run of consecutive present points (row order) exactly as a whole series is drawn:
   one polyline; one baseline-closed band and its edge; one band between its boundaries and its upper edge. Each
   carries the series mark and readout. A series with no gap is one run and is byte-unchanged.
3. **Present values only.** A missing value adds nothing to a stack's running sum, to the value domain, to a pie's
   total, to the peak clause or to a data label. A stack segment's gap is taken only where another DRAWN segment
   follows. A stacked bar with no present segment has no cap label; a Line or Area series whose last value is
   missing has no endpoint label. A Scatter row with a missing x has no position, draws nothing, and is outside
   the x domain.
4. **A pie's missing category** draws no wedge and has no legend entry. The shares are of the present total.
5. **The withheld placeholder.** A `Rectangle` with `fill: "none"`, `stroke: "currentColor"` at the axis opacity
   and the axis stroke width, of height `WithheldMarkSize` (8 on the shipped style), centred on the value axis's
   zero line (`y = zeroY − 4`). A grouped bar's placeholder spans its own bar slot. A stacked bar's slot is split
   evenly between its series, series `j` at `x + j·w/m` with width `w/m`. On a Line, an Area and a Scatter the
   series' squares sit side by side centred on the datum's x, series `j` at `cx − m·8/2 + j·8`; they are emitted
   after the series' own shapes, in row order. Each carries the datum's own mark (`<series>|<category>`, on a
   Scatter the canonical numeric x) and the readout `<series> · <category> · withheld`, with no number. A
   withheld Scatter row whose x is missing draws nothing.
6. **The withheld pie category** draws no wedge. Its legend entry reads `<category> (withheld)`, and its swatch is
   the placeholder paint above, carrying the datum's mark and readout.
7. **The summary** gains `1 value withheld` or `<k> values withheld` after the peak clause, where `k` is the
   withheld rows times the series count. A chart with nothing withheld gains no clause.
8. **The withheld heatmap cell** (Phase 2810). A heatmap row is a cell, so a cell is WITHHELD when the FIRST row of
   its pair is withheld (the first row of a pair wins, as it does for the value); a later row of the pair is never
   read. A withheld cell is neither a value nor ABSENT: its value is never read (no scale extent, no data label),
   and it draws the cell `Rectangle` at the cell's own geometry with the placeholder paint of rule 5 (`fill:
   "none"`, `stroke: "currentColor"` at the axis opacity and the axis stroke width), carrying the cell's mark
   (`<value>|<x>|<row>`) and the readout `<row> · <x> · withheld`. An absent pair keeps §3.6.35's surface tone
   (gridline opacity) and carries no mark. When any cell is withheld, the legend ramp gains a KEY: after the ramp's
   labels, a `LegendSwatchSize` square in the placeholder paint at the ramp's x, centred on
   `keyY = plotY1 + CategoryLabelOffsetY − TickLabelBaselineDy`, then the label `withheld` at `keyY` as the ramp's
   labels are placed; the legend column's width also measures the word. The summary counts the cells empty as the
   cells neither present nor withheld, and gains `1 value withheld` / `<k> values withheld` (`k` the withheld
   cells) after that clause. A heatmap with no withheld cell is byte-unchanged.

**Vectors.** `chart-lowering/withheld/`, a subfamily in the `heatmap/` shape: the top-level input contract plus
`withheldField`, with a missing cell written as an absent key, a `null` or a text. The missing cases are
`bar-missing`, `bar-stacked-missing`, `line-missing`, `area-missing`, `area-stacked-missing`, `scatter-missing` and
`pie-missing`; the withheld cases are `bar-withheld`, `bar-stacked-withheld`, `line-withheld`, `area-withheld`
(whose text `"true"` withholds nothing), `scatter-withheld` and `pie-withheld`. Rule 8's vectors sit in
`chart-lowering/heatmap/` beside the other heatmap cases: `heatmap-withheld-cells` (absent pairs, an empty value
cell and withheld cells in one grid, both first-row-wins orders, and the key), `heatmap-withheld-only` (every cell
withheld: no values) and `heatmap-withheld-diverging` (the key beside a diverging ramp's midpoint label). The gap rule is a CORRECTION of
drawn geometry: `chart-lowering/derived-series/derived-mixed-columns` was re-cut, because its empty `orders` cell
had been drawn as a zero-height bar with the readout `orders · Central · 0`. No top-level or `heatmap/` golden
moved. Adoption is recorded per host in §11.0.

### 3.6.37 The mark channels — `interval`, `sizeField`, `sortBy`, `pathField` and `ReferenceLineX` (Phase 2654)

A CHANNEL names a column of the chart's rows that a mark reads besides its x and its value. Each is an optional
member of the one `Chart` kind, never a kind of its own, and each omits when absent, so every pre-2654 document is
byte-unchanged.

```json
"interval": { "high": "upper", "low": "lower" },
"sizeField": "buyers",
"sortBy": { "direction": "desc", "field": "share" },
"pathField": "season",
"annotations": [ { "$type": "ReferenceLineX", "label": "Median", "value": 50 } ]
```

- **`interval`** (`ChartInterval`: `low`, `high`, both column names) — an extent on each datum of the single series.
  Read by `Bar`, `Line`, `Area` and `Scatter` with exactly one `yFields` entry.
- **`sizeField`** (string) — the column that sizes each `Scatter` point by area.
- **`sortBy`** (`ChartSort`: `field`, a column name, and `direction`, the `SortDirection` tokens `asc` / `desc`) —
  the rows' order before layout. Read by `Bar`, `Line`, `Area` and `Pie` on a non-temporal x.
- **`pathField`** (string) — the column whose numeric value orders a `Scatter` series' points along a path.
- **`ChartAnnotation.ReferenceLineX`** (`value`, finite, in the x axis's units; optional `label`) — a vertical line
  at a NUMERIC x on a `Scatter` whose x is numeric. A category or a date on x is `EventMarker`'s address.

**The combination rules (pre-emit, `validator/defect-vocabulary.json`).** A channel on a kind that does not read it
is `FUARAN172` (`ChartChannelKindUnsupported`, naming the channel and the kinds that read it); an `interval` over
other than one series is `FUARAN173` (`ChartIntervalSeriesShape`); a `sortBy` on a temporal x is `FUARAN174`
(`ChartSortByTemporal`); a `ReferenceLineX` on a temporal `Scatter` is `FUARAN139`, and a non-finite one
`FUARAN137`. Every column a channel names is grounded like a series (`FUARAN086`) and, being read as a number,
refused at a decidable non-numeric type (`FUARAN087`).

**The lowering (normative for every host that lowers the series arms).** A channel the kind does not read is
NEUTRALISED: the chart lowers byte-identically to the same chart without it. Every channel value is read by
§3.6.36 rule 1 (present or missing), and a withheld row reads no interval and no size.

1. **Order first.** `sortBy` reorders the rows before any other stage: rows with a present key, by that key,
   STABLY (equal keys keep source order), ascending or descending; then every row whose key is missing, and every
   withheld row, in source order.
2. **The interval.** A row's interval is `(min(low, high), max(low, high))` when both ends are present and the row
   is not withheld; otherwise it has none. Both ends join the value domain (§4l rule 3). On a `Bar` (grouped, or a
   stack of one) and a `Scatter`, each interval is an ERROR BAR: three `Line`s — the stem from the high end to the
   low end at the datum's centre x (a bar's `x + w/2`, a point's x), then a cap of `IntervalCapWidth` (8) at the
   low end and one at the high end — stroked `currentColor` at the axis opacity and the reference-line stroke
   width, each with the readout `<series> · <category> · <low> – <high>` and no mark id, emitted after every bar or
   point of the series. On a `Line` and an `Area` (overlaid or stacked) each maximal run of rows with an interval
   is one BAND: a `Polygon` along the high ends then back along the low ends, filled with the series colour at
   `IntervalBandOpacity` (0.2), readout `<series> · interval`, emitted before the series' own shapes.
3. **The size.** On a `Scatter` with `sizeField`, a row whose size is missing, negative or withheld draws no
   point. Otherwise its radius is `r2(max(ScatterMinRadius, ScatterMaxRadius · √(size / maxSize)))` (2 and 16),
   `maxSize` the largest size drawn, or `ScatterMinRadius` when that is 0; the readout gains
   `· <sizeField> <size>` in the default number form.
4. **The path.** On a `Scatter` with `pathField`, the rows with a present path order are taken in ascending order,
   stably; a row's path order is read whether or not it is withheld. For each series, each maximal run of those
   rows whose point is present (x and value) of two or more points is one `Polyline` in the series colour and
   stroke, with the series mark and readout, emitted before the points. A missing or withheld point therefore
   breaks the path.
5. **The x reference line.** Each finite `ReferenceLineX` joins the x domain, and is a `Line` across the plot's
   height at its x in the reference-line paint, mark `annotation|referencex|<n>` (document order within the case),
   emitted after the value-axis reference lines. Its label sits at the top of the plot beside the line, as an event
   marker's does, with the width budget running to the next x reference line to the right; it is emitted after
   every other annotation label.
6. **The summary** gains, after the band clause, `1 x reference line: <x>` / `<k> x reference lines: …` (x in the
   axis's tick form, a literal label in parentheses), then for each channel read: `Interval <low> to <high>`,
   `Sized by <field>`, `Path in <field> order`, `Sorted by <field>, ascending|descending`.

**Vectors.** `chart-lowering/channels/`, a subfamily in the `withheld/` shape (that input contract plus
`interval`, `sizeField`, `sortBy`, `pathField`, `xScale` and `annotations`): `bar-interval`, `line-interval`,
`area-interval`, `scatter-interval`, `scatter-size`, `scatter-path`, `bar-sort-desc`, `pie-sort-asc`,
`scatter-reference-x` and `scatter-all-channels`, and three NEUTRALISED cases that must lower as their channel-free
twins: `bar-channels-neutralised`, `line-interval-two-series-neutralised` and `line-sort-temporal-neutralised`. No
other golden moved. Horizontal orientation and facets are not channels of this section (D39). Adoption is
recorded per host in §11.0.

### 3.6.38 `Text` — running text with no parse (Phase 2536)

A `Text` node shows its words exactly as written. It is the plain counterpart of `Markdown`: the same `TextSource`,
no Markdown parse and no HTML in or out, so it is byte-identical on every host and costs a reader nothing but the
escape. Demand: a consumer's table surface measured the Markdown parse at 3.3 ms of 8.5 ms for running text that
carried no formatting at all, and models already reach for the name (`stored-emissions/stored-reject-wrong-node-kind-8dbdae822e31aede`
wrote `{"$type":"Text"}` at a node position).

```json
{"id":"search-hint","kind":{"$type":"Text","text":"Search by name or ID."}}
```

- **Shape.** One required member, `text`, a `TextSource` (§3.6's bare-string Literal form included). The node
  envelope's ordinary traits (`id`, `style`, `accessibility`, `tooltip`, …) apply as on every kind. A `Text` with no
  `text` is `MISSING_FIELD` at `…kind.text`.
- **Rendering (normative for every host that renders HTML).** The resolved words, HTML-escaped by the host's ordinary
  text encoder, as the only content of one `<span>` with no attribute, inside the node wrapper; the wrapper carries
  the kind class `fuaran-kind-text`. No character is read as markup: `*`, `_`, `` ` ``, `[`, `<` and `&` are
  text. The server and client renders are byte-identical, and there is no enhancement tier (`render-fidelity.json`).
  A projection with no stylesheet (an email) draws the words in the `Markdown` cell's typography, escaped; speech
  says the words as one utterance; a card is one literal text run.
- **`Text` or `Markdown`.** `Text` for words with no formatting: a hint, a caption, a cell of running prose, a
  sentence beside a control. `Markdown` when the text carries emphasis, a link, a list or a citation (§3.6.32):
  `Text` renders `*4%*` as five characters.
- **One tag, two families, and a third.** `Text` is also the text-input form field (`FormFieldKind.Text`) and the
  plain cell kind of a `DataGrid` column. Each is read in the family its position names (§11.4): a node position
  reads the node kind, a `Form`'s `fields[]` and a `Filters`' `items[]` read the form field, a column's `kind` reads
  the cell. So a `Text` at a node position written in the field's shape is the node missing its `text`, and a
  host's message for it says that a text input belongs in a `Form`'s `fields[]`; a `Text` inside `fields[]` written
  in the node's shape is the input, carrying a member it does not declare.
- **Versioning.** Additive: a new tag (§15.4). A behind reader meets `Text` at a node position as a kind it does not
  know and materialises the transport-only `Unknown` (§15.3), preserving the bytes. As with the tag additions before
  it, the profile step is the release act's (§15.7).

**Vectors.** `nodes/text-1.json` (words carrying every character Markdown or HTML would read as syntax, so a host
that parses or fails to escape them fails the render byte-diff), `nodes/text-beside-text-field.json` (a `Form` whose
`Text` field sits beside a `Text` node in one tree), `reject/reject-missing-text-text.json` and
`reject/reject-text-node-shaped-as-field.json` (both `MISSING_FIELD` at `$.kind.text`).
`stored-emissions/stored-reject-wrong-node-kind-8dbdae822e31aede` moves from `WRONG_NODE_KIND` to `MISSING_FIELD` at
`…kind.text`; it keeps its sampled id. Every `WRONG_NODE_KIND` hint lists `Text` after `Markdown` in the Display group.
Adoption is recorded per host in §11.0.

**Closed 2026-11-28: the undeclared member's re-encode.** A `Text` field written in the node's shape
(`{"$type":"Text","text":…}` inside `fields[]`) is decoded as the form field on every codec host; none reads it as a
node. Its `text` is a member the field does not declare, and the ruling of 2026-11-28 (§15.8) answers what the
re-encode does with it: it is **kept**, at its ordinal place, and an authoring-facing validator warns on it
(`FUARAN175`). The question was every undeclared member on every kind, not `Text`'s alone; §15.8 states the rule
once. The withheld vector lands as `kept-member/`'s `kept-2536-text-field-shaped-as-node`, demanded of each host as
it adopts the `kept-member` family.

## 4. Closure-bearing slots → `"<closure>"`

Every function-typed payload the encoder cannot observe renders as the sentinel string `"<closure>"`. The decoder reconstructs each as a **placeholder** that re-encodes to the same `"<closure>"` sentinel, keeping the round-trip byte-stable. The slots are:

- `Action.Dispatch _` → encodes as the bare `{"$type":"Dispatch"}` – 0.2.0: the `msg` sentinel field is OFF the wire (no decoder ever read it; pure token weight). On decode `Action.Dispatch (box "<closure>")`.
- `Action.Call(endpoint, _, _)` → endpoint string preserved; a `Some` `onResult` is `"<closure>"` (omitted when `None` – Phase 428; the declarative `into` target IS wire-carried data, not a closure).
- `Action.ReadFileBody(file, encoding, _)` → `file.Id` carried as the `fileRef` string + `encoding` as a bare enum; the blob (`file.Handle`) never serialises and `onRead` is `"<closure>"`. The decoded `FileRef` carries `Handle = None`.
- `FormFieldKind.*` `onChange` (every case; Phase 2177); `SelectSpec.OnChange` / `OnChangeMulti`, `TabsSpec.OnSelect` / `OnSelectTag`, `Disclosure.OnToggle` → emitted **only when present** (Phase 426 – an omitted handler arms the write-back default); a present sentinel decodes to `Some` no-op placeholder. `FileUploadSpec.OnSelect` and `StepperSpec.OnSelect` are optional in the same way – emitted **only when present**, a present sentinel decoding to a `Some` no-op placeholder and an absent key to `None`. (This line called them always-emitted until Phase 1962; the IDL and the §3.2 table have had them optional since the handler sweep, and the encoder emits them only when present. The corpus fixtures all carry one because they are closure-authored, not because the key is required.)
- `CellKindErased.*` handlers (`onEdit` / `onToggle` / `onClick` / `get` / `labelFn` / `hrefFn` / `toneFn` / `fractionFn` / `fn`).
- `GridSpec.OnRowClick`, `ChartSpec.OnPointClick`, `MapSpec.OnMarkerClick` → emitted **only when present** (rule 4); the value is `"<closure>"`. (There is no separate table spec record: a static table is the `staticRows` mode of `GridSpec` (§3.2) and is non-interactive, so it contributes no closure slot.)
- `Binding.Query` / `Binding.Selection` accessors – 0.2.0: **OFF the wire entirely** (the encoder omits the `accessor` key; no decoder ever read it). A decoded case synthesises the **identity projection** (Phases 421/427), so the host-fed `queryResults` / store-written selection flows through. `Binding.Computed` `fn`, `Column.Value`, `GridSpec.RowKey` keep their `"<closure>"` sentinels. A grid column's `value` is the host projection `Row -> CellValue`, so `"<closure>"` is the WHOLE of what the wire carries for it: `CellValue` is a HOST type — it has no wire shape, no `$type` dispatch and no corpus vector, and the type a cell resolves to is a host concern. The wire-survivable way to say what a cell shows is `Column.Field` + `CellFormat` (§5.1).
- `Binding.Local` `onCommit` / `format` / `parse` (the `flushOn` DU and `initialFrom` binding ARE encoded, and so are the optional `codec` and `commitTo` — the declarative twins of the three closures). A decoded `format` / `parse` is the IDENTITY codec, or the declared `codec` when one is present — **not** a value-discarding placeholder; see Section 3.3.3.
- `StateBehaviour.OnError` (the whole `ErrorPayload -> Node` callback).

The orchestrator's typed re-attachment happens downstream via `moduleMsgDecoder`. **The decoder is structural; type recovery is the host's responsibility.**

**Consequence (v1 limitation):** two ops differing *only* in an opaque `'Msg` / closure payload (e.g. `Dispatch (SelectRow 1)` vs `Dispatch (SelectRow 2)`) hash identically. The hash chain still detects structural tamper (op kind, NodeId, slot, fixed values, tree shape); it does not detect tamper purely inside an opaque payload.

---

## 5. `Binding.Static` payloads – typed forms + the residual `"<opaque>"` boundary

**Typed Static payloads (Phase 429).** The `Static` payload shapes the language itself enumerates encode **typed** – the encoder emits the same shape the typed decoders parse, so `encode ∘ decode` is byte-stable AND `decode ∘ encode` is value-faithful for them. The typed shapes, per slot:

| Slot(s) | Payload type | Typed wire form | Empty / `None` form |
|---|---|---|---|
| `FormFieldKind.Choice` / `SegmentedChoice` / `Combobox` `.options`, `FormFieldKind.Tokens.suggestions` (forms and filter chips), `SelectSpec.source` | `SelectOption list` | array of `{"label":<TextSource>,"value":<string>}` | `[]` |
| the same specs' `.value` — the single-value ones, i.e. every one above except `Tokens`, whose `.value` is the `string list` row below | `string option` | the plain string | `null` |
| `SelectSpec.values` (multi-select, Phase 291), `FormFieldKind.Tokens.value` (Phase 1121) | `string list` | array of strings, **in the document's own order** — never sorted, never de-duplicated | `[]` |
| `SparklineSpec.source` | `float seq` | array of numbers (rule 5 layout) | `[]` |
| `MapSpec.source` | `MapMarker seq` | array of `{"label":<TextSource>,"latitude":<number>,"longitude":<number>}` | `[]` |
| `GridSpec.source` / `ChartSpec.source` – the grid / chart / table **row feed** (Phase 665) | `Row seq`, where `Row` is an **open** `string`→scalar map (not a fixed record) | array of row objects – see *Row payloads* below | `[]` |
| `FormFieldKind.Range.value` | `float * float` | bare `{"max":<number>,"min":<number>}` – no `Static` envelope (Phase 423 shape, kept at 0.2.0) | – (both bounds always present) |
| `FormFieldKind.DateTimeRange.value` | `string * string` | bare `{"from":<iso>,"to":<iso>}` – no `Static` envelope (the `Range` posture, 0.7.0); ordered, `from <= to` by ordinal compare | – (both ends always present) |

**The option and marker labels (normative; operator ruling 2026-10-19, Phase 2345).** `SelectOption.label` and `MapMarker.label` are `TextSource`, as the table above writes them, so an option or a marker label can be bound or localised like every other user-visible text: all three arms ride the slot. A literal label is the BARE JSON string, the canonical form `TextSource.Literal` takes wherever it appears; the `{"$type":"Literal","text":…}` envelope is decode-accepted and normalises to it on re-encode; `Bound` and `I18n` labels carry their `$type` envelope. Every document written with string labels therefore reads unchanged. The IDL types both members `TextSource` since Phase 2811, which landed the widening in the announced breaking cut (Phase 2303), because widening a public record member is breaking for the hosts that construct it; every codec host reads and writes all three arms, pinned by the `select-textsource-labels` and `map-textsource-labels` vectors.

The typed encoding applies at the binding's `State.defaultValue` position too, and recursively through `Local.initialFrom` – the whole `Binding` in a typed slot is typed, not just the `Static` case. **This is not a footnote for the row feed**: the canonical editable-grid authoring shape is a `State`-sourced rows array (`nodes/grid-editable-state.json`), so a host that routes only `Static.value` through its slot-typed parser leaves the *principal* case un-normalised. Route every value-carrying `Binding` arm.

**Row payloads (Phase 665).** A row feed encodes as a JSON **array of row objects** – one object per row, its keys the row's field names, Ordinal-sorted within each row like every other canonical object (§2 rule 2). An empty feed encodes `[]`, **never** `null`. Cells are scalars under rule 11's recognised set (string / bool / int / int64 / float / float32 / `DateTimeOffset` / `DateTime` → Unix seconds); a `null` cell **omits its key** (rule 4 – absence is structural, the wire has no null); anything else renders the `"<opaque>"` sentinel *in that cell position only*. Decoded numbers surface as one number population, and an integral number renders in integer form per rule 5's shortest-round-trip layout – so a host whose runtime has a single numeric type emits bytes identical to one whose boxed types are exact. (That last point is a **conformance requirement, not an optimisation**: a host testing `int` before `float` will diverge on any runtime where every number satisfies every numeric test. Test `float` first.) Canonical fixtures: `nodes/grid-editable-state.json` and `nodes/chart-state-rows.json` (a `State`-sourced feed on both node kinds), `nodes/grid-1.json` and `nodes/chart-1.json` (a `Static`-sourced feed).

Rows carry **scalar cells only**. A cell that is itself an object or an array decodes structurally (so a lenient ingest is not rejected) but is display-opaque and re-encodes as the `"<opaque>"` cell sentinel – the residual boundary, narrowed from the whole slot to the cell seam.

**The two encode refusals (normative; Phase 1960).** Two host values in rule 11's recognised set have no faithful encoding, and a conformant row-feed encoder **refuses** each one rather than writing bytes for it. The refusal is typed and names the cell: the row's zero-based position in the feed and the cell's key.

- **A 64-bit integer outside ±2^53** — `ROW_CELL_INEXACT_INTEGER`. Every integer in [−2^53, 2^53] is exactly a double, so its bytes are exact and it encodes in integer form as before. Past either bound, the double an encoder would widen it to is a different number, which a reader cannot detect; the retired reference encoder wrote `9007199254740992` for `9007199254740993`. The rule binds the INTEGER type, not the number: a double holding the same value is a float cell and is never refused, and a value that must survive exactly rides as a string. This is the encode-side twin of the ruling that a JSON integer past 2^53 is not a number a conformant reader admits (Core's `INVALID_JSON`); the reader side is §2 rule 5's, amended with the reference host's parse move (Phase 2286).
- **A date-time that names no instant** — `ROW_CELL_UNSPECIFIED_DATETIME`: a .NET `DateTime` of `Unspecified` kind, a Python naive `datetime`. Its Unix seconds are not a property of the value; the retired reference encoder chose them through the ENCODING MACHINE's time zone, so one value encoded to different seconds on two servers. A date-time that names its instant (UTC, a local time with its zone, an offset) encodes exactly as before. No rule here reads it as UTC instead: a guess that is right on one machine and silently wrong on another is the hazard, restated.

There is no new cell kind, and no byte changes for any other cell. A feed that carries neither hazard encodes byte-for-byte as it did, which the reference host proves differentially over every row-source fixture in this corpus. A host whose authoring surface cannot hold one of the two values (a host whose only date value is an instant, or whose only number is a double) has nothing to refuse there, and says so per vector. The vectors are the hand-authored `row-encode/` family: each is a feed in host-neutral cell descriptors and either its canonical bytes or its refusal, with a boundary vector admitted beside each refusal so that a host refusing too much is caught as surely as one refusing too little.

**The residual-opaque boundary (by design).** A `Static` payload the language does NOT enumerate – a host domain record, a `PropValue.Native` op value, and (per *Row payloads* above) a **non-scalar cell inside a row** – still renders `"<opaque>"` under rule 11's best-effort primitives. This is deliberate: the wire never invents structure for content only the host can decompose; the decoder passes the sentinel through and **MUST NOT** attempt to reconstruct the original CLR type – the host's per-app schema re-hydrates downstream (`moduleMsgDecoder`). Nothing else falls through the catch-all silently: a new slot-typed payload shape MUST land its typed encoder + decoder + corpus fixtures in one §11 change-set, or be added to the residual list here.

**The row feed LEFT this list at Phase 665**, and it was the last *enumerable* payload on it. The list above is now exactly the content the wire genuinely cannot decompose – a host's own CLR/runtime object. Note what the removal cost: a row is an open name→scalar map, so a host domain record can no longer *be* a row; an author projects to that map first. That is precisely what makes rows wire-expressible, and it is why the boundary **disappeared** for the slot rather than narrowing within it. The visible consequence in the corpus is that no fixture under `nodes/` carries `"<opaque>"` any more – the sentinel now appears only in `lenient/` inputs (read-compat) and in the two typed *placeholder* re-encodes below.

**Read-compat (indefinite).** Two legacy wire forms – what the earlier encoder produced for a slot before it gained its typed form (pre-429 for the options / values / series / marker slots, pre-665 for the row feed) – stay decode-accepted at every typed slot:

- `"<opaque>"` → a **tagged placeholder**: options → `[ { Value = "<opaque>"; Label = Literal "<opaque>" } ]`; `string option` → `Some "<opaque>"`; `string list` → `[ "<opaque>" ]`; float / marker seqs → empty; **row feeds → the empty feed**, re-encoding as `[]`. A placeholder's re-encode is its **typed** form (e.g. the one-element placeholder options array) – pinned cross-host by the `lenient/lenient-opaque-static-*` corpus fixtures, and for rows by `lenient/lenient-665-rows-opaque-sentinel` (a `State`-sourced feed) and `lenient/lenient-460-explicit-default-column` (a `Static`-sourced one).
- `null` → the typed empty form (`[]` / `None`). This was the pre-429 F# boxes-to-`null` asymmetry (`box ([] : 'a list)` and `box None` are null references, which the old encoder wrote as JSON `null`); pinned by `lenient/lenient-null-static-options`. **This rule is scoped to the `Static.value` position and does NOT reach `State.defaultValue`, where `null` is a spelling of ABSENCE** — see *The absent `State.defaultValue`* below, which is the normative statement for that position and pins it with `lenient/lenient-1656-state-default-null`.

**The rows sentinel stays decode-accepted indefinitely**, exactly like the two forms above. Every tree persisted, permalinked, or op-stream-logged before Phase 665 carries `"<opaque>"` in its row-feed position; each such feed decodes to the **empty feed** and re-encodes as `[]`. This is a deliberate, permanent read-compat obligation on every conformant host, not a migration window – decoding is lenient, but the sentinel is never *emitted* for a row feed again. The rows are not recoverable (they were never on the wire); what the rule buys is that an old tree still decodes and renders as an empty grid rather than failing.

For a genuinely residual-opaque slot, the old rule still holds: the substituted placeholder must itself re-encode to `"<opaque>"` (a non-null reference of a non-recognised type). The invariant there remains `encode(decode(encode(x))) == encode(x)`, not value preservation – residual-opaque content is intentionally lost. Since Phase 665 that invariant governs the **cell** seam and the non-enumerated `Static` payloads listed above; the row feed itself is now value-faithful, so for it the stronger invariant holds – `decode ∘ encode` preserves the rows.

**Render semantics of an opaque options source (cross-host contract).** The placeholder above keeps the *codec* round-trip byte-stable, but it is **not** authored data and **MUST NOT** reach the DOM. For an options-bearing control (`Select` / `Choice` / `SegmentedChoice` – forms and filter chips alike) whose options binding is an opaque/non-array `Static` source, every conformant renderer emits **no concrete options** – only the control's own structural placeholder option (the empty-valued ` – ` entry where one is rendered). The decoder's `[ { Value = "<opaque>"; … } ]` placeholder is dropped at render time, never shown as a selectable `<option>`. The TS host realises this through its `asArray` coercion (a non-array source resolves to `[]`); the F# host strips the opaque placeholder in `resolveOptions`. This is a renderer-behaviour contract, not a wire-shape change – the JSON is unchanged and still round-trips identically. (Settled in workspace Phase 131; it superseded the earlier dual-host `form-1` parity gap.)

**The absent `State.defaultValue` (normative; Phase 1656).** The typed table above says what a
DECLARED default looks like at each slot. This says what an UNDECLARED one looks like, because rule
4 alone did not settle it and three hosts had reached three different answers.

**An absent `State.defaultValue` is OMITTED.** A canonical encoder writes the member only when the
document it re-encodes carried one, so a bare `{"$type":"State","key":k}` re-encodes as itself at
**every** slot, typed or not — including the slots whose typed empty is `[]` or `null`. Three
spellings reach the decoder and all three mean the same thing: the member missing, the member
present as JSON `null`, and either lenient alias (`initialValue` / `default`) present as `null`. All
of them decode to no default at all, and all of them re-encode to the omitted member. The typed
placeholder a slot's parser would yield for `null` is a DECODE-time artefact of that parser and is
**not** a wire fact; emitting it declares something the author did not.

**And it is not a RESOLUTION either** (amended, Phase 1690 — this sentence read "is a RESOLUTION
value (§3.3 — what an unwritten key resolves to)", which is the reading that licensed three hosts to
render a fabricated `0`). A bare `State` at an unwritten, unseeded slot resolves to NOTHING, at
every slot; [§24.8](#248-the-undeclared-half--a-bare-state-is-unresolved-phase-1690) is the
normative statement, and `render-text.json`'s `bare-state-numeric-slot-unresolved` vector pins it.

Two vectors pin it: `nodes/state-absent-default` carries a bare `State` at the five typed slots that
had no fixture — `Float`, `Int`, a row feed, an options source and a float sequence, whose
placeholders are `0`, `0`, `[]`, `[]` and `[]` — and `lenient/lenient-1656-state-default-null` pins
the two null spellings normalising to it. Their refusing twin is
`reject/reject-state-default-without-key`: the default is the OPTIONAL member of this binding and
the `key` is the required one, and a host that read the optionality the other way about would decode
a reader of the empty key rather than refuse.

*Why omission and not the typed empty.* At a collection slot the two are different claims and the
format already spends both. A declared `[]` is a claim about content that the seeding rule reads —
`{"$type":"State","key":"members","defaultValue":[]}` is the direct spelling of "I read this key and
carry no data of my own", the shape a `Transform` source's remedy text tells an author to write, and
a declaration that deliberately neither wins the first-declaration race nor conflicts with a sibling
that carries rows. Absence is the claim that nothing was declared at all. A host that re-emits the
typed empty for an absent default respells the second as the first on every round trip, and a
document that has been through such a host can no longer be told from one whose author wrote the
empty declaration deliberately.

*What the posture costs, stated plainly.* A consumer that wants to distinguish "the author
deliberately declared no default" from "the author said nothing" cannot: rule 4 gives this format no
`null` case, so the two are one fact and would need a third spelling minted for them. The narrower
and realer cost is at the `string option` slots, where the typed empty IS `null` (the table above):
a default DECLARED as `None` has no bytes of its own and is indistinguishable from an undeclared
one. That is the price of one canonical form per fact, and it is paid at exactly one slot family.

*What the posture does NOT settle.* A default the document DID carry and the slot's parser cannot
read is a different fact, and the hosts do not yet agree on it — some drop it to no default, some
substitute the slot's typed placeholder, and the hosts that do not type this position at all carry
the value through structurally. All three are non-fabricating in the sense above (none invents a
member the document lacked); none is normative here, and no vector pins it.

**`TextSource.I18n` arguments — the discriminated-BY-INSPECTION argument (normative; Phase 1661).**
An `I18n` argument bag maps a placeholder name to an ARGUMENT, and an argument is a `Binding<JSON>`
— not a bare JSON value. `"{count} items left"` therefore takes its count from the same slot the
list beside it reads, which is what the slot could not express before.

**The wire carries no tag saying which of the two an argument is; the codec INSPECTS the shape.**

- An **object carrying a `$type` member** is the BINDING form and decodes as a `Binding<JSON>`.
- **Any other JSON value** is the LITERAL form and decodes to `Static` carrying that value.

**On encode, a `Static` argument carrying a value emits the BARE value**, and every other arm emits
its own `$type` object. That is the whole reason the widening moves no shipped byte: every argument
any host has ever emitted was a literal, every literal decodes to exactly that arm, and
`nodes/image-caption-i18n-1.json` (`"args":{"year":1908}`) and `nodes/tooltip-metric-1.json`
(`"args":{}`) are byte-identical across it. A `Static` carrying NO value is `{"$type":"Static"}` —
absence is structural (rule 4, and *The absent `State.defaultValue`* above) and has no bare
spelling, so it does not collapse.

The vectors: `nodes/text-i18n-bound-arg-1` (one bound argument), `nodes/text-i18n-mixed-args-1` (one
bag carrying both arms — the only vector in which a host that read the discriminator off the BAG
rather than off each ARGUMENT fails, since both single-arm vectors pass under either mistake), and
`lenient/lenient-1661-i18n-arg-tagged-static` (the tagged `{"$type":"Static","value":v}` spelling,
decode-accepted and normalising DOWN to the bare value — §16's bare-string `TextSource.Literal` rule
one level in — beside a valueless `Static` that stays tagged).

*Two shapes the inspection makes unreachable, stated because they are not obvious.* A literal
argument that is itself a JSON object carrying a `$type` member is **not expressible**: the
inspection reads it as a binding. And an object whose `$type` names no known binding case is
**refused** (`UNKNOWN_DU_CASE`) rather than read as an unrecognised object literal —
`reject/reject-i18n-arg-unknown-binding-case`. Falling back to the literal reading there would
substitute a discriminator's own text into a sentence a reader reads, which is worse than refusing
the document. A known case with a required member missing refuses at the argument's own path —
`reject/reject-i18n-arg-binding-missing-key`.

*What is unchanged.* Rule 12 governs the LITERAL arm exactly as it governed the whole bag before: a
JSON `null` at any depth inside a literal argument is refused at the null's own path
(`reject/reject-null-i18n-arg`, `WRONG_TYPE` at `$.kind.text.args.name`), and a literal round-trips
faithfully at any depth within the §21 limits. **Rule 12 governs the TAGGED spelling of a literal
identically** — a `null` inside `{"$type":"Static","value":…}` at an argument is refused at
`<arg>.value`'s own path, not admitted through the generic binding-payload reading. One payload
position under two spellings cannot have two null postures: a host that read the tagged spelling
permissively would substitute a value where every other host refused the document, and no vector
would have caught it, because the tagged spelling is a lenient input nobody emits.

**The `Binding.I18n` relationship (normative; Phase 1661).** `Binding.I18n` and `TextSource.I18n`
now carry the **same argument type**. They keep two differences, and both are stated here rather
than left to be inferred, because a reader who assumed either way round would be wrong about one of
them:

1. **Presence.** `TextSource.I18n.args` is REQUIRED and always emitted, including as `"args":{}`;
   `Binding.I18n.args` is OMITTED when absent.
2. **The canonical spelling of one argument.** A `TextSource.I18n` literal argument is BARE, per the
   inspection rule above. A `Binding.I18n` argument always carries its `$type` envelope, including a
   `Static` one.

*Why they differ, and why that is a decision rather than an oversight.* Each slot's canonical form is
pinned by what already shipped on it, and this phase was designed so that neither moves. The
inspection rule exists precisely to keep `TextSource.I18n`'s literal bytes; `Binding.I18n`'s bag was
binding-typed from the start and has no bare literal form to preserve, so giving it the collapse
would change the canonical emission of a shipped surface to buy no capability at all — that slot can
already carry a literal, as `Static`. A host reading either slot must implement both spellings; a
host WRITING either has exactly one canonical answer at each.

---

## 5.1 Wire-survivability boundary (Phase 378)

Sections 4 and 5 define the two erasure sentinels – `"<closure>"` (a function value) and `"<opaque>"`
(a non-enumerated `Binding.Static` payload). This section **names the boundary once, across the whole
author-facing vocabulary**: which constructs survive the wire faithfully vs which erase and become
invisible to op-stream replay, structural diffing, AiTools introspection, and the TypeScript / Python
hosts.

**Verdicts.** *survivable* – round-trips value-faithfully. *host-only* – the whole case erases to a
sentinel; a decoded / replayed / introspected tree sees an inert placeholder (dead on decode).
*partial* – a survivable skeleton with a closure/opaque **sub-field** that erases (the sub-field's
posture is enumerated per-slot in Section 4 and machine-checked by `Fuaran.UI.SlotCapability`).

This table is a projection of **`Fuaran.UI.WireSurvivability`** (the authoritative, code-side
classification), which the `WireSurvivability` coverage test asserts covers **every** union case of
every DU below – so a new `NodeKind` / `Binding` / `Action` / ... case cannot ship unclassified. The
build-time `Fuaran.UI.Validator` `WireSurvivabilityCheck` (**FUARAN084**) steers authors off the one
cleanly-detectable whole-case escape, `Binding.Computed` (advisory when hand-authored, Error in
orchestrated / AI-emitted contexts); the runtime `DeadOnDecode` lint (FUARAN080/081) covers the
type-dependent cases (opaque `Static`, closure grid columns).

**The declarative escape ladder** – every host-only / partial case has a wire-survivable alternative
(the *Recoverable alternative* column): omit an event handler to arm the renderer's **write-back
default** (`Binding.State` / `Binding.Filter`); use `Column.Field` + `CellFormat` instead of a closure
grid column; use `Binding.Transform` (data derivation) / `Binding.Format` (formatting) / `Binding.State`
instead of `Binding.Computed`; use `Action.Call ... into: State/Query` instead of an `onResult` closure.

_This block is a PROJECTION of `Fuaran.UI.WireSurvivability`, and since Phase 1674 that claim is
checked rather than asserted: the reference host's `WireSurvivability` suite reads this section and
fails when a classified case is missing here, when a case here no longer exists in the code, or when
the two disagree about a verdict. It is checked from the AUTHORING side, where the change that
invalidates the projection is made. The prose in the third column stays authored - the gate governs
membership and verdict, not wording. The four rows this repair removed (`NodeKind.Layout`,
`.Display`, `.Input`, `.Visualisation`) were the category wrappers Phase 692 deleted, and the three
tables that followed them were headed by `LayoutKind` / `DisplayKind` / `InputKind`, DUs that no
longer exist; `NodeKind` is flat, and its 43 rows are below._

**`NodeKind`**

| Case | Wire | Recoverable alternative |
|---|---|---|
| `NodeKind.Custom` | survivable | – |
| `NodeKind.ErrorBoundary` | survivable | – |
| `NodeKind.Switch` | survivable | – |
| `NodeKind.FragmentDecl` | survivable | – |
| `NodeKind.FragmentRef` | survivable | – |
| `NodeKind.Mount` | partial | – |
| `NodeKind.Box` | survivable | – |
| `NodeKind.SplitPanel` | survivable | – |
| `NodeKind.Tabs` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `NodeKind.Stepper` | partial | – |
| `NodeKind.SummaryList` | survivable | – |
| `NodeKind.Disclosure` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `NodeKind.Modal` | survivable | – (both Phase 1119 members are plain wire data: `modality` a bare enum, `anchor` a string) |
| `NodeKind.ScrollArea` | survivable | – |
| `NodeKind.Heading` | survivable | – |
| `NodeKind.Markdown` | survivable | – |
| `NodeKind.Text` | survivable | – |
| `NodeKind.Metric` | survivable | – |
| `NodeKind.Badge` | survivable | – |
| `NodeKind.Sparkline` | survivable | – |
| `NodeKind.Callout` | survivable | – |
| `NodeKind.Progress` | survivable | – |
| `NodeKind.Skeleton` | survivable | – |
| `NodeKind.Icon` | survivable | – |
| `NodeKind.LabelValueRow` | survivable | – |
| `NodeKind.Fact` | survivable | – |
| `NodeKind.Link` | survivable | – |
| `NodeKind.Image` | survivable | – |
| `NodeKind.Media` | survivable | – |
| `NodeKind.Embed` | survivable | – |
| `NodeKind.List` | survivable | – |
| `NodeKind.Tree` | partial | – |
| `NodeKind.Toast` | survivable | – |
| `NodeKind.CodeBlock` | survivable | – |
| `NodeKind.Math` | survivable | – |
| `NodeKind.Drawing` | survivable | – |
| `NodeKind.Form` | survivable | – |
| `NodeKind.Filters` | survivable | – |
| `NodeKind.Button` | survivable | – |
| `NodeKind.FileUpload` | partial | – |
| `NodeKind.Select` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `NodeKind.DataGrid` | partial | use Column.Field + CellFormat instead of a closure Value; RowKeyField instead of RowKey; the click write-back default for OnRowClick. The **row feed on `source` is survivable** since Phase 665 (§5) – the remaining erasure in this kind is its closure slots, not its data |
| `NodeKind.Chart` | partial | – |
| `NodeKind.Map` | partial | – |

**`FormFieldKind`**

| Case | Wire | Recoverable alternative |
|---|---|---|
| `FormFieldKind.Text` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.Number` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.Checkbox` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.Toggle` | partial | – |
| `FormFieldKind.Choice` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.TextArea` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.RangedNumber` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.SegmentedChoice` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.Combobox` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot. `allowFreeText` and the option source are DATA and survive intact; the erasure here is the handler alone |
| `FormFieldKind.DateTime` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.DateTimeRange` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.Rating` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot. `max` and `allowHalf` are DATA and survive intact; the erasure here is the handler alone |
| `FormFieldKind.Color` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `FormFieldKind.Tokens` | partial | omit the handler – the renderer's write-back default rewrites the WHOLE token list into the control's writable Binding.State / Binding.Filter value slot on every add and remove, which is what preserves the reader's own chip order on a decoded tree. `allowFreeText` and the suggestion source are DATA and survive intact; the erasure here is the handler alone |
| `FormFieldKind.Range` | partial | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |

**`CellKindErased`**

| Case | Wire | Recoverable alternative |
|---|---|---|
| `CellKindErased.Text` | survivable | – |
| `CellKindErased.Numeric` | survivable | – |
| `CellKindErased.Date` | survivable | – |
| `CellKindErased.Editable` | host-only | – |
| `CellKindErased.Checkbox` | host-only | omit the handler – the renderer's write-back default writes the change to the control's writable Binding.State / Binding.Filter value slot |
| `CellKindErased.Button` | partial | – |
| `CellKindErased.ButtonGroup` | partial | – |
| `CellKindErased.Link` | host-only | – |
| `CellKindErased.Pill` | host-only | – |
| `CellKindErased.TonedPill` | survivable | – |
| `CellKindErased.Progress` | host-only | – |
| `CellKindErased.Custom` | host-only | – |

**`CellFormat`**

| Case | Wire | Recoverable alternative |
|---|---|---|
| `CellFormat.None` | survivable | – |
| `CellFormat.Number` | survivable | – |
| `CellFormat.Currency` | survivable | – |
| `CellFormat.Percent` | survivable | – |
| `CellFormat.SignificantDigits` | survivable | – |
| `CellFormat.DateTime` | survivable | – |
| `CellFormat.Duration` | survivable | – |
| `CellFormat.RelativeTime` | survivable | – |
| `CellFormat.Custom` | host-only | – |

**`Binding`**

| Case | Wire | Recoverable alternative |
|---|---|---|
| `Binding.Static` | partial | a language-enumerated slot payload round-trips – including the grid/chart row feed since Phase 665; a non-enumerated value (a host domain record, a non-scalar cell inside a row) erases to "<opaque>" – prefer a typed slot, Binding.State / Binding.Filter, or Binding.Transform |
| `Binding.Query` | partial | – |
| `Binding.Filter` | survivable | – |
| `Binding.Selection` | partial | – |
| `Binding.State` | survivable | – |
| `Binding.Now` | partial | – (the instant is a HOST input, never wire content — §3.3.1; only the declared `grain` rides the wire) |
| `Binding.Computed` | host-only | – |
| `Binding.I18n` | survivable | – |
| `Binding.Local` | partial | survivable with a declared codec / commit target: `codec` (a locale-free edit-buffer codec) and `commitTo` (the State key the flush writes) are the declarative twins of the format/parse/onCommit closures, and a decoded Local without them uses the IDENTITY codec and commits nowhere. Host closures remain host-only – Section 3.3.3 |
| `Binding.Format` | survivable | – |
| `Binding.Transform` | survivable | – |
| `Binding.Expr` | survivable | – (expression and params are data through the `ColExpr` codec; no closure – Section 3.3.2) |
| `Binding.Invoke` | survivable | – |

**`Action`**

| Case | Wire | Recoverable alternative |
|---|---|---|
| `Action.Dispatch` | host-only | – |
| `Action.Call` | partial | Action.Call with into: IntoState / IntoQuery is the declarative result target |
| `Action.Notify` | survivable | – |
| `Action.Navigate` | survivable | – |
| `Action.SetState` | survivable | – |
| `Action.AiTool` | survivable | – |
| `Action.Chain` | survivable | – |
| `Action.CommitLocal` | survivable | – |
| `Action.WriteToClipboard` | survivable | – |
| `Action.Print` | survivable | – |
| `Action.Confirm` | survivable | – |
| `Action.Focus` | survivable | – |
| `Action.Choose` | survivable | – |
| `Action.Require` | survivable | – |
| `Action.ReadFileBody` | partial | – |
| `Action.Invoke` | survivable | – |

**`TextSource`**

| Case | Wire | Recoverable alternative |
|---|---|---|
| `TextSource.Literal` | survivable | – |
| `TextSource.Bound` | survivable | – |
| `TextSource.I18n` | survivable | – |

**Design note - the `Binding.Computed` replacement (deferred at Phase 378; ADOPTED as `Binding.Expr`).**
Phase 378 assessed introducing a bounded scalar-expression binding as a wire-survivable replacement for
`Binding.Computed` and **deferred it**, on the ground that the residual gap was only *arbitrary scalar
expressions*, "for which no concrete demand is yet recorded". It recorded the condition on which the
decision would change: a purely *additive* `Binding` case is a minor-version change per Section 15.4, so
one "can land post-publish if demand materialises".

**Demand materialised, and the case is adopted** - `Binding.Expr`, specified at Section 3.3.2. What
changed is not the design argument, which stands unaltered, but the evidence: live composition of a
string from form fields, a total computed from current selections, a boolean combination of two state
slots, and a presence test are each recorded, cross-family and repeatedly, in the demand census - every
one of them a SCALAR, and every one of them expressible before this case only by routing through a
1x1 `Binding.Transform` frame or by an F#-only closure. Note what the adoption does NOT do: it mints no
operator (the vocabulary is `Fuaran.Core`'s existing `ColExpr`, reused verbatim), it introduces no
general expression language, and it does not retire `Binding.Computed`, which remains a clearly-marked
host-only escape - what changes there is that FUARAN084's remedy can now name a declarative replacement
for the scalar case instead of pointing at the nearest detour.

---

## 5.2 Replay verification (normative host obligation, Phase 1674)

The op-stream's hash chain is specified in §5.3 below, and the three reference hosts
compute it identically — the chain hashes agree **character for character** across F#, TypeScript and
Python, which was measured rather than assumed. What differed, and what this section settles, is
whether a host's REPLAY entry point verifies that chain before it applies anything.

It differed silently, and in the direction that matters. The F# host's `Replay.applyTo` verifies the
whole segment first and refuses everything on a break, with `applyToUnverified` as the named opt-out.
The TypeScript and Python hosts' `applyTo` / `apply_to` fold without verifying and offer a separate
`verifyChain`. Each host is internally honest — both TypeScript's module header and this host's
function names say which they are — but a host author porting the F# idiom by name gets a replay
engine with no tamper detection, and nothing outside the three implementations said so.

**What is NOT specified, deliberately.** Whether verification is the DEFAULT of a host's replay entry
point is a host API-design decision and stays one. Verification is O(n) hashing over the segment, a
host may hold a segment it has already verified, and two of the three hosts ship the unverified
default in published packages — so mandating convergence would be a breaking semantic change to
those packages in order to state a property their own documentation already states. The wire is not
what disagrees here.

**What IS required:**

1. A host MUST provide chain verification as a callable operation, distinct from applying ops. A host
   that can replay but cannot verify offers no way to tell a faithful stream from a forged one.
2. A host's replay entry point MUST document, at the entry point, whether it verifies. "Documented at
   the entry point" is the obligation: a reader reaching for the function is who needs the answer,
   and this whole divergence is what happens when the answer lives somewhere else.
3. A host that verifies as part of replay MUST refuse the WHOLE segment on a chain break and MUST NOT
   replay the prefix before it. This is the one behaviour that must not differ, because it is
   observable in the RESULT rather than in an API: a host replaying the prefix produces a tree, and a
   caller cannot tell that tree from a complete one. Both postures are defensible in isolation; only
   one of them can be the contract.
4. Naming MUST NOT imply the stronger posture. A host whose unqualified entry point does not verify
   MUST NOT name its verifying variant as the qualified one — the unmarked name goes to the weaker
   guarantee only where the marked name carries the stronger, never the reverse.

**Current conformance.** F#: verifies by default, `applyToUnverified` named for the opt-out, refuses
the whole segment (1, 2, 3, 4). TypeScript and Python: fold without verifying, `verifyChain` /
`verify_chain` separate and documented at the entry point (1, 2, 4 — obligation 3 does not apply to a
replay that does not verify). No host is out of conformance with this section as it stands; what
changes is that a fourth host now has the rule in front of it, and that a host moving to
verify-by-default inherits obligation 3 with it.

## 5.3 Op-stream chain and DAG content address (normative, Phase 2115; the DAG address re-stated by Phase 2645)

An op-stream records `TreeOp`s (§3.4) together with their provenance: who applied the op, when, under
which prompt, and with what outcome. Two record shapes carry that history, and each has its own hash.
In the **linear chain** every record names its predecessor's hash and its own position in the stream.
In the **DAG** every record names zero or more parent addresses and no position at all, so a stream can
branch and merge. The two hashes are different functions (§5.3.4). This section defines both
byte for byte: a reader holding this document and nothing else can recompute every stored hash in
`chain/chain-corpus.json` and in the `dag/` family.

### 5.3.1 Rules common to both pre-images

- **Digest.** SHA-256 over the UTF-8 bytes of the pre-image string, rendered as 64 lower-case
  hexadecimal characters. Every hash and every parent reference in this section has that form.
- **`<op>`** is the canonical encoding of the `TreeOp` (§2, §3.4), embedded verbatim as a JSON value —
  not re-quoted as a string. It is exactly the bytes of an `ops/` fixture.
- **`<ts>`** is the record's timestamp in whole Unix seconds, an integer under §2 rule 5.
- **`<actor>`** is the typed actor in a **pinned** member order (`kind` first, then the case's fields
  in this order — not Ordinal order): `{"kind":"human","id":<id>}` or
  `{"kind":"agent","model":<model>,"version":<version>,"id":<id>}`.
- **`<promptId>`** is the prompt id as a JSON string, or the literal `null` when the record has none.
- **`<result>`** is the apply outcome: `{"kind":"success"}`, or
  `{"kind":"failure","code":<code>,"message":<message>}`. This is the pre-image spelling, and it is not
  the DAG record's wire member: a `dag/` record carries `"resultEnvelope":{"$type":"Success"}` (or
  `{"$type":"Failure","code":…,"message":…}`), and a verifier maps it to the form above before hashing.
- Every string, wherever it sits, is quoted under §2 rule 6 and with no other escape. There is no
  whitespace anywhere in a pre-image.
- **A pre-image is not a wire emission.** Its members appear in the pinned order this section gives,
  not the Ordinal order of §2 rule 2, and an absent `promptId` is the literal `null` that §2 rule 4
  keeps out of every emission. A host builds the pre-image from the template, never by running its
  canonical encoder over an object holding the same members — that produces different bytes.

### 5.3.2 The linear chain (format version 2)

For the record at 1-based position `sequence`:

```text
hash     = SHA-256( previousHash + "|" + payload )
payload  = {"seq":<sequence - 1>,"actor":<actor>,"op":<entry>}
entry    = {"v":2,"op":<op>,"ts":<ts>,"promptId":<promptId>,"result":<result>}
```

- **Previous hash and separator.** `previousHash` is the preceding record's `hash`. The separator is the
  single character `|` (U+007C) between the previous hash and the payload; nothing else is inserted.
- **Genesis previous-hash.** The first record of a stream (`sequence` 1) takes sixty-four `0`
  characters as its `previousHash` — the corpus's `genesisPreviousHash`.
- **Sequence basis.** A record's `sequence` is 1-based. The pre-image folds the **0-based** index,
  `sequence - 1`, so the first record hashes `"seq":0`. The 1-based value never enters the hash.
- **The payload's members, in order:** `seq`, `actor`, `op`. The payload's `op` member is not the
  `TreeOp`: it is the provenance `entry`, whose members are, in order, `v`, `op` (the `TreeOp`), `ts`,
  `promptId`, `result`.
- **The format tag.** `v` is the chain format version, the integer `2`, and it is the **first member
  of the entry** — inside the payload, not at the head of the payload or of the pre-image. Because it is
  inside the digest, relabelling a record's format breaks its hash, and a reader can lift it from the
  entry to reject a format it does not know before it attempts a verification that would only report a
  mismatch. Any change to this pre-image, to the entry's shape or to the digest moves `v` in lock-step
  with `chain/chain-corpus.json`. An entry with no `v` member is the retired version-1 format, which
  this section does not define and which never verifies under the version-2 pre-image.
- **Verification.** A record verifies when its `previousHash` equals the preceding record's `hash` (the
  genesis previous-hash for `sequence` 1), its `sequence` is one more than its predecessor's, and its
  `hash` recomputes. §5.2 sets what a host must offer around that check.

Worked example — `chain/chain-corpus.json`'s first record (`ops/op-removenode.json`, a human actor
`u`, no prompt, timestamp `1700000000`). Its pre-image is

```text
0000000000000000000000000000000000000000000000000000000000000000|{"seq":0,"actor":{"kind":"human","id":"u"},"op":{"v":2,"op":{"$type":"RemoveNode","target":"metric-1"},"ts":1700000000,"promptId":null,"result":{"kind":"success"}}}
```

and its hash is `914d7631416d77f24aeea88a63d5e0fa376073366f390ae718f0910ae45dee0c`, the stored value.

### 5.3.3 The DAG content address

Since Phase 2645 (the cut) the op DAG is Fuaran.Core's DAG over the linear chain's provenance entry: a node's
address is Core's `Dag.nodeId` under the SHA-256 hash function of §5.3.2, over the node's parents, its actor and
its **entry** — the very `entry` §5.3.2 defines, so a node's op is byte-identical to the linear record's.

```text
hash  = SHA-256( <parents> + "|" + <actor> + "|" + <entry> )
entry = {"v":2,"op":<op>,"ts":<ts>,"promptId":<promptId>,"result":<result>}
```

- **Parents are sorted inside the hash.** `<parents>` is the record's parent addresses, **unquoted**, sorted in
  Ordinal order and joined by a single `,` (U+002C) — whatever order the record lists them in. (Each is 64
  lower-case hex characters, so Ordinal, code-point and byte order coincide.) A node with no parents — a genesis
  node — contributes the empty string, so its pre-image begins with `|`. The wire record keeps its parents in
  **author order**; only the pre-image sorts. A merge of `{A,B}` and a merge of `{B,A}` therefore have one address.
- **The separators.** One `|` (U+007C) between `<parents>` and `<actor>` (the §5.3.2 hash function's separator),
  and one between `<actor>` and `<entry>` (Core's node payload). Nothing else is inserted.
- **A merge node is an ordinary node.** It has two parents, and its `op` is its reconciliation **script** (§34.4)
  as a `Batch` — `{"$type":"Batch","ops":[]}` where the fold needs no script. Its address folds that op like any
  other; there is no outcome-tree identity. Replaying a merge node is Core's closure fold of its ancestors (both
  branches, in Core's deterministic drain order) and then the script, and a host mints a merge node only when that
  replay reaches the tree §34.4 derives.
- **What is outside the address.** `streamId` (the store's partition key). The record's `hash` member is the
  output.
- **Retired at the cut.** The `outcomeHash` member, the `"merge"` pre-image and the `tombstoned` member. A pruned
  node leaves a store's live set for its skeleton (its address and parents, no payload) and is never a wire
  record. A `dag/` record that carries `outcomeHash` or `tombstoned` is a pre-2645 record: its address does not
  recompute, and a reader refuses it by name rather than lifting it.
- **No format tag — a property, not an omission to fill in.** Nothing in a DAG record identifies the pre-image
  rule that produced its address. A change to this pre-image therefore **re-addresses every node**, and a stored
  address made under an earlier rule is simply one that does not recompute: it is not upgraded in place and does
  not carry forward. The typed actor's arrival (Phase 1144) and the cut (Phase 2645) were such changes, and the
  `dag/` manifest records each re-minting; a store written before the cut is re-addressed by the one-release
  re-mint tool.

Worked example — `dag/dag-genesis.json` (actor human `u1`, no parents, no prompt, timestamp `1700000000`). Its
pre-image is

```text
|{"kind":"human","id":"u1"}|{"v":2,"op":{"$type":"RemoveNode","target":"n1"},"ts":1700000000,"promptId":null,"result":{"kind":"success"}}
```

and its hash is `4624bd23859bd2de3ccdfebaa9f460cc4a8a962e8630a2ce2baa6f543f646192`, the stored value.

### 5.3.4 The two hashes are different (normative)

**A single-parent DAG node's address is not the linear hash of the same record, and a host MUST NOT
treat either as the other or derive one from the other.** The two share the `entry` byte for byte, but the
DAG pre-image has no sequence and no previous hash: its prefix is the sorted parents and the actor sits
beside the entry rather than in a `seq`/`actor`/`op` payload. Lifting a linear
stream into the DAG — each record becomes a node whose single parent is the previous node's address,
the first record a node with no parents — preserves the tree that replay produces and re-addresses every
record. The worked pair, recomputed from `chain/chain-corpus.json` at authoring time:

| `chain-corpus.json` record | linear hash (stored) | DAG address of the same record |
|---|---|---|
| sequence 1 (no parents in the DAG) | `914d7631416d77f24aeea88a63d5e0fa376073366f390ae718f0910ae45dee0c` | `6b60513e1c8153d9818a11190c4c37b92a011de257735515f9a3acda61f96935` |
| sequence 2 (single parent `6b60513e…`) | `5b7c55d6668e524aab6e1a6c8d443c54bba9c01deb521bc7460c28d3e1072a05` | `9a2c8df625020265e51b7c751e283ba7ad583c4bb049b567000f2c4ec71b4335` |

The first row's DAG pre-image is
`|{"kind":"human","id":"u"}|{"v":2,"op":{"$type":"RemoveNode","target":"metric-1"},"ts":1700000000,"promptId":null,"result":{"kind":"success"}}`
(re-minted by Phase 2645; the Phase 2115 addresses were the pre-cut pre-image's).

### 5.3.5 Conformance

- **The linear chain is required** of every host that claims the op-stream layer. Such a host computes
  and verifies the §5.3.2 hash and reproduces every `hash` and `previousHash` in
  `chain/chain-corpus.json`.
- **The DAG content address is a declared profile.** A host that claims it mints and verifies
  addresses under §5.3.3 and recomputes the stored `hash` of every record in `dag/`. A
  host that certifies against `dag/` only as a record codec — decode, re-encode, byte-equal — does not
  claim the profile, and it MUST NOT mint an address of its own: a guessed address fails verification
  wherever a claiming host reads it. Today the reference host is the only host that claims the profile;
  every other host certifies against `dag/` as a codec, and re-certified the re-minted records at
  fuaran#2646, each refusing a record that carries a retired member by name.

### 5.3.6 The checkpoint seal (normative, Phase 2652; the rule cut by Phase 2305)

A **checkpoint** is a tree state stored beside a stream so that replay can resume from it rather than from genesis.
Its **seal** binds the state to the point in the history it stands at. There is one seal, Fuaran.Core's strict
snapshot seal, for the linear checkpoint and for the DAG checkpoint alike; only the anchor differs.

```text
seal     = SHA-256( <anchorHash> + "|" + payload )
payload  = {"snapshot":true,"seq":<anchorSeq>,"state":<state>}
```

- **`<state>`** is the canonical encoding (§2) of the checkpoint's tree, embedded verbatim as a JSON value. A host
  decodes a stored state and re-encodes it canonically before sealing; it never seals bytes it has not re-encoded.
- **The payload's members, in this order:** `snapshot` (the literal `true`), `seq`, `state`. As in §5.3.1, this is a
  pre-image and not a wire emission: the order is pinned, and there is no whitespace.
- **The linear anchor.** A checkpoint at `sequence` N, the number of records folded into its state, takes
  `<anchorSeq>` = N and `<anchorHash>` = the `hash` of record N (its `previousChainHead`). The 1-based count enters
  the pre-image as it stands: a checkpoint after two records seals `"seq":2`.
- **The DAG anchor.** A checkpoint at node `<node>`, whose state is the fold of the node's ancestor closure with the
  node's own op applied, takes `<anchorSeq>` = `0` and `<anchorHash>` = `<node>`, the node's §5.3.3 address. It is
  the linear seal of a history that begins at the node, so the two are one function at two anchors.
- **Strict, never chain-only.** The state is inside the seal, so a swapped state, a moved anchor and a replaced seal
  each fail to recompute. There is no pre-image that binds the anchor without the state.
- **Retired.** The pre-2305 linear pre-image (`{"snapshot":true,"seq":N,"tree":…}`) and the pre-2645 DAG pre-image
  (`{"snapshot":true,"tree":…}` under the node). A checkpoint sealed by either does not recompute: a linear one is
  re-sealed once by the reference host's migration, and a DAG one is re-taken at its re-minted node (§5.3.3 "No
  format tag" — the node it stood at no longer exists under that address).

**Verification and its refusal classes.** A host verifying a linear checkpoint and the tail above it checks, in
this order, and reports the FIRST break:

1. **`seal`** — the seal does not recompute from the anchor and the state. The tail is not walked.
2. **`tail`, at a 0-based index into the tail, with one reason.** Each tail record is walked from the anchor
   `(sequence, previousChainHead)` under the §5.3.2 rule, checking in this order:
   - `sequenceMismatch` — its `sequence` is not one more than the anchor's (or its predecessor's): a dropped or an
     inserted record.
   - `prevHashLinkBroken` — its `previousHash` is not the anchor's hash (or its predecessor's `hash`).
   - `hashMismatch` — its `hash` does not recompute.

The whole tail is walked, not its first link only: a break below the first record is a break. A DAG checkpoint is
verified by recomputing its seal at its node, and the history above it under §5.3.3; a node above the checkpoint
that does not descend from its node is history the checkpoint does not cover, and is refused.

Worked example — `chain/checkpoint-corpus.json`'s checkpoint (sequence 2, state `nodes/markdown-1.json`). Its
pre-image is

```text
5b7c55d6668e524aab6e1a6c8d443c54bba9c01deb521bc7460c28d3e1072a05|{"snapshot":true,"seq":2,"state":{"id":"markdown-1","kind":{"$type":"Markdown","text":"Updated hourly."}}}
```

and its seal is `464d861fb8f8a17a06ebbd2439df01fc5eb923c803bc0db90b608ec98ec06087`, the stored `snapshotHash`. The
same state sealed as a DAG checkpoint at the §5.3.3 worked example's node `4624bd23…` (`seq` 0, that address as the
anchor hash) seals to `8d28ad3ab53318a0d6e15e809b12c1415bfbf514b8aca952ec5427cad048d63c`. (Both states are the
seal's subject only; neither is claimed to be the replay of the history below it.)

**Conformance.** A host that claims checkpoints on the linear chain reproduces the stored `snapshotHash` in
`chain/checkpoint-corpus.json` byte for byte and refuses each of its vectors at the class and index the vector
names. The DAG checkpoint follows the DAG content address: it is part of that declared profile (§5.3.5), and only a
host that claims the profile seals one.

## 6. `DecodeError` envelope + the eight codes

Every wire-shape violation surfaces a **structured, recoverable** error (never a throw). The envelope:

```json
{ "Code": "<one of the eight codes>",
  "Path": "<JSONPath-ish location, e.g. $.kind.text>",
  "Message": "<human/AI-readable description>",
  "ExpectedShape": "<optional hint string>" }
```

`Path` uses a `$`-rooted dotted form. **`$type` appears literally in the path when, and only when, the DISCRIMINATOR is at fault** — that is, when the document carries a literal `"$type"` member whose value is not a recognised case (e.g. `$.kind.$type`, `$.kind.text.$type`, `$.kind.shapes[0].$type`). A **bare enum** — a plain JSON string in a named field, with no `$type` member at that position (`style.tone`, `kind.trendPolarity`, `accessibility.liveRegion`, `kind.protection`, `kind.staticRows.defaultSort.direction`) — carries no discriminator on the wire, so its `Path` is the **field's own, with no suffix** (`$.style.tone`). Both populations raise `UNKNOWN_DU_CASE`; they differ only in the path. A suffix appended to a bare enum names a JSON member the document does not contain and an author cannot repair at, which is why this is a rule rather than a stylistic preference. _(Phase 1073 ruled the bare-enum spelling. It is a clarification of the sentence this paragraph already carried, not a new decision — but it had to be made explicit, because three hosts including BOTH reference implementations appended the suffix uniformly and the §11 reject leg's prefix matching, below, is structurally blind to it.)_ The eight codes:

| Code | Raised when |
|---|---|
| `INVALID_JSON` | The input is not syntactically valid JSON (garbage, truncation, empty string). `Path` is `$`. |
| `MISSING_FIELD` | A required key is absent on a Node / Spec / Op object. `Path` names the missing key. |
| `WRONG_TYPE` | A value is present but the wrong JSON kind (e.g. `id` is a number, `children` is an object). |
| `UNKNOWN_DU_CASE` | A `$type` discriminator (or bare-enum string) is not a recognised case. `ExpectedShape` enumerates valid cases. |
| `WRONG_NODE_KIND` | The **top-level** `kind.$type` is not a recognised node kind – i.e. not one of the discriminators the §3.2 table enumerates, in any of its five recovered categories. Raised at `$.kind.$type`. (Deliberately not re-listed here: §3.2's table is generated and this sentence would be the copy that goes stale.) (Distinct from `UNKNOWN_DU_CASE` for the eval gate-1 surface.) |
| `EMPTY_NODE_ID` | An `"id"` field is present but the empty string. (Same defect the post-apply validator catches; surfaced at decode time to save the round-trip.) |
| `LIMIT_EXCEEDED` | A **§21 resource limit** is breached – node depth, JSON depth, string length, array length, total node count, document bytes, or the expression-node count of §21.8. The input is well-formed JSON; it is refused for being structurally unbounded, which is why this is not `INVALID_JSON`. `Message` names the limit and the observed value. |
| `KIND_NOT_ADMITTED` | The document names a kind that a **§23 host-declared admission policy** does not admit. UNREACHABLE unless a host declared one, so it is the only code in this table that says nothing about the document: the same bytes decode clean at the default. Deliberately distinct from `WRONG_NODE_KIND` — that one means the vocabulary has no such kind, this one means the kind exists and this deployment does not take it, and the author repairs them differently. `Message` names the kind and the policy; `ExpectedShape` carries the admitted vocabulary. |

The <!-- fuaran:count kind=reject -->251<!-- /fuaran:count --> reject fixtures in the corpus exercise every code **except `KIND_NOT_ADMITTED`**, which cannot appear in this family at all: a reject fixture asserts what the bytes are worth, and that code is raised by a declaration the bytes do not carry. Its cases live in [`decode-policy/`](decode-policy/) (§23), where each one names the policy alongside the document. Each manifest entry pins the `expectedErrorCode` and an `expectedPath` prefix. The prefix is taken at a **segment boundary** — `$.kind.items` is a prefix of `$.kind.items[0]` and of `$.kind.items.text`, never of `$.kind.itemsX` — and an array index is ALWAYS spelled `[i]`, so a dotted segment is always a member name or a map key as written, digits included (§29.3): `$.kind.columns[2].kind.map.404` names the map key `404`, and `$.kind.children.0` names a member `0`, never the first child. An index spelled `.0` is therefore a path to a member the document does not have, and a prefix comparison cannot see it below the prefix it was given; a fixture whose `expectedPath` runs to the defect is what pins the spelling. Node-side rejects additionally populate `ExpectedShape`; op-side rejects assert Code + Path only. A node-side entry may also carry `expectedDefects`, the full list of independent defects the document holds (§29): a host that reports defect lists asserts exactly that list, and the single-error assertion above holds for every host.

---

## 7. Number-edge handling (decode side)

Symmetric with rule 5. At a float slot, a conformant decoder accepts **both** forms:

- `JNumber n` → `n`
- `JString "NaN"` → NaN
- `JString "Infinity"` → +∞
- `JString "-Infinity"` → −∞

### 7.1 Integer slots (normative; ratified with §20)

At a **typed integer slot** a conformant decoder accepts `JNumber n` when — and only when — `n` is
finite, has **no fractional part**, and lies within the **signed 32-bit range**
(`−2 147 483 648` … `2 147 483 647`). `2.0` decodes as `2`. Everything else at that slot is a
**`WRONG_TYPE`**: `2.5`, `1e10`, `1e400`, a §7 sentinel string, `"banana"`, `true`.

**32-bit, not §2 rule 5's ±(2⁵³−1), and the two bounds are answering different questions.** Rule 5's
bound is where *integer identity* stops in an untyped rule-12 payload position, and it is set by
what every host can hold exactly. This bound is the width of the slot: every typed integer slot this
format declares is a 32-bit integer, so a larger value has nowhere to land. Hosts were converting it
anyway, and divergently — `1e10` became `−2147483648` on one runtime and `1410065408` on another
from the same bytes, which is §20's defect in a slot rather than in the syntax. A value the slot
cannot hold is a `WRONG_TYPE`, not a value to be reinterpreted.

**This ratifies one of three behaviours that were shipping, and it is not the one the majority
shipped.** The rule read "integer slots truncate the parsed number via integer cast" and three hosts
did exactly that, so `2.5` decoded as `2` — a silent loss of the author's value, at a slot the author
chose to type as an integer. Two hosts refused `2.0` outright, which is the opposite error: a
document whose intent is unambiguous, refused for its spelling. The rule above takes the accepting
half of one and the refusing half of the other, and it is defensible where neither of them was —
`2.0` and `2` denote the same integer, and `2.5` denotes something an integer slot cannot hold, so
the only answer that neither invents data nor discards it is to accept the first and refuse the
second.

**Truncation is retired, not deprecated.** There is no lenient profile under which `2.5` decodes at
an integer slot; §16's lenient shorthands exist for unambiguous intent, and a fractional value at an
integer slot has none. A host converting from truncation should expect the change to be visible —
that is the point.

Note the asymmetry with a float slot,
which per §20.2 row 8 **widens** to the three sentinel strings: an integer slot does not, and a host
where one function serves both must check that the widening cannot leak.

**A §21-bounded integer slot refuses IN-range values, and that is not an exception to this rule.**
This section says what an integer slot can HOLD; §21 says how much work a document may NAME, and a
few of these slots are read as a count of something a host then produces. `Skeleton.rows` is the
first (§21.9). At such a slot the two rules compose in a fixed ORDER: this one decides first, so a
value that is not an integer stays a **`WRONG_TYPE`**, and a 32-bit-valid value past the §21 bound is
a **`LIMIT_EXCEEDED`** — never the reverse in either direction. The distinction is worth stating
rather than leaving to be inferred, because the two codes send an author to repair different things:
`WRONG_TYPE` says the value is not of this slot's type, and `LIMIT_EXCEEDED` says it is, and is too
much. A host that collapses them into a narrower `requireInt` will also refuse the at-the-bound
document §21.2 rule 1 obliges it to accept.

---

## 8. NodeId invariants

- `"id"` **present, non-empty string** → ok.
- `"id"` present but **empty string** → `EMPTY_NODE_ID`.
- `"id"` **absent** → `MISSING_FIELD` at `$.id`.
- `"id"` **wrong JSON kind** (number, object, …) → `WRONG_TYPE` at `$.id`.

The same rules apply at nested NodeId positions (e.g. an `InsertChild` child's `id` → `$.child.id`).

### 8.1 Uniqueness within a tree

**A NodeId identifies at most one node in a document.** No two nodes in one tree — at any depth, in
any slot — may carry the same `"id"`. Ids are scoped to the document, so the same id appearing in two
separate documents is unrelated and legal.

The Phase 1812 envelope `fallback` is **not** a boundary: it is walked, and its ids share the
document's one space (§3.1). Two constructs are **isolation boundaries** and so start a fresh id
space rather than extending the host tree's: `Mount` (§3.2 — the guest interior is a separate scope, produced host-side by the guest
loader, and is never inlined into the host document) and `FragmentRef` (the referenced body is not
part of the referring tree). `FragmentDecl` is *not* a boundary — its `body` is walked, so uniqueness
there is **pre-expansion**: at render time interior ids are namespaced by the referring node, so one
body referenced twice yields DOM-unique ids without an authoring duplicate.

**A `FragmentRef`'s slot arguments are inside the document, not behind the boundary (Phase 2858).**
The boundary a `FragmentRef` draws is around the body it references, which the referring document does
not hold. The tree it passes as a slot argument (`args.<name>.tree`) is a different thing: the referring
document carries it, so it is part of that document. Its ids share the document's one id space — an id
held by a slot argument's tree and by any other node of the document, another slot argument's tree
included, is a repeated id — and every pre-emit rule judges a node there as it judges one anywhere else.
That is what lets an op address a node held in a slot argument by its id alone (§34.2). This is the one
statement of the rule; the fragment-scope rule (§3.2, Phase 2285) and the `validate` family (§27.8.2)
defer to it, and the `validate` vectors `validate-duplicate-id-between-the-document-and-a-slot-argument`,
`validate-duplicate-id-between-two-slot-arguments` and `validate-switch-empty-statekey-in-a-slot-argument`
pin it. Whether a `Mount`'s `inputs` share the
host document's id space is not stated here, and no vector depends on it.

The invariant is load-bearing rather than tidy: **every `TreeOp` addresses its target by NodeId
alone** (§3.4). On a tree that repeats one, `UpdateProp`, `RemoveNode` and `MoveNode` name two nodes
and there is no tie-break — the op is ambiguous by construction, and an apply engine that picks one
is guessing. State re-seat has the same dependency: §17 step 6 **refuses** a teleport bundle whose
tree carries a duplicate, because re-seating state is keyed on stable identity.

**Where it is enforced — emit side, not decode side.** There is deliberately no eighth code for it:
duplicate detection is a whole-tree property, and a decoder streaming a document is not required to
carry the id set needed to detect one. So the obligation sits with the **emitter**, which must not
produce such a tree, and with the two whole-tree gates that see one entire — pre-emit validation
(before a tree goes on the wire) and bundle re-seat (§17). A decoder MAY reject a duplicate when its
shape makes detection free; a decoder that accepts one is still conformant, and the corpus's
round-trip family therefore proves nothing about uniqueness either way.

**And at apply.** An apply engine is the third place a whole tree is in hand, and the one place a
duplicate can be BUILT from parts that each decoded cleanly: a `ReplaceRoot` whose payload repeats an
id, an `EditNode` or `UpdateState` whose new nodes collide with the rest of the tree, an `InsertChild`
whose subtree repeats one. An apply engine therefore checks the RESULT of every op that puts nodes in,
and refuses with `DuplicateNodeId` when an id the op installed is held by more than one node. It
charges the op only for the ids it installed — a duplicate already present before the op is not that
op's to refuse, as a tree already over a §21 limit is not refused for an op that did not grow it — and
where an op also breaches a §21 limit, `LimitExceeded` is reported. A `Batch` is checked once, on the
tree it produces. The corpus pins this as the `duplicateIdsApply` family under `apply/`.

That gap is exactly how four `nodes/` fixtures came to repeat an id and round-trip cleanly for
months. The corpus now carries its own guard: every `nodes/` fixture is checked for duplicates as a
set, independently of round-tripping (§12).

---

## 9. Wire-omitted fields (by design)

The `Node` record's **host-only** fields are never emitted at all — no key appears for them — and a
decoder always sets them to their host-language default:

> **This table is generated** from [`idl.json`](idl.json) (§13) and must not be hand-edited — see
> [§12.2](#122-generated-tables-in-this-document). Its membership is exactly the node-envelope fields
> the IDL classes `hostOnly`.

<!-- fuaran:spec-wire-omitted -->
| Field | Host surface (F#) | Default on decode | Why omitted |
|---|---|---|---|
| `extraAttributes` | `Map<string, string> option` | `None` | The AI-opaque consumer-side hatch for `data-*` / `aria-*` test-hook attributes; the §4d JSON wire shape omits it on emit. |
| `keptMembers` | `Fuaran.UI.HostPrelude.KeptMembers` | `Fuaran.UI.HostPrelude.KeptMembers.empty` |  |
| `motion` | `Motion option` | `None` | Motion is consumer-authored, not AI-authored. |
<!-- /fuaran:spec-wire-omitted -->

A conformant host that emits these fields would diverge from the canonical wire shape and fail the corpus.

**Not the same claim: the OPTIONAL node fields.** `accessibility`, `state` and `style` are optional
per rule 4 — absent from the wire when unauthored, and **present when authored**. They are therefore
not wire-omitted, and a host that dropped them would fail the corpus for the opposite reason. (This
section counted `accessibility` among the never-emitted fields until Phase 699, while its own row
said "present only when authored"; the generated table resolves the contradiction from the IDL.)

---

## 10. Known v1 limitations

A conformant host MUST reproduce these *exactly* so the corpus stays byte-stable across hosts. Any change that closes one of them is a single coordinated change across encoder + decoder + corpus + every host (§11).

### 10.1 Type fields not carried on the wire

One field exists on the typed surface but is **not part of the wire format**: the encoder does not emit it, and a conformant decoder restores the type's default. A host MUST NOT expect it on the wire:

- `ButtonSpec.Tooltip` – optional `TextSource`; decodes to `None`.

**Closed by Phase 126** (previously listed here as dropped – now carried, so these round-trip losslessly): `ChartSpec.Stacked` (`bool`, carried as `stacked`), `TabsSpec.ActiveIndex` (`Binding<int>`, carried as `activeIndex`). `TabsSpec.OnSelect` is a closure – it is now carried as the `"<closure>"` sentinel (§4) and decodes to a no-op action (its behaviour cannot round-trip, but the slot is no longer silently dropped).

**Amended by Phase 1585 – both absences are now the SAME statement, and it is a contract rather than a tolerance.** Until 1585 both members were required of an encoder and tolerated on absence by every decoder, which made the tolerance a courtesy the hosts happened to share rather than a stated rule, and left the one reader that followed the declaration literally refusing what all the others accepted. Both are ordinary **omit-at-default** members now (§3.6; the generated table there is authoritative for the identity default of each).

- `stacked` – identity default `false`. A conformant encoder MUST omit it when it is `false` and MUST emit it when it is `true`; a conformant decoder MUST restore `false` on absence.
- `activeIndex` – identity default the `Static` binding carrying `0`, i.e. `{"$type":"Static","value":0}`. A conformant encoder MUST omit it when it is exactly that value and MUST emit it for every other binding – including a `Static` carrying any other index, and including a `State` / `Filter` / `Selection` / `Query` binding. A conformant decoder MUST restore that value on absence. It reached this posture one step behind `stacked` and for a reason about the VALUE MODEL rather than the rule: its identity default is a union case carrying a payload, and the generated codec had a literal form only for a payload-free case, so until that literal existed the declaration would have stated a rule the generated encoder and decoder did not follow.

For both members absence is the **contract**, not a legacy allowance, and the corpus's chart and tabs fixtures carry the omitted form as their canonical bytes. A document carrying the explicit identity default still decodes identically – §3.6's scope note governs, so it normalises to the omitted form on re-encode; the `reject/` and `lenient/` fixtures that spell either member out are the standing read-compat evidence.

### 10.2 Other v1 limitations

- **Closures are placeholders** (§4); typed re-attachment is `moduleMsgDecoder`'s job.
- **Residual-opaque `Binding.Static` values lose typed content** (§5 – host-typed payloads only; the enumerated slot-typed payloads round-trip value-faithfully since Phase 429, and the grid/chart row feed joined them at Phase 665, leaving only host domain records, `PropValue.Native`, and non-scalar row cells); the host's per-app schema re-hydrates.
- **`AriaRole.Custom` vs named roles** both encode as the raw string (e.g. `"button"`); a decoder cannot distinguish `AriaRole.Custom "button"` from `AriaRole.Button` and prefers the named case. Encoder-side discriminator tagging would close this.

---

## 11. Forward-coupling rule (load-bearing)

### 11.0 The conformant-host roster

This table is the **single authoritative list of hosts** the forward-coupling obligations below (and
the §11.1 gate) are defined over. The numbered steps and the gate legs no longer name hosts inline – 
they reference *"every codec host in the roster"*, so adding a host is a one-line edit **here**, not a
sweep across the steps (the drift class this section closes: the step-5 list rotting behind the host
set as Python, Go, and Rust hosts came online).

| Host | Language | Package / repo | Role | Conformance bar |
|---|---|---|---|---|
| `fuaran` | F# | `Fuaran.UI.*` | **codec host** – the reference (generates the corpus) | round-trip byte-identity (§11.1 Leg A) |
| `fuaran-ts` | TypeScript | `@fuaran-ui/*` | **codec host** | round-trip byte-identity vs the corpus |
| `fuaran-py` | Python | `fuaran-py` | **codec host** | round-trip byte-identity vs the corpus |
| `fuaran-go` | Go | `fuaran-go` | **codec host** (headless) | round-trip byte-identity vs the corpus |
| `fuaran-rs` | Rust | `fuaran-rs` | **codec host** (headless + WASM client) | round-trip byte-identity vs the corpus |
| `fuaran-swift` | Swift | `fuaran-swift` | **render projection** over the Rust core – *not* a codec host | render-coverage over the node corpus |
| `fuaran-kt` | Kotlin | `fuaran-kt` | **render projection** over the Rust core – *not* a codec host | render-coverage over the node corpus |

**Codec hosts** independently encode + decode the canonical wire and are held to the §11.1
byte-identity legs. **Render projections** consume a codec host's already-decoded tree for native
rendering only; they never canonically *encode*, so they carry **no** byte-parity leg – their bar is a
render-coverage checklist over the node corpus (a new `NodeKind` lacking a renderer arm is a build
error in that native tier, but is not a *wire*-conformance failure). A native render surface sits on
the cheap side of the host/surface line precisely because it inherits the certified codec from the
Rust core rather than re-implementing one – the §11 forward-coupling tax lands on `fuaran-rs` once and
the native surface rides it.

**The third role: a constrained emitter (Phase 2451) — a profile claim, never a row of this table.**
A producer that writes a few kinds, applies nothing it receives and decodes nothing of this wire (a
controller driving a panel, say) is neither a codec host nor a render projection. Held to either bar it
could claim nothing. It claims conformance under a declared **emitter profile** instead (§11.4), and the
claim is about the bytes it writes, never about a codec it holds:

| Role | Writes this wire | Reads this wire | Bar | Recorded |
|---|---|---|---|---|
| codec host | the whole vocabulary | the whole vocabulary | byte identity over the whole corpus (§11.1) | a row of the table above and of `conformance/roster.json` |
| render projection | nothing | a codec host's decoded tree | render coverage over the node corpus | a row of the table above and of `conformance/roster.json` |
| constrained emitter | a declared subset, canonical bytes only | nothing it claims | every document and frame it writes is accepted by every codec host (§11.4) | an emitter profile in `manifest.json` (§11.4); never a row of either |

The count of conformant hosts this specification states is a count of codec hosts. A constrained
emitter never joins it, whoever builds it and however many kinds its profile names, and a claim under
the role reads *conforms as a constrained emitter under `panel@1.1`*, never *conforms*.

**Render-obligation adoption (§13).** The render obligations are a *second* bar, orthogonal to the
byte-parity one above: a codec host can be byte-perfect and still fail every render obligation, and a
render projection that carries no codec leg at all still owes them for the kinds it renders. A host
adopts by driving its render suite from `render-fidelity.json`'s `obligations` arrays and reporting
every claim it does not assert, in the three-outcome shape §13 specifies. Adoption is per host and is
recorded here rather than inferred:

| Host | Render-obligation adoption |
|---|---|
| `fuaran` (F#) | **adopted** – the server-renderer suite enumerates from the artefact; nothing exempt |
| `fuaran-ts` | **adopted** – the server-renderer suite enumerates from the artefact; nothing exempt. Asserts all 19 declared claims in emitted HTML, the Phase 1128 batch's nine included |
| `fuaran-py` | **adopted** – asserts all 19 declared claims in emitted HTML; nothing exempt |
| `fuaran-go` | **adopted** – asserts all 10 in emitted HTML; nothing exempt. The hand assertions its renderer already carried are now reached *through* the artefact's enumeration rather than standing beside it |
| `fuaran-rs` | **adopted** – asserts all 10 in emitted HTML; nothing exempt. Stated over the server render emission, which is the single surface both its headless and WASM-client roles produce |
| `fuaran-swift` | **adopted** – asserts 8 of 10 over its render projections; declares 2 *exemptions*, `Image/alt-always-emitted` and `Image/figure-caption-outside-link`, both being claims about an emitted document this projection does not produce (no attribute bag, no anchor element, no network image loader) |
| `fuaran-kt` | **adopted** – asserts 3 of 10 (`Media/accessible-name-always`, `Media/no-autoplay-pathway`, `Custom/unregistered-custom-labelled`); declares 7 *exemptions* – with no playback engine and no network image loader the media arm is a labelled transport tile and the image arm a labelled placeholder box, so those claims are vacuous-and-stated rather than asserted |

A host that has not adopted is **not thereby exempt**: it owes the obligations and has simply not made
its answer visible. "Pending" here and "unchecked" in a host's own report are the same statement at two
scales, and both are recorded rather than silent.

**A declared exemption is a conformant answer; a silently absent obligation is not.** The two native
render projections carry exemptions because they render into a widget tree rather than a document, and
a checker asserting the absence of output a surface never produces would be a green that guards
nothing. What the bar requires of them is the same thing it requires of a host that asserts everything:
that the enumeration be the artefact's, so a newly declared claim arrives as a failing gate rather than
as a paragraph, and that whatever is not asserted be printed with its section and its reason on every
run.

**Contract-card adoption (§25).** A THIRD bar, and orthogonal to both above. Reading a contract card
is not implied by driving a render suite from the manifest: a host can enumerate
`unregistered-custom-labelled` from `render-fidelity.json`, correctly report it unchecked, and hold no
card reader at all. A host adopts by decoding the `cards/` corpus family (its `contract-card` /
`contract-card-bundle` decoder names) and by emitting the §25.4 degradation placeholder — the three-way
verdict marker included, since that is the part a conformance suite can assert.

| Host | Contract-card adoption |
|---|---|
| `fuaran` (F#) | **adopted** – codec, card store, and the server renderer's degradation path |
| `fuaran-ts` | **adopted** – card reader + validator in `@fuaran-ui/schema`, degradation path in the server renderer |
| `fuaran-py` | pending |
| `fuaran-go` | pending |
| `fuaran-rs` | pending |
| `fuaran-swift` | pending – a render projection owes §25.4 for the kinds it renders, and owes no codec leg |
| `fuaran-kt` | pending – as above |

**A pending host is unchanged, not broken.** §25.4's obligation is conditional on a card being
*available*, and a host with no card reader has none available for any identity, so its existing
identity-only placeholder is the conformant answer. What it cannot say is that it has adopted.

That is exactly the state the five roster hosts are now in, and it is why the two tables disagree.
Each adopted the render-obligation bar above while holding no card reader, so each asserts
`unregistered-custom-labelled` **for the uncarded path alone** — that the placeholder carries the
component identity, echoes no prop value, and invents no description — and each says so in its own
suite. Taking the obligation is not taking §25: these rows stay `pending` deliberately, and a reader
should not infer a card reader from an `adopted` row in the table above.

**Timed-advance adoption (`SwitchSpec.autoAdvanceMs`, Phase 1122).** A FOURTH bar, and narrower than
the three above because it is a single optional field rather than a family: a host adopts by decoding
the member (refusing a non-positive or fractional value, per §3), and — where it is a client tier that
drives interaction — by honouring the three WCAG 2.2.2 obligations recorded normatively with the
field. A codec-only or headless host owes the decode leg alone; the timer is not something a headless
emitter can run.

| Host | Timed-advance adoption |
|---|---|
| `fuaran` (F#) | **adopted** – decode + refusal, the client-tier advance/pause/stop state machine, the reduced-motion floor, swipe + arrow keys, and the static SSR floor |
| `fuaran-ts` | **decode adopted** (Phase 1128) – the member, and the refusal of a non-positive or fractional value. The three WCAG 2.2.2 interaction obligations are NOT claimed: this host has a client tier, so it genuinely owes them, and the row says so rather than reading its decode leg as the whole bar |
| `fuaran-py` | **decode adopted** (Phase 1128) – the member and the refusal. Its rendering tier is the static floor, which is the conforming answer here rather than a gap: advancing means writing a state key on an interval, and a static document has neither |
| `fuaran-go` | pending – headless, so the decode leg only |
| `fuaran-rs` | pending – decode leg, plus the interaction obligations in its WASM-client role |
| `fuaran-swift` | pending – a render projection owes the interaction obligations for what it renders, and owes no codec leg |
| `fuaran-kt` | pending – as above |

**A pending host is unchanged, not broken**, on this section's standing reading: the member is
optional, so a host that has not adopted it decodes every pre-1122 document exactly as before and
meets a document that carries the key with an `UNKNOWN` field it ignores or refuses per its own
policy. What it cannot say is that it advances.

**Streamed-upload adoption (`FileUploadSpec.destination`, Phase 1117).** A FIFTH bar, and the one
whose two halves are furthest apart. The decode leg is small — an optional string, with `""` refused
per §3.6.20 — and every host owes it. The DISPATCH leg is where the substance is, and only a host
that actually performs transfers owes it: the two refusals in front of a transfer, the announcement
of every refusal, the progress report, the unchanged selection path, and the mutual exclusion with a
body read. A codec-only or headless host owes the decode leg alone; it has no sink and performs no
transfer, so there is nothing there for it to get wrong.

| Host | Streamed-upload adoption |
|---|---|
| `fuaran` (F#) | **adopted** — decode + the empty-string refusal, the seam and its default-deny registry, the client-tier transfer with its gate, its typed refusals and its announced status line, the host write-back of the reference, the body-read refusal at the server-driven boundary, and the static floor |
| `fuaran-ts` | **decode adopted** (Phase 1128) — the member and the empty-string refusal, plus the static floor's read-marker, which records only THAT a destination was declared and never which. The DISPATCH leg is not claimed: this host has a client tier and therefore owes it |
| `fuaran-py` | **decode adopted** (Phase 1128) — the member, the empty-string refusal and the same read-marker. It performs no transfer, so it has no sink and owes the decode leg alone |
| `fuaran-go` | pending — headless, so the decode leg only |
| `fuaran-rs` | pending — decode leg, plus the dispatch obligations in its WASM-client role |
| `fuaran-swift` | pending — a render projection owes the dispatch obligations for what it renders, and owes no codec leg |
| `fuaran-kt` | pending — as above |

**A pending host is unchanged, not broken**, on the same reading: the member is optional, so a host
that has not adopted it decodes every pre-1117 document exactly as before and renders a document
carrying the key as the client-only upload it was. What it cannot say is that it streams — and,
specifically, it must not claim the §3.6.20 obligation that a body read is refused on a streaming
upload, because a host with no transfer has no streaming upload to refuse one on.

**Chart-annotation adoption (`ChartSpec.annotations`).** A SIXTH bar, and the one whose two halves
are furthest apart in KIND rather than in size. The CODEC leg is the optional list over the closed
`ChartAnnotation` union — `ReferenceLine` / `EventMarker` / `RangeBand`, the `ChartAnnotationX`
address and the `ChartAnnotationRange` pair — plus the three refusals that go with them, and every
codec host owes it. The LOWERING leg is the draw order and the geometry, and only a host that lowers
a chart in-host owes it: a host whose posture is require-pre-lowered has nothing there to get wrong,
and renders an already-lowered `Drawing` like any other.

The three refusals are worth naming, because they are what a host adopting the shape can still get
wrong: a NON-FINITE reference-line value or value-band end, an UNPARSEABLE event date, and an
UNORDERED value or date pair. Each is refused at the wire boundary rather than normalised, and the
reason is the same in all three — an annotation ADDRESSES a place in the data's own coordinates and
that address participates in the domain it addresses, so a non-finite one takes every gridline, tick
and mark to NaN, and a typo'd date drags the whole axis back to the epoch. The picture is not merely
wrong at the annotation; it is wrong everywhere. A CATEGORY pair's order is deliberately NOT decided
at the boundary: two band keys order only through the rows, which is a cross-reference rather than a
local property of the address, so the authoring-path check owns that one.

| Host | Chart-annotation adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: the typed slot, the three refusals, and the lowering that generates the goldens |
| `fuaran-ts` | **adopted** — codec + lowering, byte-identical on every `chart-lowering` golden |
| `fuaran-py` | **adopted** — codec + lowering. The slot is carried structurally and CHECKED, so a conformant document round-trips unchanged while the three refusals still bite |
| `fuaran-rs` | **adopted** — codec + lowering. The three cases are native `enum`s, so each lowering arm is an exhaustive `match` and a fourth member would be a build error at every site |
| `fuaran-go` | **decode adopted** — the slot and its three refusals. The LOWERING leg is `n/a` rather than pending: this host's posture is REQUIRE-PRE-LOWERED, so a raw `Chart` at its SSR boundary is a typed passthrough and a pre-lowered `Drawing` carrying annotation marks renders as ordinary inline SVG. Both halves are pinned by a test |
| `fuaran-swift` | inherited — a render projection over the Rust core owes no codec leg, and draws whatever geometry the core hands it |
| `fuaran-kt` | inherited — as above |

**`n/a` and `pending` are different answers, and the Go row is the first place this table needs the
distinction.** A pending host owes the obligation and has not made its answer visible; a host whose
declared posture excludes the obligation has answered it. Reading the Go row as pending would suggest
a gap that closing would VIOLATE its posture — so the row says which it is, and names the test that
holds it.

**Derived-series adoption (`ChartSpec.yFields` empty, Phase 2568, §3.6.29).** A lowering bar: the wire did not
move (an empty list always decoded), so only a host that lowers a chart in-host owes it, and its vectors sit in the
`chart-lowering/derived-series/` subfamily, which the hosts reading the top-level family enumerate past.

| Host | Derived-series adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: `Charts.derivedSeriesFields`, the lowering and the AG adapter, and `FUARAN168`; generates the goldens |
| `fuaran-ts` | **adopted** — the lowering, byte-identical on every `derived-series` golden, the refusal included |
| `fuaran-py` | **adopted** — the lowering, byte-identical on every `derived-series` golden, the refusal included (Phase 2872) |
| `fuaran-rs` | **adopted, bounded by its gap rule** — the lowering and the server renderer, byte-identical on every `derived-series` golden, the refusal included, but `derived-mixed-columns`, whose empty cell this host still draws as a zero-height bar (the withheld adoption below, Phase 2808); that case is held to the series the reference reads (Phase 2872) |
| `fuaran-go` | `n/a` — REQUIRE-PRE-LOWERED: a raw `Chart` is a typed passthrough, and the lowered `Drawing` it is handed renders as any other |
| `fuaran-swift` | inherited — a render projection over the Rust core |
| `fuaran-kt` | inherited — as above |

**Heatmap adoption (`ChartSpec.scale` and the `Heatmap` lowering, Phase 2655, §3.6.35).** A codec bar and a
lowering bar. Every codec host owes the optional `scale` member, and a host that lowers a chart in-host owes the
`chart-lowering/heatmap/` subfamily, which the hosts reading the top-level family enumerate past.

| Host | Heatmap adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: `ChartScale`, the lowering, the ramp gate (`ChartPalette.validateRamp`), `FUARAN169` / `FUARAN170` and the AG adapter's colour range; generates the goldens |
| `fuaran-ts` | **adopted** — the codec member and the lowering, byte-identical on every `heatmap` golden, the refusal included |
| `fuaran-py` | **adopted** — as `fuaran-ts` |
| `fuaran-rs` | **pending** — owes the codec member and the lowering (successor: Phase 2808) |
| `fuaran-go` | **pending** — owes the codec member (successor: Phase 2808); lowering `n/a` (REQUIRE-PRE-LOWERED) |
| `fuaran-swift` | inherited — a render projection over the Rust core |
| `fuaran-kt` | inherited — as above |

**Withheld adoption (`ChartSpec.withheldField` and the gap rule, Phase 2809, §3.6.36).** A codec bar and a
lowering bar. Every codec host owes the optional `withheldField` member, and a host that lowers a chart in-host owes
the `chart-lowering/withheld/` subfamily and the re-cut `derived-series/derived-mixed-columns` golden; a host that
lowers the heatmap in-host also owes rule 8 and the `heatmap-withheld-*` cases of `chart-lowering/heatmap/`
(Phase 2810).

| Host | Withheld adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: the member, the gap rule on every arm, the placeholder, the summary clause, `FUARAN171`, the withheld heatmap cell and its key (rule 8), and the AG adapter's redaction of a withheld row's values; generates the goldens |
| `fuaran-ts` | **adopted** — the codec member and the lowering, byte-identical on every `withheld` golden and every `heatmap-withheld-*` golden |
| `fuaran-py` | **adopted** — as `fuaran-ts` |
| `fuaran-rs` | **pending** — owes the codec member and the lowering rules, rule 8 included |
| `fuaran-go` | **pending** — owes the codec member; lowering `n/a` (REQUIRE-PRE-LOWERED) |
| `fuaran-swift` | inherited — a render projection over the Rust core |
| `fuaran-kt` | inherited — as above |

**Channel adoption (`interval`, `sizeField`, `sortBy`, `pathField` and `ReferenceLineX`, Phase 2654, §3.6.37).** A
codec bar and a lowering bar. Every codec host owes the four optional members and the annotation case, and a host
that lowers a chart in-host owes the `chart-lowering/channels/` subfamily.

| Host | Channel adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: the members, `FUARAN172`-`FUARAN174`, the lowering, and the AG adapter's declared order (its interval, size, path and x line are declared gaps there); generates the goldens |
| `fuaran-ts` | **adopted** — the codec members and the lowering, byte-identical on every `channels` golden |
| `fuaran-py` | **adopted** — as `fuaran-ts` |
| `fuaran-rs` | **pending** — owes the codec members and the lowering |
| `fuaran-go` | **pending** — owes the codec members; lowering `n/a` (REQUIRE-PRE-LOWERED) |
| `fuaran-swift` | inherited — a render projection over the Rust core |
| `fuaran-kt` | inherited — as above |

**Data-table adoption (a lowered chart's data-table alternative and the `chartTable` accessibility rules, Phase
2776, Phase 2804).** A lowering bar and a render bar; the wire did not move. A host that lowers a chart in-host owes
the table model, pinned by the `chart-lowering/table-model/` subfamily (a byte copy of an existing input beside
`<name>.table.json`, `null` where the cost caps refuse the chart), which the hosts reading the top-level family
enumerate past; a host that renders a lowered chart owes the "View as table" disclosure the drawing names in
`aria-details`, its markup the reference server renderer's, and the eight `chartTable` rules of `a11y-contract.json`,
which hold vacuously on a host that offers no table. Whether a table is offered is host policy, on by default.

| Host | Data-table adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: `Charts.tableModel`, `ElementPlan.ChartTablePlan` on both renderers, `RenderPolicy.ChartTable`; generates the goldens |
| `fuaran-ts` | **adopted** — the table model, byte-identical on every `table-model` golden; both renderers emit the reference server renderer's markup, the client's held to the server's; the policy switch (`chartTable`) and the `chartTable` rules on both |
| `fuaran-py` | **adopted** — the table model, byte-identical on every `table-model` golden; the server renderer's markup, the policy switch and the `chartTable` rules |
| `fuaran-rs` | **adopted, bounded by its lowering** — the table model, byte-identical on every `table-model` golden whose chart declares nothing the lowering does not yet read; a chart that does (heatmap, withheld, channels: all pending above) offers no table rather than one that disagrees with its drawing. The server renderer's disclosure, the policy switch and the `chartTable` rules |
| `fuaran-go` | `n/a` — REQUIRE-PRE-LOWERED: a pre-lowered chart arrives as a `Drawing`, which carries no rows, and a raw `Chart` is the typed passthrough; pinned by `TestChartDataTableIsADeclaredGap` |
| `fuaran-swift` | inherited — a render projection over the Rust core |
| `fuaran-kt` | inherited — as above |

**`Text` adoption (the plain running-text node, Phase 2536, §3.6.38).** A codec bar and a render bar: every codec
host decodes and encodes the kind and reads the shared tag by position (§11.4), and every host that renders HTML owes
the escaped `<span>`.

| Host | `Text` adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: the kind, its builders and veneers, both renderers through one shared plan, the email, speech and card projections; generates the vectors |
| `fuaran-ts` | **adopted** — the codec, the client and server renderers |
| `fuaran-py` | **adopted** — the codec and the server renderer |
| `fuaran-go` | **adopted** — the codec and the server renderer |
| `fuaran-rs` | **adopted** — the codec and the server renderer |
| `fuaran-swift` | **pending** — a render projection over the Rust core: owes a native arm for the kind |
| `fuaran-kt` | **pending** — as above |

**Upload-ceiling adoption (`FileUploadSpec.maxBytes` / `.maxFiles`, Phase 1548).** A SEVENTH bar, and
the one where the codec leg is smallest and the ENFORCEMENT leg is owed by the most different kinds of
host. Decoding is two optional positive integers with a shared floor, and every host owes it. What a
host owes beyond that depends on what it does with a selection: a client renderer owes the
selection-time refusal and its report (§3.6.23 obligations 1–2), a server-driven host owes the body-read
refusal (obligation 3), and a static emitter owes only the read-markers if it records them at all
(obligation 4). A codec-only or headless host owes the decode leg alone — it meets no selection.

| Host | Upload-ceiling adoption |
|---|---|
| `fuaran` (F#) | **adopted** — the reference: decode + the positivity floor, the client renderer's selection-time refusal and its report, the server-driven G1 refusal on the reported size and count, and the static tier's two read-markers |
| `fuaran-ts` | **adopted** — the two members and the positivity floor, the client renderer's selection-time refusal and its report, and the static floor's read-markers. It drives no server-driven session, so it owes no body-read refusal |
| `fuaran-py` | **decode adopted** — the two members, the positivity floor, and the SSR read-markers. It drives no selection, so it owes no selection-time refusal |
| `fuaran-go` | **decode adopted** — the two members, the positivity floor, and the SSR read-markers |
| `fuaran-rs` | **decode adopted** — the two members, the positivity floor, and the SSR read-markers. The WASM-client role's selection-time refusal is not claimed |
| `fuaran-swift` | **decode adopted** — the two members and the positivity floor as a decode rule, each reject vector asserted beside a corrected twin, and the static floor's value-free read-markers; the selection-time obligations are a declared exemption (`FileUpload/ceiling-recorded-never-enforced` in `conformance-residue.txt`), since the projection opens no picker and owes no codec leg. Landed `a2f01d5` (PR #4) |
| `fuaran-kt` | **decode adopted** — as above, on the Compose floor; landed `e5aebd8` (PR #7) |

**Teleport adoption (§17).** An EIGHTH bar, and the only one that is not about a slot inside the node
vocabulary at all: the teleport bundle is an additive TOP-LEVEL artefact (§17), so a host can be
byte-perfect on every node and op fixture and hold no bundle codec. Its table lives with the family it
records, in [§17.6](#176-conformance), beside the corpus family that certifies it.

The machine-readable mirror of this roster is [`conformance/roster.json`](./conformance/roster.json)
(Phase 2301): one row per host, naming its checkout, its role, the commands that certify it against
the corpus, its capability manifest and its bundled-snapshot check. The change-set runner (§11.3)
compares its codec hosts with this table on every run and refuses when the two differ, so **this
table stays authoritative** and the mirror cannot drift from it silently.

**Run the change-set command.** The steps below are one act, and on a workstation they are one
command, run from the reference host's checkout (§11.3):

```
dotnet run --project Build.fsproj -- ChangeSet
```

It regenerates the F# structural layer, the authoring mirrors and the proof vocabulary from the IDL,
emits the corpus, re-syncs and re-declares both bundled snapshots, and certifies every host in the
roster against the corpus, refusing to read green with a leg skipped. A phase that changes the
vocabulary names this command once; the steps that follow are the description of what it does, and
what an author must still do by hand (the edits themselves) before running it.

Adding a case to **any discriminator family on the wire** MUST, **in the same commit**, do all of the
following. A *discriminator family* is any union whose members are distinguished by a `$type` tag —
`NodeKind` and the per-kind `Spec`s are the visible ones, but the rule is deliberately stated over the
whole class, because the families nested *inside* a spec are exactly the ones that get missed:
`FormFieldKind` (the control vocabulary shared by `Form.fields[]` and `Filters.items[]`),
`CellKindErased` / `CellFormat` / `ColumnWidth` (grid columns), `Binding<'T>`,
`Action<'Msg>`, `CallResultTarget`, `TextSource`, `Format` / `LocaleSource`, `BoxLayout`,
`Shape` / `CurveCommand` (drawing), `HoleDecl` / `HoleValueSpace` / `FragmentArg` / `Scalar`
(fragments), `LocalFlushTrigger`, and `TreeOp`. A case added to any of them is invisible to the F#
compiler at the wire boundary in every host but the reference, so only the corpus and the §11.2
attestations can catch it.

`LayoutKind` / `DisplayKind` / `VisKind` / `InputKind` are **not** separate families for this purpose:
they are the NodeKind primitive groups (WIRE_FORMAT §3.2), and their `$type`s *are* NodeKind names, so
`manifest.kinds` already enumerates them. `EffectClass` is a record, not a `$type` union. Both are
called out because a list of families that quietly over- or under-counts is the failure this section
exists to end.

1. **model the case in the IDL** — the single source for the F# structural layer. The vocabulary is
   declared as data in `fuaran-dotnet` itself ([`src/Fuaran.UI.Idl/Vocabulary.fs`](../fuaran-dotnet/src/Fuaran.UI.Idl/Vocabulary.fs)
   for the declarations, [`Support.fs`](../fuaran-dotnet/src/Fuaran.UI.Idl/Support.fs) for doc comments, verbatim
   splices, decode refinements and host projections); one command in that repo —
   `FUARAN_REGEN=1 dotnet run --project src/Fuaran.UI.Idl.Tests` — rewrites `src/Fuaran.UI.Idl/idl.json`,
   `support.json` and the generated `Fuaran.UI.Generated` module together, in process, through the packaged
   IDL engine. The generated module is the **type, canonical encoder, structural decoder and `mk` constructor**
   for the case, never hand-edited, and the five files are committed together — a partial commit is a
   vocabulary describing something the tree does not contain. (The earlier flow — a declaration in the
   engine's own test fixture plus a sync script — is retired; a session following it would edit the wrong repo.) There is no hand-written node
   encoder to update: the F# op codec ([`CanonicalJson.fs`](../fuaran-dotnet/src/Fuaran.UI.OpStream.Abstractions/CanonicalJson.fs))
   splices the generated encoder and adding a kind does not touch it. _(A `TreeOp` case is the
   exception — the op envelope codec itself is hand-maintained there.)_
2. update the **policy decoder** ([`JsonDecode.fs`](../fuaran-dotnet/src/Fuaran.UI.Ops/JsonDecode.fs)) —
   the diagnostics / §16 lenient-accept layer above the generated structural decoder,
3. update the **JSON Schema generator** ([`SchemaGen.fs`](../fuaran-dotnet/src/Fuaran.UI.Ops/SchemaGen.fs)) – add the new `$type` branch / `$def` so the schema keeps describing the wire shape exactly,
4. add a fixture to [`Fixtures.fs`](../fuaran-dotnet/src/Fuaran.UI.JsonDecode.Tests/Fixtures.fs) (or a reject case to `RejectFixtures.fs`) **and regenerate the `wire-format-fixtures/` corpus + `schema.json`** (`dotnet run --project src/Fuaran.UI.JsonDecode.Tests -- --emit-corpus <workspace-root>/wire-format-fixtures` – the same command writes the corpus payloads *and* the schema), and
5. **bump every non-reference codec host in the §11.0 roster** to match – the F# reference is covered by steps 1–4; each *other* codec host gets the same encoder/decoder (+ schema-shape) update: the TypeScript host's `@fuaran-ui/schema` shape + `@fuaran-ui/ui` smart-ctor (when applicable) + TS encoder/decoder, and the equivalent codec update in the Python (`fuaran-py`), Go (`fuaran-go`), and Rust (`fuaran-rs`) hosts. The render-projection surfaces (Swift/Kotlin) take a renderer arm, **not** a codec change – see §11.0, and
6. **update the in-repo authoring veneers + analyzer vocabulary** (applies to **any admission the VB vocabulary pin covers** – every `NodeKind` case, and every FIELD added to a record the XML dialect maps; ops/bindings have no veneer surface). _This said "applies to `NodeKind` cases" until 2026-09-09. The shipped `AuthoringSurfacePin` was always wider — it fires on the mapped records' fields too — so the rule under-described the gate a session actually meets, and the text was widened to the gate rather than the gate narrowed to the text._ The surfaces: the C# fluent-factory facade ([`src/Fuaran.UI.CSharp/`](../fuaran-dotnet/src/Fuaran.UI.CSharp/) – a factory + options record for the new kind, plus its conformance expectations), the VB XML-literal mapping ([`src/Fuaran.UI.VisualBasic/Mapping/`](../fuaran-dotnet/src/Fuaran.UI.VisualBasic/Mapping/) – an element registration driving that factory), and the VB analyzer's embedded vocabulary ([`src/Fuaran.UI.Analyzers/VisualBasic/Vocabulary.cs`](../fuaran-dotnet/src/Fuaran.UI.Analyzers/VisualBasic/Vocabulary.cs) – the kind name, any new structural sub-elements, and their attribute rows).

**Native render surfaces (roster render projections).** A `NodeKind` addition also obliges a renderer
arm in every render-projection surface – the Swift/Kotlin native tiers
render from a sealed/exhaustive tree, so a kind lacking an arm is a *build* error there. This is the
client-side analogue of step 6's authoring veneers: no codec change (the Rust core owns the codec), a
render arm only. It is not a wire-conformance leg (§11.0) – it is listed here so a vocabulary change's
full obligation set stays derivable from the roster rather than remembered.

A missing case is an `UNKNOWN_DU_CASE` defect at runtime (the decoder consumes JSON, not the F# DU, so the compiler can't catch it). Encoder and decoder symmetry is load-bearing for hash-chain integrity; both move together. Two CI gates fail if this rule is skipped: the corpus coverage-gate test (`Fixtures.allNodes` / `allOps` count == corpus count) catches a fixture added without regenerating the corpus, and the **stale-schema guard** (`SchemaConformanceTests.fs` – re-derives `SchemaGen.wireFormatSchema` and asserts byte-equality with the committed `schema.json`) catches a contract change that didn't regenerate the schema. The schema-conformance suite additionally asserts every accept-fixture validates and every reject-fixture fails against `schema.json` using an off-the-shelf Draft 2020-12 validator – so the schema stays a faithful drop-in for external tooling.

Step 6 is pinned by three further gates in the same repo test run: the C# and VB conformance suites' **coverage-vs-corpus** tests (every node fixture's `kind.$type` must have a C# authoring factory / a VB XML element – they fire the moment step 4's fixture lands), and the VB analyzer **vocabulary-pin** test (`Vocabulary.Kinds == FuaranXml.KnownElements()`). Mind the pin's blind spot: a kind missing from **both** the VB translator and the analyzer keeps the pin green (the two lists agree on the gap) – it is the corpus anchor that surfaces the omission, which is one more reason step 4's fixture must land in the same commit as the kind. `Mount` and then `Switch` both shipped without step 6 and left the repo test gate red for every subsequent session until a follow-up closed each gap; the step is named here so that class of drift dies at authoring time instead.

### A `lenient-accept` fixture lands with its classification

The numbered steps above are stated over a **discriminator family**. Adding a shorthand to the §16
accept set is a *different* act with its own forward coupling, and it is easy to read as finished
one artefact too early: the fixture lands, every codec host's lenient-accept leg goes green, and the
obligation looks discharged. It is not, because a leniency is never only something a decoder must
accept — it is something an emitting surface must decide whether to **teach**. §16.1 states that
accepted is not the same as preferred; a new leniency is a new place where that distinction has to
be drawn, and drawing it is part of landing the fixture rather than a later tidy-up.

So: **a new `lenient-accept` fixture MUST, in the same change-set, be classified in the teaching
table of every surface that derives an emission dialect from this corpus.** For each such surface:

1. **Classify it** against that surface's own class vocabulary. The question is the emitter's, not
   the decoder's: is the shorthand taught as the preferred emission, accepted but deliberately not
   taught, or already the *canonical* side of the pair with nothing to teach beyond the rule the
   surface states anyway?
2. **Record what the judgement rests on** — the rule of this document the leniency follows, and the
   property that decides it: is the normalisation total, is it loss-free for every legal input the
   accept set admits, and is the shorthand actually cheaper than the canonical form. This evidence
   is **not optional prose**. A classification with no stated ground cannot be reviewed, and cannot
   be re-examined when the rule it depends on moves — which is the case the evidence exists for, and
   the only one in which nobody can reconstruct the reasoning from the class name alone.

A leniency whose normalisation cannot be shown loss-free for every legal input is **not taught**;
that default is a floor rather than an answer, and a classification taking it says so.

The corpus side of this coupling is the fixture's `description` in `manifest.json`. It is the
statement of *what the leniency pins*, in the corpus author's own words, and it is the first input
to every downstream classification — so it names the rule, the accepted spelling, and the boundary
of the accept set (what stays refused), rather than restating the fixture id.

An unclassified fixture is the same class of defect as step 6's missing veneer: everything still
decodes, every conformance leg stays green, and the surface that teaches *authors* goes quietly out
of date. Where a teaching table's partition over this family is asserted mechanically, the fixture
fails that surface's build until it is claimed, which is the posture to prefer — the reference host
does this in
[`fuaran-dotnet/docs/tools/authoring-pack.fsx`](../fuaran-dotnet/docs/tools/authoring-pack.fsx),
whose classification table is asserted total over the manifest's `lenient-accept` family and whose
generated `docs/prompt-pack/DIALECT-APPENDIX.md` publishes the result. A host with no teaching
surface owes nothing here; a host with one owes the classification, not merely the decode.

### An additive family lands with its own forward coupling

The numbered steps are stated over a **discriminator family**, and the subsection above carves out a
second act — a §16 leniency — which shares the corpus but not the artefact set. Both are about the
node and op codecs. Most of this corpus is neither, and the rule binds it just the same.

**An additive family is any family of this corpus a host certifies against that the numbered steps do
not reach:** every top-level fixture directory other than `nodes/`, `ops/`, `reject/` and `lenient/`
(whose own act is the subsection above), plus the declaration artefacts a host's suite reads —
[`render-fidelity.json`](./render-fidelity.json) and `a11y-contract.json`. Defined that way the class
is derivable from the repository rather than from a list here that would rot, and it is most of the
tree: the document-level artefacts a host decodes *beside* a tree (`envelope/` §15, `elicitation/`
§18, `cards/` §25, `teleport/` §17, `attestation/` §26), the op-graph and merge families (`dag/`, `chain/`,
`merge-conformance/`, `diff/`), the host-obligation and policy families (`sanitization/` §19,
`decode-policy/` §23, `validator/`, `laws/`, `function-registry/`, `devtools-relay/`), and the
lowering and render goldens (`chart-lowering/`, `sparkline-lowering/`, `markdown/` §14).

Four things at this repository's root are **not** in the class, and they are named so the definition
neither over- nor under-counts: `schema.json` and `idl.json` are generated projections of the core
that steps 1–4 already move; `spec-annotations.json` holds the hand-authored notes attached to §12.2's
marker-block projections; `copies.json` and `secrets.json` are declarations *about* this repository
rather than artefacts a host certifies against; and `conformance/` is the cross-host runner, not a
family.

**Why this needs saying at all.** A family outside the numbered steps gets re-read against the wrong
scope precisely because the steps are the only place the obligation is written down — so a session
lands the payloads, watches every byte-parity leg stay green, and reasonably concludes the change-set
is whole. Every byte-parity leg staying green is *exactly* what an unread family looks like: those
legs assert agreement on the node and op fixtures, and a host holding no reader for a new family
passes all of them without asserting anything about it. That is the §11.2 argument, one level up — and
it is worse here than for a discriminator case, because a discriminator case at least rides a fixture
in a family every host already reads.

Changing or adding an additive family MUST, **in the same change-set**:

1. **amend the normative section of this document that specifies it** — the shape, the refusal
   vocabulary (which is often *not* §6's eight codes; see §17.6 for the standing instance), and any
   derived value. A family with no normative section is not additive but undocumented, and no host
   can be held to it. Its §27.8 record — the section, the producer that emits it (or the reason it is
   authored), and the producer's source stamp — lands beside it, and the corpus's own check fails
   until it does;
2. **regenerate its enumeration** — its own `manifest.json` where it carries one, or its rows in the
   root `manifest.json` where it rides that. §12 says which of those the reference emitter authors and
   which are hand-maintained, and carries the merge rule that preserves a family the emitter does not
   build. A manifest or a digest reconciled BY HAND is the one artefact to regenerate instead;
3. **update its resident checker or generator** where it carries one — several families ship their own
   (`sanitization/`, `validator/`, `conformance/`) — because a checker still describing the previous
   shape reports green about the wrong thing, which is the one failure mode worse than no checker;
4. **update every codec host in the §11.0 roster that reads the family, and record the answer of every
   host that does not** in that family's own adoption table. This is the step that gets skipped. An
   additive family is by construction one a host may hold no reader for at all, so the byte-parity legs
   cannot speak for it and its adoption is a *separate* bar — which is the shape the adoption tables
   above and in the family sections already have (§13's render obligations, §25's contract cards,
   §17.6's teleport). `pending` and `n/a` are conformant answers there, and silence is not; and
5. **re-sync the bundled snapshots** where the family sits inside the bundled payload. The TypeScript
   and Python hosts each bundle a wholesale copy of this corpus, so a corpus commit that re-syncs
   neither leaves both serving a spec this format no longer matches; a payload whose FILE SET moved is
   re-declared in [`copies.json`](./copies.json) by the bundling host's own declare step, never by
   editing that file. The two hosts that read this corpus directly from the workspace are deliberately
   undeclared there, and that file's own note says which is which.

**The five are one act.** The per-host consumer report on this repository's own push (§11.1) makes a
missed step 4 visible on the corpus commit that caused it, rather than days later on some host's
unrelated push in a repository whose author cannot attribute it — but a report is a detector and never
a substitute. What discharges the coupling is landing the change-set whole.

### 11.1 Cross-implementation conformance gate (step 5 enforced mechanically)

Steps 1–4 above are enforced inside the F# repo's own test run (coverage-gate + stale-schema guard). Step 5 – *keep every non-reference codec host in the §11.0 roster byte-identical* – is enforced by pinning **each codec host to the committed corpus**, so a divergence between any two conformant hosts is caught rather than discipline-maintained. The committed corpus **is** the F# encoder's canonical output (`Corpus.emit` writes `CanonicalJson.encode*` into the `expectedFile` payloads and the `DecodeError` code/path into `manifest.json`); each codec host's leg asserts its own canonical output is byte-identical to that corpus, and `X == corpus` for every host `X` proves `X == Y` byte-for-byte across the roster.

**The workstation form of this gate is the change-set command (§11.3).** Its leg stage,
`conformance/cross-host-conformance.mjs --roster`, runs every leg below (and the render projections'
coverage legs) on one machine against the corpus `FUARAN_WIRE_FIXTURES` names, so an author meets on
their own tree, before any push, the red this gate would report afterwards.

**The legs are enumerated from the roster** (one per codec host; render projections have no leg – §11.0):

- **Leg A – `fuaran` (F#):** `dotnet run` the `Fuaran.UI.JsonDecode.Tests` suite – the current encoder/decoder re-produces the committed corpus byte-for-byte (round-trip), surfaces the canonical reject code/path, and is schema-valid + stale-schema-guarded. ⇒ `F# == corpus`.
- **Leg B – `fuaran-ts` (TypeScript):** a Node runner drives the TS encoder/decoder over the same corpus and asserts its canonical output is **byte-identical to the F# canonical form** and schema-valid against `schema.json` (off-the-shelf Draft 2020-12 validator). ⇒ `TS == corpus`. Legs C/D extend this to a generative sample space (FsCheck-emitted trees round-tripped F#→TS and TS→F#).
- **Leg E – `fuaran-py` (Python):** the `fuaran_ui` codec round-trips the corpus byte-for-byte (node + op), surfaces the canonical reject code/path + float layout, re-encodes to schema-valid wire, and holds its offline-snapshot drift guard. ⇒ `Python == corpus`.
- **`fuaran-go` (Go) / `fuaran-rs` (Rust):** each host pins itself to the **same** corpus in its own repo's conformance suite (`fuaran-go/conformance/`, `fuaran-rs/tests/conformance.rs`), consuming the workspace corpus directly (no bundled snapshot). ⇒ `Go == corpus`, `Rust == corpus`.

**Enforcement topology (current).** Two mechanisms, answering two different questions. The **cross-host gate** runs every codec host's leg in one workspace CI job (`.github/workflows/wire-conformance.yml`, driving [`wire-format-fixtures/conformance/`](./conformance/)) and FAILS when any leg does not pass — reached nightly, by hand, and by a `repository_dispatch` this repository and the host repositories each POST on push-to-main. It answers *do the hosts still agree*. This repository's own **per-host consumer report** (`.github/workflows/consumers.yml`, Phase 1660) reassembles the same side-by-side layout with this corpus at the PUSHED commit and each host at `main`, runs each host's own declared gate, and reports PER HOST on the corpus commit — never marking that commit red because a host is behind, and failing only when a host could not be MEASURED. It answers *which host has not moved with the corpus yet*, at the moment the corpus moves rather than on that host's next unrelated push in a repository whose author cannot attribute it, and it is the detector for step 5 above and for step 4 of the additive-family coupling. A one-byte divergence in any host's encoder turns its leg red with a per-fixture byte diff naming the fixture, host, and first differing byte. Together these are the mechanical enforcement of the forward-coupling rule **across the roster** – see [`wire-format-fixtures/conformance/README.md`](./conformance/README.md).

### 11.2 Vocabulary attestation (the discriminator-family enumerations)

Step 5's byte-identity legs certify that every host agrees on the fixtures the corpus *contains*. They
say nothing about a case a host has never met — a host that simply lacks a decode arm for a new
discriminator still passes every fixture that does not exercise it, and the corpus grows a fixture the
unadopted host quietly skips or fails as an ordinary decode error attributable to anything.
**Vocabulary attestation is the separate leg that names the gap.**

`manifest.json` therefore carries a generated enumeration per attested family, derived by `Corpus.emit`
from the encoded fixtures of the family's own carrier — the node fixtures for the two that ride inside a
node, the op fixtures for `ops` — and never hand-authored. Each codec host pins its own declared
vocabulary against it in **both** directions — *the manifest names a case this host lacks* and *this
host declares a case the corpus does not know*. Both failures name the offending case, so the report is
"host X lacks `DateTimeRange`", not a diff.

| Manifest array | Family | Wire position(s) | Attested in |
|---|---|---|---|
| `kinds` | `NodeKind` | `$.kind.$type`, recursively | all five codec hosts (since the kind-set pin landed) |
| `formFieldKinds` | `FormFieldKind` | `Form.fields[].kind.$type`, `Filters.items[].kind.$type` | F#, TypeScript, Python against the array; Go and Rust by generation — each derives its `FormFieldKind` vocabulary from [`idl.json`](./idl.json) and drift-tests the generated tables against the corpus copy, so neither can lack a case the corpus names (Go since Phase 2297, Rust since its IDL codegen) |
| `ops` | `TreeOp` | `$.$type` on an op payload (§14) | F#; every other host pending |

The `ops` row closes an ASYMMETRY rather than a missing check. The op vocabulary already had the
estate's strongest declaration — [`idl.json`](./idl.json)'s `ops` array carries each op's tag *and* its
wire field names *and* their optionality — but no host's harness reads `idl.json`; every one of them
loads `manifest.json`. So a host with no op decode arm at all could certify the op fixtures it happened
to carry and still declare nothing about the op set, because the list it would have failed against was
in the artefact it never opens. The enumeration is the reach; the IDL remains the stronger statement.

**Match a carrier by its parent discriminator, never by property name.** `DataGrid.columns[].kind.$type`
is a `CellKindErased` and shares the token `Text` with `FormFieldKind`; a sweep keyed on the property
name `kind` under any array silently attests the wrong family and reports green.

Every other family named above is **unattested**: a case added to one of them is caught only by the
fixture it ships with, in the hosts that decode that fixture. Most of their case sets *are* already
published — `schema.json` carries a `$defs` entry per family, with a `const` `$type` per case — so
those are extendable without a further manifest change. Two shapes are not directly readable that way
and would need the manifest route this phase took: `TextSource`, whose §16 bare-string shorthand makes
one `oneOf` branch a plain string rather than a discriminated object, and any family whose cases are
spread across sibling `$defs`. The families are enumerated so the scope is a stated one rather than an
assumed one. Adding a row to the table above is the way to close one.

### 11.3 The change-set command, fixture `since`, and the AHEAD grade

**The command (Phase 2301).** `dotnet run --project Build.fsproj -- ChangeSet`, in the reference host's
repository, performs the §11 change-set as named stages, each with its own exit, stopping at the first
that fails:

| Stage | What it does |
|---|---|
| `corpus` | the corpus `FUARAN_WIRE_FIXTURES` names (else the sibling `wire-format-fixtures`) holds a `manifest.json`; a set-but-missing path is refused, never replaced by a fallback |
| `regenerate` | `Generated.fs`, the C# and VB authoring mirrors and the proof vocabulary, from the IDL |
| `emit` | the corpus payloads, `manifest.json`, `schema.json`, `idl.json` and `enum-tokens.json` (step 4); refused when it adds a fixture while the reference `<Version>` is already a tagged release, because the new fixture's `since` would then name a release that does not carry it |
| `resync` | both bundled snapshots (TypeScript, Python), re-synced and re-declared in [`copies.json`](./copies.json) by each host's own declare step (step 5 of the additive-family rule) |
| `legs` | [`conformance/cross-host-conformance.mjs --roster`](./conformance/change-set.mjs) over [`conformance/roster.json`](./conformance/roster.json) |
| report | one line per stage; GREEN only when every stage ran and passed |

The leg stage first checks the corpus against the hosts — every fixture row carries a `since`; the
roster's codec hosts are §11.0's; every codec host's §27 manifest declares `corpusFamilies` naming
every family the corpus tree enumerates (§27.7) and no other; every bundled snapshot is the corpus
under test — and then runs each host's leg in its own checkout with `FUARAN_WIRE_FIXTURES` set. Its
verdict is **green** only when every check passed and every selected leg ran and passed. A leg whose
checkout is absent is **unresolved**, which is red. `--legs <host,…>` narrows the run for development
and the verdict is then **partial**, which is never green. A leg bound to one platform (the Swift
projection) is reported by name as `n/a` elsewhere. `--dry-run` prints the plan. New families and new
hosts are rows in the corpus repository's data, never edits to the command. The snapshots record the
corpus COMMIT they copy, so once the corpus change-set is committed the `resync` stage runs once more;
it then rewrites only each snapshot's sentinel, and the hosts commit that with their side of the change.

`--perturb <fixture>` is the runner's **altered-fixture probe**: it copies the corpus, inserts one
non-canonical byte into that fixture's expected payload and, for a node, renames its kind tag, runs the
legs against the copy, and holds only when every leg goes red naming the fixture. It is the proof that
each host certifies against the corpus it is pointed at rather than one it found by itself. Two edits,
because a render projection has no byte-parity bar (§11.0) and decodes whitespace away: the renamed
kind is what it refuses, as the stray byte is what a codec leg's byte comparison refuses.

**Fixture `since`.** Every row of `manifest.json` carries `since`: the reference tier release (the
`Fuaran.UI` version line) that first specifies the fixture. The emitter stamps a new row with its own
`<Version>` and keeps an existing row's value across every later emit; the rows present when the field
was introduced were back-filled from the corpus history (the first release tagged at or after the
commit that added the fixture's payload).

**The AHEAD grade.** A host runner that executes a PINNED release, and so knows its tier version,
grades a fixture whose `since` post-dates that tier **AHEAD**: the pinned release cannot know it, so
the fixture is not run, and it is reported by id and counted in the run's summary — never silently
passed, never red. Every fixture at or below the tier must pass. AHEAD is a statement about the host's
tier, never about the fixture. A runner that cannot read its own tier version, and a host built from
source at HEAD (every leg of the change-set command), has no tier to be ahead of and grades nothing
AHEAD. The first adopter is the projection-conformance gate that certifies the corpus against the
released hosts at a pinned tier.

### 11.4 Constrained-emitter profiles (normative, Phase 2451)

A device that writes eight of the node kinds, applies no op it receives and decodes only the events
its own placement reads cannot be held to whole-corpus byte identity, and before this section it
could make no conformance claim at all. This section gives it one. The role is the third row of
§11.0's role table, and the claim is a **profile claim**: a statement about the bytes an emitter
writes, checked against vectors every codec host already certifies. It is never a host claim (§11.0).

#### The three axes

An emitter profile fixes three things about what an emitter writes. The first two use the program
wire specification's profile vocabulary (its §10.8), so the two wires name the same properties the
same way. There they narrow what a READER accepts; here they bound what a WRITER emits, and a codec
host reading the output is never put under them.

| Axis | The emitter writes | Declared |
|---|---|---|
| `canonical-bytes` | only canonical bytes: every document it writes is the canonical encoding (§2) of the value it denotes, so `encode(decode(x)) = x` on every codec host. An emitter whose tree is compiled in as a constant string holds this by construction | always |
| `integer-only` | no number token with a fraction or an exponent, at any depth, a structured payload position (§2 rule 12) included. The axis reads the token, not the value: `2.0` is outside it although it is whole | when claimed |
| the declared subset | only the wire discriminators its profile names, in three families, each a set of `$type` strings in §23.2's form: `kinds` (every `NodeKind` at a node position, nested and op-borne nodes included, exactly the positions a §23 policy gates), `formFieldKinds` (every `FormFieldKind` at a control position: a `Form`'s `fields[]` and a `Filters`' `items[]`) and `ops` (an op document's own `$type` and every `Batch` member's) | always |

The subset enumerates those three families and no other. Every other discriminated value a declared
kind's fields carry (a binding, an action, a layout, a tone) is a FIELD of a declared kind, and §15.6
protects it as one. **A `$type` is read in the family its POSITION names**: a node position reads
`kinds`, and a `Form`'s `fields[]` and a `Filters`' `items[]` read `formFieldKinds`. The families are
separate namespaces, so one tag may name a member of each (`Text` does, §3.6.38), and a tag declared
in a profile's `formFieldKinds` grants nothing in its `kinds`, nor the reverse. The reference host's
leg pins the classification with a revision declaring `Text` in one family only, which must refuse a
document carrying the other family's `Text`; the corpus pins the reading itself
(`nodes/text-beside-text-field`, `reject/reject-text-node-shaped-as-field`), so every codec host
certifies it. Until Phase
2536 this paragraph required the two families to stay disjoint; positions already decided every
reading, and a profile declares each family apart, so disjointness protected nothing the positions
did not.

**A frame is an op document.** The unit an emitter streams after its first document is a `TreeOp`
(§3, the `ops/` shapes). Any envelope a transport puts around a run of them (a sequence number, an
array of ops, a chain hash) belongs to that transport and is outside this wire and this claim.

#### The bar

*Every document and every frame the emitter writes is accepted by every codec host in the roster*:
each decodes at the host's default (no §23 policy, §23.1), and a document or frame of the profile's
current revision re-encodes byte-identical. The bar is certified by the emitter's own continuous
integration: build the same producing code for a target with a standard library, drive it through its
scenarios, decode every output with the codec hosts (the reference and the TypeScript host at least),
and assert the bar and the axes on each. An emitter claiming a revision states its id beside the
claim, and any limits tighter than §21's it declares are deployment policy (§21.2 rule 6), never part
of the profile.

#### The declaration

The manifest declares emitter profiles in a top-level `emitterProfiles` object, one member per
**lineage**:

```json
"emitterProfiles": {
  "<name>": {
    "description": "…",
    "oldestAccepted": { "<codec host>": "<revision id>", … },
    "revisions": [
      { "id": "<name>@<major>.<minor>", "wire": "core@1.0",
        "axes": ["canonical-bytes", "integer-only"],
        "subset": { "kinds": […], "formFieldKinds": […], "ops": […] },
        "vectors": ["<fixture id>", …],
        "description": "…" }
    ]
  }
}
```

- A **revision id** takes §15.1's grammar in its own namespace. It is never a `$profile` value; `wire`
  names the §15.1 profile the revision's documents are read under. A lineage's revisions are listed
  oldest first. A later revision is minted when the spelling the lineage writes moves under a §15.6
  shim, or when its subset grows.
- **`vectors`** name rows of the families every codec host already runs: `node-round-trip` and
  `op-round-trip` rows for what the revision writes that is canonical today, `lenient-accept` rows
  (§16) for what it writes that a later rename turned into an alias. So the vectors need no family of
  their own, and every codec host certifies their acceptance through the legs it already runs. Every
  vector lies inside its revision's subset and, under `integer-only`, carries no non-integer token.
- **`oldestAccepted`** names every codec host of the roster, and for each the oldest revision of the
  lineage that host still accepts (§15.6).

#### The emitter-acceptance leg

A codec host adopts the role by running, for every lineage, every revision from its own
`oldestAccepted` entry to the newest, and asserting of each vector: that it names a row of one of the
three families; that it carries no non-integer token when the revision claims `integer-only`; that it
lies inside the revision's subset (decoded under a §23 policy admitting exactly the subset's `kinds`,
with its control and op tags read at their positions); and that it is accepted: a round-trip row
re-encodes byte-identical, an alias-shim row re-encodes to its expected file. The leg also asserts
that `oldestAccepted` names exactly the roster's codec hosts, that the newest revision declares only
tags the corpus attests (§11.2), and that each check goes red on a perturbed input. The subset and
integer checks are properties of the bytes, so they need running only once to hold for all; acceptance
is a property of each host, and that is the part every host's round-trip and lenient legs certify.

| Host | Emitter-acceptance leg |
|---|---|
| `fuaran` (F#) | **adopted** (Phase 2451) — the reference emitter writes the declaration and refuses one naming a vector it did not author |
| `fuaran-ts` | **adopted** (Phase 2451) — the conformance package's own leg, over the bundled snapshot and the workspace corpus |
| `fuaran-py` | pending — accepts the vectors through its round-trip and lenient legs |
| `fuaran-go` | pending — as above |
| `fuaran-rs` | pending — as above |

#### The declared lineage

The corpus declares one lineage, `panel`: a status-and-control panel with a heading, a reading, a
status badge, a command button, a schedule form and an alarm row that comes and goes. Its subset is
seven kinds (`Badge`, `Box`, `Button`, `Callout`, `Form`, `Heading`, `Metric`), two controls and five
ops (`InsertChild`, `RemoveNode`, `ReplaceBinding`, `ReplaceRoot`, `UpdateProp`), integers only.

- **`panel@1.1`** is the current spelling: `nodes/emitter-panel.json` (the first frame's document),
  `ops/op-emitter-replaceroot.json` (the first frame) and the four frames after it.
- **`panel@1.0`** is the same panel as written before Phase 1811 renamed the form-field `Date` to
  `DateTime`. The two documents carrying the old tag are alias-shim vectors
  (`lenient/lenient-2451-panel-1-0`, `lenient/lenient-2451-panel-schedule-1-0`). The first normalises
  to exactly the bytes of `nodes/emitter-panel.json`, so the shim maps an old device's first frame
  onto the current one and changes nothing else. The four frames carrying no renamed tag are canonical
  under both revisions and are the same rows.

A reading travels as `ReplaceBinding` on the reading's slot. `UpdateState` is not a data update: it
replaces a node's loading, empty and error presentations (§3).

**Open, and recorded as open.** The lenient family is read by the node decoder only, so a frame of an
old revision that carries a renamed node inside an op (a `ReplaceRoot` of the old panel) is pinned
through that node's document vector rather than as a frame of its own. Every node-bearing op decodes
its node with the node decoder (§23.4), so the shim reaches it. A vector kind for op-borne aliases
would be a new family, with every host's adoption in its change-set.

---

## 12. Regenerating / consuming the corpus

The corpus is generated from the F# fixture values (the authoritative `Node`/`TreeOp` constructions in [`Fixtures.fs`](../fuaran-dotnet/src/Fuaran.UI.JsonDecode.Tests/Fixtures.fs) + [`RejectFixtures.fs`](../fuaran-dotnet/src/Fuaran.UI.JsonDecode.Tests/RejectFixtures.fs)):

```powershell
# from fuaran-dotnet/
dotnet run --project src/Fuaran.UI.JsonDecode.Tests -- --emit-corpus ..\wire-format-fixtures
```

Layout:

```
wire-format-fixtures/
├── manifest.json     # index: { version, schema, description, fixtures: [ { id, kind, decoder, inputFile, expectedFile?, expectedErrorCode?, expectedPath?, description } ] }
├── schema.json       # canonical Draft 2020-12 JSON Schema (see §13) — co-emitted by the same --emit-corpus run
├── nodes/   *.json   # canonical Node wire forms
├── ops/     *.json   # canonical TreeOp wire forms (incl. the Phase 364 nested-path set)
├── lenient/ *.json   # §16 shorthand inputs + their canonical twins
├── envelope/*.json   # §15 profile-envelope negotiation cases
├── elicitation/*.json# §18 elicitation envelopes, outcomes + answer documents
├── teleport/*.json   # §17 teleport bundles + their decoded envelopes
└── reject/  *.json   # malformed inputs
```

**What a `node-round-trip` fixture is an oracle FOR, ruled here because the answer was assumed
(Phase 1674).** A round-trip fixture is a **codec** oracle and nothing else: decode the bytes,
re-encode, compare. It is deliberately ISOLATED — one node, the smallest tree that carries the shape —
and isolation is what makes a byte pin about that shape rather than about a composition.

It follows that **a round-trip fixture is not required to pass a pre-emit validator, and a corpus-wide
"the fixtures validate cleanly" gate would be measuring the wrong thing.** The instance that raised the
question is `nodes/button-setstate-valuefrom.json`: a lone `Button` whose `valueFrom` selects on a grid
that is not in the fixture, which the reference host's Action-binding walk correctly reports as a
dangling reference. Nothing validates corpus fixtures today so nothing is red — but a sibling host
porting that walk meets it first, and would reasonably read a CORRECT defect report as a corpus defect.

The ruling is the **declared exception at the CLASS level**, not a second node in that one fixture.
Adding a grid to it would make its byte pin a pin about two nodes and would leave the next isolated
cross-reference fixture in the same position; and the property under test — that a `Button` carrying
`valueFrom` round-trips — is not made truer by a neighbour. A host that wants to run its validator over
the corpus SHOULD do so over the families whose contract is validity (`reject/`, and its own
authoring-side suites), and SHOULD treat a cross-node reference defect on a `node-round-trip` fixture as
expected rather than as a finding. A fixture that means to pin a validator verdict belongs in a family
whose kind SAYS so.

**One rule about that command, and it is load-bearing for every family the reference emitter does not
build.** `--emit-corpus` **merges** into `manifest.json`. It rewrites every row whose `kind` it
authors, and returns every other row exactly as it found it — original property set, original order,
original bytes — because the emitter cannot know what a family it does not construct needs to carry.
The `teleport-*` vectors are the standing instance: their bundles come from the reference encoder and
their payloads and manifest rows are checked in by hand, so a regeneration leaves all of them
untouched. The emitter's `description` names them alongside the families it builds, so the harness
contract survives with the rows rather than one level above them.

It did not always, and the failure is worth recording because nothing about it was visible. Until this
rule landed the command rewrote the manifest **wholesale** from the emitter's own fixture list, so a
regeneration deleted every hand-maintained family in passing: silently, leaving the payload directory
orphaned on disk and every host that certified against it quietly un-certified. It happened twice on
2026-09-07 to the nine `teleport-*` rows, and both times a person put them back. Two guards hold the
rule now, on either side of the boundary. The reference host's emit suite regenerates the committed
corpus into a scratch copy and **fails** when any row it did not author comes back missing or changed
— including when the document as a whole comes back differently, since a row can keep its own bytes
and still land in the wrong place. And the F# and TypeScript teleport suites **fail**, rather than
skipping, when the corpus they can see carries no teleport family, so a regeneration that dropped it
anyway turns a gate red in some other repo instead of quietly un-certifying a format.

**What the merge does not do is make the emitter authoritative for a family it does not build.** A
preserved row is preserved, never validated: adding a family still means adding its payloads, its
manifest rows and its sentence in the manifest's `description` by hand, and what certifies the family
is a host that reads it.

Fixture counts are **not restated in prose** — `manifest.json` is the authoritative enumeration, and
the counts drift where the manifest cannot. The current tallies, projected from it:
<!-- fuaran:count kind=total -->792<!-- /fuaran:count --> fixtures in all —
<!-- fuaran:count kind=node-round-trip -->293<!-- /fuaran:count --> `node-round-trip`,
<!-- fuaran:count kind=op-round-trip -->38<!-- /fuaran:count --> `op-round-trip`,
<!-- fuaran:count kind=reject -->251<!-- /fuaran:count --> `reject`,
<!-- fuaran:count kind=lenient-accept -->92<!-- /fuaran:count --> `lenient-accept`,
<!-- fuaran:count kind=envelope-round-trip -->5<!-- /fuaran:count --> `envelope-round-trip`,
<!-- fuaran:count kind=envelope-reject -->3<!-- /fuaran:count --> `envelope-reject`,
<!-- fuaran:count kind=elicitation-round-trip -->7<!-- /fuaran:count --> `elicitation-round-trip`,
<!-- fuaran:count kind=elicitation-reject -->15<!-- /fuaran:count --> `elicitation-reject`,
<!-- fuaran:count kind=elicitation-answer-accept -->3<!-- /fuaran:count --> `elicitation-answer-accept`,
<!-- fuaran:count kind=elicitation-answer-reject -->7<!-- /fuaran:count --> `elicitation-answer-reject`,
<!-- fuaran:count kind=teleport-decode -->1<!-- /fuaran:count --> `teleport-decode`,
and <!-- fuaran:count kind=teleport-reject -->8<!-- /fuaran:count --> `teleport-reject`.

A conformant host's test harness loads `manifest.json` and, per entry:
- `kind: "node-round-trip"` / `"op-round-trip"` → decode `inputFile` with the `decoder`-named entry point, re-encode, assert byte-equal to `expectedFile`.
- `kind: "reject"` → decode `inputFile`; assert the error's code == `expectedErrorCode` and its path starts with `expectedPath`. **Matching stays a PREFIX, with one ruled exception: where `expectedPath` does not end in `.$type`, the emitted path MUST NOT either** (§6). The latitude is deliberate — a host may legitimately name a position *deeper* than the corpus's stated slot, and is then more precise rather than divergent: the corpus records the author-facing `$.kind.trend` where a decoder reports the wrong-typed `$.kind.trend.value` (the four `reject-binding-*` fixtures), and records `$` for the whole refused document where §21 licenses naming the position at which the limit was breached (`reject-limit-node-depth`, `reject-limit-op-depth`). Tightening to equality would red those six on arrival and buy nothing. What the exception forbids is different in kind — a suffix naming a position that does not exist in the document **at all**, which is precisely the defect that survived undetected until Phase 1073 because a prefix match cannot see it.
- `kind: "teleport-decode"` / `"teleport-reject"` → read `inputFile` as a document, not as a payload: it carries `encoded` (the `FT1.` string) and, optionally, `limits` (`maxEncodedChars` / `maxDecodedBytes`) naming the ceilings this vector is to be run under. Run the `teleport` entry point under those limits — the host's own defaults when the document names none — then either re-render the verified envelope byte-equal to `expectedFile`, or assert the refusal exactly as a `reject` entry does. The vocabulary is §17.4's, not §6's (see §17.6).

### 12.1 Third-party certification kit

Third-party implementations do not need to hand-build the harness above: the published **`@fuaran-ui/conformance`** npm package is a packaged certification kit – it bundles a versioned snapshot of this corpus (named in every report by manifest version + SHA-256 content digest), drives a candidate implementation through a small adapter seam (`decodeNode` / `encodeNode` / `decodeOp` / `encodeOp`, all optional), and emits a per-leg pass/fail report with honest partial-certification semantics for hosts that implement only part of the contract. The certification procedure – what "conformant host" means, mandatory vs optional legs, how to read the report, and the per-corpus-version caveat that follows from §11 – is defined in the TypeScript reference repo's `CONFORMANCE.md`. The bundled snapshot is byte-synced from this corpus and guarded by the kit's own test suite; when the corpus advances under §11, a new kit release ships the regenerated snapshot and hosts re-certify against it.

### 12.2 Generated tables in this document

Five surfaces of this specification are **projections**, not authored prose. Each sits between a
marker pair and is regenerated from a machine-readable artefact; a hand edit inside one is reverted
by the next regeneration and, before that, reported as drift by a gate.

| Marker | Section | Source |
|---|---|---|
| `fuaran:spec-kinds` | §3.2 — the `kind.$type` → category table | [`idl.json`](idl.json) |
| `fuaran:spec-enums` | §3.5 — the closed bare-string enum vocabularies | [`idl.json`](idl.json) |
| `fuaran:spec-omit-defaults` | §3.6 — the identity-default table | [`idl.json`](idl.json) |
| `fuaran:spec-wire-omitted` | §9 — the host-only node fields | [`idl.json`](idl.json) |
| `fuaran:count kind=…` | every in-prose fixture count | [`manifest.json`](manifest.json) |

```powershell
# from fuaran-dotnet/ — regenerate, then verify
dotnet run --project src/Fuaran.UI.JsonDecode.Tests -- --project-spec ..\wire-format-fixtures
dotnet run --project src/Fuaran.UI.JsonDecode.Tests -- --check-spec   ..\wire-format-fixtures
```

**Notes columns are hand-authored.** A projection may not add information its source does not carry,
so anything the IDL cannot know — that `Image.src` is routed through the §19 URL-scheme floor at
render time, that `HashStrictness` lives inside `Custom.contentHash` — is written in
[`spec-annotations.json`](spec-annotations.json), keyed by the vocabulary name it describes, and
emitted verbatim into a Notes column. **The generator refuses to run when a key names nothing**: an
annotation whose subject was renamed or retired is a stale claim in a normative document, and a
projection exists precisely so that such a thing cannot survive a regeneration. Adding a kind, enum
case, or omitted-when-default field therefore updates §3.2/§3.5/§3.6 **mechanically** — one fewer
hand-step in §11.

`--check-spec` also runs as an ordinary test in the F# host's conformance suite and as its own leg of
the cross-implementation conformance workflow, so a specification edit and a vocabulary edit are both
caught, from either side.

---

## 13. Canonical JSON Schema artefact (`schema.json`)

The corpus ships a machine-readable **Draft 2020-12 JSON Schema** at [`wire-format-fixtures/schema.json`](./schema.json) – the third co-equal expression of this contract, alongside this prose spec and the fixture corpus. It is the enabling input for provider-native constrained emission, a drop-in artefact for external validators and editor tooling, and a second executable check on the wire shape.

- **`$id`:** `https://fuaran.dev/wire-format/v1/schema.json`. The `/v1/` segment pins the wire-format major version (see the **Version** banner at the top of this doc).
- **Generated, not hand-authored.** It is emitted by [`Fuaran.UI.Ops.SchemaGen`](../fuaran-dotnet/src/Fuaran.UI.Ops/SchemaGen.fs) – a structural hand-walk of the same DU surface [`CanonicalJson.fs`](../fuaran-dotnet/src/Fuaran.UI.OpStream.Abstractions/CanonicalJson.fs) walks, so it *describes* the canonical JSON the encoder produces (and the decoder accepts) rather than introducing a parallel contract. It is regenerated by the same `--emit-corpus` command that writes the fixture payloads (§12).
- **Shape.** DU positions encode as `oneOf` of branch objects, each pinned by a `$type` `const` discriminator (an unrecognised `$type` matches no branch – mirroring `UNKNOWN_DU_CASE` / `WRONG_NODE_KIND`). Bare-string enums (§3.5) encode as `{ "type":"string", "enum":[…] }`. Closure slots (§4) are the `const "<closure>"`.

  **`Binding<'T>` carries one `$def` per instantiated element type, and each states whether its `Static` payload is required.** A slot points at `Binding_str` / `Binding_float` / `Binding_int` / `Binding_bool` / `Binding_list_SelectOption` / … rather than at one shared type-erased definition, so a boolean at `Metric.trend` or a §7 sentinel at the integer `Stepper.activeStep` is refused by the schema and not only by the decoder. Two element types stay `true` (any JSON) and that is **abstention, not erasure**: a structured JSON payload position (rule 12) and a HOSTED row feed carry content the encoder deliberately does not decompose (§5) – any JSON except `null`, which the decoder rejects. The second axis is **presence**: the four scalar instantiations put `value` in the `Static` arm's `required` list, because absence routes through the slot's own parser (§2 rule 4 — absence is structural) and a scalar parser has no reading for it. The collection instantiations and the two abstentions leave it optional, because theirs normalise absence to the empty payload. `Binding_str_choice` is the one place the element type does not decide it: `Choice.value`, `SegmentedChoice.value`, `Combobox.value` and `Select.value` are `Binding<string>` whose **absent `Static` payload IS the value** ("no selection"), so they carry their own definition with `value` optional and a `description` saying so, and every other string-valued slot keeps the required form. One definition could not state both contracts – which is why this is a split rather than a tightening.

  Wire-omitted fields (§9, §10.1) are absent from the schema. The schema does **not** set `additionalProperties:false`, matching the decoder's tolerance of unknown keys (§2 rule 2) and the encoder's keeping of them (§15.8). The top-level schema is `oneOf: [ {$ref Node}, {$ref TreeOp} ]`; `$defs/Node` and `$defs/TreeOp` are exposed directly for hosts that want to validate one shape.
- **Conformance.** `SchemaConformanceTests.fs` validates every accept-fixture (must validate) and every reject-fixture (must fail) against `schema.json` using an off-the-shelf Draft 2020-12 validator, and runs the stale-schema guard (§11). The schema describes the *existing* wire shape only – it introduced no change to the canonical JSON (additive-only; the fixture payloads are byte-unchanged by Phase 96).

### Canonical IDL vocabulary artefact (`idl.json`)

The corpus also ships [`wire-format-fixtures/idl.json`](./idl.json) – a canonical data rendering of the **IDL**, the declarative model of this wire vocabulary. `manifest.json` points at it under the `idl` key, exactly as it points at the schema under `schema`.

**The two artefacts answer different questions, and neither subsumes the other.** `schema.json` is the **validation surface**: given a payload, is it legal? `idl.json` is the **structural source**: what *is* the vocabulary? A JSON Schema is lossy about precisely the things a vocabulary consumer needs, because validation does not need them:

- **Optionality collapses.** Draft 2020-12 can say a property is `required`; it has no way to say "omitted when equal to this value". So every omit-at-default field (§3.6) is indistinguishable from a plain optional one in the schema, and the identity default **value** is absent entirely. `idl.json` carries a four-way optionality class per field – `required` / `optional` / `omitDefault` (with the default value) / `hostOnly` – which is what makes §3.6 and §9 mechanically derivable rather than prose-only.
- **The declared-default rule is a declaration (§3.6, Phase 2300).** Rule 1's declaration is the field's `omitDefault` class with its default value, and the §3.6 identity-default table is rendered from it; a host generator applies it to every row without a per-kind site, so the fifteen fields Phase 2300 declared reached every host by regeneration. The two further canonical-form rules want two more per-field declarations — a **presence condition** (which sibling values make the field meaningless, and what absence means) and an **alias list** (the retired spellings that normalise to the canonical name) — that the field model does not yet carry; they land with the announced breaking cut (Phase 2340), and when the IDL engine gains them both tables become projections like this one.
- **Unions flatten** into `oneOf` branches; `idl.json` keeps the union, its named cases, its type parameters, and its transparent case (the bare-value encoding of `TextSource.Literal`, §3.5).
- **Host-surface declarations have nowhere to live** in a schema at all.

Consequences for a consumer:

- **Where they disagree about legality, `schema.json` governs** – it is the artefact validators actually run, and the fixture corpus is the arbiter above both.
- **Today the two are independent expressions of one vocabulary, not one derived from the other.** `schema.json` is emitted by a structural hand-walk of the same DU surface the encoder walks (above); `idl.json` is emitted from the IDL. Each carries its own regenerate-and-byte-compare drift guard, and the shared fixture corpus is what holds them to the same contract. Do not assume a change to one has reached the other.
- **`hostSurface` keys are not wire spec.** Function-typed slots (`fn`) and host-codec slots (`hosted`) carry the host-language declarations the F# and TypeScript tiers generate from. Nothing in them is observable on the wire – the accompanying `wire` key states the fixed wire form (`"<closure>"`, or arbitrary JSON) – and a host building a codec from this artefact must ignore them.

- **Shape.** A single JSON object: `version` (the *encoding* version, bumped when this artefact's shape changes, never when the vocabulary does), `description`, then `kinds`, `unions`, `enums`, `records`, `defaults` and `nodeFields` (the node envelope, §3.1). Object keys are Ordinal-sorted throughout, per §2 rule 1. **Ordering is a contract, so the artefact is diffable:** the top-level collections are sorted by identity (kinds by tag; unions, enums and records by name; defaults by kind then field), so reordering a vocabulary declaration produces no diff and an addition lands as one clean insert – while *within* an entry the declared order is preserved verbatim, because union-case fields and type parameters are positional and a reorder there is a real change.
- **Generated, not hand-authored** – and **not** by the `--emit-corpus` command that writes the fixtures and `schema.json` (§12). The encoder is the packaged IDL engine (`Fuaran.Core.Idl.Artifact`); the vocabulary it renders lives in `fuaran-dotnet` (`src/Fuaran.UI.Idl/`), and the same regeneration command that rewrites the generated module rewrites that repo's committed `idl.json`. **This corpus's copy is carried over by hand from that file, byte for byte, in the same change-set as the vocabulary edit** — the fixture emitter does not write it, so a session that regenerates and forgets the copy leaves this corpus describing the previous vocabulary while the projection check beside it (which reads *this* copy) stays green.

  ```
  cd fuaran-dotnet
  FUARAN_REGEN=1 dotnet run --project src/Fuaran.UI.Idl.Tests
  cp src/Fuaran.UI.Idl/idl.json ../wire-format-fixtures/idl.json
  ```

- **Conformance.** A stale-artefact guard in `fuaran-dotnet` asserts byte-equality between that repo's committed `idl.json` and a fresh emission, and names the regeneration command on failure – the same discipline as the stale-schema guard above, so a vocabulary edit that skips regeneration fails a test rather than quietly serving a stale spec. Adding the artefact changed no fixture payload and did not touch `schema.json`.
- **Scope.** The IDL models the **node** vocabulary. `TreeOp`s (§3.4) are outside it, as are decode-side policy surfaces a structural model cannot state: the §16 lenient-accept profile, the reject semantics of §6, and the §15/§17/§18 envelopes. For those, this prose spec and the corpus remain the only sources.

### Render-fidelity manifest artefact (`render-fidelity.json`)

The corpus also ships [`wire-format-fixtures/render-fidelity.json`](./render-fidelity.json) - the per-`NodeKind` declaration of **how far a target's render is held to this contract**. Where `schema.json` asks *is this payload legal?* and `idl.json` asks *what is the vocabulary?*, this artefact answers *for this kind, which render tiers exist, what does the parity-checked fallback pin, and what is declared client-only rich?*

**The three tiers (the contract this artefact summarises).** For every fidelity-sensitive kind the render splits into declared tiers, and only the middle one is compared:

1. **Source** - the deterministic, parity-clean data the wire carries: the LaTeX string, the code text, the raw markdown, the overlay's `open` binding. The wire never carries a rendered form.
2. **Fallback** - the deterministic render that the SSR-parity corpus and the cross-host byte-diff compare. This is what a no-JS reader, a crawler, an email client, or a non-browser host receives, and it is pinned byte-for-byte across every conformant host. `Modal` / `Toast` / `ScrollArea` render **inline, never portaled**, with a closed overlay held behind the native `[hidden]` attribute rather than omitted (§3.2, the overlay + overflow contract). `CodeBlock` pins a bare escaped `<pre><code class="language-{x}">`. `Math` pins native MathML for the closed LaTeX subset and the escaped source otherwise. `Markdown` pins one deterministic GFM render (§14).
3. **Rich** - the client-only render, **declared outside every parity comparison rather than silently divergent**: syntax highlighting, KaTeX, a chart or map library drawing into the placeholder. Because it is declared, a host that omits it is *degraded by contract*, not non-conformant.

The artefact also distinguishes a third posture from those two. A **`behavioural`** rich tier - overlay focus management, keyboard navigation, the handlers an inert server-rendered control gains at hydration - is attached after hydration and **must not alter the hydrated DOM**. That is precisely why the overlay contract admits a focus trap while refusing a portal, and a consumer that reports fidelity needs the distinction: `clientOnly` means the DOM you are looking at is not the parity-checked one; `behavioural` means it still is.

- **`$id`:** `https://fuaran.dev/wire-format/v1/render-fidelity.json`, pinning the wire-format major version exactly as `schema.json` does.
- **Generated, not hand-authored.** It is emitted from [`Fuaran.UI.RenderFidelity`](../fuaran-dotnet/src/Fuaran.UI/RenderFidelity.fs), the declaration the F# tier itself reads. The same `--emit-corpus` command that writes the fixtures and `schema.json` (§12) co-emits it; a declaration-only change that touches no fixture can publish it alone:

  ```
  cd fuaran-dotnet
  dotnet run --project src/Fuaran.UI.JsonDecode.Tests -- --emit-fidelity ..\wire-format-fixtures
  ```

- **Shape.** A single JSON object: `version`, `$id`, `description`, `tiers` (the three tier definitions above, so the artefact is self-describing), `speechClasses` (the closed speech-ruling vocabulary — see "The speech column" below), `adaptiveCardClasses` (the closed Adaptive Card ruling vocabulary — see "The Adaptive Card column" below), `obligationVocabulary` (the closed set of checkable claims — see "Render obligations" below), `traits` (the node-level members whose claims ride any kind — see "Node-level traits" below), and `kinds` - one entry per canonical `kind.$type`, Ordinal-sorted so an addition lands as one clean insert. Each entry carries `kind`, `sensitive` (whether the kind has an explicit, phase-pinned fidelity contract, as against being trivially single-tier), `source`, `fallback`, `rich` (`{ "class": "none" | "behavioural" | "clientOnly", ... }`), `fixtures` (corpus-relative paths pinning the fallback, declared for the fidelity-sensitive kinds), `obligations` (the checkable claims this kind owes, each bound to the section that states it), `speech` (the kind's speech ruling, `{ "class", "note" }`), `adaptiveCard` (the kind's Adaptive Card ruling, `{ "class", "elements", "note" }`), and `contract` (where the contract is written down).
- **Conformance.** Two guards on the F# side. A **completeness rule** asserts one row per canonical wire kind, measured against this manifest's own generated `kinds` enumeration rather than a hand list - so a kind added under the §11 forward-coupling rule appears here and fails the rule until its posture is declared, and the class cannot silently grow. A **stale-artefact guard** asserts byte-equality between the committed file and a fresh emission, naming the regeneration command, exactly as the stale-schema guard does. Every fixture a row names is checked to exist. The artefact **describes the existing render contract only**: no wire byte and no renderer behaviour changed when it landed.
- **Scope.** Render fidelity, not interactivity. An inert server-rendered control becoming live at hydration is `behavioural`; what happens *after* a user interacts is outside this artefact entirely. Kinds the §15.3 tolerance path preserves without understanding have no row by construction, which is the honest answer rather than a missing one.

**The speech column (Phase 1813).** A speech projection is a render target with no pixels: it walks the tree and produces a spoken script. Each kind entry's `speech` object declares what such a projection says for the kind when a node carries no `accessibility.speak` of its own (§3's envelope; `speak`, where it resolves, is said exactly on every kind). `class` is drawn from the closed top-level `speechClasses`: **`spoken`** — the kind's authored prose is read as written; **`derived`** — the utterance is composed from what the node already carries (typed fields, a heading, its accessible label, its children in authored order); **`announced-only`** — the node is announced as what it is and its content is never read, the rule for every interactive or client-drawn kind; **`omitted`** — nothing is said. `note` states the per-kind derivation in words a second host can reproduce. Across every kind, `accessibility.hidden` resolved true or `visible` resolved false excludes the whole subtree, and `accessibility.liveRegion` does not move a node out of authored order. A conforming speech projection reports every node it leaves out of the script — by node id, with a reason — rather than dropping it. The column is generated from the same declaration as the rows, and the F# completeness rule fails for a kind with a row and no ruling.

**The Adaptive Card column (Phase 1814).** An Adaptive Card projection lowers a tree to one Adaptive Card for hosts that already ship a card renderer. Each kind entry's `adaptiveCard` object declares what such a projection does with the kind. `class` is drawn from the closed top-level `adaptiveCardClasses`: **`mapped`** — the kind projects to its card counterpart; **`structural`** — the node lays out its children in a `Container` or `ColumnSet`, and the children project; **`open-live`** — a labelled `Action.OpenUrl` to the live surface (a labelled note when none is declared), never a half-working control; **`flatten-to-text`** — the content survives as literal text and its form does not; **`omitted`** — nothing is emitted. `elements` is the closed set of card element types the node itself may emit at its own level (a container's children add their own; an empty set on a structural kind means the node is replaced by the child it selects). `note` states the per-kind rule. The column records one projection's declared posture, at card schema 1.4; it is not a wire contract, and a host that ships no such projection owes nothing against it. Across every kind, `visible` resolved false omits the whole subtree, every binding resolves once at projection time, and every node the projection does not project as itself is reported by node id with a rule rather than dropped. The column is generated from the same declaration as the rows, and the F# completeness rule fails for a kind with a row and no ruling.

**Render obligations — the checkable remainder (normative).** The `fallback` prose above is complete and normative, and a machine cannot check a paragraph. A host can render a kind, pass every byte-parity fixture in the corpus, and still have silently dropped an obligation that paragraph states: `<audio>` gaining an autoplay pathway the case declares no slot for, `autoplay` emitted without its `muted` pair, an accessible name emitted only where an author supplied one, an expansion anchor pointing at a destination the egress floor refused. None of those is a missing discriminator arm, so no codec test and no compiler reaches them.

Each kind entry therefore also carries an `obligations` array — the subset of its fallback contract stated as **checkable claims**, drawn from a **closed vocabulary** the artefact enumerates at the top level as `obligationVocabulary`:

```json
"obligationVocabulary": [
  { "id": "autoplay-muted-pairing", "meaning": "autoplay is emitted only together with muted; neither attribute ever appears without the other" }
],
"kinds": [
  { "kind": "Media",
    "obligations": [
      { "id": "autoplay-muted-pairing",
        "statement": "`autoplay` is emitted ONLY together with `muted`, and `muted` rides `autoplay` — the pairing is what the declaration means, not a default",
        "section": "WIRE_FORMAT.md 3.6.6" } ] }
]
```

- **`id`** is the vocabulary token, and the vocabulary is **closed**. An open free-form vocabulary would let a host accept a claim it has no checker for; a closed one means a host can enumerate what exists independently of the rows it happens to read, and report an id it does not implement.
- **`statement`** is the normative sentence *for that kind* — the same claim reads differently on a transport (an accessible name is mandatory on the wire) and on a decorative image (it is the empty string).
- **`section`** binds the claim to the section that states it. An obligation with no section is an assertion about a host's habits rather than about this specification, and is not admissible.

**A conformant host's render suite asserts every obligation declared for the kinds it renders, and REPORTS every one it does not — because not checked is not passed.** The reporting shape:

| Outcome | When | What the host must do |
|---|---|---|
| `asserted` | the host renders the kind and its suite checks the claim in emitted output | nothing; the claim is met |
| `unchecked` | the host renders the kind and has no checker for the claim | print the kind, the claim id, the section, **and a reason**; fail the gate unless the exemption is *declared* in the suite |
| `not rendered` | the host does not render the kind at all | print it; nothing is owed |

The enumeration a host iterates is **this artefact's**, never a list beside its checkers. That is the whole mechanism: an obligation added to one kind's row arrives in every adopting host as a claim with no checker and turns that host's gate red, rather than as a paragraph a future reader may or may not re-read. A host whose closed vocabulary does not carry a claim id the artefact names is **behind the artefact** and must report that too — it cannot have checked what it cannot name.

Obligations are **additive within a major version** and land under the §11 forward-coupling rule: declaring one is a change to this artefact and to every adopting host's suite in the same change-set. A kind whose `obligations` array is empty states no checkable claim; that is not a statement that its fallback prose is optional.

**Node-level TRAITS — the second subject population (`traits`, Phase 1696; normative).** Every obligation above is owed BY A KIND, and the shape says so: a host reads `kinds`, finds the row, asserts its claims. A **trait** is the other population. `style.direction` (§3.1) rides the node ENVELOPE, so a `Badge`, a `Markdown` and a `DataGrid` owe it alike and none of them owns it — and until this array existed there was no honest place to declare it. Repeating it on every kind row would state forty-odd separate claims where there is one; declaring it on the one kind a fixture happens to use would be a claim about that fixture. The consequence was concrete and lasted two phases: §3.1's five numbered render obligations were normative prose no gate could reach, and each of two consecutive passes deferred the declaration to the other because arming it is a five-host change-set.

`traits` is therefore a top-level array beside `kinds`, one entry per node-level member:

```json
"traits": [
  { "trait": "style.direction",
    "summary": "the declared base direction of ONE value's own run - …",
    "appliesTo": { "scope": "allKinds", "kinds": [] },
    "fixtures": ["nodes/style-direction-ltr-1.json", "nodes/style-direction-isolated-1.json"],
    "obligations": [
      { "id": "declared-direction-emitted", "rule": 1,
        "statement": "a node whose `style.direction` is `ltr` or `rtl` emits that direction on the element carrying the node's own run — as HTML `dir`, or the receiving surface's equivalent …",
        "section": "WIRE_FORMAT.md 3.1" }
    ],
    "contract": "Phase 1472; Phase 1653; Phase 1696; WIRE_FORMAT.md 3.1 + 13" }
]
```

- **`trait`** is the trait's identity, and it is **the wire path of the member it governs** (`style.direction`) rather than a name of its own. Two things follow, and both are the reason. A host's checker registry is keyed by one string — `<subject>/<claim id>` — and a dotted path can never collide with a `kind.$type`, which is a bare identifier; so the two subject populations coexist in one registry with no second field saying which is which. And a name beside the member would be a second thing to keep in step with it, which is the drift this whole artefact exists to remove.
- **`summary`** is what the member declares, in one sentence: the trait-level counterpart of a kind row's `source`.
- **`appliesTo`** names the kinds whose rendering owes the claims — `{ "scope": "allKinds", "kinds": [] }` for a member that rides the envelope, `{ "scope": "namedKinds", "kinds": [...] }` for one that does not. A tagged scope rather than a bare list, because "every kind" must not be spellable as an empty array: an empty list reads as *no* kinds, which is the opposite claim, and a trait riding nothing would be satisfiable by rendering nothing at all. A host that renders none of the named kinds reports `not rendered`, exactly as it does for a kind row it does not render.
- **`fixtures`** name corpus payloads that CARRY the trait, so a host asserts against documents already under byte-parity certification rather than minting its own.
- **`obligations`** is the same shape as a kind row's, plus **`rule`** — the ordinal of the numbered rule in the cited section. It is carried rather than left to be matched from the prose: §3.1 states five numbered obligations, a conformant host registers five checkers, and without the ordinal the correspondence between them is a reader's reconstruction rather than a fact in the artefact. A section that does not number its rules omits the member.
- **The claim ids come from the SAME closed `obligationVocabulary`** the kind rows draw from. This is the load-bearing choice. The vocabulary answers *which checkable claims exist*, and that question has nothing to do with which subject owes a claim; a second vocabulary would let a host enumerate one and miss the other, which is precisely the silent-acceptance failure the closed set replaces. So `not checked is not passed` reads identically for a trait claim and a kind claim, and a host's report needs no new outcome.

**What a conformant host does with it.** Exactly what it does with `kinds`: enumerate the artefact's obligations — both arrays — answer `asserted` / `unchecked` / `not rendered` for each, print everything it did not assert with its section and a reason, and fail the gate on any unasserted claim without a declared exemption. The enumeration is the artefact's, never a list beside the checkers, which is why a trait declared tomorrow arrives in every adopting host as a claim with no checker rather than as a paragraph somebody may re-read.

**Two of `style.direction`'s five claims are COMPARISONS, and that is what makes them checkable rather than a weakness.** Rule 4 says `auto` is the absence of a declaration; the honest test is that the two emissions are **byte-identical**, because the reference host emits `dir="auto"` for a bidi-isolated display leaf under its own heuristic (§3.1's host-adoption note) while a host with no such heuristic emits nothing — so "emits nothing" would be a claim that means different things per host, which is not a conformance claim at all. Rule 5 says nothing else is derived; the test is that a declared emission differs from the undeclared one by the direction and its isolation **alone**, a subtraction that no single-node assertion can express. A host is free to satisfy either by another route, but a checker that only asserts an emission has not checked these two.

Traits are **additive within a major version** and land under the §11 forward-coupling rule on exactly the terms obligations do: declaring one is a change to this artefact and to every adopting host's suite in the same change-set. The two are not separable — a declaration without the checkers reddens every host, and the checkers without the declaration guard nothing enumerable.

**Deriving a fidelity badge (the consumer recipe).** A surface that shows per-node fidelity - a legend, a certification report, a degradation exhibit - derives it and hard-codes nothing:

1. Read the node's wire discriminator, `kind.$type`. (A host with its own kind vocabulary adapts at that boundary first: the F# tier's `Kind.name` says `Grid` where the wire says `DataGrid`.)
2. Look the token up in `kinds`. A miss means an unknown kind arriving over the tolerance path (§15.3), which is reported as unknown, never as single-tier.
3. Emit three segments in order - `source`, `fallback`, `rich` - taking the detail text from the matching fields. The `rich` segment is *absent* exactly when `rich.class` is `none`, which is a positive statement ("the fallback is the whole render"), not missing information.
4. To say which tier the current target is *delivering*, intersect with what that target runs: a scripts-disabled render delivers `fallback`; a hydrated browser render delivers `rich` where one is declared. The `fixtures` array names the corpus payloads that pin the fallback, which is what a per-node "and here is the fixture that proves it" affordance links to.

Each language tier ships the same derivation over the same artefact, so the three segments a badge shows are identical whichever host produced the page.

### Render-text conformance family (`render-text.json`) — Phase 1663

The manifest's `renderText` pointer names [`wire-format-fixtures/render-text.json`](./render-text.json), the **executable** half of this section. The fidelity table above declares, in normative sentences, what a kind owes the reader; the obligation vocabulary makes some of those claims nameable. Neither says what a slot actually READS. So "N renderers agree on the text" was a claim no host could check, and a cross-host parity task was deferred, carrier-less, by five consecutive phases.

**The vector shape is `(fixture, pinned sources, expected text)`.** Each entry of `vectors` carries:

| field | meaning |
|---|---|
| `id` | the vector's stable identity, Ordinal-sorted so an addition lands as one clean insert |
| `fixture` | a corpus-relative path to an **existing, committed** node fixture (`nodes/now-grain.json`) |
| `nodeId` | the `id` of the node inside that fixture whose slot is read; the fixture root's own id is admissible |
| `slot` | `<kind>.<field>`, from the CLOSED `slotVocabulary` this artefact enumerates at the top level |
| `sources` | the PINNED host sources — see below |
| `expectedText` | the text every conformant host must produce for that slot under those sources |
| `description` | why the vector exists, in one sentence |

**The vectors name existing fixtures rather than minting payloads.** Those documents are already under byte-parity certification on every host, so the family adds a render claim over bytes that are already agreed, rather than a second set of documents to keep in step. A vector naming a fixture, a node id or a slot the corpus does not carry fails the generator rather than shipping as an unevaluable claim.

**The sources are PINNED, and that is the whole reason the family is checkable.** `sources` is the three-member shape a host's binding-source seam carries:

- **`now`** — the host instant, an **ISO-8601 UTC** string (`2026-08-02T06:59:24Z`). A `Binding.Now` slot (§4b) rendered against the machine's own clock has no expected text at all, so the instant is data in the vector. `""` means **this host furnishes no clock** — the identity default.
- **`locale`** — the ambient BCP-47 tag a `LocaleSource.Ambient` reads (§4b). `""` means the runtime default. Every seeded vector pins `""`, because every seeded vector is locale-independent.
- **`values`** — the identity-keyed host value map a `State` key / a `Query` or `Filter` name / a `Selection` nodeId resolves against (§4b). Empty in every seeded vector: each vector's sources are `Static` or `Now`. A future vector that needs a host value declares its identity key here and every host reads it by that key.

**`expectedText` is the FALLBACK-tier render** — tier 2 of the three above: the deterministic, non-`Intl` text a no-JS reader, a crawler, an email client or a non-browser host receives. It is not the `rich` tier and makes no claim about it.

**What an unresolvable instant renders: ABSENCE.** An empty `now`, or one whose leading `YYYY-MM-DD` will not parse, resolves the slot to the host's ordinary unresolved state, which a text slot renders as the empty string. That is deliberately loud and deliberately NOT a value: a relative time computed against an invented "now" is a confidently wrong answer, and the raw epoch source rendered where a reader expects a phrase is worse. It is also **not** an error in the §5 sense — the document is answerable, the host simply furnished no clock, which is the same fact as an unwritten `Query`.

**`excluded` is the legitimately-differing tier, enumerated.** A slot listed there is one the family deliberately does not pin, with the reason and a corpus site that carries the shape so a reader can inspect what is being declined rather than take it on trust. The seeded exclusions are `Format.Number`, `Format.Currency`, `Format.Percent` and `Format.Date`: their text comes out of a locale database — `Intl.NumberFormat` / `Intl.DateTimeFormat` on a browser host, `CultureInfo` on .NET, a hand-rolled fixed-point or ISO form on a stdlib-only host — and all three answers are correct for their target while none is canonical. A cross-host byte comparison over those slots would measure CLDR, not this contract.

`Format.Since` and `Format.RelativeTime` are deliberately **IN** the family, and the distinction is worth stating because it is the one a reader is most likely to get backwards. Their `(unit, count)` reduction is host-shared and canonical (the §4b threshold ladder, with the count truncating toward zero); only the final PHRASING step differs, and the fallback-tier phrasing is the deterministic English form. A host whose only relative-time path is `Intl.RelativeTimeFormat` therefore delivers a `rich`-tier divergence on those vectors and reports them as such — **not checked is not passed**, exactly as for a render obligation.

- **`$id`:** `https://fuaran.dev/wire-format/v1/render-text.json`, pinning the wire-format major version as `schema.json` and `render-fidelity.json` do.
- **Generated, and the generator PROVES it.** The vectors are authored in `fuaran-dotnet` (`src/Fuaran.UI.JsonDecode.Tests/RenderTextFixtures.fs`); the writer decodes each named fixture, resolves the named slot through the reference resolver under the pinned sources, and **refuses to write the file** when the produced text differs from the authored expectation. So the artefact cannot publish a claim the reference host does not meet — the discipline the §15 and §16 families' emitters already carry. The same `--emit-corpus` command that writes the fixtures co-emits it, and a vector-only change can publish it alone:

  ```
  cd fuaran-dotnet
  dotnet run --project src/Fuaran.UI.JsonDecode.Tests -- --emit-render-text ..\wire-format-fixtures
  ```

- **Conformance.** A conformant host's render suite reads THIS artefact's `vectors` — never a list beside its own checkers — and for each one decodes the named fixture, resolves the named slot under the pinned sources, and asserts byte-equality with `expectedText`. A slot outside its reader's vocabulary is REPORTED by name with the vector id, never skipped silently. A stale-artefact guard on the authoring side asserts byte-equality between the committed file and a fresh emission, so a fixture edit that moves a pinned slot fails for the author who made it.
- **Growth.** Vectors are additive within a major version and land under the §11 forward-coupling rule: a new vector, or a new entry in `slotVocabulary`, is a change to this artefact and to every adopting host's reader in the same change-set. The seeded set covers the locale-independent slots first — every `Binding.Now` grain, the `Format.Since` cases (auto-selected unit, declared unit, future, zero, no clock) and `Format.RelativeTime`.

### Enum wire-token table artefact (`enum-tokens.json`) — Phase 1691

The manifest's `enumTokens` pointer names [`wire-format-fixtures/enum-tokens.json`](./enum-tokens.json), the flat, per-case rendering of the closed bare-string enum vocabularies [§3.5](#35-bare-string-enums) enumerates.

**It exists because §3.5 states the WIRE side alone.** That list is exhaustive and normative about which strings are legal, and it is generated from [`idl.json`](idl.json), so it cannot fall behind the vocabulary. What it does not carry — what no list of tokens can carry — is which HOST CASE each token belongs to. For most of this vocabulary that is not a question: the token *is* the case name. For six enums it is not, and those six are where an emitter goes wrong:

| Enum | Cases → tokens |
|---|---|
| `CompareOp` | `Eq`→`"eq"`, `Neq`→`"neq"`, `Lt`→`"lt"`, `Lte`→`"lte"`, `Gt`→`"gt"`, `Gte`→`"gte"` |
| `LinkProtection` | `Email`→`"email"` |
| `LiveRegionKind` | `Polite`→`"polite"`, `Assertive`→`"assertive"`, `Off`→`"off"` |
| `SortDirection` | `Asc`→`"asc"`, `Desc`→`"desc"` |
| `TextDirection` | `Auto`→`"auto"`, `Ltr`→`"ltr"`, `Rtl`→`"rtl"` |
| `TextFormat` | `Email`→`"email"`, `Url`→`"url"`, `Tel`→`"tel"` |

**The failure this addresses is silent in the direction that still builds.** An emitter that derives the token from the case name compiles, passes its own type checks, and writes `"Polite"` where every conformant host expects `"polite"`. It was found in a reference-host projection leg by deliberately reverting one enum's mapping and re-running the corpus — not by any gate — which is precisely the shape of defect a published artefact is for.

- **Shape.** `version` (the *encoding* version, bumped when this artefact's shape changes, never when the vocabulary does), `source` (the artefact it is derived from), `description`, then `enums`: an array of `{ name, mapped, cases: [ { case, token } ] }`. `mapped` is `true` exactly when the enum declares a non-identity mapping, so a consumer never has to compare strings to learn what it is holding. **Ordering is a contract, so the artefact is diffable:** mapped entries come first, each group Ordinal by name, and within an entry the cases are in declaration order — the same order [`idl.json`](idl.json) preserves and the same order a generated encoder's branches follow.
- **A seventh non-identity mapping is a DECLARATION, not a discovery.** Every enum appears here, including the forty whose mapping is the identity, so an enum that acquires one changes this file visibly rather than changing an emitter's behaviour invisibly.
- **Generated, not hand-authored.** Derived from [`idl.json`](idl.json) and co-emitted by the same `--emit-corpus` command that writes the fixtures, `schema.json` and the copy it is derived from — so the artefact the manifest names is written by the command that writes everything else the manifest names.
- **Conformance.** The reference host's suite drives, per case, its generated encoder and decoder, its hand-written policy decoders, the `enum` arrays of `schema.json`, and its render-fidelity token mirror against this table; for a mapped enum it also asserts each decoder REFUSES the host case name, because a decoder that accepts both spellings is what lets a derived-token emitter pass a round trip while writing bytes no other host reads. A host adopting the artefact reads `enums` and checks its own codec the same way; a host that does not may instead show that its existing round-trip vectors already exercise every token, which is the same claim by a longer route.
- **Relationship to §3.5 and to `idl.json`.** All three are projections of one declaration and none supersedes another: §3.5 is the normative prose statement of the closed sets, `idl.json` is the full structural model, and this is the pairing an emitter needs without reading either. Where they disagree, the corpus fixtures are the arbiter, as everywhere else in this document.

### Style-observer conformance family (`style-observer/`) — Phase 1752

The manifest's `style-observer` fixture rows name the vectors under [`style-observer/`](./style-observer/), the executable half of the resolved-style observability contract. It is a family of files rather than a single artefact — the render-text precedent one directory down — because its three tiers ask three different questions and each needs its own evidence.

**What it pins, and what it is not.** The observer reports what a rendered tree actually LOOKS like: the composited foreground, the opaque surface behind it after the ancestor walk, the WCAG contrast between them, and a small closed vocabulary of legibility interpretations derived from those. Those interpretations are carried to an AI consumer as JSON, and that JSON is a wire the same way a node tree is: two hosts that disagree about its bytes disagree about what the model reads. This family is not, however, a claim about RENDERING — nothing here says what a host must paint. It says what a host must REPORT, given resolved colours it was handed.

**Why it exists.** Before it, the byte-identical `StyleFlag` / `StyleObservation` encode was a cross-host law only in the sense that four hosts had each written the same literals into their own test files: the Python cases were ported into Rust by hand and the Go tier was measured by eye. Four suites that agree are not an oracle. A fifth host has nothing to certify against but the other four's tests; a change to any one of them is caught only if somebody remembers to change the rest; and a regression introduced in all four at once — by the port that created them — is invisible from every one of them.

- **Shape.** One JSON document per case, carrying `id`, `description`, a `tier`, and the evidence and expectations that tier needs. Every expectation is a STRING holding the exact bytes the encoder must produce, never a re-parsed object: the claim is about bytes, so comparing anything else would let two hosts agree while writing different documents.

  | `tier` | Evidence | Expectations |
  |---|---|---|
  | `observation` | `options` (the three thresholds), `nodeId`, `input` (`foreground`, `backgroundLayers` element-first, `fontFamily`, `emittedTone`) | `expectedFlags` — the encoded manifest-free flag list, in derivation order; `expectedObservation` — the whole encoded snapshot |
  | `per-node-manifest` | `manifest` (see below), `observation` (a snapshot's fields, flags excluded) | `expectedManifestFlags` — the encoded manifest-aware per-node flag list |
  | `usage-budget` | `manifest`, `nodeAreas` (each an `observation` paired with its rendered `area` in px²) | `expectedBudgetFlags` — the encoded tree-level budget flag list |
  | `manifest-validation` | `manifest` | `expectedManifestDefects` — the encoded validation defects, in order (Phase 2133, below) |

- **The manifest is a STRING, deliberately.** A manifest-aware vector needs a theme manifest, and every host reaches one through its own `decode(json)`. Carrying it as a nested JSON object would oblige each host to re-serialise before decoding, and re-serialisation is exactly where hosts differ — key order, number rendering, escape choices. Fed verbatim to each decoder, the field also pins that the manifest wire form is decodable by all of them, which no other vector in this corpus asserts.
- **Generated, and the generator PROVES it.** The cases are authored in `fuaran-dotnet` (`src/Fuaran.UI.StyleObserver.Tests/StyleObserverCorpus.fs`), beside the reference implementation of the derivation. Each case declares the flag KINDS it exists to exhibit, and the writer refuses — before a single file is touched — when the reference derivation disagrees, so the family cannot publish a regression as an expectation. The bytes are the implementation's; the claim is the case author's. The first run of that gate earned its keep immediately: it refuted an authored case that four hosts' own suites had left unasserted.

  ```
  cd fuaran-dotnet
  dotnet run --project src/Fuaran.UI.StyleObserver.Tests -- --emit-style-observer ..\wire-format-fixtures
  ```

  It is deliberately NOT part of the wholesale corpus emit, and `style-observer/` is deliberately not a directory that emitter owns — the `teleport/` and `laws/` arrangement — so a regeneration can neither rewrite nor delete the family. Its manifest rows carry a `kind` the wholesale emitter does not author, which is what carries them across a regeneration.
- **Conformance.** A conformant host reads the rows from `manifest.json`, loads each named document, reconstructs the evidence its tier names, runs its OWN derivation, and asserts byte-equality against the expectations. A tier or a flag kind outside its vocabulary is REPORTED by name with the vector id, never skipped silently: not checked is not passed. A host's own inline literals are kept only as go-red partners — a checker that cannot fail certifies nothing, and a byte comparison falls silently into that state whenever the corpus is absent, the enumeration is empty, or the list was skipped.
- **Growth.** Vectors are additive and land under the [§11](#11-forward-coupling-rule-load-bearing) forward-coupling rule: a flag case added to the vocabulary, a field added to the snapshot, or a change to any encoded rendering moves the derivation, this family, and every adopting host's checker in the same change-set.

#### The theme-manifest byte law and its validation pass — Phase 2133

The theme manifest the `manifest` member carries is decoded **tolerantly and totally** on every host: an absent member decodes to its default, because the canonical manifest every host writes OMITS a member at its default — keys Ordinal-sorted (rule 2), no whitespace, numbers under rule 5, and an empty `$type`, `meta` name or version, an anonymous role binding (`{"named":""}`), a zero number, a weight of `1`, and an empty `meta`, `roles` or `invariants` block all left out. `tokens` is never omitted: a top-level `tokens` key is what selects the manifest wrapper over a bare DTCG tree. So `{"kind":"ContrastFloor","role":"x"}` IS the canonical encoding of a floor of `0`, and a decoder that refused it would refuse every host's output.

A manifest string is read under §21.1's syntactic limits — JSON depth, string length, array length, object members and document bytes (the node bounds do not apply: a manifest has no nodes) — and one past any of them is refused as `LIMIT_EXCEEDED` on the same terms §21.2 sets for a document, on every host (Phase 2653).

A floor of `0` passes every contrast pair, though, and so does an explicit `0.5`; an empty or unbound role floors nothing; a budget on an undeclared token can never be measured; and an invariant kind a host does not know would, if dropped, leave a newer constraint unenforced in silence. Each of those fails OPEN, and none is a syntax error. They are caught by a **validation pass run after decode**, on every host that consumes manifests, with this one code table:

| Code | Raised when | `subject` |
|---|---|---|
| `CONTRAST_FLOOR_OUT_OF_RANGE` | A `ContrastFloor`'s `minRatio` lies outside [1, 21], the range WCAG's contrast formula produces (an omitted `minRatio` is `0`). | the role |
| `CONTRAST_FLOOR_ROLE_EMPTY` | A `ContrastFloor`'s `role` is empty (or omitted). | `""` |
| `CONTRAST_FLOOR_ROLE_UNBOUND` | No role binding binds the floor's non-empty `role` — a tone binding binds its tone's wire name, a named binding its name. | the role |
| `USAGE_BUDGET_TOKEN_UNDECLARED` | A `UsageBudget`'s `token` names no token the manifest declares. | the token |
| `INVARIANT_KIND_UNKNOWN` | The invariant's `kind` is outside the host's vocabulary. The decoder KEEPS such an invariant — its kind, its members and its weight round-trip through decode and encode — and this code reports it as enforced by nothing. | the kind |

A defect encodes as `{"code":…,"index":…,"subject":…}`, keys in that (Ordinal) order, where `index` is the invariant's position in the decoded invariant list. Defects are listed invariant by invariant, in list order, and within one invariant in the table's order; a floor that is both out of range and unbound reports both. `UsageBudget`'s `targetPct` / `tolerancePct` and `MotionVoice`'s `maxDurationMs` have no rule: each defaults to `0`, and "never use this token" and "no motion" are strict, not vacuous. The pass never refuses and never repairs; a host decides what a defect costs it. `INVARIANT_KIND_UNKNOWN` is relative to a host's vocabulary, so the vectors use a kind no host knows. The manifest schema (`theme-manifest.schema.json`, beside the reference host's manifest package) keeps `kind` an enum for AUTHORING, documents `minRatio`'s range, and marks every defaulted member optional with its `default`.

---

## 14. Markdown rendering (render-only; not a wire concern)

`DisplayKind.Markdown` carries its content as a raw `TextSource` on the wire – markdown is **never**
parsed into the wire format, so adding/removing a markdown feature is **not** a wire-format change and
does not touch the corpus in this directory. How that text is *rendered* to HTML is a separate,
render-only contract: **one deterministic GFM → HTML renderer** (`Fuaran.UI.Renderer.Markdown.toHtml`
in `Renderer.Core`), shared by the F# client + server renderers and re-implemented byte-identically
by the TS and Python hosts. It has its own conformance corpus at
[`wire-format-fixtures/markdown/corpus.json`](./markdown/corpus.json) and its
own cross-host gate, mirroring §11.1. The supported GFM subset, the IN/OUT/DEFERRED buckets, and the
Phase 292 behaviour change (npm `marked` + Markdig removed) are documented in
[`MARKDOWN.md`](../fuaran-dotnet/docs/MARKDOWN.md).

### 14.1 Destination policy for markdown link + image destinations (normative for rendering hosts)

§19's scheme floor answers *is this URL safe to have*. It does not answer *is this destination one
the composition declared*, and only the second question closes exfiltration:
`https://collector.example/?s=…` passes every rule in §19 — allowlisted scheme, well-formed host, no
script anywhere in it — and in an `![](…)` the browser contacts it **with no user act at all**,
because rendering *is* the request.

A **rendering host** that renders a markdown body from a **decoded** tree MUST therefore offer a
render entry point that takes a *destination policy* and consults it for every link and image
destination the body names. The policy itself is **host-constructed and never carried on the wire** —
a policy an emission can supply is a policy a hostile emission can widen, so this section describes
what a host must be able to *express*, not a document it must be able to *parse*.

**The two egress classes this section uses.** A **hyperlink** is an `href` the reader must act on: an
inline or reference link, a `<scheme:…>` or bare-URL autolink, an email autolink. **Media** is a
`src` the browser fetches unprompted: an inline or reference image. They are scoped separately
because only one of them is contacted by rendering alone.

**What a policy must be able to say.** Whether same-origin destinations are permitted (a relative
path, a fragment, an empty URL); whether hostless schemes are permitted (`mailto:`, `tel:` — an
egress channel with no host a rule could name, so it can only be permitted wholesale); whether every
origin is permitted; and otherwise a positive list of rules, each naming a **host** — never a scheme,
never a path — as either an exact host or a **suffix matched at a label boundary** (`docs.example`
matches `eu.docs.example`, and never `notdocs.example`), scoped to a set of classes.

**What a refusal renders as.** Not a silent neuter — "nothing happened" and "this was refused" are
different facts and only one of them is debuggable. The destination becomes the inert literal

```
about:blank#fuaran-egress-refused
```

and the element carries `data-fuaran-egress-refused="<class>:<what>"`, where `<class>` is
`hyperlink` or `media` and `<what>` is the normalised host, or the scheme for a hostless refusal
(`hyperlink:mailto`). **The marker carries the class and the host, never the path or the query**: the
query string of a refused exfiltration attempt is the payload itself, so a refusal record that quoted
it would become the disclosure it exists to prevent. The attribute is emitted **last** on the
element, after every attribute that was already there.

**The scheme floor's own answer is unchanged.** A URL §19 rejects still renders the bare
`about:blank` it rendered before this section existed, with **no** marker. The floor's refusal is a
different fact from a policy refusal, it is pinned by the `sanitization/` corpus in this directory,
and re-spelling it here would churn that corpus inside a change about egress — which is exactly where
a genuine divergence hides.

**Conformance.** A fixture in [`markdown/corpus.json`](./markdown/corpus.json) MAY carry a `policy`
naming the policy the render is performed under. A host maps the name to a policy **it constructs**:

| `policy` | The policy the host constructs |
|---|---|
| absent, or `"permissive"` | every origin permitted, same-origin permitted, hostless schemes permitted |
| `"denyNonLocal"` | no rules; same-origin permitted; hostless schemes refused; no origin permitted |
| `"declaredExample"` | `denyNonLocal`, plus exact host `cdn.example` scoped to **media**, plus host suffix `docs.example` scoped to **hyperlink** |

`permissive` is the pure `source → html` function this corpus has pinned since Phase 292 and its
fixtures are unchanged to the byte, so a host adopting this section changes no existing expectation.
`declaredExample` is what makes the gate falsifiable in both directions: a host that refused every
non-local destination unconditionally would fail its allowed fixtures, and one that ignored the
policy would fail the `denyNonLocal` ones.

**Forward coupling.** A change to the refusal shape, the class assignment of a destination, or the
named policies updates the renderer in **every** conformant host and the corpus in the same
change-set, per §11.

---

## 15. Wire versioning + forward/backward compatibility (Phase 319)

§11 keeps every host in **lockstep** – one coordinated change across encoder + decoder + schema + corpus + every host. That is the right discipline while the hosts ship together, but it cannot run a published standard with N independently-generated hosts: an *older* consumer will eventually meet a *newer* artifact, and §3.2's `WRONG_NODE_KIND` / §6's `UNKNOWN_DU_CASE` hard-reject it – a crash, not a graceful degrade. This section adds the missing contract: a versioned wire that lets a behind consumer **detect → preserve → degrade**, while the authoring/generation surface stays **closed and exhaustive** – no host can ever *emit* an unknown kind. Tolerance lives **only** on the decode boundary of a consumer that is behind.

The mechanism is host-neutral substrate in [`Fuaran.Core.Wire`](../../Fuaran-Core/src/Fuaran.Core.Wire/Wire.fs) (`Versioning` module, FSharp.Core-only + Fable-clean); each language host (F#, TS, Python) adopts the same envelope + tolerance rules, certified against the corpus.

### 15.1 Profile id + the versioned envelope

A **profile id** names a capability set: `<name>@<major>.<minor>` – e.g. `core@1.0`. `name` is the capability namespace; **`major` is the `/vN/` incompatibility boundary** (it pins the `$id` path of §13 – a removal/rename mints a new major); **`minor` is the additive capability counter** – it counts the TAGS a consumer might meet and be unable to map, not every additive edit, and §15.4 enumerates exactly what moves it (an optional field does not). The current wire is **`core@1.0`**.

An artifact may be wrapped in a **versioned envelope** that carries the producer's authored profile alongside the payload tree/op:

```json
{ "$payload": <Node | TreeOp>, "$profile": "core@1.0" }
```

`$payload` / `$profile` are `$`-prefixed so they sort before any lower-case data key under the §2 rule-2 canonical order (and are reserved per §2.1). The bare (un-enveloped) form is unchanged and is read as the implicit base profile `core@1.0`, so **every existing v1 fixture is byte-unchanged** – the envelope is opt-in carriage, not a reshape of the artifact. A producer MAY instead declare the profile an artifact requires inline via an optional `"$requiredProfile":"<profile>"` key on the artifact object (the "artifact declares what it needs" shape); a behind consumer reads it to name the gap in a degraded placeholder.

> **Decision – `$requiredProfile` reservation (Phase 404).** Phase 319 first shipped this inline key un-prefixed as `requiredProfile`. It is a **spec-minted** key that sits directly on the artifact object alongside a host's lower-case data keys, so it belongs under the §2.1 reservation exactly as `$profile` / `$payload` do: `$`-prefixing marks it spec-reserved and guarantees it sorts *before* the data keys instead of interleaving among them (`requiredProfile` sorts wherever `r…` falls). The three versioning keys are therefore uniformly `$`-reserved. This is a wire-visible rename, taken now (pre-1.0, pre-flip, no external consumers) so it lands **before** the `envelope-*` fixtures freeze. **The wire migration – `Fuaran.Core.Wire.Versioning`'s `Unknown` carrier key, the TypeScript host (`@fuaran-ui/ops` `versioning.ts`), and the `envelope-*` corpus fixtures + manifest – lands with Phase 403's fixture regeneration** (the workstream that owns the shared `wire-format-fixtures/` corpus + cross-host envelope certification). Until that lands, the shipped hosts still emit the un-prefixed `requiredProfile`; this spec states the reserved target so 403 freezes the `$`-prefixed shape.

### 15.2 Capability negotiation

A consumer compares its own supported profile against the authored profile:

| Outcome | When | Consumer behaviour |
|---|---|---|
| **Current** | same `name`+`major`, authored `minor` ≤ consumer `minor` | decode fully |
| **Behind** | same `name`+`major`, authored `minor` > consumer `minor` | may meet unknown kinds – **tolerate** (§15.3): preserve + degrade, never crash |
| **Foreign** | different `name`, or different `major` | an incompatible `/vN/` boundary – **hard-refuse**, never silently mis-decode |

Minor-ahead is always tolerable (additive-only by the §15.4 policy); a major or namespace difference is never tolerable (it may have *removed* or *renamed* a kind this consumer relies on).

**A `$profile` that does not parse is `Foreign` (Phase 1938).** A string that is not `<name>@<major>.<minor>` — `"not-a-profile"`, `"core@1"`, `"core@01.0"` — names no capability set a consumer could be compatible with, so negotiation answers `Foreign` and the envelope is refused exactly as a foreign one is: **`FOREIGN_PROFILE` at `$.$profile`**. There is no separate malformed-profile code. The two cases are one fact to a consumer (it cannot read the payload under any profile it holds) and one repair to an author (name a profile this consumer speaks), and a second code would split a refusal into two spellings with nothing to choose between them. A `$profile` that is ABSENT is `MISSING_FIELD`, and one that is not a string `WRONG_TYPE`, both at `$.$profile`: those are shape faults of the envelope rather than a profile the consumer declines.

### 15.3 Transport-only `Unknown` + must-ignore-but-preserve

When a `Behind` consumer's decoder meets a discriminator it does not recognise, it does **not** raise `WRONG_NODE_KIND` / `UNKNOWN_DU_CASE`. It produces a **transport-only** `Unknown { kind, payload, requiredProfile }`:

- **Transport-only** means it is reachable on the **decode** path and **nowhere on encode** – there is no authoring constructor and no encoder entry point that takes one. The closed/exhaustive authoring surface (the AI-reliability moat) is intact: a producer still cannot emit an unknown kind; only a behind *reader* ever materialises one. This is enforced by construction in `Fuaran.Core.Wire.Versioning` (`decodeTolerant` is the sole producer of `Unknown`; `reencode` of a `Known` value can never yield one).
- **`payload`** is the **verbatim parsed object**. Re-encoding it with the canonical renderer (§2) reproduces the producer's bytes exactly – **must-ignore-but-preserve**: an old client that doesn't understand a kind round-trips its bytes intact, so it **cannot destroy data a newer producer authored**. This is load-bearing for op-stream / collaboration, and the hash chain (§4 consequence) makes the preservation verifiable – a preserved-but-unrendered subtree hashes identically through an old client.
- **`$requiredProfile`** (the reserved key of §15.1 – when the artifact declared one) lets the consumer render a labelled placeholder ("needs `core@1.4`") rather than a blank.

- **`fallback`** (Phase 1812, §3.1) — when the producer authored one, the behind consumer **lifts** it out of the preserved payload (the `fallback` key of the verbatim object, decoded through its ordinary policy-gated node decoder) and renders it **in place of** the labelled placeholder. The lift reads the payload and never edits it, so the preservation bullet above holds exactly as before — the re-encoded bytes carry the fallback. `envelope/envelope-unknown-fallback.json` is the vector: an unknown kind, a `requiredProfile`, and an authored fallback, preserved verbatim.

**Members as well as kinds (Phase 2880, §15.8).** Must-ignore-but-preserve is not only the unknown kind's rule. A
member an object's shape does not declare is ignored on decode and kept on re-encode, at every position, so a
behind consumer cannot destroy a member a newer producer authored either. §15.8 states the rule, its scope and its
gates.

A behind consumer thus has three honest responses to an unknown kind: **detect** it (negotiate → `Behind`, decode → `Unknown`), **preserve** it (re-encode the verbatim payload), or **degrade** it (render the author-declared `fallback` where one was authored, else a labelled placeholder). Crashing is no longer one of them. A genuinely malformed object – no discriminator at all – still fails the decode (the tolerance is for *unknown* kinds, not *invalid* ones).

### 15.4 Evolution policy – what moves the profile, and what does not

| Change class | Version step | Old-consumer effect |
|---|---|---|
| **Additive – a new TAG** in a closed discriminated vocabulary: a `NodeKind`, a `TreeOp`, a `Spec` / `Binding` / `Action` union case, or an enum case in a slot an existing decoder already reads | **minor** (`core@1.N` → `core@1.(N+1)`) | `Behind` → must-ignore-but-preserve (§15.3) absorbs it, but only because the profile TOLD the consumer to tolerate; without the step it meets the tag as `Current` and hard-rejects |
| **Additive – a new OPTIONAL FIELD** on an existing kind / op / case / record | **no step** – exempt | `Behind` never arises. §2 rule 2 ignores an unknown key on decode, and §15.8 keeps it on re-encode, so the consumer never consults the profile at all and does not change the document it passes on |
| **Additive – a member LOOSENED or WIDENED**: a required field becoming optional, or an `int` slot widened to `float` (Phase 2509, measured by fuaran-core Phase 587) | **minor** (`core@1.N` → `core@1.(N+1)`) | Every old document still decodes, so the change is additive. A `Behind` consumer still requires the member or reads an integer, so it refuses a NEW document that omits the member or carries `2.5`, and §2 rule 2 does not help it. The profile has to name the gap, as for a new tag |
| **A new REQUIRED field** on an existing owner, or an optional field becoming required | **major** (`core@1.x` → `core@2.0`, new `/vN/` + `$id`) | Every document written before the change lacks the member, and a decoder refuses a document missing a required member, so a document that was valid is not: the removal row's class. Graded a wire break since fuaran-core Phase 304 (`Fuaran.Core` 0.34.0); until then this row read **no step** and named only the emitters. Old EMITTERS also produce invalid documents and need the coordinated change. For a field of a kind a declared emitter revision writes, §15.6 says it: the field is not made required on the wire |
| **A narrowing of the CANONICAL form** where the accepted set is unchanged – an omit-at-default arriving on a field that was optional-by-convention | **no step** | Every document that was valid stays valid and decodes to the same value; what changes is which of two spellings a conformant host EMITS. Certified by the `lenient-accept` family, which is where a normalisation belongs |
| **Removal / rename** – a kind/case/field present before and absent after | **major** (`core@1.x` → `core@2.0`, new `/vN/` + `$id`) | `Foreign` → hard-refuse; a migration shim rewrites old→new. A tag or field a declared emitter revision writes keeps a §16 alias for §15.6's period |

**The optional-field exemption is the PRECEDENT made into the rule (Phase 1670).** Until then this table's first row said an optional field bumped the minor, and nothing had ever bumped it: `pageStateKey` (Phase 862), `editStateKey` (Phase 863) and Phase 934 each added one and each declined the step, deliberately and with the reason recorded, while the profile stood at `core@1.0` throughout. Two readings were available – that the practice was drifting, or that the policy over-specified – and the second is correct on the mechanism: §2 rule 2 already tolerates an unknown key, so a behind consumer absorbs a new optional field with no negotiation, no degradation and nothing to name. A minor step there communicates nothing a consumer can act on, and spending the counter on changes it cannot describe is what makes the counter useless for the changes it can. A rule nobody follows is worse than no rule: it makes a reviewer who enforces it look wrong, and it makes the three declined bumps read as oversights rather than as the correct call they were. **The exemption rests on a fact since Phase 2880 (§15.8).** Until the ruling of 2026-11-28 the row's "keeps its bytes" was a claim four hosts falsified at most positions, because they dropped an undeclared member on re-encode; each host that covers the `kept-member` family now keeps it, so a behind consumer's re-encode leaves the new member in place.

The classification is **derivable, not hand-disciplined**, and since Phase 1670 it is also DERIVED: an IDL diff (the canonical-source inversion, Phase 316) over two `idl.json` revisions classifies each change – no removed tags ⇒ additive; any removed tag ⇒ breaking (a *rename* surfaces as a removal + an add, correctly breaking) – and the table above is applied to that classification to produce the step. Since Phase 2626 the reference host does not apply the table itself: it reads the step off the substrate's classifier under this format's decode rule, `Fuaran.Core.Idl.Diff.bumpProfileUnder Versioning.DecodeRule.IgnoresUnknownMembers` (fuaran-core Phase 587), which is the table above stated as code: an added optional member and the rows no document carries are absorbed, and every other additive row moves the minor. Where a decided wire break sits beside an undecided row the substrate answers **undecided** rather than major, and the report prints the substrate's own advice (major) beside it. `Fuaran.Core.Wire.Versioning.classify` / `bump` are the host-neutral primitives, `Fuaran.Core.Idl.Diff` is the artifact-level differ, and the IDL generator is what emits the per-host migration shims for a major step.

The reference host wires this to the one command a deliberate vocabulary change goes through – its regeneration check (`fuaran-dotnet`, `src/Fuaran.UI.Idl/WireProfile.fs`, reported from `src/Fuaran.UI.Idl.Tests`) – so a change that moves `idl.json` prints its own class before it is committed, and the rows above are exercised by tests that perturb the real vocabulary rather than a reference one. **Advisory, never authoritative**: it prints and does not gate, because a classifier that auto-applied would make the hand-declared classification unfalsifiable, and the whole value of deriving it independently is that the derived and the declared answers can disagree out loud. Another host adopting this section reproduces the table, not that implementation.

This makes "is this change breaking?" a computed property of the IDL delta, not a reviewer's judgement call – the same posture as the §11 forward-coupling gate, extended across version boundaries.

**The temporal-vocabulary rename (Phase 1811) — the operator ruling on the vehicle, recorded before
any renamed byte (2026-09-23, operator ruling, driver session).** Phase 1811 renames four `$type`
discriminators and two type names so the temporal family says what it already does: the form-field
kinds `Date` → `DateTime` and `DateRange` → `DateTimeRange`, the formatters `Format.Date` →
`Format.DateTime` and `CellFormat.Date` → `CellFormat.DateTime`, the enum `DateVariant` →
`DateTimeVariant` (cases unchanged) and the pair record `DateRangePair` → `DateTimeRangePair`;
`DateStyle` does not move. The removal/rename row above names a **major** as the step, and the phase's
first task was to rule on the vehicle: **(a)** a profile major (`core@2.0`, a new `/vN/` + `$id`,
`Foreign` refusal for every old consumer, a generated shim per host) or **(b)** a coordinated
clean-break revision on the 0.2.0 precedent (§1.1). **Ruled (b).** The ground: no *released*
consumer reads the old names — the reference host's `0.86.0` slot is an untagged draft, pinned by no
public-path consumer and already minted BREAKING by Phase 1810, so 1811 rides it (the reference
host's `docs/DECISIONS.md` D8 carries the full record). Spending the profile's major counter on a
pre-1.0 rename that no shipped reader has to negotiate would make the counter say something no
consumer can act on — the optional-field exemption's reasoning, applied one row down. Every host in
the §11.0 roster moves in ONE change-set, the corpus is regenerated on the new bytes in that
change-set, and the old `$type`s survive **only as §16 lenient-ingest aliases**, never emitted — a
departure from the pure 0.2.0 form that §16 records on the same footing as the 0.28.0 column-member
aliases. **The consequence this vehicle carries, stated per §15.3:** a **behind** reader meets
`DateTime` / `DateTimeRange` (and `Format` / `CellFormat` `DateTime`) as a discriminator it does not
recognise, materialises a transport-only `Unknown`, preserves the bytes verbatim and renders the
placeholder or the author-declared `fallback` — it does not refuse, and it cannot destroy what the
newer producer authored. That is the price of (b) instead of (a)'s `Foreign` refusal, and it is paid
knowingly.

### 15.5 Cross-host coordination

This contract is part of the wire format, so it is a **cross-host change** like any §11 addition: each host implements the same envelope shape (§15.1), the same negotiation table (§15.2), and the same transport-only-`Unknown` + preserve rule (§15.3) – the envelope and tolerance are conformance-corpus-certified, not host-private. The substrate primitives live once in `Fuaran.Core.Wire.Versioning` (the F# reference); a host in another language re-implements them against this section + the corpus, exactly as it does the rest of the codec.

The contract is executable in the shared [`wire-format-fixtures/`](./) corpus as the **`envelope-round-trip` / `envelope-reject`** fixture families (regenerated by the §12 `--emit-corpus` run). A conformant host reads the `$profile` / `$payload` envelope, negotiates the authored profile against its own `core@1.0`, and either re-renders byte-identical (Current/Behind – unknown kinds preserved verbatim) or refuses a `Foreign` profile with the `FOREIGN_PROFILE` code; the emitter proves the law at generation time. Certification status:

- **F#** (`Fuaran.UI` + `Fuaran.Core.Wire.Versioning`) – certified against the corpus families, in addition to the value-level `VersioningTests` in the `Fuaran.Core` codec suite.
- **TypeScript** (`@fuaran-ui/ops`) – certified against the same families via the `@fuaran-ui/conformance` kit (the `envelope-round-trip` / `envelope-reject` legs).
- **Python** – adopts the same envelope + tolerance rules and certifies against these fixtures through its own conformance phase; the corpus families are the shared authority the moment it does.

> **Declared entry point (§20.1).** Neither reference host exposes profile negotiation on its
> ordinary decode surface: `decodeNode` / `decodeOp` are structural readers, and negotiation lives in
> each host's own conformance harness as a bridge over the versioning substrate. The `envelope-*`
> families' `decoder` field says `node` for want of a better name, and a tool that takes it literally
> hands a `$profile`-carrying document to the structural decoder — which refuses it for its SHAPE
> (`MISSING_FIELD` at `$.id`), a plausible answer to a different question. The cross-host comparison
> therefore reports this family as a NAMED SKIP on both hosts rather than manufacturing a
> disagreement out of a gap. Recorded here per §20.1 rather than left for the next tool to
> rediscover; a host that DOES expose negotiation publicly should say so, and the family stops being
> a skip for it.

### 15.6 The producer-support commitment (normative, Phase 2451)

§15.2 to §15.5 are written for a behind consumer meeting an ahead producer. A constrained emitter
(§11.4) is the opposite case: a producer that writes one revision of one profile for its whole service
life and meets consumers that keep moving. §15.4 leaves that producer with two weak answers: a new
required field makes its documents invalid, and a major step makes them `Foreign`. This section is the
commitment such a producer can rely on. It binds every codec host in the §11.0 roster, for every
revision of every lineage `manifest.json` declares.

1. **No field of a declared kind is made required, and no tag or field a declared revision writes is
   renamed or removed, without a shim.** A field a revision's documents may omit keeps decoding when
   omitted: its absence still decodes to a default (§16's restore-on-absence), whatever a later
   authoring surface requires. A rename or removal of a declared `kinds` / `formFieldKinds` / `ops` tag,
   of a field of a declared kind, or of a value such a field carries lands only with a shim that maps
   the revision's spelling onto the new one.
2. **The shim is a §16 lenient-ingest alias.** It is decode-only and never emitted: a host accepts the
   old spelling and re-encodes the new one, so the shim never becomes a second dialect. It lands in the
   change-set that renames, with a `lenient-accept` vector added to the revision's `vectors` that pins
   the old spelling to the new canonical bytes. Producer support is the alias's admission ground, beside
   §16's own (evidence that models write the form) and the ruled pre-rename spellings already listed
   there.
3. **The period is the life of the wire major the revision names.** A revision whose `wire` is
   `core@1.0` is accepted by every codec host for as long as that host reads `core@1`, through every
   minor step. A major step does not end the obligation silently either: its change-set carries each
   shim forward or advances, for each host that drops one, that host's `oldestAccepted` entry past the
   revisions the shim served, in the same change-set and with the reason in that host's decision record.
4. **The record is `oldestAccepted`.** Per lineage, per codec host, the oldest revision that host still
   accepts. A host's emitter-acceptance leg (§11.4) reads every revision from its entry onward, so an
   entry naming a revision the host no longer accepts turns that host's leg red. The record is a claim
   with a falsifier, and the one a device maker reads.

**What it does not promise.** It promises that a host reads the revision's documents and frames, not
that a host renders them any particular way, and nothing to a producer outside a declared lineage. A
kind the language adds later is not admitted to a revision: a later revision names it.

**The first instance.** The `panel@1.0` revision (§11.4) writes the form-field `Date`, which Phase 1811
renamed to `DateTime`. That rename's alias (§16, the temporal table) is the shim, and the
`lenient/lenient-2451-*` vectors pin it as one. Every codec host already carried that alias for the
Phase 1811 ruling, so `oldestAccepted` names `panel@1.0` for all five.

### 15.7 The announced breaking cut (Phase 2303)

The reference host's release `0.105.0` (the `Fuaran.UI` version line) is the one announced breaking release of the
pre-1.0 line. It was named for the cut on 2026-11-21. The riders that a wire reader can see are below, each with
its §15.4 class. A rider that has landed records its own change in the section it amends. This entry records only the
set and the version.

| Rider | Wire change | §15.4 class |
|---|---|---|
| Phase 2107 | `Action` gains `Choose` and `Require` (§3.6.34, §30.1) | Additive: a new tag |
| Phase 2413 | `Select.multiple` is omitted at its default `false`. An explicit `false` is a lenient accept. | A narrowing of the canonical form: no step |
| Phase 2811 (Phase 2345's label half) | `SelectOption.label` and `MapMarker.label` are `TextSource` in the IDL, as §5's ruling already states | Additive: a member widened |

Phase 2345 itself shipped ahead of the cut: the §5 ruling paragraph and the §3.6 coercion row. Its open half is Phase
2811. No other rider moves a wire byte. The remaining riders change the reference host's F# and C# surface only, and
the host's `STABILITY.md` records them.

**Moved out of the cut (2026-11-21).** Phase 2340 (rules 2 and 3 of the canonical form, and the renames) was announced
for this cut and does not ship in it: the code generator's TypeScript and F\* targets cannot yet emit member aliases or
presence conditions. No wire name changes in 0.105.0. It waits for a later breaking release.

**The profile step is not decided here.** §15.4's table names a minor step for a new tag and for a widened member;
with Phase 2340 out of the cut there is no rename, so no major step is in question. The profile has stood at `core@1.0` through earlier tag additions, and the Phase 1811
ruling carried a rename without a major. The release act rules on whether the cut steps the profile. It records the
ruling in this section, and each host lands it in the same change-set.

### 15.8 Keeping an undeclared member (Phase 2880)

**Ruled 2026-11-28 (D45 of the reference host's decision record, designed in Phase 2879).** A member that an
object's shape does not declare is **kept** on re-encode, on every host and at every position. Decode still
ignores it: no host reads it, renders it, resolves it, binds it, executes it or follows it. Re-encode keeps it.
This makes §15.3's must-ignore-but-preserve hold for members as it holds for kinds, and makes §15.4's
optional-field row true: a behind consumer that meets a new optional member writes it back, so a document
crossing that consumer is not changed by it.

**Scope: what is undeclared.** A member is undeclared on an object when the object's shape, as `idl.json` and
this document define it, names neither the member nor a lenient alias of it. The positions are every object a
host decodes against a closed table: the node envelope, every kind, every record, every union case
(`Binding`, `Action`, `TextSource`, the form-field kinds and the rest), and every `TreeOp` object. An object that a
host's own hand-written codec decodes against a closed table is one of these positions, though `idl.json` types its
member `hosted` (ruled 2026-11-29): a `Binding` or `TextSource` case wherever it sits, a form-field or filter `value`,
a `Local` binding's `flushOn`, `codec` and `initialFrom`, and an `I18n` argument written as a binding among them; the
`Static` option, source and suggestion rows (`SelectOption`, `MapMarker`) and their labels; and a `Range` or
`DateTimeRange` value, bare (`{"max":…,"min":…}`) or bound. Four kinds of member look similar and are **not**
undeclared; each keeps its present rule:

- **A declared alias or shorthand** (§16, §3.6) is read and normalised to its canonical spelling.
- **A declared normalisation** is applied as declared. Phase 1962's drop of a multi-select `Select`'s `value` is
  one: `value` is declared on `Select`, and so is the rule that drops it. It is not an exception to keeping.
- **A retired member** is declared, as a refusal: `source` on `Metric` and `LabelValueRow`, and the retired
  position members of ops (`reject-op-insertchild-retired-position`).
- **An enumerated refusal** stays a refusal: the accessibility, DataGrid and form-field near-miss sets (§3.1),
  the `Print` arm (§3.6.14), and every member of a closed artefact (§18.3, §26.1, the page document and the
  demanded document of §32).

A rule-12 payload (a `Custom` prop, the payload of `Notify`, `SetState` or `AiTool`, an `I18n` argument's literal
value, an `UpdateProp` value) is already carried faithfully; keeping adds nothing to it. A `hostOnly` row of `idl.json` is
declared: the encoder never writes it, and a decoder that meets it (a `"<closure>"` sentinel, the legacy `Button`
`tooltip`) reads it and drops it, a declared normalisation. **A hosted slot keeps its owner's rule.** The hosted
slot is the column codec's (ruled 2026-11-29): a `Transform` binding whole, its columnar source and schema
(§3.6.26) and its `pipeline` with every stage in it, and every expression, the `Expr` binding's `expr` and every
`Expr` node and cell value inside a stage or a parameter. It is decoded by that codec, not against `idl.json`, and
keeps that codec's rule for a member its entry does not define. Today that rule reads the member past and does not write it back, and the codec's own
vectors (`laws/fieldLaws`' `codecDecode`, emitted by Fuaran-Core per §27.8) pin it; so a host leaves the slot to
that codec, and keeping there is that codec's change to make, with its vectors.

**Carriage: the object-local rule.** A kept member belongs to the JSON object it was read from. It travels
wherever that object travels, it is replaced when that object or any object enclosing it is replaced, and it is
never moved onto another object. An object that a declared canonicalisation re-spells is the same object: a bare
`Grid` layout with no column spec, canonicalised to `Auto` (§3.6), keeps its kept member on the `Auto` (ruled
2026-11-29). How a host stores it is its own choice; the corpus pins the behaviour. The
Python and Go hosts keep it in their structural map; the typed hosts keep one host-only slot per node, keyed by
the member's path inside the node and stopping at child nodes, and one per decoded op.

**Canonical form.**

1. A kept member takes its ordinal place among its object's declared keys, by rule 2's UTF-16 order; a kept
   `$`-key sorts first, as every `$`-key does (§2.1). There is no region for kept members at the end.
2. Its value is re-encoded **canonically**, under rule 12, as a structured payload: keys sorted at every depth,
   numbers under rule 5 (a `1.0` token is a double and lays out as `1`; `1e21` lays out as `1E+21`), strings
   under rule 6. It is not copied verbatim. On canonical input this is a fixed point, so every host reproduces
   the producer's bytes.
3. **A member whose value is `null`, or holds `null` at any depth, is not kept.** It is dropped: neither refused
   (every host accepts such a document today) nor written back (rule 4: a canonical emission never contains
   null). No conforming encoder writes one, so nothing a producer authored is lost.
4. A kept value is held to the §21 bounds of a rule-12 payload.
5. **A kept member inside an object the encoder omits at its default is written, with the object.** A `style`
   holding only kept members, or one whose declared members are all at their defaults, is written as a `style`
   object holding the kept members alone (`kept-style-alone`, `kept-style-otherwise-default`), at its ordinal place.

**Identity.** A kept member is in the encoding, so it is in every identity defined over it: the content hash,
the op-stream hash chain (§4), the teleport digests, the attested-document digest (§26.2) and the tree diff's
canonical-JSON equality. On a typed host, structural equality includes the slot.

**What an op does to one.** No op writes or names a kept member: an `UpdateProp` whose path names an undeclared
member answers `FieldNotFound`. An op that writes a declared member replaces that member's whole value, so the
kept members under it go, and the op's own value brings the kept members its bytes carry (an
`UpdateAccessibility` or an `UpdateState`, for example). `UpdateStyle` writes the declared member `style`, so it
replaces the kept members under `style` with those its value brings. `PatchStyle` writes declared members inside
`style` and does not write `style`, so the node's kept style members stay, also when the patch returns every
declared member to its default; a member its payload carries undeclared stays on the op, which re-encodes it, and
applying the op moves it onto no node (ruled 2026-11-29; the `kept-member` apply vectors `updatestyle-*` and
`patchstyle-*`). `EditNode` replaces the kept members of the kind with those of the new kind it carries. `RemoveNode` removes the node's kept members with the node. `InsertChild`,
`MoveNode` and `ReorderChildren` touch no kept member of the parent. Every other object keeps its kept members
through every op. **The diff floors:** a change confined to kept members has no field-level op. Inside the kind
it lowers to `EditNode`; on the node envelope to `RemoveNode` then `InsertChild` at the node's seat, or to
`ReplaceRoot` at the root.

**Gates.** A kept member carries no content past a gate on the host where the content would take effect,
because a host that declares the member decodes it through its own decoder, policy and validators.

- **The default decoder never refuses an undeclared member.** Refusing would narrow the wire, which §23.1
  forbids of a default decoder. The strict posture of §28.1 governs parse repair, not members, and is unchanged.
- **Under a §23 policy narrower than admit-all**, a kept member whose value contains a `$type`-discriminated
  object at any depth is refused with **`KIND_NOT_ADMITTED` at the member's path** (`$.kind.zzz`, not the
  inner object's), and the refusal is logged and attributable as §23.4 requires; its message says the policy
  cannot inspect what the member holds. Scalars, enum tokens, flags and plain objects without a discriminator
  are kept. A decoder given no policy (admit-all) keeps everything: it promised no closure.
- **An authoring-facing validator reports each kept member as a warning, never an error**, naming the member's
  path and its node, under one code: **`FUARAN175`**. A validator pass says nothing about kept members
  otherwise; the warning is what keeps an author's mistaken member (the Phase 2536 `Text` field written like the
  `Text` node) from round-tripping unremarked.
- The AI introspection surface (`availableFields`) never lists a kept member.

**The corpus family.** `kept-member/` (`kept-member-vectors.json`: decode and op round trips, apply, the policy
refusal under the `decode-policy/` policies, the enumerated refusals that stay, and the validator warning) and
`diff/keptMember` (`diff/kept-member-goldens.json`) are in the default set: they are demanded of every codec host
(§27.7), and a host may not answer either `pending`. They were first demanded only of the hosts that declared them
covered, as §31.7's `operability/` is, while each host adopted in its own change-set (Phases 2880 to 2884); they
joined the default set on 2026-11-28, when the fifth codec host declared them covered (Phase 2882). A host's
`notApplicable` answer stands where it names a capability the host does not have: a host that ships no structural
tree diff answers `diff/keptMember` as it answers `diff/treeDiff`, and still runs the goldens' `Apply(ops, before)
== after` half through its apply engine. A host with no §23 admission policy runs the admit-all `policy` vectors;
the vectors under a narrower policy bind it the day it offers one.

| Host | `kept-member` | `diff/keptMember` |
|---|---|---|
| `fuaran-dotnet` (reference) | covered | covered |
| `fuaran-go`, `fuaran-rs`, `fuaran-py` | covered | covered |
| `fuaran-ts` | covered | notApplicable: no structural tree diff, as for `diff/treeDiff` |

---

## 16. Lenient AI-ingest profile (decode-only convenience)

The **encoder** is strict and canonical – it always emits the verbose forms above, and the byte-stable
round-trip property (§1) is defined over that canonical output. The **decoder** additionally accepts a
small set of author-friendly shorthands so a model spends fewer tokens emitting a tree. These are a
*decode-only* convenience: every shorthand decodes to exactly the value its verbose form would, and
**re-encodes to the verbose canonical bytes** – so the shorthand never becomes a second wire dialect,
and `encode(decode(x)) == encode(verbose(x))`.

**Normative (every conformant host, present and future – F#, TS, Python, Go, …):**

- A conformant decoder **MUST** accept each shorthand below and decode it to exactly the value its
  verbose form denotes. Rejecting a shorthand, or decoding it to a different value, is
  **non-conformant** – an AI author must be host-independent.
- A conformant decoder **MUST NOT** extend the profile with shorthands not listed here (a private
  leniency is a second dialect and a silent cross-host divergence).
**What earns a place in this profile (Phase 673).** A shorthand is admitted only when it is a
**genuine assist to the emitting model** — evidence that models actually produce that form, and that
its intent is unambiguous. §16's own origin is exactly that: 38 of 122 first-time parse failures in
the first 0.2.0 cohort. **Backward compatibility is NOT an admission ground.** Accepting a superseded
spelling so that older output still parses is a deprecation seam, and §1.1 rules those out for this
language. The distinction matters because the two are easy to confuse in review: both look like
"the decoder accepts more", but only one of them pays for itself at the point where models fail.

- The profile is **enforced by the corpus**: the `lenient-accept` fixture family
  (`wire-format-fixtures/lenient/`, manifest kind `lenient-accept`) asserts
  `encode(decode(shorthandInput)) == expectedFile` for every shorthand. A host's conformance run
  **MUST** include this family alongside the round-trip and reject families – a host that skips it
  can pass certification while diverging, which is precisely what this family exists to prevent.
  (Round-trip fixtures themselves stay canonical.)

Accepted shorthands:

1. **The `Literal` envelope (0.2.0 direction-flip).** Anywhere a `TextSource` is expected (a
   heading's `text`, a button's `label`, help text, a callout body, …), the **bare JSON string IS
   the canonical form** since 0.2.0 – the encoder emits `"Revenue"`, and labels/text being the most
   common leaves makes this the largest single token saving. The verbose
   `{"$type":"Literal","text":"Revenue"}` envelope is the *lenient-accept* side of this pair now:
   decode-accepted indefinitely (pre-0.2.0 trees keep parsing) and normalised to the bare string on
   re-encode. (`Bound` / `I18n` still require their `$type` object.)

2. **Omitted default fields** (already implied by rule 4). Because the encoder omits `None` / all-
   default fields, the decoder already restores them on absence; an author may likewise omit any field
   whose default is acceptable (`state` / `style` / `accessibility`, a `Box`'s `heading`, a bare-
   default style, …). Genuinely required fields (`id`, `kind`, a node's discriminating spec fields)
   still error with `MISSING_FIELD`. (No dedicated fixtures: the canonical encoder itself omits
   defaults, so every round-trip fixture already exercises restore-on-absence.)

**Op-value spelling (producer discipline).** In a `TreeOp.UpdateProp` value position targeting a
`TextSource` field, both the bare string and the `$type: "Literal"` object decode to the same typed
value at apply time – but the op encoder is *faithful* to the JSON it carries, so the two spellings
serialise (and therefore hash-chain) differently. Producers **SHOULD** emit the bare-string spelling
for literal-text op values (the 0.2.0 canonical form, what the reference diff emits, and the
token-cheapest); hosts **MUST** accept both. Two op logs differing only in this spelling are semantically equivalent but not
hash-identical – a comparer that needs spelling-independence compares post-apply trees, not chain
hashes.

The profile is additive and does not change the negotiated wire version (§15).

### 16.1 Emitter preference – accepted is not the same as preferred

§16 and the shape-coercion table in §3.6 say what a decoder **MUST accept**. They deliberately say
nothing about which of the accepted forms an author should *write*, and the choice is otherwise
rediscovered by every emitting surface. This subsection states it once. It binds **authoring
emissions only** – any surface producing a tree for the first time, whether generated or built
through a programmatic authoring API – and it is a **SHOULD**: nothing here narrows what a conformant
decoder accepts, and an emission that ignores it is still conformant, merely more verbose than it
needs to be.

**Why it is worth stating.** Several accepted forms are strictly more compact than the verbose form
they normalise to, and the verbose form is the one an author reaches for by default. The difference
is not only emission budget: a long run of low-information literal tokens – a `validity` mask that is
`true` all the way down, a `schema` restating types the cells already carry – is an error surface in
its own right. The longer the mechanical run, the more chances to drop an element, mis-align a column
against its neighbour, or disagree with the data sitting beside it. Preferring the compact form
removes the run rather than checking it.

| Prefer | Over | Rule |
|---|---|---|
| a column as a bare array – `"amount": [100, 200]` | `{"values":[100,200],"validity":[true,true]}` | an embedded `Transform` source column whose cells are **all valid** SHOULD be emitted bare. The wire has no JSON null, so the bare array already denotes all-present – the mask carries no information (§3.6) |
| an embedded `Transform` source with **no** `schema` | `"schema":[{"name":"amount","type":"int"},…]` | when every column's type is **inferable** – `string` / `int` / `float` / `bool` – `schema` SHOULD be omitted and left to inference. Emit it explicitly only where inference cannot decide: an empty or mixed column, or a `date` / `timestamp` type of any unit, which never infers (§3.6, §3.6.25) |
| a `Static` source carrying the values | a `Binding.Transform` whose `pipeline` is `[]` | literal data the author already holds SHOULD be emitted as the slot's own `Static` source. `Transform` is the declarative-**compute** case; with an empty pipeline it buys a schema, a columnar re-shaping of data already in hand, and an empty step array, for no computation. Reach for it when the pipeline does work – `filter` / `groupBy` / `sort` / `derive`. (§5.1 still governs *survivability* where a slot's `Static` payload is not one the language enumerates; this row ranks compactness, it does not re-rank that boundary) |
| a `DataGrid` with `staticRows` | a `DataGrid` whose literal rows sit in `source` | a **static table of literal text** SHOULD be authored as the `staticRows` mode (§3.2). This row ranks **semantics**, not compactness — and its original rationale has been superseded: before Phase 665 a grid `source` carrying literal rows erased to `"<opaque>"`, so this was a survivability ranking. Both forms now round-trip value-faithfully (§5), so the preference rests on what the two modes *mean*: `staticRows` cells are `TextSource`, so `Bound` and `I18n` apply and localisation reaches table content, and the mode declares the table read-only and non-interactive (§3.2), which a renderer honours with semantic `<table>` markup. A `source` feed carries bare scalars and declares a *data-bound* grid. Choose by which of those you mean. The preference is stated for *literal text* tables; how a **data-bound** grid should best carry its rows is ranked by the rows above, not here |

The same preference for the omitted form applies to every omitted-when-default field (§3.6): an
emission carrying only the semantic fields is the preferred one, not merely an accepted one.

**Boundary – canonical encoding is UNCHANGED.** Every row above is about which accepted form an
author emits, never about what a host produces. `encode(decode(x))` still emits the canonical
envelope form in each case – a bare column re-encodes to `{values, validity}`, an inferred schema
re-encodes explicitly, a `Static` payload re-encodes per §5 – exactly as §16's normalisation law
requires. Hosts' byte-parity conformance legs (§11) are therefore untouched by this subsection, and
no round-trip or lenient-accept fixture changes on account of it.

---

## 17. Teleport state bundle (Phase 437)

A **teleport bundle** serialises a *running* application – the tree, its `Binding.State` values, an optional bounded op-history window, and the op-chain head hash – into one string small enough to ride a URL fragment or a QR code, and resume exactly where it was on any device. It is a **new, additive top-level artefact**: the Node/TreeOp wire forms of §§1–16 are embedded unchanged, and the existing tree-only fragment-permalink format is untouched. The F# reference implementation is `Fuaran.UI.OpStream.Abstractions.Teleport` (encode/decode), over the byte substrate in `Fuaran.UI.Compression` (`Utf8` / `Base64Url` / `Deflate`).

### 17.1 String format

```
FT1.<base64url(deflate(canonical-JSON envelope))>
```

- **`FT1.`** – the self-identifying format tag (Fuaran Teleport, format 1). A future compression/framing change mints `FT2.`; the envelope's own `bundle` field versions the JSON shape.
- **deflate** – a raw RFC 1951 stream (no zlib/gzip wrapper). The reference *encoder* emits a single fixed-Huffman block with deterministic greedy LZ77 (32 KB window), so the same bundle produces the same string on every host and pipeline; a conformant *decoder* accepts the full RFC 1951 range (stored / fixed / dynamic blocks), so a host producing bundles with a standard deflate library interoperates. Decoders MUST cap decompression output (the reference default is 1 MB) and fail a bomb as a typed error.
- **base64url** – RFC 4648 §5, unpadded. The encoded string is pure ASCII (chars = bytes).

### 17.2 Envelope (canonical-JSON inner form)

```json
{ "bundle":    "teleport@1",
  "chainHead": "<64-hex op-chain head>",
  "digest":    "<64-hex SHA-256>",
  "history":   [ <TreeOp>, … ],
  "state":     { "<key>": <value>, … },
  "tree":      <Node> }
```

Rendered under the §2 canonical rules (Ordinal-sorted keys, canonical numbers, canonical escapes). Fields:

| Field | Required | Content |
|---|---|---|
| `bundle` | yes | the envelope version, `teleport@1`. An unrecognised version is refused by name (never mis-decoded). |
| `digest` | yes | integrity digest – see §17.3. |
| `tree` | yes | the §3 canonical Node wire form of the live tree. |
| `state` | omit when empty | the `Binding.State` value map: state key → any canonical JSON value (rule 12 discipline; no `null`). Capture is best-effort per rule 11 – the recognised primitives (string / bool / int / float) and already-JSON-shaped values (the decoded-path `SetState` payload) ride the bundle; host-typed content the wire cannot decompose is dropped. |
| `history` | omit when empty | a **bounded window** of §3.4 canonical TreeOps – the most recent ops, newest-last. Carried for provenance/inspection at the destination; resume does not re-apply them (the `tree` already reflects them). |
| `chainHead` | omit when absent | the op-chain head hash at bundle time (`OpRecord(Sequence).Hash`, §4-consequence vocabulary) – binds the bundle to a position in the source op-stream, the same anchoring discipline as a checkpoint's `PreviousChainHead`. |

### 17.3 Integrity digest

```
digest = sha256Hex( "fuaran-teleport:v1|" + render(envelope minus the digest field) )
```

where `render` is the §2 canonical rendering of the envelope object *without* its `digest` member (all other fields, Ordinal-sorted). Because the preimage covers every field, **any tamper – a rewritten `chainHead` included – fails verification** as a typed `DigestMismatch`, before any tree decode runs. Both encode and decode MUST assemble the preimage through the same canonical renderer (the reference implementation re-parses its own sub-documents and renders the assembled envelope through one code path, so verification cannot drift from production). The digest is an integrity check against corruption and casual tamper, not an authenticity proof – signing is the attestation seam's job, as for checkpoints.

### 17.4 Decode–validate–resume

A conformant decoder runs, in order, and surfaces every failure as a typed, recoverable error (the §6 envelope discipline – never a throw):

1. **Size gate** – reject over-long input before any decompression work; cap inflate output (both `Oversize`).
2. **Unwrap** – prefix check, base64url, inflate, UTF-8 (`InvalidFormat`), JSON parse (`InvalidJson`).
3. **Envelope shape + version** (`InvalidEnvelope` / `UnsupportedVersion`).
4. **Digest verification** (`DigestMismatch`) – before decoding any payload.
5. **Standard wire decode** of `tree` and each `history` op through the §§3–7 decoder (`TreeDecode` / `HistoryDecode` carry the standard `DecodeError`).
6. **Pre-emit validation** of the decoded tree. Node-identity defects (duplicate / empty NodeId) **refuse** the bundle (`TreeInvalid`) – state re-seat is keyed on stable identity; other findings surface as non-fatal defects.
7. **State re-seat** – the host seats the decoded `state` map into its state store (the reference lowering is the standard structural `JVal → obj` one), and the tree's `Binding.State` readers – same stable keys, same stable NodeIds – resume mid-interaction (a wizard's active step, a buffered form draft).

**FGP 3 – closures cannot exist on the wire.** The bundle rides the standard codec: closure-bearing slots are `"<closure>"` sentinels that decode to inert placeholders (§4), and only the wire-survivable action cases dispatch after resume – through the host's standard `CanDispatch` default-deny gate, exactly as for any decoded tree. A teleported app is interactive to precisely the bounded, gate-checked extent any decoded tree is.

### 17.5 Size budgets (measured)

Budgets are in encoded characters (= bytes; the string is ASCII). Reference ceilings (`TeleportBudget`):

| Surface | Budget | Rationale |
|---|---|---|
| QR, hard ceiling | **2 953** | byte-mode capacity at QR version 40, EC level L |
| QR, comfortable | **1 273** | ≈ version 25-L; above this, dense codes scan poorly on mid-range cameras |
| URL fragment, practical | **8 000** | browsers accept far more, but shared-link surfaces (chat, mail, logs) degrade beyond a few KB |

Measured on the reference exemplar (an onboarding wizard: heading + 3-step stepper + 2-field form + button, 4 state keys, a 2-op history window, chain head):

| Bundle | Encoded size |
|---|---|
| tree only | 983 chars |
| tree + state | 1 071 chars |
| full (+ history + chain head) | 1 196 chars |

 – comfortably inside every budget; roughly, the canonical JSON compresses ≈ 3× and base64url costs the ⁴⁄₃ back. **When a bundle runs over budget** (the reference `encodeWithin` refuses with a typed `Oversize`): truncate the `history` window first – it is provenance, not resume material – then prune `state` keys the tree no longer reads; the `tree` itself is the floor. Producers targeting QR should treat 1 273 as the working budget and 2 953 as the hard stop.

### 17.6 Conformance

Round-trip is byte-exact at the string level: `encode(decode(s)) == s` for every valid bundle (closures re-encode to their sentinels, §4). That law is an **encoder** obligation and is exercised where an encoder lives — the F# reference implementation's own suite (`Fuaran.UI.OpStream.Tests/TeleportTests.fs`) builds an exemplar, round-trips it, and pins the budgets. What follows is the **decoder** obligation, and it is a corpus family, because a decoder that is only ever fed bundles its own encoder made has not been shown to decode anything.

#### The `teleport-decode` / `teleport-reject` family

The corpus carries the family in `teleport/`, registered in the root `manifest.json` under the two
kinds above — root kinds, not a self-enumerated sub-corpus, because teleport decode is an obligation
every conformant host's loader should *see* rather than opt into. Each entry's `inputFile` is a
document rather than a payload:

```json
{ "encoded": "FT1.…",
  "limits":  { "maxEncodedChars": 256 } }
```

`encoded` is the bundle string. `limits` is **optional** and names the ceilings that vector is to be
run under; a host runs its own defaults when the document omits it. Limits are a fixture member here
and a fixed table in §21 for a reason that is not an inconsistency: §21's bounds are *part of the
format*, so every host must agree on the number, whereas §17.1 fixes only that a decoder MUST cap
both the input length and the inflate output, and leaves the values to the deployment. A vector can
therefore assert that the **gate exists** without asserting a threshold no host owes.

**What a conformant decoder MUST accept.** Every `teleport-decode` entry: unwrap the string, verify
the integrity digest, decode the payload through the ordinary §§3–7 decoder, and render the resulting
envelope canonically (§2) to bytes byte-identical to `expectedFile`.

**`expectedFile` is the DECODE EXPECTATION, not the carried bytes** — the same relation
`lenient-accept` has to its input, and for the same reason. A bundle's payload is an ordinary wire
document, so every §16 normalisation applies to it: the reference bundle in this family carries
`TextSource.Literal` in its decode-accepted `{"$type":"Literal","text":…}` envelope, and the expected
tree spells it as the bare string §3.5 makes canonical. Two consequences worth stating, because each
is a trap:

- **A decoder that treats the payload as opaque JSON fails this family**, and that is deliberate. It
  is the difference between resuming a bundle and merely relaying one.
- **The integrity digest is over the envelope AS CARRIED, never over `expectedFile`.** §17.3's
  preimage is the bytes that arrived, minus the digest member; re-canonicalising a *decoded* payload
  and hashing that would refuse every bundle whose payload used any accepted spelling but the
  canonical one. `expectedFile` keeps its `digest` member so a host can compare what it verified, and
  that member does **not** verify against `expectedFile`'s own bytes.

Three further properties of the accept obligation are the point of the family rather than incidental
to it:

1. **Any RFC 1951 stream.** The reference *encoder* emits one fixed-Huffman block with deterministic
   greedy LZ77, so its output is reproducible — but a *decoder* MUST accept stored, fixed and dynamic
   blocks alike (§17.1), which is what lets a host produce bundles with a stock deflate library. The
   reject vectors in this family are re-compressed with an ordinary library precisely to exercise it.
2. **The expectation is the envelope, not a host's tree type.** A host certifies by comparing bytes it
   renders against bytes in the corpus, with no access to any other host's tests and no shared type
   model. That is the whole difference between corpus-governed conformance and a golden constant
   pasted into one host's test file.
3. **Version and digest are refusals, not repairs.** An unrecognised `bundle` version is refused *by
   name*; a digest that does not recompute is refused *before* any payload is decoded. Neither may be
   downgraded to a warning, and neither may be skipped because the payload "looks fine".

**What it MUST refuse**, and with which error — the `teleport-reject` entries' `expectedErrorCode`
draws on §17.4's vocabulary (`Oversize`, `InvalidFormat`, `InvalidJson`, `InvalidEnvelope`,
`UnsupportedVersion`, `DigestMismatch`, `TreeDecode`, `HistoryDecode`, `TreeInvalid`), **not** the eight
§6 `DecodeError` codes. The two vocabularies are deliberately disjoint: a bundle is a *container*, and
the §6 decoder runs inside it, so `TreeDecode` is the case that carries a §6 error rather than being
one.

A §17.4 error is a typed *case*, not a `(code, path)` pair like §6's, so the position each case
concerns is fixed **here** rather than left to each host's harness to invent — otherwise `expectedPath`
would be decorative and two conformant hosts could disagree about a fixture while both passing:

| Case | `expectedPath` | Why there |
|---|---|---|
| `Oversize` | `$` | a limit on the string or the inflate output; no envelope has been read |
| `InvalidFormat` | `$` | tag, base64url, deflate or UTF-8 — all before any JSON exists |
| `InvalidJson` | `$` | the inflated bytes are not a JSON document at all |
| `InvalidEnvelope` | the case's own `path` | it names the offending member (`$.digest`, `$.tree`, …) |
| `UnsupportedVersion` | `$.bundle` | the member whose value is unrecognised |
| `DigestMismatch` | `$.digest` | the member that failed to verify, whatever was tampered with |
| `TreeDecode` / `HistoryDecode` | the carried §6 `DecodeError.Path` | the container defers to the payload decoder's own position |
| `TreeInvalid` | `$.tree` | node identity is a property of the decoded tree as a whole |

Matching is a **prefix**, on the same terms §12 sets out — a host naming a position deeper than the
corpus's stated slot is more precise, not divergent.

The family covers §17.4 steps 1–4 — the size gate at both ends (an over-long input and a deflate bomb),
the unwrap (a missing tag, a non-alphabet payload), the envelope shape and version, and the digest.
Steps 5–7 — payload decode, pre-emit validation, state re-seat — are **not** vectored here: their
obligations are §§3–7 and §8, already certified by the node and reject families, and re-asserting them
through a bundle would measure the same decoder twice while pretending to measure the container.
`TreeDecode` / `HistoryDecode` / `TreeInvalid` are therefore in the vocabulary and not in the corpus,
which is a scope boundary rather than a gap.

#### Teleport adoption

The **seventh** bar of §11.0, and the only one not about a slot inside the node vocabulary:
teleport is an additive top-level artefact, so a host can be byte-perfect on the whole node and op
vocabulary and hold no bundle codec at all. Adoption is therefore recorded per host rather than
inferred, and a host that has not adopted is listed as such rather than omitted.

| Host | Teleport adoption |
|---|---|
| `fuaran` (F#) | **encode + decode adopted**, and it is the reference encoder — every bundle in this family came from it. Its suite round-trips its own exemplar as the ENCODER obligation, and certifies `Teleport.decodeWith` against this family, accept and reject, as the decoder one. The family is still hand-maintained rather than emitted by the corpus generator, which is a deliberate boundary and no longer a hazard: the generator MERGES (§12), so a regeneration preserves it |
| `fuaran-ts` | **decode adopted** — certifies `decodeTeleport` against this family, accept and reject, with no golden constant of its own. It holds no bundle encoder, so it owes the decode leg alone |
| `fuaran-py` | pending — decode leg only unless it grows an encoder |
| `fuaran-go` | pending — headless, so the decode leg only |
| `fuaran-rs` | pending — decode leg, plus resume in its WASM-client role |
| `fuaran-swift` | pending — a render projection over the Rust core, so a bundle reaching it is already decoded; were it to accept a bundle string directly, the obligation would be its own |
| `fuaran-kt` | pending — as above |

**A pending host is unchanged, not broken.** Nothing in §§1–16 requires a bundle codec, so a host
without one is conformant on every bar it has taken. What it cannot say is that a bundle minted
elsewhere resumes on it. Each pending host's leg is its own phase, on the host's own repo and its own
rhythm — the same shape every other bar uses; nothing here dispatches work into a host from this
document.

---

## 18. Elicitation envelope – question-as-UI with a typed answer contract (Phase 465)

An **elicitation** is a question posed *as a live Fuaran tree*: the asker emits a canonical `Node`
tree plus a declared **answer contract** – which nodes' committed state entries constitute the
answer, each typed by a value space – and the interaction resolves to exactly **one** typed outcome.
The answer is canonical typed JSON conforming to the contract, never prose for the asker to
re-parse.

Like §17, this is a **new, additive top-level artefact**: the `Node` wire form of §§1–16 is embedded
unchanged, and no `NodeKind` / `Action` / `Binding` case is added – the envelope *wraps* a tree, it
does not extend the tree vocabulary. All §2 canonical-encoding rules apply (Ordinal-sorted keys,
canonical floats, no whitespace); optional fields are omitted when absent, never `null`.

### 18.1 The envelope

```json
{ "$elicitation": "1",
  "contract":  { "fields": [ {
      "name":     "salary",
      "nodeId":   "ask-form",
      "required": true,
      "space":    { "$type": "intRange", "max": 1000000, "min": 0 },
      "stateKey": "salary" }, … ] },
  "default":   { "grade": "a", "salary": 45000 },
  "id":        "elc-full",
  "timeoutMs": 30000,
  "tree":      { …canonical §3.1 Node… } }
```

| Field | Required | Meaning |
|---|---|---|
| `$elicitation` | yes | Format-version tag, currently `"1"`. `$`-prefixed (reserved per §2.1) so it sorts first. Any other value is refused (`UNSUPPORTED_VERSION`) – the envelope is a protocol artefact whose evolution is explicit, not tolerance-based. |
| `contract` | yes | The answer contract: a non-empty `fields` array (below). |
| `default` | no | A proposed answer the presenting host may pre-fill / fall back to. Must itself conform to the contract (`DEFAULT_NONCONFORMANT`). |
| `id` | yes | The elicitation id (non-empty). Outcomes correlate back to it. |
| `timeoutMs` | no | Integer ≥ 1. **Data only** – no conformant codec reads a clock; the *presenting host's* clock decides when to dispatch a `TimedOut` outcome. |
| `tree` | yes | The question, as a standard §3.1 canonical `Node`. Decode errors from the embedded tree surface re-rooted under `$.tree` (e.g. `MISSING_FIELD` at `$.tree.kind`). |

**Answer fields.** Each `contract.fields[i]` object (all five keys required):

| Field | Meaning |
|---|---|
| `name` | The key this field's value takes in the answer object. Unique across the contract (`CONTRACT_DUPLICATE_FIELD`). |
| `nodeId` | The id of the **node** whose committed state carries the value – for a form question, the `Form` node itself (a `FormField` is a spec record, not a child node). Must name a node present in `tree` (`CONTRACT_UNKNOWN_NODE`). |
| `stateKey` | The state key the node's binding (e.g. a `Binding.Local` `initialFrom`/commit target) writes the value under. |
| `space` | The value space (below). |
| `required` | Whether a conforming answer must carry the field. |

**Value spaces** reuse the platform's established `$type`-tagged space vocabulary (the same wire
shape the capability codec uses – one space vocabulary across the platform):

```json
{ "$type": "intRange",   "max": 5,  "min": 1 }
{ "$type": "floatRange", "max": 1,  "min": 0 }
{ "$type": "stringLen",  "max": 10, "min": 0 }
{ "$type": "enum",       "values": ["s", "m", "l"] }
{ "$type": "anyString" }
```

`min`/`max` are inclusive and must satisfy `min ≤ max`; `enum.values` is a non-empty string array;
`anyString` is the only unbounded space. An unrecognised `$type` is `UNKNOWN_DU_CASE`.

### 18.2 The answer object

An answer is a JSON object mapping declared field `name`s to **scalar** values (string or number – 
booleans and structured values are not answer values; model a yes/no as a two-value `enum`).
Conformance rules, per field:

- `intRange` – a JSON **integer** in `[min, max]`. A string of digits is `ANSWER_TYPE_MISMATCH`, not
  a coercion. Integer classification is by **value**, never by spelling: a whole-valued number
  (`4.0` ≡ `4`; the canonical layout renders it `4`) within 32-bit signed range **is** an integer – 
  JSON has one number type, and hosts whose parsers cannot see the spelling must agree with hosts
  whose parsers can. `intRange` bounds and values are 32-bit signed; a whole-valued number beyond
  that range is not an integer (`ANSWER_TYPE_MISMATCH`).
- `floatRange` – a JSON **number** in `[min, max]`.
- `stringLen` / `enum` / `anyString` – a JSON **string** (length within bounds / a member of
  `values` / any string).

Every `required` field must be present (`ANSWER_MISSING_FIELD`); optional fields may be omitted;
keys not declared by the contract are refused (`ANSWER_UNDECLARED_FIELD`) – the answer surface is
closed by shape, exactly as the authoring surface is.

### 18.3 Outcomes

The outcome set is **closed** – exactly one of four `$type`-discriminated shapes, correlated by
`elicitationId` (non-empty, required on every outcome):

```json
{ "$type": "Answered",   "answer": { "grade": "a", "salary": 52000 }, "elicitationId": "elc-full" }
{ "$type": "Declined",   "elicitationId": "elc-full" }
{ "$type": "TimedOut",   "elicitationId": "elc-full" }
{ "$type": "Superseded", "by": "elc-next", "elicitationId": "elc-full" }
```

`Superseded.by` (the elicitation that replaced this one) is optional. An unrecognised `$type` is
`UNKNOWN_DU_CASE`; a key not declared for the outcome's shape is `UNDECLARED_FIELD` (a `Declined`
outcome cannot smuggle an answer). Decoding an outcome does **not** check contract conformance – 
the outcome does not carry the contract; conformance is the §18.4 validation step, run by whatever
pairs the outcome with its pending elicitation *before the answer reaches the asker*.

**Strictness.** Every object position in this artefact – envelope, contract, field, space, outcome,
answer document – rejects undeclared keys (`UNDECLARED_FIELD`). The elicitation envelope is a
protocol artefact, not a forward-compat carrier: there is no must-ignore tolerance here; evolution
is explicit via `$elicitation` (and, when carried inside a §15 envelope, the profile negotiation
applies to the embedded tree as usual).

### 18.4 Decode + validation pipeline

A conformant decoder runs, in order, failing fast with one structured §6-shaped error
(`{ code, path, message }`) so every host surfaces the **same first error**:

1. **JSON parse** (`INVALID_JSON` at `$`); root must be an object (`WRONG_TYPE`).
2. **Undeclared envelope keys** (`UNDECLARED_FIELD` at `$.«key»`, first offender in document order).
3. **Version tag** – `$elicitation` present, a string, equal to `"1"` (`MISSING_FIELD` /
   `WRONG_TYPE` / `UNSUPPORTED_VERSION`).
4. **`id`** – non-empty string.
5. **`tree`** – the standard §§3–7 node decode; errors re-rooted under `$.tree`.
6. **`contract`** – structure (`fields` non-empty: `CONTRACT_EMPTY`), per-field shape in array
   order (strict keys, non-empty strings, space decode), duplicate names
   (`CONTRACT_DUPLICATE_FIELD` at the *second* occurrence), and tree membership of each `nodeId`
   (`CONTRACT_UNKNOWN_NODE`).
7. **`timeoutMs`** – integer ≥ 1 when present.
8. **`default`** – decoded as an answer object, then validated against the contract; any violation
   is `DEFAULT_NONCONFORMANT` at the offending path under `$.default`.

**Answer validation** (the gate before an `Answered` outcome reaches the asker) is deterministic
and fail-fast: (1) undeclared answer keys, in the answer's Ordinal key order; then (2) each
contract field in **declaration order** – missing-required, then JSON-type-vs-space
(`ANSWER_TYPE_MISMATCH`), then in-space (`ANSWER_OUT_OF_SPACE`).

### 18.5 Error codes

Structural failures reuse the §6 codes (`INVALID_JSON` / `MISSING_FIELD` / `WRONG_TYPE` /
`UNKNOWN_DU_CASE`) on the same error envelope; the elicitation layer adds (kept OUT of the core
six-code set, like §15's `FOREIGN_PROFILE`, which also answers a `$profile` that does not parse, §15.2):

| Code | Meaning |
|---|---|
| `UNSUPPORTED_VERSION` | `$elicitation` names a version this codec does not accept |
| `UNDECLARED_FIELD` | an object position carries a key its shape does not declare |
| `CONTRACT_EMPTY` | the contract declares no fields |
| `CONTRACT_DUPLICATE_FIELD` | two answer fields share a `name` |
| `CONTRACT_UNKNOWN_NODE` | a field's `nodeId` names no node in `tree` |
| `ANSWER_MISSING_FIELD` | a `required` field is absent from the answer |
| `ANSWER_UNDECLARED_FIELD` | the answer carries a key the contract does not declare |
| `ANSWER_TYPE_MISMATCH` | an answer value's JSON type does not fit its declared space |
| `ANSWER_OUT_OF_SPACE` | a well-typed answer value is outside its declared space |
| `DEFAULT_NONCONFORMANT` | the envelope's `default` violates its own contract |

### 18.6 Conformance

Four corpus families in the shared [`wire-format-fixtures/`](./) corpus
(regenerated by the §12 `--emit-corpus` run; the emitter proves every law at generation time):

- **`elicitation-round-trip`** – decode with the `decoder`-named entry point (`elicitation` ⇒ the
  envelope codec, `elicitation-outcome` ⇒ the outcome codec), re-encode, assert byte-equal to
  `expectedFile`.
- **`elicitation-reject`** – decode with the named entry point; assert the error's code ==
  `expectedErrorCode` at a path starting with `expectedPath`.
- **`elicitation-answer-accept` / `elicitation-answer-reject`** (`decoder: "elicitation-answer"`) – 
  the `inputFile` is a `{ "answer": …, "contract": … }` conformance document (it carries no tree,
  so the `CONTRACT_UNKNOWN_NODE` probe does not apply); run the host's answer validation and assert
  acceptance, or the expected refusal.

Like §15's envelope families (and unlike the node/op families), these fixtures are **outside
`schema.json`'s scope** – the embedded `tree` payloads are already schema-described; the envelope's
own shape is normative here. F# (`Fuaran.UI.OpStream.Abstractions`) and TypeScript
(`@fuaran-ui/ops`) certify against these families; any further host certifies the same way.

---

## 19. Renderer URL-scheme floor (normative renderer obligation)

URL-valued slots – `DisplayKind.Image.src`, `InteractiveKind.Link.href`, the `Action.Navigate`
destination, and every other slot documented as carrying a URL – are **opaque strings on the wire**.
Since Phase 1536 the `Action.Navigate` destination is a `TextSource` rather than a string, and the
floor below applies to the string it RESOLVES to at dispatch time, never to the declaration (§3.6.21).
The decoder does not validate them, and this section does not change that: a URL that fails the
floor below is still a *valid wire document*, and a decoder MUST NOT reject it.

What this section adds is the other half of the contract. A **rendering host** – any host that emits
markup, or drives a live document, from a decoded tree – MUST apply the following floor to a
URL-valued string before it reaches an `href`, `src`, or equivalent navigation/fetch sink. This was
previously a per-host choice, which meant a tree vetted on one host was not thereby safe on another;
it is now an obligation. Hosts that only decode, re-encode, or transform trees are unaffected.

**The floor.** Given the slot's string value:

1. **Normalise the string exactly as the [URL Standard](https://url.spec.whatwg.org/) basic URL
   parser does before it parses anything**, in this order, ASCII-exact:
   1. Remove leading and trailing **C0 control or space** — every code point in U+0000–U+0020
      inclusive, not merely the whitespace subset ([URL §4.1 basic URL parser, step
      1](https://url.spec.whatwg.org/#concept-basic-url-parser)).
   2. Remove **all** U+0009 TAB, U+000A LF and U+000D CR from anywhere in what remains ([URL §4.1,
      step 2](https://url.spec.whatwg.org/#concept-basic-url-parser)). Note this second step is those
      three code points only — U+000B and U+000C are removed by step 1 at the edges and **kept** in
      the interior, matching the parser.

   Both are validation errors in the standard that nonetheless proceed, so the string the floor
   inspects is the string the browser will parse. An empty result is **accepted** and passed through
   (a same-page reference; the documented HTML behaviour).

   **Do not substitute the implementation language's native trim.** Every one differs from this rule
   and they differ from each other: measured across five hosts, `str.strip` also removes
   U+001C–U+001F while `.NET`, JS, Go and Rust do not, and JS alone leaves U+0085 NEL where the other
   four remove it — divergence in the one rule whose whole purpose is that a tree vetted on one host
   is safe on another. All five also over-remove non-ASCII whitespace (U+00A0, U+2028, U+1680,
   U+3000) that the parser keeps; going ASCII-exact ends both classes at once.
2. Determine the scheme: the substring before the first `:` that occurs **before** any `/`, `?`, or
   `#`. If no such `:` exists, the reference is *schemeless* – go to rule 5. Otherwise remove every
   character at or below U+0020 from the candidate and ASCII-lowercase it, so that obfuscations such
   as `java<TAB>script:`, `  javascript:` and `JAVASCRIPT:` all classify as `javascript`.
3. **Accept** the scheme if and only if it is one of `http`, `https`, `mailto`, `tel`, `ftp`, `sftp`.
4. **Reject** every other scheme. This is default-deny, not a denylist: `javascript`, `vbscript`,
   `file` and `data` are rejected because they are known execution or exfiltration vectors, and an
   unrecognised scheme is rejected because the floor cannot reason about it. Widening the accept set
   is an additive, per-host-coordinated change; narrowing it is not a wire-format change at all.
5. A schemeless reference is a relative reference and is **accepted** – *except* a
   **protocol-relative** reference, which MUST be **rejected**. A reference is protocol-relative when
   its first two characters are each `/` or `\`; that is, `//host`, `/\host`, `\\host` and `\/host`.
6. On rejection the host MUST NOT emit the original value. It either omits the attribute entirely or
   substitutes the literal `about:blank`; `about:blank` is recommended where the element would
   otherwise be invalid or lose its semantics.

**Rule 1's output is the value that gets emitted**, not the original string. An accepted URL carrying
an interior tab is therefore emitted without it. That is correct — it is what the browser would have
parsed anyway — but the emitted bytes differ from the input, which is a visible behaviour change and
the reason a host adopting this rule is making a breaking change.

**Rule 1 and rule 2 cannot disagree, and rule 2 needs no amendment.** Removal never reorders the
surviving characters, and none of the removed code points is `:`, `/`, `?` or `#` — so which
delimiter comes first is invariant and rule 2 selects the same candidate substring before and after
normalisation. Rule 2 then already discards everything at or below U+0020 from that candidate, so the
classification is identical either way: `java<TAB>script:` is refused under both readings.

**Rule 2's ≤U+0020 strip is deliberately stricter than the browser and MUST NOT be narrowed to
rule 1's TAB/LF/CR set.** `java<VT>script:` is refused by the floor and treated by the parser as a
relative path — an over-rejection, which is the safe direction. The two rules answer different
questions: rule 1 reproduces what the parser will see, rule 2 refuses anything that *could* be read
as a dangerous scheme.

**Positional tests are defined over the normalised form.** Any rule in this section that inspects a
URL string by character position — rule 5 is the first, and is not intended to be the last — operates
on rule 1's output. Without this, each new positional rule would independently reinherit the gap
between the floor's idea of the string and the parser's, which is exactly how rule 5 came to be
evadable by a single interior tab.

**Two deliberate divergences remain, both in the safe direction.** Rule 2 is stricter than the parser
(above). And because rule 1 is ASCII-exact, non-ASCII whitespace is no longer removed: a leading
U+00A0 now survives to rule 5, which sees `<U+00A0>` rather than `/` and **accepts** — matching the
parser, which also keeps it and resolves an ordinary same-origin path. That is a loosening relative to
a native trim, and it is the correct answer.

**Why rule 5 is part of the floor and not an edge case.** A protocol-relative reference carries no
scheme, so rules 2–4 never see it and the schemeless branch would admit it. But a browser resolves
it against the *current document's* scheme and lands on the named host – which is off-origin.
The same-origin intent that makes a schemeless reference safe simply does not hold for it. On a link
that is off-origin navigation the tree never asked for; on an image source it is an off-origin
request that leaks the referring URL. The backslash forms are included because WHATWG URL parsing
treats `\` as `/` for special schemes, so all four spellings resolve identically – a floor that
rejected only `//` would be trivially evaded.

Rule 1's normalisation is what makes rule 5 hold against the two evasions that defeated its
pre-normalisation form. Without step 1.2, `/<TAB>/host/x` has first two characters `/` and `<TAB>`,
so rule 5 read an ordinary relative reference and accepted, while the parser removed the tab and
resolved off-origin — and the same for LF, CR, and every mix of the four slash spellings. Without
step 1.1, a leading C0 control that is not whitespace (`<U+0001>//host/x`, `<NUL>//host/x`) survived
every native trim, pushed the two slashes out of positions 0 and 1, and reached the parser, which
removed it and resolved off-origin. Neither is script execution — rules 2–4 still classify
`java<TAB>script:` as `javascript` and refuse it — but both are off-origin navigation, or an
off-origin subresource fetch that leaks the referrer, from a tree that asked for neither.

**Case folding in render-time sanitisers (normative where it applies).** A host whose sanitiser
scans a **case-folded copy** of a string and then applies the resulting offsets to the **original**
MUST use an **ASCII-only** fold. Locale-aware and full-Unicode folds are not length-preserving –
U+0130 folds to two code points – so the two strings desynchronise and the host operates on the
wrong span: it removes the wrong bytes, leaves a fragment of the construct it meant to remove, and,
in a byte-indexed host, can split a multi-byte character and emit invalid UTF-8. The vocabulary such
a scan matches (element names, scheme names) is ASCII, so an ASCII-only fold loses no matches. A
host that folds and rescans without reusing offsets is unaffected.

### 19.1 The `embed` class — a stricter floor for a slot that EXECUTES (Phase 1111)

`DisplayKind.Embed.src` does **not** ride the accept set above. Everything else §19 governs is
fetch-and-display or navigate-on-a-click; an embed is fetch-and-**execute**, and the floor for it is
correspondingly narrower. A rendering host MUST apply this rule instead of rules 2–5 for that slot:

1. Normalise exactly as **rule 1** does, unchanged. That rule is what makes any positional or prefix
   test see the string the browser's parser will see, and sharing it is deliberate.
2. Determine the scheme exactly as **rule 2** does — same extraction, same ≤U+0020 strip, same
   ASCII-lowercase.
3. **Accept if and only if the scheme is `https`.** Reject everything else.
4. On rejection the host MUST emit the element with **no source attribute at all**. It MUST NOT
   substitute `about:blank`, and MUST NOT emit the original value.

**Two of the exclusions are things §19 accepts, and both are deliberate.** `http` is refused because a
document delivered over a channel any intermediary can rewrite is an intermediary's script running in
a frame this page created — a risk that does not arise when the same channel delivers an image. And a
**schemeless** reference is refused, which is the sharper departure: a relative reference names a
same-origin document, and a same-origin frame is exactly the shape where a document granted both
`AllowSameOrigin` and `AllowScripts` can reach its own frame ELEMENT and remove the sandbox attribute
from it. A host that wants to compose its own content has `Mount`; this kind is for the uncooperative
third party.

**The class admits no schemeless reference, so it needs no rule-5 analogue** — and that is a property
worth stating rather than an omission. Rule 5 exists because the schemeless branch would otherwise
admit a protocol-relative reference, and its two historic evasions were both positional. A class that
accepts exactly one scheme performs no positional test and cannot inherit that surface.

**Deployment-policy scoping is separate and also distinct.** Where a host applies a destination
policy, an embed's destination is checked under its own class — named `embed`, never `media`. A
composition that declared an origin for image egress has said nothing about which DOCUMENTS it is
willing to run, and a class that conflated the two would let the first declaration answer the second
question.

As everywhere else in §19, this is a RENDER-time obligation and not a wire constraint: a document
naming an `http` or relative embed source is a **valid wire document**, a decoder MUST NOT reject it,
and a host that only decodes, re-encodes or transforms trees carries the value through unchanged.

---

## 20. Decode determinism (normative)

> **Status: ratified.** The rules in §20.2 are binding on every conformant host, the corpus pins
> each of them with a `reject` fixture, and a host that answers differently is non-conformant. This
> section was PROPOSED from its first appearance until the ratification recorded in §20.5; the
> measured five-host matrix that motivated it is kept as history in §20.4 rather than deleted,
> because a host adopting these rules late will recognise its own row there.

§1 states the fundamental conformance property as byte-stable round-trip, and the corpus enforces it
per fixture. That property is silent about a narrower question: given **the same input bytes**, do
two conformant hosts produce **the same tree**, or the same rejection? For a small set of inputs they
did not — and because every host is individually self-consistent, the corpus could not see it. The
divergences are all at the **JSON syntax layer**, below the `$type` dispatch this document otherwise
specifies, which is why they escaped: §2 describes what a conformant *encoder* emits and, until this
section, never constrained what a *decoder* must refuse.

### 20.1 What a §20 row binds: an ENTRY POINT, not a host

A row below binds every **decode entry point** through which a host admits wire bytes — not the host
as a whole, and not one parser inside it. The distinction is not pedantry: it is the defect this
section met first.

The reference host carries **two** JSON parsers with different answers to the rows below. Its
structural decoder has one; the substrate library its secondary readers use — teleport bundles,
elicitation envelopes, op-stream entries, theme manifests, chart specs, contract cards — has another,
stricter one. A host-level claim ("this host refuses a leading `+`") is therefore not even
well-formed: it was true at one entry point and false at the other, and the matrix in §20.4 measured
whichever entry point the person taking the measurement reached for.

So, normatively:

1. A host **MUST** apply every §20.2 rule at **every** entry point that decodes wire bytes into a
   tree, an op, or a rule-12 structured payload — not merely at its primary `decodeNode` / `decodeOp`.
2. Where a host cannot route all of them through one parser — a vendored substrate package, a
   platform-supplied parser it does not own — it **MUST DECLARE** the divergent entry point and the
   rows on which it diverges, in its own conformance documentation, and the declaration is read as a
   **conformance gap** rather than as a second dialect. There is no profile under which two entry
   points of one host may answer a §20 row differently.
3. A conformance claim naming a host without naming its entry points is unfalsifiable, and this
   specification does not recognise one.

The reference host's own declaration is the worked example, and the shape of it is the argument for
the rule. Its policy decoder — the one every `decodeNode` / `decodeOp` call reaches — enforces all
eight rows. Its IDL-generated structural layer reads through the substrate's parser, which
**refuses** row 2, row 4 and three of row 3's four arms (`+1`, `.5`, `1.`), and **accepts** row 1,
row 3's leading-zero arm (`03`), row 5, and row 6 in all three shapes.

So the divergence is neither "the substrate is stricter" nor "it is looser": it is a *different
accept set*, arrived at by a parser written against RFC 8259 in one place and not another. That is
precisely why a host-level claim is not well-formed, and why the honest report is an enumeration
rather than an adjective. The reference host carries this list in the test that guards the two
decoders' agreement, so the declaration is executable rather than prose, and the gap closes when the
substrate and the policy parser are one parser — not by a refinement to either.

**The gap closed on 2026-10-22 (Phase 2286).** The reference host's two entry points are one parser
since then: its policy decoder carries no JSON parser of its own and reads through the substrate's
token reader, under this host's §21 values, as its structural layer does. The declaration above is
kept as the worked example, because the shape of it is the argument for the rule; the test that
carried it now asserts that the two entry points agree on every §20.2 row and on each §21 bound at
and past its value, and fails if a second parser returns. Closing it moved the reference host's
answers on two inputs, both now the substrate's: row 7 and the §2 rule 5 integer past 2⁵³, each a
refusal, amended here in the same change-set across every host.

### 20.2 The rules

Each row is `INVALID_JSON` in the §6 envelope unless stated otherwise, with `Path` naming the
position at which the rule was breached. None of them can be reached by a conformant **encoder**:
every input class below is one no host can emit, which is why ratifying them costs no legitimate
document. That is the test a further row must meet.

| # | Input class | Required answer | Why |
|---|---|---|---|
| 1 | A **repeated member** in one object (`{"id":"a","id":"b"}`) | **`INVALID_JSON`** at the object's path | see §20.3 |
| 2 | **Content after the root value** (`{…}garbage`) | **`INVALID_JSON`** | §1: a wire artefact is a single JSON document. Requiring end-of-input closes an obvious framing ambiguity |
| 3 | A number token outside the **RFC 8259 grammar**: leading `+` (`+1`), leading zero (`01`), no integer part (`.5`), no fractional digits after the point (`1.`), no digits after the exponent (`1e`, `1e+`) | **`INVALID_JSON`** | RFC 8259 does not permit them. A host that reaches its platform's number parser without a grammar check will accept some arbitrary subset of them, differing per platform |
| 4 | A **bare `NaN` / `Infinity` / `-Infinity` literal** | **`INVALID_JSON`** | RFC 8259 forbids them as bare numbers. §7's quoted sentinels are the specified representation and are unaffected |
| 5 | A **raw C0 control character** (`U+0000`–`U+001F`) unescaped inside a string | **`INVALID_JSON`** | RFC 8259 requires them escaped; §2 rule 6 requires a conformant encoder to escape them. A host that passes them through admits bytes its own encoder cannot produce |
| 6 | An **unpaired surrogate** — a `\uD800`–`\uDBFF` escape not followed by a `\uDC00`–`\uDFFF` escape, or a `\uDC00`–`\uDFFF` escape not preceded by one | **`INVALID_JSON`** | see §20.3 |
| 7 | An **overflowing exponent** (`1e999`): a number token whose value lies outside the finite double range | **`INVALID_JSON`** | amended by Phase 2286 (2026-10-22) from an accept; see below |
| 8 | A **§7 sentinel string** (`"NaN"` / `"Infinity"` / `"-Infinity"`) at a typed float slot | **accepted**, decoding to the float | §7. Restated here because it was measured with the rows above; see §20.4 |

**Row 7 was amended by Phase 2286 (2026-10-22).** It was ratified as an **accept** — `1e999`
decoding to the IEEE-754 infinity a finite decimal overflows to — because all five hosts agreed and
the row was therefore unspecified rather than divergent. It is now a refusal, and it meets the
admission test above: the wire's value model has no non-finite float, §7's quoted sentinels are the
only spelling a conformant encoder writes for an infinity, so no encoder can produce the token, and a
host that admitted it held a value its own encoder renders as a different document. The reference
host's substrate grammar refuses it at every entry point (a value outside the finite double range is
a malformed number there), and the row now says what every entry point answers. An UNDERFLOWING
exponent (`1e-999`) is unaffected: its value is the finite double zero. Row 4 still refuses the
bare literals, and row 8 still reads the quoted sentinels. The corpus pins the refusal as
`reject-json-number-overflow-exponent`.

**Repair is not decode, and §28 is where it lives.** Ratifying row 2 changed what the reference
host's *parser* does with a surplus closing brace: it refuses now, where before it stopped at the root
value and silently ignored the remainder. For a while that host then re-admitted such a document
through a repair pass inside its default decode. Phase 1923 took that pass out of decode: **every
decode entry point is strict** (§28.1), and the two repairs that host carried are now a separate,
specified function — `repair`, with a closed catalogue of named repairs (§28.2) — that a caller
invokes deliberately and whose every repair is named in its result. A host that keeps an opt-in
lenient posture defines it as `repair` followed by the strict decode, and never makes it the default.
So a §20 row is answered by the decoder, always; what `repair` makes of the same bytes is a
different act with a different, attributed result.

**Rows 3 and 6 are enforced on the way down**, per the same principle §21.2 rule 4 states for depth:
a grammar check applied after a platform parser has already accepted the token measures that
parser's dialect rather than this one, and a surrogate check applied after a string has been
assembled cannot tell a pair from two lone halves.

### 20.3 Why two of the rows are the serious ones

Rows 2–5 and 7 differ on whether a document is *accepted*; a disagreement there is loud, and the
stricter host simply refuses to proceed. **Duplicate keys (row 1) and unpaired surrogates (row 6)
differ on what the document MEANS**, silently, with no error anywhere.

**Duplicate keys.** A host that vets a tree and a host that renders it can be looking at two
different trees derived from identical bytes — `{"href":"https://ok","href":"javascript:…"}` is a
different document to a first-wins reader than to a last-wins one. That is a smuggling primitive,
not merely an inconsistency. Rejection is the only answer that cannot silently differ: both
first-wins and last-wins are defensible, so a host that picks the other one is wrong in a way
nothing detects. Last-wins was the fallback had rejection proved incompatible with some host's
parser shape; it did not. First-wins was never recommended even though the reference host did it,
because it was the minority behaviour and it was **emergent, not designed** — its object parser
accumulated entries in reverse and folded them into a map that lets later list entries win, so the
reversal left the *first-parsed* key standing.

**Unpaired surrogates.** A lone `\uD800` has no Unicode scalar value, so every host must invent
something: two lower it to `U+FFFD` (losing the distinction between a lone surrogate and a genuine
replacement character), two keep it in their UTF-16 string type (where it cannot be UTF-8 encoded),
and one keeps it and then raises an **uncatchable-by-contract** encoding error at the first
canonical-bytes boundary — a hash-chain append, a teleport bundle — rather than at decode. So the
same bytes yield three different trees and one deferred crash, and the crash lands in a component
that is not the decoder and cannot return a `DecodeError`. Refusing at decode is the only answer
that keeps §6's promise: **every wire-shape violation surfaces as a structured, recoverable error**.
It costs nothing legitimate — §2 rule 1 has a conformant encoder emit literal UTF-8, so a lone
surrogate is unreachable from any valid value.

Both rows are added to every host's decoder-fuzz alphabet, not only to the corpus: a stored fixture
pins the one vector it carries, and the class is larger than its vectors.

### 20.4 The measured matrix, kept as history

The behaviour that motivated this section, across the five codec hosts, before ratification. It is
retained because a host adopting §20 later will recognise its own shape here, and because the
`(ref)` column is the record of a reference implementation being the outlier.

| Input | F# (ref) | TypeScript | Python | Go | Rust |
|---|---|---|---|---|---|
| Duplicate object key (`{"id":"a","id":"b"}`) | **first** wins | last wins | last wins | last wins | last wins |
| Content after the root value | accepted | accepted | **rejected** | **rejected** | accepted |
| Overflowing exponent (`1e999`) | → `Infinity` | → `Infinity` | → `Infinity` | → `Infinity` | → `Infinity` |
| Leading `+` on a number (`+1`) | accepted → `1` | accepted → `1` | **rejected** | **rejected** | accepted → `1` |
| Bare `NaN` / `Infinity` literal | rejected | rejected | **accepted** | rejected | rejected |
| Raw C0 control character in a string | accepted | **rejected** | **rejected** | **rejected** | **rejected** |
| Unpaired `\uD800` escape | kept | kept | kept, crashes on encode | → `U+FFFD` | → `U+FFFD` |
| §7 sentinel string at a typed float slot | accepted | accepted | accepted | accepted | accepted |

**The last row WAS a round-trip hole, and every host's CODEC closed it before this ratification.**
§7 requires a decoder to accept the quoted `"NaN"` / `"Infinity"` / `"-Infinity"` sentinels at a
float slot, and every host *emits* them. Two hosts did not accept them at every such slot, so a
non-finite value encoded by one host did not decode on those hosts at all — a host emitting bytes
its own decoder refused. Unlike the rows above this was a §7 conformance defect rather than an open
question, and it needed no spec decision, which is why it closed on its own while the rest stayed
open.

That row is a re-measurement, taken per **slot class** rather than at one slot, because the two
lagging hosts each accepted the sentinels at *some* float slots and not others — a fix designed from
one slot would have been a fix for one slot. The classes measured on all five hosts, with all three
sentinels: a typed float scalar, a typed float nested in a shape, an optional typed float, a float
inside a coordinate pair, a float behind a `Binding`'s `Static` envelope, and an element of a float
**sequence**. All five hosts accept at every one of them, `decode → encode → decode` closes, and the
canonical bytes agree.

Two properties of that fix are worth stating, because a later host will have to reproduce them:

- **A float slot widens; an integer slot does not.** §7 constrains an integer slot and says nothing
  about sentinels there, so `"Infinity"` at an integer slot stays a `WRONG_TYPE` on every host. Both
  lagging hosts reached their integer slots through a separate gate, so the widening could not leak
  into them — worth checking rather than assuming, in a host where one function serves both. A
  non-sentinel string (`"banana"`) at a float slot stays a `WRONG_TYPE` everywhere too: the accept
  set widens by exactly three strings.
- **The decoded value is the FLOAT, not the sentinel string.** §7 says `JString "NaN"` → NaN, and
  the distinction is observable: the bare overflowing literal `1e999` then decoded to an infinity
  (row 7, before Phase 2286 made it a refusal), so a host that answered a re-decode of its own canonical output with a string would hand
  a consumer a float the first time and a string the second. Byte-stability alone does not catch
  that.

The corpus pins it with three fixtures rather than one, and they are ACCEPT cases rather than
rejects: the defect was a *conformant* document being refused, so what needs pinning is that it
decodes. Three, because the per-slot-class measurement found the lagging hosts accepting at some
float slots and not others, so "this host accepts the sentinels" was never a well-formed claim. One
per distinct decoder path: `drawing-nonfinite-sentinels` (all three sentinels at typed float
scalars, plus one at a coordinate nested inside a shape), `spark-nonfinite-sentinel` (elements of a
float **sequence**, among finite neighbours), and `metric-nonfinite-sentinel` (behind a `Binding`'s
`Static` envelope — the one class every host already handled, pinned so that stays a fact rather
than an assumption). The integer boundary keeps its own pins: the corpus's integer controls go on
refusing.

Landing them needed the reference host's **IDL-generated structural layer** first, which is a second
decoder inside that host and one a codec fix does not reach: every node fixture must also decode and
re-encode byte-identically through it, and its float primitive modelled a finite double only, in
both directions. So a fixture pinning §7 would have failed the reference host's build on a defect in
a different layer from the one it was pinning — the same shape the corpus met when a UI vocabulary
addition reached the fixtures ahead of the IDL. The order that worked then worked again: IDL first,
fixture second. The generated float slot emits the sentinel and reads it back, and the generated
JSON schema admits it at a float slot and still refuses it at an integer one. The hosts' generative
decoder-fuzz legs — where the hole was found in the first place — keep running beside the fixtures
rather than in place of them.

### 20.5 The ratification, and why it takes no version step

**What ratification changed.** Rows 1–6 moved from proposed to binding, rows 7 and 8 from
unspecified-but-agreed to specified. Rows 5 and 6 are **new** rows, not present in the proposal:
they were found by a later scan measuring the same entry points against a wider input set, and they
belong here because they have the shape rows 1–4 have — an input no conformant encoder can produce,
on which the hosts silently disagree. §20.1 is likewise new, and is the correction of a framing
error in the proposal rather than an addition to it.

**No profile step, and no language-revision step.** §15.4 classifies a change by what it does to the
**authoring vocabulary**: an added kind/case/field is a minor step, a removed or renamed one a
major. A §20 row narrows the **decode accept set** and touches the authoring vocabulary not at all.
Concretely: the set of documents a conformant **encoder** can produce is byte-for-byte unchanged, so
every existing artefact, fixture, op-stream record and teleport digest is unaffected, and profile
negotiation — which asks what an emitter *authored* — has nothing to negotiate. Bumping `core@1.0`
to `core@1.1` would assert a capability that does not exist and would silently invalidate the
implicit profile every un-enveloped artefact carries; bumping the 0.2.x language revision would
assert a canonical-bytes change that did not happen. The wire stays **`core@1.0`, language rev
0.2.0**.

That is a decision rather than an omission, and it is worth stating what *would* have needed a step:
a row that refused an input a conformant encoder CAN emit. There is no such row here, and §20.2's
preamble makes that the admission test for a further one — which is also why a row cannot be added
by a host discovering it is stricter than its peers.

**What the corpus carries.** Fourteen `reject` fixtures at ratification, and every one of them is a
one-character corruption of a fixture the corpus ALREADY certifies as canonical — `nodes/markdown-1.json` or
`nodes/skel-1.json`. Phase 2286 added two, each a one-token corruption of `nodes/metric-1.json` and
`nodes/custom-1.json` on the same principle. That is deliberate: each vector's "corrected twin decodes" is then pinned by an
existing round-trip fixture rather than by a near-duplicate added beside it, and the twin is named in
each fixture's description so repairing the named defect visibly reproduces those bytes.

| fixture | row |
|---|---|
| `reject-json-duplicate-key` | 1 |
| `reject-json-trailing-content` | 2 |
| `reject-json-number-leading-plus`, `-leading-zero`, `-no-integer-part`, `-trailing-point`, `-empty-exponent` | 3 |
| `reject-json-bare-nan` | 4 |
| `reject-json-raw-control-char` | 5 |
| `reject-json-lone-high-surrogate`, `-lone-low-surrogate`, `-surrogate-pair-split` | 6 |
| `reject-int-slot-fractional`, `reject-int-slot-out-of-range` | §7.1 |
| `lenient-1521-int-slot-integral-float` | §7.1 (the ACCEPT side) |
| `reject-json-number-overflow-exponent` | 7 (Phase 2286) |
| `reject-json-integer-beyond-int53` | §2 rule 5 (Phase 2286; was the lenient `lenient-1521-payload-integer-beyond-int53`) |
| `custom-nonascii-keys`, `metric-float-1e17` | §2 rules 2 and 5 (round-trips) |

Note that five of those go beyond one vector per row. Rows 3 and 6 are CLASSES, not examples: a
grammar check that refuses `+1` and admits `01` is a different implementation from one that refuses
both, and a surrogate check written as "a high must be followed by a low" passes a lone LOW and
passes a pair whose halves are separated. A family of refusals is also silent about the accept side,
which is where the `lenient-` vector and the two round-trips come in — §7.1 refuses `2.5` and
must still accept `2.0`, and §2 rule 5's boundary is only observable from a document that sits on it.

**What ratification cost each host.** Rows 1–6 are each a decoder-visible **breaking change** for at
least one host, in the narrow sense that a document some host used to accept is now refused. The
§11 coordination is therefore the ordinary one — spec, corpus, encoder, decoder, every host, one
change-set — with one deliberate ordering: the fixtures land **with** the reference hosts and are
reported by name as pending on the remaining hosts until those hosts adopt, rather than landing
ahead of every host and turning five builds red for a rule none of them had yet. A fixture the
corpus carries and a host has not adopted is a named, dated, tracked gap; a fixture nobody carries
is not a rule at all.

---

## 21. Resource limits (normative)

§6 promises that every wire-shape violation surfaces a **structured, recoverable** error, never a
throw. That promise held on *semantics* — a wrong-typed field, an unrecognised discriminator — and
was silent on *shape*. A decoder for this format is a recursive descent over a recursive document,
and nothing in §1–§20 bounded the recursion. A payload of a few hundred kilobytes consisting only of
`[[[[[…` — two bytes per level — drives a host off the end of its stack, and that is **not** a
`DecodeError`. On several host languages it is not even a catchable condition: the .NET
`StackOverflowException` cannot be caught and terminates the process outright, and Python's
`RecursionError` and JavaScript's `RangeError` escape a decoder that catches only its own error
type. Any host decoding untrusted input therefore had a one-request remote kill — and this document
mandated it, because rule 12 required structured payloads to round-trip "at any nesting depth".

This section closes that. The limits below are **part of the format**, not a per-host deployment
choice: a document within them is a valid wire document that every conformant host MUST be able to
decode, and a document beyond them is one that every conformant host MUST refuse, with the same
typed error.

### 21.1 The limits

| Limit | Value | Bounds |
|---|---|---|
| **max node depth** | **24** | NODE nesting – the longest root-to-leaf chain of `Node` objects, the root counting as 1. |
| **max JSON depth** | **256** | SYNTACTIC nesting – the depth of the underlying JSON document; every `{` and `[` counts, whether it carries a node, a spec, or a rule-12 payload. |
| **max string length** | **1 048 576** | **Unicode code points** in a single decoded JSON string — see §21.6. |
| **max array length** | **100 000** | Elements in a single JSON array, and members in a single JSON object. |
| **max total nodes** | **100 000** | `Node` objects in one document, summed across the whole tree. |
| **max document bytes** | **33 554 432** | UTF-8 bytes of the whole input document — see §21.7. |
| **max expr nodes** | **512** | `ColExpr` nodes in ONE expression — a `Binding.Expr`'s expression (§3.3.2), or an expression a `Binding.Transform` pipeline embeds — see §21.8. |
| **max skeleton rows** | **10 000** | The value of ONE `Skeleton` node's `rows` slot (§3.2) — see §21.9. |

**Why node depth and JSON depth are two numbers and not one.** They are not derivable from each
other in either direction. One tree level costs several JSON levels — a `Box` costs three (the node
object, its `children` array, the child object) and the worst-shaped kinds about five — so a single
figure cannot express both. More importantly they bound different things: a rule-12 structured
payload position nests freely *within* one node and consumes no node depth at all, so the node bound
does not constrain it and the syntactic bound is the only thing that does. 256 is chosen so that it
comfortably admits a maximally-deep tree of any kind shape with payload room left over — a host must
never report a node-depth breach as a syntax-depth breach, because that diagnosis sends the author to
repair the wrong thing.

**Why a total-node bound is needed once depth is bounded.** Depth, string length and array length
together still admit a document that is hostile by being **wide**: 24 levels of 100 000 siblings is
within every other limit. Its cost is linear in the input, but the constant is not — a decoded tree
is far larger in memory than the bytes that produced it.

**What these limits do not bound.** The first five bound *structure*; **max document bytes** bounds
size, and §21.7 records why the format needed both. A host still owns its transport-level cap (a
request-body limit) separately and MAY set it tighter, per rule 6. The two remain complementary: a
size limit cannot express "not more than 24 levels deep", and a structural limit could not express
"not more than 8 MB" — which is exactly the gap §21.7 closes, at the value this paragraph had been
naming rhetorically since the section was written.

### 21.2 Host obligations

1. A conformant host **MUST accept** any document within every limit above. Refusing one is not
   conservatism, it is non-conformance: a tree vetted on one host would not be decodable on another.
2. A conformant host **MUST refuse** any document exceeding any limit above, with a `LIMIT_EXCEEDED`
   error in the §6 envelope. `Path` names the position at which the limit was breached; `Message`
   names the limit and the observed value, so an author repairing the document knows which bound to
   come back under. A limit breach **MUST NOT** be reported as `INVALID_JSON` — the input is
   well-formed and merely too large to walk, and calling it malformed is an actively wrong diagnosis.
3. The refusal **MUST NOT** be an exception, a panic, a process exit, or any escape from the host's
   declared error type. This is the obligation the section exists for, and the one a host is most
   likely to satisfy partially: catching a language-level recursion error is **not** equivalent to
   counting depth, because in at least one host language the condition is not catchable at all, and
   in others it is catchable only outside the decoder's own error contract.
4. The bound **MUST be enforced on the way down**, before the recursion that would breach it — never
   detected afterwards by measuring the structure that was built. A check that runs after the walk it
   is meant to bound has already paid the cost it exists to refuse, and on a host with a hard stack
   limit it never runs at all.
5. **Every walk over a decoded tree is subject to the node-depth bound, not only the decoder** —
   validation, transformation, cost accounting, and rendering alike. A document that decodes must not
   be able to kill a later stage. Where a host's walk has a signature that cannot express refusal (a
   total `tree -> markup` renderer, say), it MUST still bound the walk rather than recurse, and MUST
   make the truncation observable in its output rather than silently emitting a shortened tree.
6. A host **MAY** apply a **tighter** operational ceiling than the values above — a per-tenant node
   budget, for instance. A tighter ceiling is deployment policy, not a conformance claim: the host
   MUST document it, and MUST NOT describe a document it refuses under a tighter ceiling as
   malformed.

### 21.3 Amendment to rule 12

Rule 12's "faithfully at any nesting depth" is amended by this section to "faithfully at any nesting
depth within the §21 limits". Nothing else about rule 12 changes: within the bound the round-trip
guarantee is exactly as strong as it was, and the key-ordering, number and no-null rules are
untouched.

### 21.4 How the values were chosen

The node-depth figure is the only one derived from measurement rather than judgement, and it is the
tightest, so the derivation is recorded rather than asserted. Each walk in the reference (F#) host
was bisected for its true overflow depth, with the guards raised out of the way, on a thread with an
explicitly-sized 1 MB stack — the platform default — in both build configurations. Because a stack
overflow terminates the process, each probe ran as its own process; the figures are the deepest
level that survived.

| Walk | Optimised | Unoptimised | Unit |
|---|---|---|---|
| JSON parser | 2 095 | 805 | JSON nesting |
| structural node decoder | 186 | 31 | tree nesting |
| canonical encoder | 348 | – | tree nesting |
| pre-emit validator | 294 | 151 | tree nesting |
| server-side renderer | 67 | 30 | tree nesting |

Depth scales linearly with stack size (512 KB / 1 MB / 4 MB gave 31 / 67 / 285 for the renderer), so
these are genuine per-frame costs rather than an artefact of one stack size. The **binding
constraint is the server-side renderer** at roughly 15 KB of stack per node level optimised and 34 KB
unoptimised — its per-kind dispatch is one large function whose frame carries every branch's locals.
**24** is the largest round figure that keeps a real margin on that walk in *both* configurations. A
larger figure was rejected deliberately: 32 fits the optimised build comfortably but is past the
unoptimised renderer's and unoptimised decoder's budget, which would leave the guard working only in
the configuration hosts ship and not in the one they debug — and a guard with a hole is worse than a
smaller limit, because it reads as covered.

For scale, the deepest tree in this corpus is 3 levels, and a deliberately deep application tree
(dashboard > grid > card > stack > tabs > panel > split > disclosure > form > field) reaches about
16. Other hosts' per-frame costs will differ; the limit does not, because it is a protocol number.
A host that measures a *tighter* budget than 24 on some walk of its own should bound that walk
by §21.2 rule 5 rather than propose a smaller wire limit.

### 21.5 Conformance status

The reference (F#) host enforces **every limit in §21.1** — the document-bytes ceiling of §21.7 at
the parse entry point, before any allocation, and the string bound in §21.6's code-point unit.
Specifically: the JSON-level bounds — syntactic depth, string length, array length (applied to an
object's members as well as an array's items) and document bytes — are enforced by the substrate's
limited parse, on the way down, with **this host's values** (Phase 2286: the host passes its own
limits record to the substrate's reader and carries no parser of its own). The host-side figures
remain the protocol numbers; the substrate states no wire's limits. A breach is reported at the
breach's path (§21.2 rule 2). Its structural decoder enforces the
node-depth and total-node bounds; its **op** decoder enforces the same node-depth figure over
`TreeOp.Batch` nesting, counted on its own axis; and — per rule 5 — its pre-emit validator, its
server-side renderer and its interaction-cost accounting each enforce the node-depth bound on their
own walks, the renderer by the visible-marker route rule 5 allows for a total signature.

The two VALUE bounds sit at the slot that reads them rather than on a walk: §21.8's expression count
in the `Expr` binding arm, §21.9's row ceiling in the `Skeleton` spec decoder, each after the §7.1
integer read and never before it (the composition order §7.1 states). Counting the enumeration in
prose is deliberately avoided here — a stated count is one more thing a new limit must remember to
move, and §21.1's table is the enumeration.

**A note for implementers, because it cost this host a second pass.** Bounding the node decoder is
not sufficient. `TreeOp.Batch` makes the *op* decoder self-recursive on a separate axis, and the
syntactic bound looks like adequate cover for it (two JSON levels per Batch level, so 256 admits only
about 127) — it is not. On the reference host, 2.6 KB of 100 nested Batches killed the process with
every other bound already in place. Enumerate every recursive entry point, including the ones whose
recursion is over ops rather than nodes.

**And the note earned its keep: `TreeItem` (Phase 1120) is a THIRD axis, arriving the same way.** A
`Tree`'s rows nest inside ONE node, so the node bound cannot see them at all however deep they go,
and at roughly two JSON levels per row the syntactic bound is not reached either — the same two
false comforts, at a new slot. A conformant host MUST bound item nesting **on its own axis**, counted
from the root row list, and MUST refuse a breach with `LIMIT_EXCEEDED` on the way down.

**The FIGURE is `max node depth`, reused rather than a sixth limit minted.** These frames cost what
the node decoder's frames cost, so a second number would be two figures for one per-frame budget and
every host would have to carry both. That is the same choice the op axis made, for the same reason.
The rule generalises past both: *any* self-referential record this format grows is bounded by that
figure on its own axis, and a new one is a conformance obligation on the day it lands rather than a
limit row added later.

**The four remaining hosts have since adopted them.** What follows is the record of what each was
found doing beforehand — kept rather than deleted, because the four failed in four different ways and
a host adopting §21 later will recognise its own shape here. The measurements are the ones the
adoption was designed against.

- **TypeScript** – `parseValue` / `parseObjectValue` / `parseArrayValue` were mutually recursive with
  no counter, and neither the parser nor the `decodeNode` entry point wrapped the walk in a
  `try`/`catch`. The engine's `RangeError` is catchable in principle but is not part of the declared
  `Result` contract, so it escaped the decoder as a throw. *Fixed: the parser counts depth and the
  parse error carries a flag distinguishing a limit breach from a syntax error, so the decoder can
  honour rule 2.*
- **Python** – `decode_node` caught `ValueError` around `json.loads`, and CPython raises
  `RecursionError` on deep nesting, which is not a `ValueError`. It escaped the same way. *Fixed:
  the parse is wrapped to catch `RecursionError` as `LIMIT_EXCEEDED`, and the shape bounds run over
  an explicit stack — a recursive checker would be the bug it is checking for.*
- **Go** – measured, and the finding is that Go does **not** crash: its goroutine stacks grow, and
  `encoding/json` applies its own syntactic nesting cap first, so a hostile document is refused
  rather than fatal. Two conformance defects remain. The cap sits at the JSON nesting the standard
  library enforces, not at §21.1's figures — a node tree decodes happily at 1 000 levels and is
  refused only around 4 000, and nested `Batch` around 5 000 — so Go **accepts documents rule 1
  requires every host to refuse**. And when it does refuse, it reports **`INVALID_JSON`**, which
  rule 2 explicitly forbids: the input is well-formed and merely too deep, so that diagnosis sends
  an author to repair the wrong thing. Go therefore needed the limits and the code, not a crash fix.
  *Fixed: the walk state is THREADED rather than package-level — its decoders can be called
  concurrently, so shared counters would be a data race — and the syntactic bound is checked on the
  raw text BEFORE parsing, so the standard library's own cap can no longer refuse a document as
  malformed before §21 refuses it as too large.*
- **Rust** – measured, and it is the worst case in this table: its hand-rolled `parse_value` /
  `parse_object` / `parse_array` are unbounded mutual recursion, and a Rust stack overflow **aborts
  the process** — not a catchable condition, and rule 3's exact prohibition.

  **It cannot decode a document rule 1 says it MUST accept.** Bisected on the default main-thread
  stack, the deepest surviving node-decode depth is **7 unoptimised / 102 optimised**, and nested
  `Batch` **22 / 296**; bare syntactic nesting reaches 917 / 3 176. The node figure is the one that
  matters: §21.1 sets max node depth at **24**, so the unoptimised Rust host dies on a
  *conformant* document, three times under the limit, in the configuration its developers build in.

  This is a per-frame-cost problem and **a depth counter alone does not fix it**. A guard at 24
  would never be reached unoptimised, because the process is gone at 8. Per §21.4 the limit is a
  protocol number and does not move for one host's frame size, so the work is to make the Rust
  decode walk cheaper per level — or to stop using the call stack for it — and *then* to add the
  guard. Recorded here rather than left to be rediscovered, because the obvious reading of "port
  the guard" underestimates this host specifically.

  *Fixed, and the frame came first.* Its kind dispatch was one match over the whole vocabulary, and
  in an unoptimised build a function's frame reserves space for every branch's locals, so each level
  of the recursion carried the entire vocabulary's worth of stack — about 128 KB. Split into small
  groups called in sequence, one level now costs a fraction of that: the same measurement clears 90
  levels on both axes, against a limit of 24. The guard was added after, because until the frame
  shrank it could not be reached.

**Method, so the figures above can be re-derived rather than trusted.** Each host was driven with
generated documents of increasing depth — nested `Box` nodes for the node axis, nested `Batch` for
the op axis, bare `[[[…` for the syntactic axis — and the deepest surviving depth found by
bisection, one process per probe because an overflow terminates the process. The same shape as
§21.4's F# derivation, and worth repeating on any host before it adopts a figure.

Bringing each into line is a per-host change against this section, not a spec question.

**All five hosts now enforce §21, and the corpus carries the family.** The status list above is
history: TypeScript, Python, Go and Rust adopted the limits alongside the reference host, each
bounding its parser, its structural decoder and its **op** decoder on separate axes.

**The fixtures are STORED, not generated — the expense this section anticipated turned out to be
misjudged.** The reasoning was that the smallest input breaching the *smallest* limit runs to
hundreds of kilobytes. That is true only of the two LINEAR limits: a max-string or max-array vector
really is about a megabyte. The bound that matters for the recursion class is **node depth**, and it
is breached far more cheaply — a 25-level node chain is about 3 KB, nested `Batch` under 1 KB, bare
syntactic nesting under 1 KB. So the depth family stores comfortably, needs no generator vocabulary
in the manifest, and runs on the reject machinery every host already implements.

The two linear limits stay **host-local tests** rather than corpus fixtures, deliberately: a
megabyte of `"aaaa…"` committed to a shared repository to assert one integer comparison is a poor
trade, and unlike the depth bounds it is not a recursion hazard. Each host asserts them in its own
suite.

Four fixtures, and note that one of them is an ACCEPT case:

| fixture | what it pins |
|---|---|
| `limit-node-depth-at-max` (node-round-trip) | a tree at EXACTLY 24 levels **decodes**. Rule 1, and the half hosts actually failed — two of the five aborted the process here |
| `reject-limit-node-depth` | 25 levels → `LIMIT_EXCEEDED` |
| `reject-limit-op-depth` | 25 nested `Batch` → `LIMIT_EXCEEDED`, the separate op axis |
| `reject-limit-json-depth` | 257 levels of bare nesting — one PAST the limit → `LIMIT_EXCEEDED`, not `INVALID_JSON` |
| `reject-limit-json-depth-at-max` | 256 levels — exactly AT the limit. Fails on shape, and must not be a limit breach |

**Every boundary is now pinned from both sides, on all three axes.** The syntactic pair above is the
last to land, and it is worth recording what it took, because the divergence it closed was invisible
until a fixture sat exactly on the line.

When the depth family first landed, the hosts disagreed by one level: four refused 257 while the
reference host accepted 257 and refused 258. §21.1 is not ambiguous — 256 levels are admissible and
257 are not — so this was an off-by-one in one implementation, not an under-specification. The cause
is worth naming because any host can reproduce it: its parser tested the depth **after** deciding the
composite was empty, and an empty `{}` / `[]` returns without ever incrementing the counter. The
innermost level of a `[[[…]]]` payload is always the empty one, so exactly one level went unmeasured.
Test the bound **before** the empty-composite arm; §21.1 counts every `{` and `[`, empty or not.

The at-the-limit fixture is the guard against the same class in the other direction. It expects a
SHAPE error, not a limit breach — so a host whose bound sits one level too tight answers
`LIMIT_EXCEEDED` there and fails. That is rule 1 expressed in the only form the reject machinery can
express it for a syntactic bound, and a family of refusals alone would not have caught either
version of the off-by-one.

### 21.6 The string-limit UNIT is Unicode code points (normative)

§21.1's max-string-length row said "characters", and **"character" is not a unit**. Measured, the
five hosts counted in three: two counted UTF-16 code units, one counted Unicode code points, one
counted UTF-8 bytes, and one did not enforce the bound at all. A 600 000-character CJK string is
600 000 code points, 600 000 UTF-16 units and 1 800 000 UTF-8 bytes, so three hosts accepted it and
one refused it — rule 1 and rule 2 breached simultaneously, by hosts each of which believed it was
enforcing the same number.

**The unit is the Unicode code point** — a Unicode scalar value, since §20.2 row 6 makes an unpaired
surrogate a decode error, so every code point in a conformant document is a scalar value. A
surrogate **pair** counts as **one**. Neither of the other two candidates survives the requirement
that a limit be a property of the format:

- **UTF-16 code units** make the bound depend on a host's internal string representation. An astral
  character would cost twice what a BMP character costs, on the two hosts whose strings happen to be
  UTF-16 and on no others, so the *same document* would sit inside the limit on three hosts and
  outside it on two.
- **UTF-8 bytes** make the bound depend on the alphabet the author writes in. A Latin document and a
  CJK document of identical length would get different allowances — the limit would refuse a
  Japanese string a third the length of the English one it accepts, which is not a defensible
  property for a protocol number.

Code points are the only unit that is a property of the *text*. The cost is that a host whose native
length is UTF-16 units must count rather than ask, which is one branch in the accumulation loop it
already runs, and a host whose native length is bytes must do the same.

**Count it on the way down**, per rule 4: the bound exists to refuse a hostile string before it is
built, and a check on the finished string has already paid the allocation it exists to refuse. A
host counting after the fact is enforcing a different limit from the one specified, on an input the
specification says it must never have assembled.

**The boundary is pinned from both sides, and the vectors are host-local.** Per the fixture note
above, the two linear limits stay host-local tests rather than corpus fixtures — a megabyte of
`"aaaa…"` committed to a shared repository to assert one integer comparison is a poor trade. Each
host asserts four cases in its own suite: a string of exactly `max` BMP code points **decodes**; one
of `max + 1` is refused with `LIMIT_EXCEEDED`; a string of exactly `max` astral code points (each
two UTF-16 units, four UTF-8 bytes) **decodes**, which is the case a UTF-16-counting or byte-counting
host fails; and one of `max + 1` astral code points is refused. A host that ports only the first two
has not changed its unit and will not notice.

### 21.7 Max document bytes (normative)

The five structural limits **compose multiplicatively**, and a document that respects every one of
them can still be arbitrarily large: 100 000 array elements each holding a 1 048 576-code-point
string is inside every bound in §21.1 and is a hundred gigabytes. Each individual check refuses
nothing, because each individual check is satisfied. The structural limits bound the *shape* of the
walk; nothing bounded its *total*.

**A conformant host MUST refuse a document whose UTF-8 encoding exceeds 33 554 432 bytes (32 MiB),
with `LIMIT_EXCEEDED`**, and MUST do so **before parsing** — the check is one comparison on the
input's length, so a host that defers it has chosen to allocate the document twice for no benefit.
`Path` is `$`; the breach is a property of the document, not of a position in it.

**Why 32 MiB, and why the first candidate was wrong.** This figure is constrained from BELOW by
`max total nodes`, and getting that backwards is easy: 8 MiB looks generous beside a 1 MiB string
bound, and it is — until you notice that a document at exactly 100 000 nodes is about 8 MB of small
nodes. An 8 MiB ceiling would therefore have refused a document rule 1 requires every host to
ACCEPT, quietly lowering `max total nodes` while leaving its stated value in the table above. (Found
by the reference host's own at-the-limit node test, which is the shape of evidence a protocol number
should be chosen against; the *inverse* of this constraint is why §21.5's at-the-limit fixtures
exist.) 32 MiB leaves about 335 bytes per node at the node ceiling — comfortable for a real tree —
while still refusing the multiplicative blow-up this limit exists for by three orders of magnitude.
Like every other figure in §21.1 it is a **protocol number**: a host that measures a tighter budget
bounds its own transport under rule 6 and does not propose a smaller wire limit.

**The vector is HOST-LOCAL, not a corpus fixture**, for exactly the reason the other two linear
limits are: committing 32 MiB of padding to a shared repository to assert one integer comparison is
a poor trade, and unlike the depth bounds it is not a recursion hazard. Each host asserts the pair in
its own suite — a document one byte over is refused with `LIMIT_EXCEEDED`, and the at-the-node-limit
document above decodes.

**It is measured in UTF-8 bytes, not in code points or in the host's string length**, and that is
the one place this limit's unit differs from §21.6's — deliberately. §21.6 bounds a *value* the
author wrote, so it is measured in the units of text. This bounds the *carriage*, which is what an
attacker actually sends and what a host actually allocates, and carriage is bytes. A host receiving
the document as bytes measures them directly; a host handed an already-decoded string measures the
UTF-8 length that string would encode to, and must not substitute its native length — on a UTF-16
host that would under-count a CJK document threefold, which is the direction that admits rather than
refuses.

**It does not replace a transport cap and does not claim to.** A request-body limit runs before the
host has a document at all and protects against inputs this bound never sees. This is the limit that
makes "within §21" a statement about total size as well as shape, so that a host with no transport
layer — a library handed a string, a CLI handed a file — has the same guarantee as one behind a
gateway.

---

### 21.8 Max expression nodes (normative)

An expression is something a host EVALUATES, which the other six limits do not bound in the way that
matters: an expression is small in bytes and shallow in JSON relative to the work it names, so a
document well inside every structural limit can still name an evaluation that is not. **512
`ColExpr` nodes in one expression**, counted per expression rather than per document — a tree may
carry many expressions, each bounded here, with the whole still bounded by max document bytes.

**The bound covers EVERY expression a decoded document can name**, and there are exactly two places
one appears:

| Position | Path of the breach |
|---|---|
| a `Binding.Expr`'s `expr` (§3.3.2) | the `expr` member |
| an expression a `Binding.Transform` pipeline embeds — a `derive` step's `expr`, a `filter` step's `pred` (§3.3) | that step's `expr` / `pred` member, e.g. `$.kind.source.pipeline[2].pred` |

A breach is `LIMIT_EXCEEDED` at that path, so an author repairing the document is told which
expression — and, in a pipeline, which STEP — to come back under. Where several expressions breach,
a host reports one; which one is not specified.

**Those two are the whole surface, and that is a fact about the vocabulary rather than a promise.**
`filter` and `derive` are the only pipeline steps carrying an expression: `groupBy`, `window`,
`pivot`, `unpivot` and `sort` name columns by string, and the operand of `join` / `union` /
`intersect` / `except` is a data source — an embedded table or a named `ref` — never another
pipeline. So the bound is not "the expression positions we have thought of"; it is all of them, and
§11's forward-coupling rule is what keeps that true when the step vocabulary grows.

**Where the count is taken.** Over the decoded expression, at each expression root above, at DECODE
— before the pipeline reaches any evaluator. Not at validation: a document that DECODES must not be
able to name an unbounded evaluation, since a host may decode, store, forward and later evaluate a
tree without ever running a validator over it. The recursion the count itself walks is already
bounded by max JSON depth at the parse, which is why counting over the decoded sub-tree satisfies
rule 4 of §21.2 here — what this limit bounds is the evaluation the document NAMES, and the count
is taken before anything acts on it.

**ONE budget for both positions, not two.** The thing bounded is identical either way — the
evaluation named by one `ColExpr` — so a second figure would be one more number to keep in step
across the hosts and would refuse nothing this one does not. **And per EXPRESSION rather than per
pipeline:** twenty `derive` steps of ten nodes each are twenty cheap evaluations, not one expensive
one, so a whole-pipeline sum would refuse that legitimate shape while catching no blow-up the
per-expression bound misses. The aggregate is max document bytes' job, exactly as it is for the many
`Expr` bindings of one tree.

**A document a host previously accepted is REFUSED OUTRIGHT.** Until this section was amended the
pipeline positions were explicitly excluded, which made the limit bypassable by wrapping an
expression in a Transform: every conformant host accepted a 513-node `derive` expression, including
the one shape a `Binding.Expr` refuses. Closing that changes what an already-shipped decoder
accepts, so the decision is stated here rather than left to be read off any host's code:

- There is **no profile boundary and no grandfathering**. §21.2 rules 1 and 2 admit no second
  acceptance class — a document is within the limits or it is not — and the format's one
  host-narrowing mechanism (§23) is deliberately a NARROWING that never appears on the wire and is
  never negotiated. Widening in the other direction has no spelling here, and inventing one for a
  resource limit would be a larger and more durable change than the hole it papers over.
- It is a **breaking** change, and the affected shape is stated rather than estimated away: a
  document that stops decoding is one carrying more than 512 `ColExpr` nodes in a single pipeline
  step's expression. That is the blow-up this limit exists to refuse, not a shape an author writes —
  see the value paragraph below.
- A host **MUST NOT** report the refusal as a shape error. The document is well-formed and its
  expression is a well-formed expression; it is too large to evaluate, which is what
  `LIMIT_EXCEEDED` says (§21.2 rule 2).

The `limit-expr-nodes-pipeline-at-max` node fixture and the three `reject-limit-expr-nodes-*` reject
vectors pin both sides of the bound on this surface, the third of them being the bypass itself.

**One count, not a count and a depth.** Depth ≤ node count for every expression, so an expression 600
deep is already 600 nodes and already refused; a second number would be one more figure to keep in
step across the hosts and would refuse nothing the first does not.

**Why the value.** An expression a person writes is single digits of nodes. The widest shape the
vocabulary admits is an `in` over a literal set, and 512 admits a membership test over roughly 500
values. What it refuses is the blow-up — a nested `case` chain deep enough to make evaluation itself
the attack.

_(This section carried the opposite scope rule until it was amended: "its SCOPE is `Binding.Expr` and
nothing else", with the pipeline positions named as deliberately unbounded because bounding them
would change what an already-shipped decoder accepts. That reasoning is preserved above rather than
deleted — it is why the amendment states the refusal of previously-accepted documents explicitly
instead of leaving it to be inferred — but the rule itself is superseded: a stated exclusion on the
one surface an expression could be moved to is not a scope, it is a bypass.)_

---

### 21.9 Max skeleton rows (normative)

`Skeleton.rows` names a number of placeholder rows a renderer EMITS, and it is the first bound in
this section that a document breaches with four digits rather than with bulk. §21.8's argument for
`Binding.Expr` applies here more sharply, because it is not even an evaluation: the rows are simply
not present in the input. A server-side renderer emits one row of markup per count, so
`{"$type":"Skeleton","rows":100000000}` is a document well inside every other limit — a handful of
bytes, one node, three JSON levels — that names a hundred million rendered rows. Every structural
limit is satisfied, and each is satisfied because none of them is looking at the value.

**A conformant host MUST refuse a `Skeleton` whose `rows` exceeds 10 000, with `LIMIT_EXCEEDED`**,
counted per node rather than per document — a tree may carry many `Skeleton` nodes, each bounded
here, with the whole still bounded by max total nodes and max document bytes. `Path` is the `rows`
member; `Message` names the bound and the observed value, as §21.2 rule 2 requires everywhere.
**The bound holds on the write path too** (Phase 1925): an `UpdateProp` setting `Rows` past it is
refused with the shared `LimitExceeded` apply code, in the same §7.1-first order (§3.4,
`apply/update-prop-apply.json`).

**§7.1 decides FIRST, and the ORDER is the whole of what keeps the two rules apart.** §7.1 governs
what a typed integer slot can HOLD, and `2147483647` is finite, fraction-free and inside signed
32-bit, so §7.1 admits it; this section then refuses it because of the work it names. So a value
that is not an integer at all — `2.5`, `1e10`, a §7 sentinel string — is a **`WRONG_TYPE`** and
never a limit breach, and a 32-bit-valid value past the bound is a **`LIMIT_EXCEEDED`** and never a
wrong type. A host that answers `WRONG_TYPE` at `2147483647` has read this bound as a narrowing of
the slot's TYPE, and the same reading makes it refuse the at-the-bound document every host MUST
accept — one misreading, breaching rule 1 and rule 2 at once. That is why both halves are corpus
fixtures (`limit-skeleton-rows-at-max`, `reject-limit-skeleton-rows`) and why the reject vector's
value is the 32-bit maximum rather than `10 001`: `10 001` cannot separate the two readings, and the
32-bit maximum is the only value that can.

**Why 10 000, and why not a shape limit's figure.** It keeps a skeleton's EXPANSION an order of
magnitude under the 100 000 max array length already fixes for a single position's element count,
and the asymmetry is the justification rather than caution: an array's elements are *carried*, so the
document's own size bounds them, while these rows are *named*, so the input gives a host no size
signal at all and this figure is the only thing between two bytes and the expansion. For scale, a
loading placeholder standing in for a real list is single or double digits; 10 000 is three orders of
magnitude above any of them. Like every other figure in §21.1 it is a protocol number, and a host
that wants a tighter operational ceiling bounds it under rule 6.

**An UPPER bound only, and the omission is deliberate.** A negative `rows` is not refused by this
section. It is not a resource breach — nothing expands — and answering `LIMIT_EXCEEDED` for it would
be the actively-wrong diagnosis rule 2 forbids in the `INVALID_JSON` direction: it tells an author to
come back under a ceiling when what they wrote is a count that cannot be drawn at all. It is an
authoring defect, and it belongs to the pre-emit validator
([`validator/defect-vocabulary.json`](validator/defect-vocabulary.json), code `FUARAN152`), which
holds BOTH ends of the range because that is the surface an author is standing on. A host
implementing the decode bound and not the authoring rule is conformant — the pre-emit family is
per-host declared coverage (`validator-coverage.json`, §11.2's sibling mechanism) and always has
been. A host implementing neither is not.

**No per-host exemption, here or anywhere in §21**, and the question is worth answering once because
this is the first bound a host might plausibly already breach by ACCEPTING rather than by refusing:
rule 1 says refusing a document inside the limits is non-conformance, so a limit a host may decline
is not part of the format at all. The dial that DOES exist is the pre-emit one named above, and it
exists for a reason that does not generalise — a headless codec legitimately carries fewer authoring
rules than an authoring tier. Decode conformance has no such dial and must not acquire one.

## 22. Render-time safety floor (normative renderer obligation)

§19 states one renderer obligation in detail — the URL-scheme floor. This section states the rest of
them, and says what a *conformant renderer* owes at every seam where a string from the tree reaches a
document. §19 remains the normative text for URL-valued slots; this section does not restate it.

**This is a renderer obligation, not a decode one.** A tree carrying a hostile payload is a **valid
wire document** and a decoder MUST NOT reject it — the payload is data, and the format's whole claim
is that data cannot execute. What must hold is that a conformant renderer cannot be made to emit it
as anything but data. Hosts that only decode, re-encode, transform or route trees are unaffected.

### 22.1 The obligations

A rendering host — any host that emits markup, or drives a live document, from a decoded tree — MUST
ensure that for every string it takes from the tree:

1. **Text-bearing slots reach the document as text.** A payload in a text slot is content. It may
   appear in the output escaped; it must not appear as markup. There is no markup language in play at
   a text slot, so there is nothing to interpret.
2. **Markdown-bearing slots yield no live markup from the source.** A markdown body is rendered
   through the host's markdown renderer; no element, attribute or scheme originating in the source
   survives into the output as live markup. Whether the host escapes by construction, strips, or
   both, is the host's business — the obligation is on the output.
3. **No `on*` event-handler attribute is emitted from tree-supplied material**, in any spelling. Case,
   whitespace and separator variation are the attacker's, not the format's.
4. **Consumer-supplied attribute NAMES pass a positive character allowlist**, not a prefix rule alone.
   This one is stated as a mechanism rather than an outcome because the outcome is unreachable
   otherwise: HTML has no escape for an illegal character in an attribute name. A name carrying a
   space and an `=` is not a mangled attribute — it is several attributes, and one of them can be a
   live handler. Escaping cannot express the fix, so the response must be rejection.
5. **URL-valued slots** are governed by §19.

Attribute **values** are deliberately held to a weaker rule than names: a conformant renderer escapes
values, and that escaping is what makes a quote or an angle bracket inert. A value-level check is
defence in depth beneath it, not a replacement for it, and MUST NOT be relied on as the only gate.

### 22.2 Semantic invariants, not byte parity

Every other conformance family in this corpus compares bytes. This one cannot, and the reason is
worth stating rather than working around: the markup a host wraps around a payload differs
legitimately between a React renderer, a static-HTML emitter and a native render projection. Byte
comparison would pin those accidents and call it safety.

So the `sanitization/` family asserts **invariants over the rendered output**:

| Invariant | The host must |
|---|---|
| `inert` | not emit the payload as live markup. It may appear as text. Checked as forbidden substrings, case-insensitively, over the host's own output. |
| `reject` | refuse the payload at a predicate seam (an attribute key, a URL) — omit it, or substitute the documented fallback. |
| `accept` | admit the payload, and emit the stated normalised form where one is stated. |

A host declares any group **not-applicable** when the seam does not exist on it: a host with no markup
sink owes nothing on markdown or text escaping, and one that exposes no attribute hatch owes nothing
on attribute names. Not-applicable is a declared state with a reason, exactly as an abstention is —
what a host may not do is be silently untested.

### 22.3 Known limits are recorded, not implied

A group may carry a `nonGoals` list: payloads the floor deliberately does not catch, each with the
reason. They are recorded and never asserted.

This is not a hedge. A defence-in-depth substring sweep over markup that a deterministic renderer
produced is not a general-purpose HTML sanitiser, and pretending otherwise is how a floor comes to be
trusted for a job it was never doing. Stating the limits is what makes the asserted invariants a gate
rather than a wishlist — and it is what tells a reader which of the two they are looking at.

### 22.4 Forward-coupling

**A new string→output seam ships with a sanitisation fixture in the same change-set.** A new
`NodeKind` slot that carries text, markdown, a URL, or consumer-supplied attributes adds its case to
the `sanitization/` family alongside the codec fixtures §11 already requires. The codec families
prove the slot round-trips; they say nothing about what happens when its contents reach a document,
and a slot that round-trips perfectly while emitting a live handler is exactly the shape this
obligation exists to refuse.

---

## 23. Host-declared kind admission policy (optional, host-side narrowing)

An application that uses none of the vocabulary's escape hatches is *functionally* closed by
omission: it registers no custom renderers, installs no guest seam, and so a `Custom` or `Mount` node
in a decoded tree selects nothing. Closure by omission has two defects. It is invisible — nothing in
the deployment states it, so it cannot be checked, claimed, or audited. And it is not monotone: it
stops holding the day an unrelated registration lands somewhere else in the process, silently, with
no change to any tree.

This section specifies the mechanism by which a host closes the algebra **by declaration** instead: a
decoder may be given an **admitted-kind set**, and a document naming a kind outside it is refused
with `KIND_NOT_ADMITTED` rather than decoded into a node the host will not render. The refusal is a
logged, attributable event naming the kind and the declaration that refused it.

### 23.1 The default is unchanged, and this is a host narrowing rather than a wire one

§22 states that a tree carrying a hostile payload is a **valid wire document** and that a decoder
MUST NOT reject it. That is unchanged and this section does not qualify it. Specifically:

- **A decoder given no policy has exactly the obligations it had before.** Every valid document
  decodes; `KIND_NOT_ADMITTED` is unreachable.
- **Conformance is measured with no policy declared.** Every other family in this corpus is decoded
  at the default, and a host whose default decoder refuses any of them has narrowed the wire, which
  this section does not permit.
- **A document refused under a policy is still a valid wire document.** The refusal is a fact about a
  deployment, not about the format. A host that re-encodes, forwards or stores a document it will not
  itself decode under its policy must not treat it as malformed.

The narrowing is therefore *of one host's acceptance*, never of the vocabulary. §11's forward-coupling
rule and §15's version negotiation are untouched: a policy is not a profile, does not appear on the
wire, and is not negotiated with a peer.

### 23.2 The policy is written in wire discriminators

An admitted set is a set of `kind.$type` **strings**. This is a specification choice rather than an
implementation detail, and hosts must not substitute a closed enumeration of their own:

- The admission decision is made at the discriminator, **before** any kind-specific decoding — which
  is what makes the refusal cheap, and what makes it possible at all for a discriminator the host's
  own type system cannot name.
- The vocabulary is shared across hosts in five languages, only some of which have sum types. The
  string set is the one representation all of them already agree on, and it is the one the corpus and
  the JSON Schema are written in.
- A host may be pinned to an older release than the tree's author. A string set expresses "the kinds I
  declared" without requiring the declaring host to be able to *name* the kinds it excludes.

### 23.3 Allow-list semantics

A policy admits exactly the kinds it names. There is no deny-list form, and the asymmetry is
deliberate: a deny-list of the hatch kinds known today silently admits any hatch-shaped kind added
tomorrow, which is the same "closed until something changes elsewhere" failure that motivates the
whole section.

A host that prefers to think in exclusions resolves them **at the moment of declaration**, against a
vocabulary it names, producing an allow-list. So a kind added to the language later is not admitted by
a policy declared earlier. Hosts SHOULD offer this as a constructor; they MUST NOT offer a policy
whose admitted set is computed lazily against whatever vocabulary is current at decode time.

A policy carries a short, stable **identity** string. It appears in every refusal, so two deployments
running different profiles produce distinguishable evidence; a refusal that does not say which
declaration produced it is not auditable.

### 23.4 The refusal

A kind outside the admitted set is refused with:

| | |
|---|---|
| `Code` | `KIND_NOT_ADMITTED` |
| `Path` | the offending `kind.$type` — including for a kind nested below the root, whose whole document is refused. A policy applied only at the root admits a hatch one level down and is the obvious wrong implementation. |
| `Message` | names the refused kind and the policy identity. |
| `ExpectedShape` | the admitted vocabulary, so a repairing author sees what this deployment does take. |

A discriminator that is not in the vocabulary at all stays `WRONG_NODE_KIND` under a policy, exactly
as without one. The two are different facts: one says the spelling is wrong, the other says the
spelling is right and the deployment declines it, and collapsing them sends an author to invent a name
that is already correct.

**A kept member a policy cannot inspect is refused too (Phase 2880, §15.8).** Under any policy other than
admit-all, a member a decoder keeps because its shape does not declare it, and whose value contains a
`$type`-discriminated object at any depth, is refused with `KIND_NOT_ADMITTED` at the member's own path (`$.kind.zzz`).
The decoder never decodes that value, so the policy cannot vouch for what it holds, and a consumer that declares the
member would decode it with no policy of its own. The message says so. A kept scalar, enum token, flag or plain
object without a discriminator is kept under every policy.

**Ops are gated on the same terms.** A node kind reaches a `TreeOp` two ways — inside a node-bearing
operation, and as `EditNode`'s replacement kind — and a conformant policy-bearing op decoder refuses
both. A policy enforced only on the initial tree is a property of the first decode rather than a
closure.

### 23.5 The recommended closed profile

For an application that uses no escape hatches, the recommended profile admits the whole vocabulary
**except `Custom` and `Mount`** — the two kinds through which host-supplied behaviour enters a
rendered tree. `Custom` selects a host-registered renderer by a name taken off the wire; `Mount`
composes a guest tree produced host-side under its own scope. Neither carries behaviour on the wire —
decoding constructs no closures — which is precisely why omission alone does not close them: the tree
still *selects*, and the selection becomes live the moment something registers.

**What this profile does NOT close, stated because a partial closure read as a total one is worse
than none.** A kind gate reaches kinds. It does not reach the action vocabulary a tree can name, a
declared field rule's pattern (a slot on `Form` / `Filters`, both of which this profile admits), a
renderer's own output, or anything a host registers outside a tree altogether. Those are different
seams with different mechanisms, and a deployment claiming "no escape hatches" on the strength of this
profile alone has claimed more than it has closed.

**Forward coupling.** A new kind whose semantics is that a host supplies behaviour it names — a
registry it selects from, a guest it composes, a seam it reaches — joins this profile's exclusions in
the same change-set that adds the kind. A kind admitted into the recommended closed profile by default
is one that has been asserted not to be a hatch, and that assertion should be deliberate.

### 23.6 Conformance

The [`decode-policy/`](decode-policy/) family is the executable form. Each case pairs a document with
a declared policy and the outcome, and the same bytes appear under both an admitting and a refusing
policy — the pairing is the assertion, since neither half alone distinguishes a policy from a decoder
that simply dislikes the document. Its manifest is hand-authored and is not emitted by any host's
corpus generator.

A host that has not implemented this section declares the family **not-applicable with a reason** — in its capability manifest's `corpusFamilies` member (§27.7), where its own gate reads it — on
the §22.2 footing. Implementing §23 is optional; being silently untested on it is not.

---

## 24. Declared-default resolution (normative renderer obligation)

§19 and §22 state what a renderer owes at the seam where a string reaches a document. This section
states what it owes at the seam **before** that one: what a `Binding` carrying a declared default
resolves to when nothing has written its slot.

### 24.1 The obligation

**A `Binding.State` carrying a `defaultValue` resolves to that value until the named state slot is
first written.** The same holds for `Binding.Filter` and `Binding.Selection`, whose declared defaults
§1.1 and §3.3 already describe.

**A renderer that holds no state MUST still resolve it.** A declared default is *authored data* — it
travels in the document, it is the same on every host, and it is available to a renderer that has no
store, no session and no client. It is not store state, and treating it as store state is the error
this section exists to name. A host that emits nothing for a defaulted binding is emitting an
**incomplete document**, not a cautious one.

Writing wins over defaulting, and the order is normative: a renderer resolves the slot from its
sources first and consults the declared default only when the slot is unwritten. Hydration therefore
**re-resolves** a value the server already rendered; it never *first-fills* one the server left
empty. A binding with neither a written slot nor a declared default is genuinely unresolved —
[§24.8](#248-the-undeclared-half--a-bare-state-is-unresolved-phase-1690) states that half, which
this subsection left open.

### 24.2 Why this is stated on `State` and not left to its mirror

§1.1's third 0.2.0 item introduces `Binding.Filter.defaultValue` as "the value the resolver yields …
before the filter is first written", and calls it **a mirror of `State.defaultValue`**. That sentence
fixed the resolution behaviour of the mirror and left the original implicit, on the reasonable
assumption that a rule stated for one arm would be read across to the other.

It was not. Measured across five render tiers on 2026-08-26 with the corpus fixture
`nodes/a11y-wrapper-state-bound.json`, whose accessible name is a `Binding.State` with a declared
default of `"Site footer"`: four tiers emitted `aria-label="Site footer"` and one emitted no
`aria-label` at all — and **neither answer was non-conformant**, because the specification had not
taken a position. A declared default that means different things on different hosts is not a default;
it is a suggestion, and an author cannot build on it. So the rule is stated on the original.

The divergent host was not being careless. It resolved the two sibling defaults and declined this one
under a documented "unresolved until written" posture, which is a defensible reading of a slot named
for a *store*. What made it wrong was not the reading but that the format permitted both.

### 24.3 Conformance

The existing `nodes/a11y-wrapper-state-bound.json` fixture is the executable form: a `Binding.State`
carrying a declared default in a slot whose resolution is visible in rendered output. It needs no new
bytes — the fixture was already in the corpus, and the divergence it exposed was a *render*-parity
finding rather than a codec one, which is precisely why no codec family caught it.

A rendering host asserts the resolved value; a host that only decodes, re-encodes or routes trees is
unaffected by this section, on the §22 footing.

### 24.4 Slot seeding — a declared default fills the slot, not only its own reader

§24.1 states what a declared default resolves to **for the reader that carries it**. This subsection
states what it means for every OTHER reader of the same slot, which §24.1 left open and which two
readers of one key make unavoidable.

**A `Binding.State` carrying a `defaultValue` SEEDS its slot: the declared value is the value of
`$state.<key>` for every reader in the tree, not a fallback private to the binding that declares
it.** So a grid bound to `$state.members` and carrying the rows, beside a badge whose `Transform`
derives over the same key and carries nothing, read the same rows.

Five rules complete it, and each answers a question two readers raise that one does not.

1. **Who declares.** Any `Binding.State` with a present `defaultValue`, in any slot. There is no
   separate declaration form and no new namespace — `$state.<key>` is the one the language already
   has.
2. **Precedence: host value > written value > seed.** A seed is the value of a slot before anything
   else has said anything, never an override. This is the only reading consistent with the standing
   posture that a host owns named data (§24.5), and it is what makes §24.1's "writing wins over
   defaulting" continue to hold unchanged.
3. **Order-independence.** Seeding happens over the whole tree BEFORE any binding resolves — decode
   produces a tree and resolution happens at render, so there is no ordering between a declaration
   and a reference. A badge that appears before the grid declaring the rows is not a special case,
   and document order carries no meaning here.
4. **Two declarations of one key.** Two readers declaring the SAME value agree and are unremarkable.
   Two declaring DIFFERENT values are a defect (`FUARAN106`, Error — one slot cannot hold two
   values); a renderer must still be deterministic and takes the FIRST declaration in tree order, so
   every conformant host renders the same thing while the validator names the disagreement. An
   **empty** declaration (`"defaultValue": []` in a table-shaped slot) declares nothing: it is the
   value an unseeded slot already has, so it neither seeds nor conflicts.
5. **A host-reserved key is never seeded.** A seed is a tree-originated write, and §12's reserved
   `host.` namespace refuses those on every path. A declaration naming one resolves for its own
   reader exactly as §24.1 says and fills nothing.

**What this changes for an already-shipped document, stated plainly because it is a heavier class of
change than adding a case.** No wire byte moves and no document changes its decode. What moves is
what a document RENDERS, and only in one direction: a tree in which one reader declared a value and
another read the same key now shows the declared data where it previously showed the slot's empty
state. A tree with at most one reader per key renders exactly as before.

### 24.5 `DataSource.Ref` and `Binding.State` — one line that keeps them apart

The format has exactly one way to name host data and exactly one way to name tree-scoped data, and
seeding does not add a third:

> **`DataSource.Ref` names a table the HOST HAS. `Binding.State` names a slot the TREE CAN FILL.** A
> tree that carries its own rows uses the second; a tree that defers to its deployment uses the
> first.

`Ref` keeps its exact meaning — the host resolves the name, the wire carries the name and never the
rows — and gains no sibling case, no tree-first resolution order and no second reading.

### 24.6 Conformance for §24.4

`nodes/shared-source-seeded-pair.json` is the executable form: one declared table under
`$state.members`, read by a grid's `source` and by a badge's `Transform`. A conformant rendering host
resolves the badge's derivation over the grid's two rows. It is a *render*-parity obligation, like
§24.3's: the bytes round-trip identically with or without the rule, which is exactly why no codec
family catches a host that has not adopted it.

### 24.7 Float-sequence resolution — the element rule and the accept set (Phase 1704)

§24.1 says what an UNWRITTEN slot resolves to and §24.4 says who else its declaration reaches. This
subsection says what a WRITTEN one resolves to when the value the host wrote is a SEQUENCE — the one
slot shape where the answer is not obvious, and where five conformant hosts had reached four
different answers while the format said nothing.

**A binding that resolves to a sequence at a float-sequence slot yields exactly one reading per
element.** Each element is read by §7's rule for a float — a JSON number, or one of the quoted
sentinels `"NaN"`, `"Infinity"`, `"-Infinity"`. **An element that is neither reads as NaN.** A host
MUST NOT drop such an element, truncate the sequence at it, or abandon the whole sequence because of
it.

*Why the position is the point.* A series index IS a position. Dropping element 1 does not leave a
gap at 1 — it slides every later reading one place left, so the chart is not missing a point, it is
showing the wrong points at the wrong places, and it looks entirely plausible doing it. Abandoning
the whole series is the more honest of the two failures and is still wrong: one unreadable element
out of two hundred discards the other hundred and ninety-nine, and tells the reader nothing at all
rather than telling them one point is missing. The sentinel says "there is no number here" in the
position where the number is not, which is the only answer that neither invents data nor destroys
it.

**And `"3.5"` is NOT a number at this slot.** The accept set is §7's, and it is closed: a JSON
number and the three sentinel spellings.

*The alternative, stated because it is the more forgiving rule and one shipped host applied it.*
Accepting any string the host's own float parser accepts loses on three counts. It makes the accept
set the RUNTIME's rather than the format's — Go's `ParseFloat` takes `"0x1p-2"`, `"infinity"` and
`"+Inf"`; JavaScript's coercion takes `"0x10"` and the empty string; Python's `float()` takes
`" 1_0 "` — so "a numeric string" names a different set on every host, and one store draws different
pictures on two conformant hosts. It contradicts the DECODE path at the same slot, which admits
exactly §7's set and refuses `[1,"3.5",3]` outright (`reject/reject-spark-element-nonnumeric`, with
`reject/reject-spark-element-sentinel-case` pinning that even a mis-cased `"nan"` is out), so a
document could not carry the value the resolver would accept and the two halves of one slot would
disagree about what a number is. And the format already spells the values a string is allowed to
carry here: the three sentinels exist precisely because JSON has no syntax for them, and no other
number needs a string.

*What the rule governs, and what it does not.* It governs a value the host HAS resolved to a
sequence. A host whose store is TYPED — one for which a foreign element means the whole value fails
to resolve as a sequence of numbers, rather than one element failing — reads no elements and
therefore drops none; that is the ordinary unresolved case §24.1 leaves open, not a breach of this
rule. What no host may do is read SOME elements and then abandon the sequence on one it could not
read: that is the shortening above in its most misleading form, because the host has demonstrably
read the others already.

It also says nothing about how a NaN reading DRAWS. A non-finite coordinate is a host-wide question
every host already answers for a NaN arriving through the decode path —
`nodes/spark-nonfinite-sentinel.json` carries three of them — and this rule's whole job is to make
the two paths agree about what the SERIES is.

*Conformance, and why the bytes cannot carry it.* A float-sequence slot TYPES its elements at decode
(§5), so a foreign element is a `WRONG_TYPE` and no conformant document can hold one. The only place
one exists is a HOST STORE, which no fixture can carry. The executable form is therefore two render
obligations on the `Sparkline` row of `render-fidelity.json` (§13) —
`float-seq-reads-element-wise` and `float-seq-accept-set-closed` — each host asserting them over a
series it feeds its own resolver, against the corpus's bound-source sparkline
(`nodes/state-absent-default.json`, node `absent-default-sparkline`, whose `source` is a
`Binding.State` on `$state.series`). Two claims rather than one because a host can satisfy either
alone: one that reads element-wise while coercing `"3.5"` passes the first and fails the second, and
the reverse is equally reachable.

### 24.8 The undeclared half — a bare `State` is UNRESOLVED (Phase 1690)

§24.1 says what a `Binding.State` carrying a `defaultValue` resolves to. This subsection says what
one carrying NONE resolves to, which §24.1's closing sentence left open and which five hosts had
answered four different ways.

**A `Binding.State` with no `defaultValue`, at a slot nothing has written and §24.4 has not seeded,
is UNRESOLVED. It resolves to no value at all.** Not the slot's zero value, not the slot's typed
empty, not the runtime's own name for absence rendered as text, and not an error. The answer is the
same at every slot: `Float`, `Int` and `Percent` are not distinguished from one another or from a
text, boolean, options, row-feed or float-sequence slot, and a host that answers differently by slot
type is not applying a rule but reporting its runtime's spelling of nothing.

*Why: `State` joins its own mirrors, in both directions.* §24.1 calls `Binding.Filter` and
`Binding.Selection` this arm's mirrors, and §24.2's whole argument is that a rule stated for one
must be read across to the other. Both mirrors have always answered "unresolved" when unwritten and
undeclared. The operator ruling of 2026-08-26 that §24.2 records made `State` join them for the
DECLARED half; this is the same ruling's undeclared half, and stating it is what makes the family
one rule rather than two thirds of one.

*Why not the slot's zero.* A zero is an answer, and no answer was furnished. A `Metric` labelled
"Revenue" reading `0` cannot be told by any reader from a business that took no revenue — it is the
"confidently wrong" rendering [§13](#render-text-conformance-family-render-textjson--phase-1663)
refuses for a relative time computed against an invented instant, and the fabrication
[§5](#5-bindingstatic-payloads--typed-forms--the-residual-opaque-boundary) refuses when it declines
to re-emit a typed empty the author never wrote. It is also unspecifiable without a per-slot
placeholder table that every host would have to reproduce exactly, for a value none of them should
be producing. And it is at its worst in a `visible` predicate, where a fabricated `false` REMOVES
the node: §22's own posture is that a node vanishing because a source was missing is the one failure
a reader can neither see nor report, so the resolution that makes the predicate unresolved — and the
node therefore rendered — is the only one consistent with it.

*Why not an error.* The error channel means the document is UNANSWERABLE — a decoded `Computed`
whose payload was erased to a `"<closure>"` sentinel. Here the document is perfectly answerable and
the host simply holds nothing for the key, which is the same fact as an unwritten `Query`, an
unwritten `Filter` with no declared default, or a host that furnishes no clock — all three of which
§13 and §5 already place outside the error channel. An error surface on an untouched form is a worse
rendering than an empty one, and the remedy an author wants is the one the format already has:
declare a `defaultValue`, and §24.1 resolves it.

*What this does NOT pin: how a slot DRAWS absence.* That is each renderer's own surface, exactly as
§24.7 declines to say how a NaN reading draws. In practice every conformant host today writes the
em-dash `—` at a numeric slot and the empty string at a text slot, and the vector below pins the
numeric one; this subsection mints no new drawing obligation beyond it.

*What this does NOT change: the wire.* No byte moves. §5's absent-`State.defaultValue` posture is
unaffected — a bare `State` still re-encodes as itself at every slot — and the typed placeholder §5
names is a DECODE-time parser artefact, never a resolution.

**Conformance.** `render-text.json`'s `bare-state-numeric-slot-unresolved` vector is the executable
form: `nodes/state-absent-default.json`, node `absent-default-metric`, slot `Metric.value`, a
`Binding.State` on `$state.revenue` with no declared default, resolved under empty sources and
pinned to the em-dash. It is a *render*-parity claim, like §24.3's and §24.6's: the bytes round-trip
identically with or without the rule, which is exactly why no codec family catches a host that has
not adopted it.

---

## 25. Contract cards + the unregistered-degradation obligation (Phase 1108)

`NodeKind.Custom` is the language's bounded escape: a host registers a component under a
`moduleId`/`componentId` pair, declares its prop contract, and from then on the component behaves
like a built-in — an emitter targets its declared prop schema, a validator checks the prop bag, and
a renderer dispatches to it. **All of that is deployment-local.** Cross the deployment boundary and
every part of it disappears at once: a conformant host receiving the same node has no contract, no
schema, and no renderer, so the best it can honestly do is name the component and stop.

What the issuing deployment had, and the receiving one did not, was never a *renderer*. It was the
**description** — the prop rows, the content hash, the declared payload languages (§25.1), and one
line saying what the component is. A **contract card** is that description as a specified,
transportable artefact. It makes a foreign `Custom` node **legible but unrendered** rather than
opaque, at a small fraction of the cost of a portable renderer, and without asking any host to
execute anything it did not choose to execute.

> **A card is not a renderer, not a permission, and not evidence that a component is safe to run.**
> Nothing in this section dispatches to anything. A card's only two consumers are a **prop
> validator** and a **placeholder**. The trust boundary stays exactly where §3.2's `Custom` contract
> and each host's own registry put it, and a card arriving from anywhere cannot move it.

### 25.1 The card document

```json
{ "$card":       "1",
  "componentId": "sparkline",
  "contentHash": { "algorithm": "SHA256", "hash": "<hex digest>" },
  "moduleId":    "analytics",
  "props": [
    { "name":     "series",
      "payload":  { "gate": "chartspec-gate:1.2", "language": "chartspec" },
      "required": true,
      "type":     "string" },
    { "name": "title", "required": false, "type": "string" } ],
  "summary": "A compact trend line with a period-over-period delta." }
```

Canonical §2 encoding throughout — Ordinal-sorted keys, canonical escaping, optionals omitted when
absent. Decoders stay order-tolerant, as everywhere else in this format.

| Member | | Meaning |
|---|---|---|
| `$card` | required | Format-version tag. `"1"` is the only version. |
| `moduleId` / `componentId` | required | The identity the card describes — the same pair a `Custom` node carries. |
| `contentHash` | required | `{ algorithm, hash }`: the digest the issuing deployment derived from the component's declared shape. **Required**, and see §25.4 for why. |
| `props` | required | The declared prop rows, **in declaration order** (a schema is ordered; the array is not sorted). May be empty. |
| `summary` | optional | One line saying what the component IS. |

A **prop row** carries `name`, `type`, `required`, and an optional `payload`.

- **`type`** is the prop's declared type as a stable tag: `string` / `int` / `float` / `bool` /
  `object` / `array` / `json`, or `enum(a|b|c)` for a closed choice. `enum()` is not a legal tag —
  an enum admitting nothing would be spelled as though it admitted one empty choice.
- **`payload`** is the payload-language declaration: `language` (required within the object)
  names the inner wire format the value is written in, and `gate` optionally names the gate that
  judges it, as the single `gate:version` stamp. **A `payload` carrying a gate and no language is
  refused** — the language is the declaration and the gate is an annotation on it, so a gate alone
  names a judge for nothing. `gate` absent is the *declared-but-ungated* state, which is a real and
  distinguishable claim rather than a spelling of "undeclared".

**`summary` does not enter `contentHash`.** The hash folds the declared *shape*; a reworded sentence
must not invalidate every strict-replay consumer of a component that emits exactly what it emitted
before.

**`contentHash` carries no strictness.** A `Custom` node's `ContentHash` (§3.2) has a third member
saying what a host should do on mismatch, because the *emitter of that tree* is declaring a policy
about its own replay. A card is a description of a component, not a policy about anyone's tree; a
card that carried a strictness would be a foreign deployment's policy arriving as data.

### 25.2 The card bundle

The document a deployment publishes:

```json
{ "$cards": "1",
  "cards": [ <card>, <card>, … ] }
```

`$cards` is the bundle format-version tag; `cards` is emitted **sorted by `(moduleId, componentId)`
Ordinal**, so two deployments holding the same cards publish the same bytes whatever order their
registries iterated in.

**A bundle carrying two cards for one identity is refused (`DUPLICATE_CARD`).** A host's card *store*
may resolve a duplicate by whatever order it folded cards in; a *document* has no order to appeal
to, so accepting one would make the description a reader gets depend on decoder implementation
detail.

### 25.3 Decode

Both documents are **default-deny by shape**: every object position refuses an undeclared key
(`UNDECLARED_FIELD`). A card is a protocol artefact, not a forward-compatibility carrier — its
evolution is the explicit `$card` / `$cards` version bump, and a decoder that shrugged at an unknown
key would silently accept a newer producer's document while ignoring exactly the part that was new.
Decode is fail-fast with one structured §6 `DecodeError`, in the deterministic member order this
section lists, so every conformant host surfaces the same first error.

Structural failures reuse the §6 codes (`INVALID_JSON` / `MISSING_FIELD` / `WRONG_TYPE`); three are
specific to this artefact.

| Code | When |
|---|---|
| `UNSUPPORTED_VERSION` | `$card` / `$cards` names a version the decoder does not implement |
| `UNDECLARED_FIELD` | a key this section does not declare, in any object position |
| `DUPLICATE_CARD` | a bundle carries two cards for one `(moduleId, componentId)` |
| `UNKNOWN_DU_CASE` | a prop `type` tag the decoding host's vocabulary does not carry |

That last one is the one worth stating plainly. A card written by a **newer** producer can name a
prop type that did not exist when the reading host was built. **Refusing it at the boundary is
normative**: resolving an unreadable tag to a permissive type would silently turn a check into a
pass, which is worse than not reading the card at all. A host that constructs a card in-process
rather than decoding one (a registry projecting its own contracts) may hold an unresolvable row; it
reports the row as unresolvable and offers no verdict on it.

### 25.4 The unregistered-degradation obligation (normative)

**Where a host renders a `Custom` node for which no renderer is registered, and a contract card for
that identity is available, the emitted placeholder MUST carry the component identity, the card's
summary where the card declares one, and a machine-readable verdict marker (below). It MUST NOT emit
a prop value, and MUST NOT guess at the component's appearance. Where no card is available the
placeholder is unchanged — the identity-only form §3.2 already required.**

That the uncarded path is untouched is not a courtesy. It is what makes this obligation safe to
declare on a kind every roster host already renders: a host that holds no cards emits exactly the
bytes it emitted before.

**The verdict is three-way, and the three cases are different licences to speak rather than three
degrees of confidence in one answer.** A `moduleId`/`componentId` pair is an *address*: two
deployments can ship different components at the same address, and the same component at two
versions certainly will. So a card that matches by name is not thereby a description of *this* node.

| Marker | When | What the host may show |
|---|---|---|
| `described` | the node declares a content hash and it equals the card's | everything |
| `unverified` | there is nothing to compare — the node declares no hash, or the two name different algorithms | everything, **and the marker says the claim is unverified** |
| `hash-mismatch` | the node declares a hash and it differs from the card's | identity and the marker only |

Two of those rows are decisions rather than consequences.

**`unverified` shows the description.** Most nodes declare no hash, so degrading to identity-only
here would throw away the common case for no gain — a card matching by name is still the best
description anyone has, and saying so is the honest form. **Two digests under different algorithms
are `unverified`, never `hash-mismatch`**: they are incomparable, not unequal, and reporting a
mismatch would withhold a good description on the strength of a comparison that was never made.

**`hash-mismatch` WITHHOLDS the summary and the prop rows.** The card describes a different shape at
the same address; printing its description would be exactly the guess this obligation forbids, and a
confident wrong description is worse than none. What is **not** withheld is the identity and the fact
of the mismatch — hiding those would leave a reader with less than the uncarded placeholder gave
them.

**Prop validation.** A host holding a card MAY validate the node's prop bag against the card's rows,
and where it does it MUST reach the same verdict a host holding the contract reaches — that
agreement is the entire claim a card makes. This is the half of the mechanism that is not cosmetic:
a foreign host can now say a `Custom` node is *malformed*, where before it could only fail to render
it. Under `hash-mismatch` no verdict is offered, for the same reason the description is withheld: the
schema is not this node's.

**In the render-fidelity manifest.** This obligation is carried as the §13 claim
**`unregistered-custom-labelled`** on the `Custom` row, so an adopting host's render suite
enumerates it from `render-fidelity.json` rather than from this paragraph, and reports it in the
three-outcome shape §13 specifies. §13's rules apply unchanged, the reporting shape included: a host
that has not adopted is not thereby exempt.

### 25.5 Transport (deliberately minimal)

**v1 specifies the artefact, not a protocol.** There is no card registry service, no fetching
protocol, no negotiation, and no discovery mechanism. A host supplies its cards however it likes —
bundled beside the application, read from disk at start-up, or served — and folds them into its own
lookup.

Where a host *does* serve its bundle over HTTP, the conventional location is
**`/.well-known/fuaran-cards.json`**. That is a convention and nothing more: no host is obliged to
serve it, none may assume another does, and nothing in this format fetches it. The convention exists
so that hosts which choose to serve a bundle all choose the same path, which is the whole of what a
convention buys. A transport worth specifying is a later, separately-motivated question — and it
should be asked only once demand exists, because the failure mode of specifying one early is a
protocol nobody implements sitting in a normative document.

### 25.6 Conformance

The corpus family is **`cards/`**, with the `contract-card-round-trip` and `contract-card-reject`
manifest kinds and the `contract-card` / `contract-card-bundle` decoder names. `manifest.json` is the
authoritative enumeration.

**It is its own family, and never `nodes/`.** A card is not a node: it never appears inside a tree,
it is not addressed by a `NodeId`, and the node family's round-trip law is stated over the canonical
*node* encoder, which has nothing to say about this document. Filing a card among the node fixtures
would quietly change what every host's node-corpus leg was asserting.

The round-trip payloads are **emitted by a conformant encoder from typed card values**, not
transcribed, so a hand-copying error cannot make the corpus disagree with the encoder it exists to
pin. The reject payloads are hand-written of necessity: their whole content is a document no encoder
would produce.

**Adoption is per host and recorded in §11.0**, on the same terms as the render-obligation adoption
table beside it. Reading a card is a *second* obligation beyond §13's: a host can drive its render
suite from the manifest, correctly report `unregistered-custom-labelled` as unchecked, and still hold
no card reader at all.

**Forward coupling.** A change to any member, ordering, encoding, refusal class or verdict rule in
this section updates the normative text, the `cards/` corpus family, and every codec host in the
§11.0 roster that has adopted, in the same change-set.

---


## 26. Attested document envelope (Phase 1549)

A tree says what it contains. It does not say who produced it. §15's envelope negotiates a profile,
and a host that signs a segment of its op-stream can say who wrote a run of ops, but a standalone
document, the artefact one party emits and another stores, forwards or mounts as a guest, carries no
author claim at all.

This section specifies an optional envelope that wraps a document with a signature over its canonical
bytes, naming the signing key, the instant it was signed, and an open set of claims such as a model
identity and a prompt digest. The envelope is **outside** the document: the tree's canonical bytes,
every fixture in `nodes/`, and every existing decoder are untouched, and a document that carries no
envelope decodes exactly as it did before.

### 26.1 The envelope

```json
{"$attestedDocument":"1","attestation":{"algorithm":"ecdsa-p256-sha256-v1","claims":{"model":"example-model-1","promptDigest":"4fec…"},"digest":"a524…","keyId":"doc-key-2026","signature":"MEUC…","signedAt":1755648000},"document":{"id":"markdown-1","kind":{"$type":"Markdown","text":"Updated hourly."}}}
```

Three members, no others, member order Ordinal per §2:

| Member | Type | Meaning |
|---|---|---|
| `$attestedDocument` | string | The self-identifying format tag. This section specifies version `"1"`; a decoder refuses any other value rather than guessing. |
| `attestation` | object | The signed claim, below. |
| `document` | object | The attested document, in the ordinary canonical node form of §3. |

The `attestation` object carries exactly six members, again Ordinal-ordered: `algorithm`, `claims`,
`digest`, `keyId`, `signature`, `signedAt`.

| Member | Type | Meaning |
|---|---|---|
| `algorithm` | string | A registered algorithm id naming the signature primitive, the digest and the signature encoding together. `ecdsa-p256-sha256-v1` is ECDSA over NIST P-256 with SHA-256, the signature being base64 of the 64-byte IEEE P1363 `r||s` pair. |
| `claims` | object | An open map of string keys to string values. The format reserves no key and interprets none of them; `model` and `promptDigest` are conventions, not vocabulary. Member order is Ordinal. |
| `digest` | string | Lower-case hex SHA-256 over the canonical bytes of `document`. See §26.2. |
| `keyId` | string | Names the signing key in the verifier's own key directory. It is not a key, and it is not a trust root. |
| `signature` | string | The signature over the claim pre-image of §26.3, in the encoding the algorithm id declares. |
| `signedAt` | integer | Unix seconds, asserted by the signer. Whole seconds is the resolution the pre-image binds, so it is the resolution the signature covers. |

An undeclared member at either level is a refusal, not a thing to ignore. This follows the
default-deny-by-shape rule the elicitation envelope states in §18.3, and for the same reason: a
member a verifier silently skips is a member an adversary can add.

### 26.2 The digest, and exactly what it covers

`digest` is the SHA-256 of the **canonical node bytes** of the document, rendered lower-case hex. It
is not a digest of the envelope, and it is not a digest of the bytes the document happened to arrive
in. A verifier recomputes it by decoding the `document` member and re-encoding the decoded tree
through the canonical node encoder of §2 and §3.

Two consequences follow, and both are deliberate.

A document transmitted in a non-canonical spelling that the lenient profile of §16 normalises to the
same tree still verifies, because what was signed is the tree and not its transport spelling. A
verifier that wants byte fidelity of the received document as well has a separate question to ask,
and this envelope does not answer it.

A document whose canonical form differs by one byte fails the comparison, whatever produced the
difference. The refusal is the digest comparison and not the signature, which is worth distinguishing
in a report: a digest mismatch says the attestation is authentic and the document is not the one it
covers, where an invalid signature says the claim itself does not stand up.

The digest, the signing input of §26.3 and any content address a host computes elsewhere are three
different things over three different byte sequences, and a document that conflates them will
eventually join on the wrong one.

### 26.3 The claim pre-image

The signature covers the UTF-8 bytes of one canonical string, and that string is never the envelope.
Its member order is **pinned**, not sorted, in the same shape and for the same reason as the segment
attestation's claim payload: it is a signing input, produced identically by every signer and every
verifier, and pinning removes any question of what a sort would have done.

```
{"documentVersion":1,"algorithm":<algorithm>,"digest":<digest>,"keyId":<keyId>,"signedAt":<signedAt>,"claims":<claims>}
```

`documentVersion` is the literal `1`, the version of the claim shape itself, and it is folded into the
pre-image rather than carried in the envelope. It is therefore bound by the signature, and a verifier
folding a different version reproduces different bytes and reports an invalid signature.

`<claims>` is the same object the envelope carries, rendered with Ordinal member order and the string
escaping of §2 rule 6. `<signedAt>` is the bare integer. String members use §2 rule 6 escaping, so the
pre-image is byte-identical on every host that follows §2.

Every field of the claim is inside the pre-image, so a party who can rewrite the stored envelope can
alter none of them without invalidating the signature. That includes `signedAt`, which is what makes
a revocation boundary meaningful against a store-writer, and `claims`, which is what makes the model
identity a claim rather than an annotation.

### 26.4 Verification is a host obligation

**A conformant decoder does not verify anything by decoding.** Verification is a separate act a host
performs deliberately, and this specification names it here so that no implementation can treat it as
implied. A host that decodes an attested document and reads its claims without verifying has read an
unauthenticated assertion, and must not describe it otherwise.

A verifier holding a key directory of its own performs these steps, in this order:

1. Parse the envelope. Refuse an undeclared member, a missing member, a member of the wrong type, or a
   `$attestedDocument` value this decoder does not implement.
2. Resolve `keyId` in the verifier's **own** directory. An unresolved id is its own refusal class: the
   remedy is establishing the key out of band, not distrusting the document.
3. Refuse when the resolved key's algorithm differs from the claim's. A signature cannot be valid
   under a key of a different algorithm, and an algorithm id names one curve, so a verifier checks the
   curve rather than the key size. A key size does not identify a curve.
4. Refuse when the key carries a revocation boundary at or before `signedAt`.
5. Reconstruct the pre-image of §26.3 and verify `signature` over it under the resolved key.
6. Decode `document` and recompute the digest of §26.2. Refuse a mismatch.

Advisory lifecycle findings, an expiry that predates `signedAt` or a validity start that postdates it,
are warnings on a successful verdict and never failures. An expiry that silently invalidated history
would be a mechanism for losing records, not for authenticating them.

The verdict is typed, never a boolean. The refusal classes above demand different responses from a
consumer, and a caller handed `false` cannot tell an unknown key from a forged signature from an
edited document.

Verification requires nothing beyond the envelope and the verifier's own directory. In particular a
key travelling inside the envelope, or beside it, is never a trust root: a party who mints a key pair
and publishes the public half has produced a document that agrees with itself.

### 26.5 What the envelope proves, and what it does not

It proves exactly this: the holder of the named key signed these canonical document bytes together
with these claims, at the asserted instant.

It does not prove that the claims are true. `model` and `promptDigest` are assertions by the signer,
carried intact and bound to the bytes; nothing here checks that the named model produced the document
or that the digest is of the prompt that was used.

It does not prove that the key holder is honest. A compromised or dishonest signer signs its own
forgery, and the mechanism moves the question to key custody rather than answering it.

It does not prove that a person authored the document. A key is held by a host, so the claim is that
this host stood behind these bytes.

It does not defend against a signer backdating `signedAt`. The field is bound against a store-writer,
not against the signer, so a revocation boundary compared against it is a co-operative-failure
mechanism.

It says nothing about a document that carries no envelope. An unattested document is honestly
unattested: that is a true statement about it, not a defect in it, and a consumer asking an evidence
question treats it as a refusal. Whether an envelope is required is a policy that belongs with the
verifier and never with the document, because a document that could declare itself exempt could have
that declaration written by whoever wrote the rest of it.

### 26.6 Capability admission

A `Mount` (§4o) carries a `capabilities` list, and that list is a request rather than a grant: it
arrives on the wire, so a decoded tree names whatever tags it likes. A host that admits guests from
elsewhere may make a verified attestation a precondition of granting any of them, denying the whole
list when verification did not succeed or when the verified key is not one the host admits for that
purpose.

This is a host-side narrowing, on the same footing as §23's kind admission policy. It narrows no wire:
a document refused a capability is still a valid document, and conformance is measured with no such
policy in force.

### 26.7 Conformance

The vectors are `attestation/document-corpus.json`, a self-contained corpus file beside the segment
attestation's `descriptor-corpus.json`.

**It is deliberately outside `manifest.json`.** A host that has not adopted this section runs its
manifest-driven suites unchanged and reports nothing new, which is what lets the corpus land ahead of
any host implementing it. A host that has adopted reads the file by name, exactly as the segment
attestation's corpus is read.

Its `claims` array pins the pre-image of §26.3: build the string from the fields, assert byte
equality with `canonical`, and cross-check the `sha256` convenience digest. This leg needs no
signature verification at all, so a host can pin the bytes before it has any crypto.

Its `documents` array carries an envelope, the key directory contents a verifier is to hold, and the
expected verdict: `verified`, `digest-mismatch`, `signature-invalid` and `unknown-key`. The three
refusals are the point. A corpus of accept vectors alone cannot tell a verifier that works from one
that returns success unconditionally.

**Forward coupling.** A change to any member, ordering, encoding, refusal class or verification step
in this section updates the normative text, the `attestation/document-corpus.json` vectors, and every
host that has adopted, in the same change-set.

---


## 27. Host capability manifest (Phase 1582)

A harness that runs a host against this corpus meets two kinds of shortfall, and they have opposite
remedies. A fixture may exercise a construct the **host** does not model — a kind, a union case, a
slot its type model has no spelling for — in which case nothing the harness can do will make the
fixture pass, and the honest outcome is to hold it aside until the host grows the construct. Or the
fixture may exercise a construct the host models perfectly well and the **harness** does not emit, in
which case holding it aside hides the harness's own lag.

Telling the two apart has, until now, been done by hand: a list of fixture ids beside the harness,
each with a sentence naming a construct. Such a list is exactly as honest as its last
re-measurement, and it decays silently in both directions — an entry outlives the release that
closed its gap, and a shortfall nobody listed reads as a pass. This section specifies the mechanism
that replaces it. A conformant host **publishes a capability manifest**, generated from its own type
model, enumerating the wire constructs it can author; a harness **computes** its expected-unmodelled
fixture set as *corpus minus manifest*. A wrong entry then cannot exist, because there are no
entries — there is a projection.

The manifest is a **host-side declaration**, like a §23 admission policy and unlike everything else
in this document: it never appears on the wire, is not negotiated with a peer, and does not narrow
the format. §11's forward-coupling rule is untouched.

### 27.1 The generation rule (normative)

- A manifest **MUST be generated from the host's own type model** — the declarations that decide what
  the host can author — and **MUST NOT be hand-written**, in whole or in part. A hand-maintained
  token list is the artefact this section exists to remove, and one embedded inside a generator is
  the same artefact with a longer path to it.
- The generation **MUST run in the host's own gate**, and the gate **MUST fail** when the published
  artefact differs from what the generator now produces. A manifest that is only regenerated when
  someone remembers is a hand-written list with extra steps.
- The generation **MUST be falsifiable**: removing a construct from the host's type model removes
  exactly that construct's tokens from the manifest, and nothing else. A host's gate is expected to
  prove this against its own model rather than assert it.
- A host **MUST NOT declare a token it cannot author.** The two directions of error are not
  symmetric. **Under-declaration is recoverable** — a consumer holds a fixture aside that would have
  passed, and §27.4's self-clearing rule names it on the next run. **Over-declaration is a defect**:
  a consumer reads a genuine host gap as its own lag and is sent to fix code that is not wrong.
  Where a host cannot decide a family mechanically, it declares that family **not covered** (§27.3)
  rather than guessing at it.

### 27.2 Token grammar

A **construct token** names one position in the wire vocabulary, keyed to the §4b vocabulary as
`idl.json` renders it — `kinds[].tag`, `unions[].name`, `unions[].cases[].tag`, `records[].name` and
the `fields[].name` wire keys. It is a dotted path:

```
token          := kindTok | fieldTok | caseTok | hostedTok
kindTok        := "Kind" "." Tag                            ; Kind.Drawing
caseTok        := Union "." Tag                             ; Binding.Expr
fieldTok       := "Kind" "." Tag "." wireField              ; Kind.Chart.annotations   (kindFields)
                | Union "." Tag "." wireField               ; Binding.Transform.params (caseFields)
                | Record "." wireField                      ; Accessibility.liveRegion (recordFields)
hostedTok      := fieldTok "." HostedTag                    ; Binding.Transform.source.State
Tag            := [A-Z][A-Za-z0-9]*                         ; a wire discriminator ($type)
HostedTag       := [A-Za-z][A-Za-z0-9]*                     ; a discriminator inside a hosted payload
wireField      := [a-z][A-Za-z0-9]*                         ; a wire key
Union          := an `unions[].name`;  Record := a `records[].name`
```

Three properties of the grammar are load-bearing:

- **`Kind` is the one reserved head.** `NodeKind` is not an `idl.json` union — the kinds are their own
  top-level enumeration — so it has no name to borrow, and a reserved head is what keeps
  `Kind.Badge` from reading as a case of a union called `Kind`.
- **Case matters, and it is the whole disambiguation.** A discriminator is `PascalCase` and a wire key
  is `camelCase` throughout this format, so a two-segment token whose second segment starts uppercase
  is a union case and one that starts lowercase is a record field. A host that spells its own fields
  differently (`snake_case`, say) maps them to the wire key when it generates: a token is a statement
  about the *wire*, not about a host's identifiers.
- **A `hosted` slot is addressed by extension, one level only.** `idl.json` types a few slots as
  `hosted` — opaque to the structural vocabulary, with the payload's own discriminator inside — and a
  host may model such a slot more narrowly than the wire allows. `hostedTok` extends the token of the
  *field* that holds the slot with the discriminator immediately inside it, and stops there; deeper
  structure inside a hosted payload is outside this grammar. **A hosted payload's discriminator is
  the one place the PascalCase rule above does not hold** — the compute vocabulary those slots carry
  spells its own tags in `camelCase` (`groupBy`, `binary`, `lit`) — so `HostedTag` admits either
  case. It stays unambiguous because a hosted token is always one segment longer than the field token
  it extends, and a field token's last segment is always `camelCase`.

### 27.3 The document

```json
{
  "$manifest": "fuaran.host-capability/1",
  "host": "fuaran-py",
  "hostVersion": "0.5.0",
  "corpusAuthority": "87063b3b815c1c4e96eeaf25b394411c91be014a",
  "generator": "fuaran_ui.conformance.host_capability",
  "families": {
    "kinds":       { "covered": true },
    "unionCases":  { "covered": true, "scope": ["Action", "Binding", "…"], "reason": "…what the scope leaves out…" },
    "hostedCases": { "covered": false, "reason": "…one sentence…" },
    "kindFields":  { "covered": false, "reason": "…one sentence…" }
  },
  "tokens": ["Binding.Static", "Kind.Badge", "…"]
}
```

- `$manifest` is the format identifier and version. A consumer that does not recognise it **MUST
  refuse the document** rather than read the members it happens to know.
- `hostVersion` is **the host release this manifest describes** — see §27.4's version binding, which
  is the whole reason the field is required.
- `corpusAuthority` is provenance, not a dependency: the corpus commit the host's vocabulary was last
  attested against, or `null`. A manifest is a projection of the host's type model and is generated
  without reading this corpus at all.
- `families` declares, per token family (`kinds`, `kindFields`, `unionCases`, `caseFields`,
  `recordFields`, `hostedCases`), whether this manifest makes any claim about it. A family the
  document omits is **not covered**. A `covered: false` entry carries a one-sentence `reason`, and
  that sentence is the artefact: it is where a host says what it could not decide mechanically, in a
  place a consumer reads rather than in a comment nobody does.
- A covered family may narrow itself with **`scope`** — the list of *scope keys* it makes claims
  about. Absent `scope` means the whole family. The scope key is the union name for `unionCases` and
  `caseFields`, the record name for `recordFields`, and the `Union.Case.field` slot for
  `hostedCases`; `kinds` and `kindFields` have no scope key and take no `scope`. A narrowed family
  also carries a `reason` saying what the narrowing leaves out.

  **`scope` is the member that keeps a partly-derivable family usable at all.** A host will typically
  resolve most of a family from its model and one or two members not at all — a union whose
  discriminator it computes at runtime, say, which no introspection can enumerate. Without `scope`
  that host has two bad choices: declare the family uncovered and lose every union it *did* resolve,
  or declare it covered and have a consumer read its unresolvable members as gaps. Neither is what it
  knows.
- `tokens` is the sorted, deduplicated set of tokens the host can author, in the covered families and
  within their declared scope. A token outside that is a defect.

The structural rendering is [`schemas/host-capability-manifest.v1.json`](schemas/host-capability-manifest.v1.json),
subordinate to this text as every schema in this repository is.

### 27.4 Consuming a manifest (normative for a harness)

Given a manifest and a corpus, a harness derives each fixture's token set by walking the fixture's
wire document against `idl.json`, and then:

1. **The expected-unmodelled set** is every fixture exercising at least one token that is **claimed**
   — its family is declared covered and its scope key is within that family's `scope` — and is
   **absent** from `tokens`.
2. **Silence outside a claim is NO CLAIM.** A harness **MUST NOT** infer that a construct is
   unmodelled from its absence in a family the manifest does not cover, or in a scope key that family
   does not list. This is the rule that makes §27.1's "declare it not covered rather than guess" safe
   to obey.
3. **A fixture that fails outside the expected set is the HARNESS's lag** and MUST fail the suite.
   That is the entire point of computing the set: a shortfall nobody declared is now a failure rather
   than an omission.
4. **A fixture inside the set that PASSES MUST fail by name.** Either the host grew the construct and
   the manifest is stale, or the manifest under-declares — both are worth knowing, and a silently
   passing quarantined fixture is how the hand-written list decayed.
5. **Version binding.** A consumer **MUST NOT** derive an expected set from a manifest whose
   `hostVersion` differs from the version of the host it is actually executing. It reports the
   mismatch **by name** — both versions — and falls back to whatever pre-manifest path it has. A
   manifest is a statement about one release; applying it to another is precisely the stale claim
   this section replaces, made harder to see because it looks computed.
6. **A harness MAY keep a declared RESIDUAL beside the computed set, and every residual entry MUST
   name the uncovered claim it stands in for.** Rule 2 leaves a hole by design: where a manifest makes
   no claim, the harness knows nothing, and a fixture whose only host gap lies there is neither
   computed-unmodelled nor honestly failable. A residual entry fills that hole — and, so it cannot
   become the hand-written list again, it carries the family (and scope key, where the family has
   one) it relies on being unclaimed. A harness **MUST fail** on a residual entry whose named family
   and scope key the manifest *does* claim: that entry is either already computed or contradicted, and
   either way it is stale. The residual therefore shrinks monotonically as hosts widen coverage, and
   an entry cannot outlive the gap it names without saying so out loud.

### 27.5 What is not claimed

- **A manifest is not a conformance claim.** A declared token says the host has a spelling for the
  construct — never that its bytes are right. The corpus decides that, and a host that declares
  everything and round-trips nothing fails exactly as it did before.
- **`hostedCases` rests on the host's own model alone.** A hosted slot is opaque to `idl.json`, so
  there is no spec-side enumeration to check a host's correspondence against, and the
  under/over-declaration asymmetry of §27.1 is the only protection there is. It is stated here rather
  than left to be discovered.
- **Decode is not covered by the token families above.** These name what a host can AUTHOR. Lenient
  decode (§16), a §23 admission policy, and a host's decode-upgrade tags are separate declarations
  and are not derivable from a manifest.
- **A manifest describes one host at one version**, and nothing in it is transitive: two hosts'
  manifests are comparable only as sets, and no host may read another's as evidence about its own.

### 27.6 Adoption

Each host adopts on its own phase; a host with no manifest is not non-conformant, and a consumer of
one keeps whatever pre-manifest path it had (§27.4 rule 5).

- **`fuaran-py` is the first host** (Phase 1582). Its generator reads the host's authoring model — the
  discriminator each authoring record writes, and the union aliases that group them — and publishes
  `conformance/host-capability-manifest.json`. It covers `kinds`, and `unionCases` narrowed by
  `scope` to the twenty unions its aliases resolve; it declares the three field families and
  `hostedCases` not covered, each with its reason. Its scope excludes the two unions whose host
  spelling computes a discriminator at runtime rather than declaring it — the shape §27.3's `scope`
  paragraph describes, met on the very first adoption.
- **`fuaran-ts`** has the easiest adoption of the three that follow: its factory namespaces and its
  decoder's case tables are both values, so the token set is an enumeration rather than an
  introspection, and its `hostedCases` correspondence is explicit in the compute module.
- **`fuaran-go`** has no sum types, so its union cases live as discriminator strings already — the
  representation §23.2 chose for the same reason. Its manifest is closer to a projection of its
  existing case tables than to a derivation from a type model, which satisfies §27.1 provided the
  tables are the model rather than a copy of it.
- **`fuaran-rs`** models the closed wire DUs as native `enum`s with exhaustive `match`, so its
  generator can be a compile-time enumeration and its under-declaration risk is the lowest of the
  four. The one thing to watch is the opposite error: an `enum` variant that exists for decode but
  has no authoring path is an over-declaration, which §27.1 forbids.

**Forward coupling.** A change to the token grammar or the document members in this section updates
the normative text, `schemas/host-capability-manifest.v1.json`, every published manifest, and every
harness that consumes one, in the same change-set.

### 27.7 Corpus families — what a host certifies (Phase 1938)

The token families above say what a host can AUTHOR. A second question has had no machine-readable
answer: which of this corpus's families does a host's suite actually RUN? Each script host answered it
with a printer — a hand list of covered fixture kinds beside a loop that logged the rest — and a
printer cannot be wrong loudly. It saw only the root manifest's kinds, so it could not see a family that
enumerates itself (`decode-policy/`, `laws/`, `merge-conformance/`, `stored-emissions/`); the same
copied list logged `style-observer` as a lag on three hosts that certified it in another test; and
§23.6's "silently untested is not allowed" had nowhere to be checked. `corpusFamilies` replaces the
printers.

**The family set is derived from this repository's tree, never listed.** A corpus family is:

1. each distinct `kind` among the root [`manifest.json`](./manifest.json)'s `fixtures` — the families
   the reference emitter generates (`node-round-trip`, `envelope-reject`, `style-observer`, …); and
2. each top-level directory that carries a `manifest.json` of its own — the **self-enumerated**
   families — named by the directory (`decode-policy`, `dag`, `merge-conformance`, …). Where that
   manifest carries a `families` array of objects, the directory is not one family but several: each
   entry's `id` names the family `<directory>/<id>` (`laws/capabilityLaws`, `apply/limitsApply`).

So a family joins the set by existing — a new root kind, a new directory with its own manifest, or a new
entry in a self-enumerated manifest's `families` — and nothing else is edited for it to be demanded of
every host. A top-level directory with no manifest of its own (a single goldens file, a lowering pair
set) is not yet an enumerated family; giving it a manifest is how it becomes one.

**The member.** A host's capability manifest carries `corpusFamilies`, an object naming **every** family
in that set exactly once:

```json
"corpusFamilies": {
  "decode-policy": { "notApplicable": "this host declares no §23 admission policy" },
  "laws/transformLaws": { "pending": "the evaluator does not yet run the drawn transform sample" },
  "node-round-trip": "covered"
}
```

- `"covered"` — the host's own suite RUNS the family and asserts its outcomes. A family read only to be
  counted is not covered.
- `{ "notApplicable": "<reason>" }` — the family describes a capability this host deliberately does not
  have (a §23 policy it does not offer, a renderer obligation on a host with no renderer). The §22.2
  footing: one sentence a reader can check.
- `{ "pending": "<reason>" }` — a lag: the host has the capability, or should, and its suite does not
  run the family yet. §11's additive-family step 4 already distinguishes `pending` from `n/a`; this is
  that answer, where a gate reads it.

**The obligation is on the host's own gate.** A host that publishes the member MUST fail its own gate
when the member omits a family the corpus has, and when it names one the corpus no longer has — the
second is a declaration that outlived its family. A harness reading the member derives the set from the
corpus it is running against, never from a copy. Unlike the token families, the member is a host
**statement**, not a projection of a type model: no introspection can see which families a test suite
runs. §27.1's generation rule therefore binds `families` and `tokens`; `corpusFamilies` is declared in
the host's generator source, published through the same generator, and held to the corpus tree by the
gate — which is what a printer never was.

**Adoption.** `fuaran-py` publishes it in `conformance/host-capability-manifest.json`; `fuaran-ts` in
`packages/conformance/host-capability-manifest.json`; `fuaran-go` and `fuaran-rs` in
`host-capability-manifest.json` at their repository roots. The TypeScript, Go and Rust manifests make no
token claim yet — each declares the six token families not covered, with its reason, which §27.1 makes
the honest form until a token generator lands — and their `corpusFamilies` member is what they were
published for. **The member is required of every codec host in the §11.0 roster (Phase 2301)**: the
schema makes it a required member, and the change-set runner (§11.3) refuses a roster run in which a
codec host's manifest is absent, omits a family the corpus enumerates, or names one it does not. The
reference host therefore publishes one too, `host-capability-manifest.json` at its repository root,
declared by hand (the runner is its family gate); it makes no token claim yet, for the same reason as
the three above.

**Forward coupling.** A change to the derivation rule or to the member's value grammar updates this
section, [`schemas/host-capability-manifest.v1.json`](schemas/host-capability-manifest.v1.json), every
published manifest and every host's family gate in the same change-set. A new family needs none of
that: each host's gate turns red until its manifest names it, which is the point.

### 27.8 Every family has a producer and a normative sentence (Phase 2302)

§27.7 says which families a host runs. This section says where each family comes from. The corpus
certifies behaviour as well as bytes (the apply, law and diff families are behaviour), and a behaviour
the corpus does not certify is found again in every host by audit. A family whose vectors no program
writes is worse: it drifts from the behaviour it pins, because nothing re-derives it when the
behaviour moves. So **every family in the §27.7 set carries a record naming its producer, the stamp
that pins the producer state it was emitted at, and the section that holds its normative sentence**.

#### 27.8.1 The record

The records live in [`corpus-producers.json`](corpus-producers.json) under `families`, one per family,
keyed exactly as §27.7 derives the family:

```json
"envelope-reject": { "spec": "15.2", "producer": { "repository": "fuaran-ui/fuaran-dotnet", "emit": "dotnet run --project src/Fuaran.UI.JsonDecode.Tests -- --emit-corpus <corpus dir>" }, "source": "since" },
"laws/decimal":    { "spec": "27.8.2", "producer": { "repository": "Fuaran-Core/fuaran-core", "emit": "dotnet run --project tools/Fuaran.Core.Tools -- render laws <corpus dir>" }, "source": "kitVersion" },
"lowers-to":       { "spec": "30.3", "authored": "hand-authored from the section 30 table and never emitted by any host encoder" }
```

- `spec` — the section of this document (or `<FILE>.md <n>` of a sibling specification) whose text is
  the family's normative sentence. Text first, vectors second: a family is specified before a vector
  of it is accepted.
- `producer` — `{ repository, emit }`: the program that writes the family's vectors and the command
  that runs it. The vectors are that program's output; a row added by hand to an emitted family is
  erased by the next emit, and so is a defect.
- `source` — the stamp pinning the producer state the vectors were emitted at: `"since"` (each root
  row's reference release, §11.3), `"kitVersion"` (the producer release the family file carries), or
  `{ "commit": "<40 hex>" }` (a producer commit). Where a producer writes no stamp, the record's
  commit is the producer's main-line commit at the corpus commit that last wrote the family — the
  same date approximation §11.3 states for back-filled `since` values — and the next emit replaces it
  with the commit it ran at.
- `tier` — optional, and `"ui"` is its one value: the family's vectors carry bytes only a UI-tier codec
  writes (a UI `TreeOp`, a UI node tree), so the substrate tier cannot emit it and the UI hosts stay its
  producers. `chain`, `dag`, `merge-conformance` and `diff/treeDiff` carry it (fuaran-core D191, which
  found every one of their vectors UI-shaped). The check refuses any other value.
- `authored` — instead of `producer` and `source`: the reason no program emits the family. That is
  legitimate where the inputs ARE the specification (a §28 repair catalogue, a §23 policy table, a
  chosen sample of real emissions, the §22 semantic-invariant payloads) and is otherwise a lag, named
  in the reason, that a producer closes.

**The corpus checks itself.** [`check-family-producers.mjs`](check-family-producers.mjs) derives the
family set with the same function the change-set runner uses and holds the records to it. A family
with no record — a family without a producer — is a finding, and so are a record for a family the tree
no longer has, a record with neither or both of `producer` and `authored`, a producer with no source
stamp (or a `since` / `kitVersion` source over rows or a file that carry none), and a `spec` naming a
section the document does not have. A finding fails the corpus repository's own gate. A new family
therefore lands with its record, exactly as it lands with every host's §27.7 declaration.

#### 27.8.2 Behaviour families with no other home

The sentences below are normative for the families whose vectors are behaviour rather than wire bytes
and that no other section specifies.

- **`laws/<family>`** (`laws/manifest.json`) — a law-vector family carries `(input, expected)` pairs a
  producer computed by running its reference implementation; a host that implements the behaviour runs
  every vector through its own implementation and asserts the expected verdict or value, never the
  framing of the file. `capabilityLaws` pins the invocable-capability contract (argument validation,
  capture-replay key, declaration round-trip, id-stable enumeration); `decimal` the exact decimal's
  canonical text, order, exact sum and refusals; `fieldLaws` (§3.6.26) the schema field's canonical
  bytes, decode and refusals, and what its metadata moves in the schema fingerprint, delta and compatibility verdict; `propagationLaws` (Phase 2328, emitted by Fuaran-Core from
  `Fuaran.Core.Propagation`) the incremental propagation of a declared dependency graph — which nodes
  a change makes stale (the changed ids and every node that transitively reads one), the order the
  reference evaluates them in and its cyclic groups, an incremental re-evaluation from a prior
  evaluation that equals a full one and recomputes exactly the stale set, and the refusals of a change
  the graph does not hold and of an undeclared read; a host whose bindings re-render on a write asserts
  its own stale set against the `dirtySet` vectors, and its binding walk against `binding-propagation`; `canonicalFormLaws`
  (Phase 2381, emitted by Fuaran-Core from `Fuaran.Core.Idl`) the three canonical-form declarations of an IDL
  vocabulary over the fixture vocabulary the file carries as `vocabulary` — a member's aliases and an enum case's
  aliases, a member's presence condition (a member whose condition fails is dropped unread, whatever its value), and
  an empty-map or JSON default omitted at its default — each vector a `document` and the canonical bytes the
  reference decodes and re-encodes it to; a host whose codec is driven by an IDL reads the file's vocabulary and
  asserts those bytes, and §3.6 says why the UI vocabulary declares no presence condition or alias list yet; `transformLaws` (a drawn sample) and `dataframeParity` (one authored case per
  evaluator feature) the reference evaluator's answer to a `(source, pipeline)` pair — the result
  table's canonical bytes, or the refusal — which a host with an evaluator reproduces byte for byte. `derivationTraceLaws` (Phase 2767, emitted by `fuaran-dotnet` from
  `Fuaran.UI.Derivation`) is the derivation trace over those same pipelines, and §35 is its normative section.
- **`apply/skeletonApply`** — over the skeleton witness surface, each op either applies, with the
  result's canonical bytes and hash, or is refused with the class the vector names; a `Batch` applies
  atomically.
- **`merge-conformance`** — the merge by fold (§34), the DAG's only merge since Phase 2645: under the
  `foldFixtures` key (manifest version 2), two op deltas reconciled from a base, to the derived tree, the
  refusal envelope or the gate's verdict. The three-way tree merge's keys (`fixtures`, `refusalFixtures`,
  `totalityFixtures`) were retired with it at the cut.
- **`diff/treeDiff`** (`diff/manifest.json`) — over every authored `(before, after)` pair a host's
  structural diff produces the pinned op-script (the per-host script for a `divergent` pair), and
  `Apply(Diff(before, after), before)` encodes byte-equal to `after`. The round-trip law binds every
  host, including one whose diff differs in granularity from the pinned scripts.
- **`formatting`** (`formatting/manifest.json`, Phase 1941) — the `CellFormat` projection of a number:
  the text a host renders for a `Metric` value or trend, a `LabelValueRow` value and a grid cell. Each
  vector is `(value, format, expectedText)`; a host decodes `format` as a `CellFormat`, renders `value`
  through it, and asserts the text byte for byte. The text is the hydrating JavaScript's, because a
  server-rendered figure the browser re-renders differently is a hydration mismatch: `None` and
  `DateTime` are `String(x)`; `Number(d)` is `x.toFixed(d)`, and `Number` with no `decimals` is
  `x.toFixed(0)` for an integer and `String(x)` otherwise; `Percent(d)` is `(x * 100).toFixed(d)`
  followed by `%`, one place by default; `Currency(code, d)` is the code, one space and `x.toFixed(d)`, two places by default (Phase 2499);
  `SignificantDigits(d)` is `Number(x.toPrecision(d)).toString()`. So the text depends on no locale
  (a decimal point, no grouping; a figure that declares a `locale` is outside this family, Phase 2490), a tie at the last place rounds away from zero over the double's
  exact value, `String(x)` is positional from `1e-6` up to `1e21` and exponential (`1e+21`,
  `1.234e-7`) outside it, and a negative zero renders unsigned. A `value` that is a negative zero is
  written `-0.0`, so every JSON reader keeps its sign. A precision outside JavaScript's own range
  (`toFixed` 0 to 100, `toPrecision` 1 to 100) is not pinned.
- **`binding-propagation`** (`binding-propagation/manifest.json`, Phase 1764) — which bindings a write
  makes stale. A write names the channels it changed: a state key, a filter name, the selection a
  producer node publishes, a named query's result. **The bindings a write makes stale are exactly those
  of every node whose spec holds a binding that reads a written channel** — a `State` read of the key,
  which includes a `Transform` whose live `source` is that key and a `Transform` whose `params` bind a
  param to it; a `Filter` read of the name, including a param bound to it; a `Selection` read of that
  producer; and a `Query` read of that query, or of a query whose `dependsOn` names a written filter.
  No other binding is stale, and a write that names no channel makes nothing stale. Staleness is per
  node, not per slot: a host may re-evaluate every binding of a stale node. A read the spec cannot
  attribute widens the set and says so — a `Custom` node's host renderer may read any state key, so
  every state write makes it stale, and a filter, selection or query write does not. Each vector is
  `(tree, write, expected)`: a host decodes `tree` with its own decoder, computes the stale set with
  its own walk, and asserts `expected.readers`, the stale node ids sorted ordinally, and
  `expected.verdict` — `Exact` when no unattributable read took part, the set then being minimal as
  well as sound, and `Conservative` otherwise, naming each such read in `expected.because`. The
  vectors pass through a tree, which `laws/propagationLaws` does not: they certify the walk that
  derives the dependency graph, where those certify the graph's closure.
- **`validate`** (`validate/manifest.json`, Phase 2381) — which pre-emit defects a document carries,
  and where. [`validator/`](validator/) fixes the defect vocabulary (each code's severity and the
  concepts its message conveys) and says which codes each host implements; this family says which of
  them a given document raises. Each vector is `(tree, expected)`: `tree` is a canonical node
  document, and `expected` lists the defects the reference validator reports on it, each with its
  `code` and `severity`, the `node` id it is raised on (`null` where the defect names no node), and
  `path`, the location in `tree` of the node whose occurrence raised it. A node is an object at a
  position the vocabulary (`idl.json`) declares to hold a node: the root; a node's envelope `fallback` and
  its `state.onEmpty` and `state.onLoading`; and, in its kind, `children[i]`, `cases[i].child`, `child`,
  `fallback`, `body`, `default` and a slot argument's `tree`. An object anywhere else is not a node though
  it carries a string `id` and an object `kind`: a form field is located at the `Form` holding it. Every node the document holds is judged (§8.1): the envelope
  `fallback`, the kind's own positions, and the state alternatives `state.onEmpty` and
  `state.onLoading`, which are members of the node object and so part of the document. An id held by
  a state alternative and by the tree is a repeated id, and a defect on a node in a state alternative
  is raised there. A tree passed as a `FragmentRef`'s slot argument (`FragmentRef.args.<name>.tree`)
  is part of the referring document too (§8.1, Phase 2858): it shares the document's ids and its
  pre-emit rules, so an id held there and anywhere else in the document, another slot argument
  included, is a repeated id, and a defect on a node there is raised there. Whether a `Mount`'s
  input (`Mount.inputs.<name>.tree`) shares them is not stated, and no vector depends on it. **A finding is located at the occurrence
  that raised it**: where two nodes share an id and the later one carries a defect, the finding is
  at the later one. That holds for a finding judged across the whole tree too: it is judged from a
  binding, a form field or a declaration that one node holds, and it is located at that node, so
  where two nodes share an id and the later one's binding raised it, it is at the later one. `path`
  is `null` only where no node of the document raised the finding. **A finding whose subject is a
  repetition is one finding at EACH occurrence after the first, in document order, located at that
  occurrence** — a repeated node id (`FUARAN-DUP-ID`), a repeated case `match` value (`FUARAN082`), a
  repeated tree row id (`FUARAN126`), a repeated static token (`FUARAN136`), a state key written
  back by more than one handler-free form field (`FUARAN085`: at each writer after the first, on the
  `Form` holding it), a state key declared again with a different seed (`FUARAN106`: at each later
  declaration that disagrees with the first, which is the one that takes effect; a later one that
  agrees changes nothing and is no finding), a repeated inline table (`FUARAN107`: at each later
  copy, never one finding per pair of copies), and every other code whose subject is a repeated
  thing. The count of findings is the count of things to change, and the thing to change is the
  later one: `x, x, x` is two findings and `x, x, y, y` is two, and an id held three times is two
  findings, at the second and the third occurrence. `expected` lists a vector's findings in document
  order of their `path`. Document order is the canonical document's, positions compared as §29.3
  orders paths: `children[2]` before `children[10]`, and a node's envelope `fallback` before its
  `kind` and its `kind` before its `state` (§2 member order), so an id held by a node's fallback and
  by its child occurs first in the fallback. A host that implements the pre-emit tier
  validates every tree with its own decoder and validator and asserts that its findings, restricted
  to the codes its `validator-coverage.json` declares `implemented`, are exactly the expected
  defects restricted to the same codes, each on the stated node. **A finding's location is a path in
  the §29.3 grammar** — `$`-rooted, `.name` member segments and `[i]` for an array element,
  whatever the array holds (children, case arms, the
  entries of a `params` list); never an empty index (`params[]`) or an entry's `name` standing in
  for its index. An array element is always bracketed, so `$.kind.children.0` names a member `0`,
  never the first child. A host whose finding carries a
  path asserts that the path is the stated one or extends it at a segment boundary (§6), so a finding
  located below the node (its `stateKey`, a case's `match`) still names the node's own spelling.

**Forward coupling.** A new family's record lands in the same change-set as the family. A change to
the record grammar updates this section, the check, and `corpus-producers.json` together.

---

## 28. Deliberate repair (Phase 1923)

Models emitting canonical JSON drop or add a closing bracket often enough to be worth measuring:
over 12,707 stored emissions, 316 are malformed in one of the two shapes this section catalogues, and
282 of those decode once the bracket is put right. Each is a saved turn of an authoring loop. What
this section settles is **where** that value is taken: in a separate function the caller invokes and
can see, never silently inside decode.

**This section is non-normative for decode and normative for any host that offers repair.** A host
need not offer repair at all (§28.5). A host that does implements exactly this catalogue, with these
ids, these admissibility conditions and these output bytes.

### 28.1 Decode is strict

A conformant node decoder is **strict**: a document the parser refuses is `INVALID_JSON` (§6, §20),
and no decoder repairs a document by default. §20.2 row 2 in particular binds every decode entry
point: a surplus closer after the root value is `INVALID_JSON`, whatever repair would make of it.

A host may keep a **named, opt-in** decode posture that repairs, for callers that relied on an
earlier lenient default. Such a posture MUST be exactly `repair` (§28.3) followed by the strict
decode of what it returns: one implementation, never a second copy of a repair, and never the
default. It MUST report which catalogue ids it applied to each document it decoded.

### 28.2 The catalogue

The catalogue is **closed and versioned**. Catalogue version: **2**. Its entries, in the order
`repair` tries them:

| Id | Act | Touches | Since |
|---|---|---|---|
| `implied-node-close` | inserts the closing `}` a node wrapper owes | insertion only | version 1 |
| `over-close-unique` | deletes one or two surplus closers, iff exactly one deletion decodes | deletion only | version 1 |
| `wrong-type-close` | puts right a `}` that met a node-list array, iff its two readings agree | insertion or replacement of one closer, plus §28.2.1 completion | version 2 (Phase 1961) |

Every repair is **structural**: it inserts, deletes or replaces closing brackets (`}` / `]`) and
nothing else. No key, value, opening bracket or separator is ever invented, edited or removed. A new
repair, or a change to an existing entry's admissibility or output, is a specification change with
fixtures, and it moves the catalogue version. Version 2 added `wrong-type-close` and left both
version-1 entries, their admissibility and their output exactly as they were: every document a
version-1 host repairs, a version-2 host repairs to the same bytes with the same ids, and every
version-1 refusal by an `over-close-*` token is unchanged.

Positions below are **UTF-16 code unit** offsets into the input text, and lengths are counted in
UTF-16 code units. The scans below are over the raw text and are **string-aware**: inside a string
literal (from an unescaped `"` to the next unescaped `"`), a `\` skips the character after it, and
no bracket counts.

#### 28.2.1 `implied-node-close`

The class: a node wrapper's closing brace dropped at the end of an element of a `children` or `cases`
array — typically after a run of closers, the emission closes the nested value and `kind` and stops
one brace short of the node's own `}` — or the root node left open at end of input.

**Scan.** A pushdown scan over the text, starting at the first non-whitespace character, which MUST
be `{` (otherwise the entry does not apply). It tracks, for each open container, whether it is an
object or an array, its position in the JSON grammar (expecting a key, a `:`, a value, or `,`/closer),
the key of the member currently being read (objects), and — for an array — the key of the object
member whose value it is. Scalars are skipped as maximal runs of `-+.0-9a-zA-Z`; their validity is
the parser's concern, not the scan's. The scan closes **owed wrappers** at two tokens:

1. `]` read while the innermost open container is an object between members (after `{` or after a
   complete member), or
2. `,` read in an object after a complete member and followed (after whitespace) by `{` — an object
   continuation must be a key, so `,{` there is only legal at an enclosing array.

At either token the **owed chain** is: the innermost object, then every enclosing object that is
awaiting a value (its value being the object above it), ending at the first enclosing array. The
close is **admissible** only if that array exists and is the value of a member keyed `children` or
`cases`. Then one `}` is inserted at the token's offset for each object in the chain, the chain is
popped, and the array's pending element is complete. Any other token that does not fit the grammar,
an inadmissible chain, an unterminated string, or content after the root value makes the entry
**decline**.

**End of input.** If the text ends with the root value incomplete, the innermost open container MUST
be between members (object) or between elements (array); a cut mid-key, after `:` or after `,` is
truncation and the entry declines. Otherwise one closer per open container is appended, innermost
first (`}` for an object, `]` for an array).

**Output.** The input with each `}` inserted at its offset (offsets ascending, each insertion placed
before the character at that offset) and the end-of-input closers appended. The entry declines if it
inserted nothing, if it would insert more than the §21 maximum JSON depth (256) closers, or if the
output does not parse.

#### 28.2.2 `over-close-unique`

The class: the mirror image — one closer too many, `…}}}` where `}}` was owed. An owed closer has
exactly one legal home; a surplus one has as many candidate homes as there are enclosing levels, and
every choice re-assigns the members that follow it to a different owner. So this entry repairs only
when the choice is **unique**, and refuses otherwise.

**Profile.** A string-aware scan counts `depth` (+1 per `{`/`[`, −1 per `}`/`]`), its running
minimum, the offset of every closer, and the **first mismatch** — the first closer that finds no open
container, or closes one of the other kind. The document is in the profile iff it does not end
inside a string, its final depth is −1 or −2 (the **surplus**, 1 or 2), the running minimum equals
the final depth (the surplus is never re-opened), and a first mismatch exists. Otherwise the entry
does not apply (`not-in-catalogue`, if nothing else does).

**Bounds.** A document in the profile is refused with `over-close-bounds` when its length exceeds
**65,536** UTF-16 code units, when it has more than **512** closers, or when its deletion sets —
the closers (surplus 1) or the unordered pairs of closers (surplus 2) — number more than **8,192**.

**Candidates and enumeration order.** A candidate is the text with one closer (surplus 1) or two
closers (surplus 2) deleted. The **failure run** is the contiguous run of closers, whitespace
between them tolerated, ending at the first mismatch. Candidates are enumerated in two passes: first
every deletion set containing a closer in the failure run, then every other set; within a pass, by
the first deleted offset ascending, then the second.

**Admissibility.** Each candidate is parsed; unparseable candidates are skipped, and parseable ones
are **de-duplicated by parsed value** (two deletions inside one closer run yield two strings and one
document, which is one repair). Each distinct document is decoded by the strict node decoder **with
no admission policy** (§23 narrows at the decode that follows, never here). More than **32** distinct
documents is `over-close-bounds`. The entry repairs iff **exactly one** distinct document decodes
clean; none is `over-close-no-clean-candidate`, two or more is `over-close-ambiguous`.

**Output.** The **first candidate, in enumeration order,** whose parsed value is the accepted
document.

#### 28.2.3 `wrong-type-close` (catalogue version 2)

The class: an object closer `}` read while the innermost open container is an array — a node-list
array, closed with the wrong kind of bracket. Unlike the two version-1 shapes it has more than one
reading, and the entry exists to tell when those readings agree:

- **the array's `]` was dropped**: insert `]` before the `}`, which then closes the object the array
  belongs to;
- **the `}` was written for the `]`**: replace it with `]`, and the object it closed is still owed
  its own closer, later.

A third reading — the `}` is a surplus — is deliberately not one. A surplus closer has as many homes
as there are enclosing levels; enumerating them is `over-close-unique`'s work, under its own
profile, and taking the one at hand would be a guess.

**Profile.** A string-aware scan (§28.2) to the **first structural mismatch** — the first closer
that finds no open container, or closes one of the other kind. The document is in the profile iff
that mismatch is a `}`, the innermost open container is an array, and that array is the value of an
object member keyed `children` or `cases` (the key as written, between its quotes): the node-list
positions `implied-node-close` is gated to, for the same reason. The same defect in a data array
stays a visible error. A document cut inside a string, with no mismatch, whose first mismatch is any
other shape, or whose mismatching array is keyed otherwise is not in the profile.

The mirror — a `]` read while the innermost container is an object — is not this entry's: an owed
`}` before a `]` is `implied-node-close`'s class, and that entry's version-1 profile gate stays
exactly where it was.

**Readings, completion and admissibility.** With `p` the offset of the mismatching `}`, the readings
are, in this order:

1. **insert** — the text with `]` inserted before offset `p`;
2. **replace** — the text with the `}` at offset `p` replaced by `]`.

A reading that parses is kept as formed, with applied ids `[wrong-type-close]`. A reading that does
not parse is offered **once** to `implied-node-close` (§28.2.1) — whose end-of-input rule is what
completes a reading that leaves the root open — and if that entry repairs it and the result parses,
the result is kept with applied ids `[wrong-type-close, implied-node-close]`. Nothing else composes:
no reading is offered to `over-close-unique`, and no entry is applied twice. The kept readings are
**de-duplicated by parsed value**. The entry repairs iff **exactly one** distinct document remains;
two is `wrong-type-close-ambiguous`, and none is `wrong-type-close-no-candidate`. Uniqueness is
structural: nothing here consults the node decoder, which decides the repaired text afterwards
exactly as it decides any other (§28.3).

The two readings typically agree when the owed closer has one home — the replace reading's owed `}`
lands, by `implied-node-close`, exactly where the insert reading put it — and disagree when members
follow the mismatch, because each reading gives those members a different owner. That disagreement
is the field-ownership ambiguity §28.2.2 refuses, and it is refused here for the same reason.

**Output.** The text of the **first reading, in the order above,** whose parsed value is the
accepted document, and that reading's applied ids.

**Bounds.** None beyond the input's: two readings, each at most one `implied-node-close` scan and one
parse, so the work is linear in the input. A reading whose parse breaches a §21 limit is not kept.

**Measured (2026-10-01).** Over the 394 stored emissions that are not valid JSON, the version-1
catalogue refuses 38 as `not-in-catalogue`. Of those, 23 are not bracket defects (comments,
arithmetic written into a value, unescaped quotes, a stray quote), 6 are truncated, and 9 have a
bracket defect. **No closer replaced alone repairs any of the 38**; the shape the data does hold is a
dropped `]` before a `}`, sometimes with the end of input also short. Version 2 repairs 1 of the 38,
refuses 3 as `wrong-type-close-no-candidate` (each a surplus `}` at the mismatch with an owed `}`
missing elsewhere: two defects, refused), and leaves 34 `not-in-catalogue`; the version-1 entries'
counts are unchanged. The entry was specified for a model emission outside that set — a `}` closing
the root children array at the end of a document — which it repairs, and which the `repair/` family
pins.

### 28.3 The `repair` function

```
repair(text) → Repaired { text; applied: RepairId list } | NotRepairable { reason }
```

Pure: text in, text out, no other effect. In order:

1. `text` parses: **`Repaired { text unchanged; applied = [] }`**. Repair is the identity on
   well-formed input, which makes "repair, then decode strictly" a total composition.
2. The parse fails for a §21 limit: `NotRepairable { limit-exceeded }`. That is not malformed JSON.
3. `implied-node-close` repairs it: `Repaired { output; applied = [implied-node-close] }`.
4. The text is in the `over-close-unique` profile: its verdict — `Repaired { output; applied =
   [over-close-unique] }`, or its refusal.
5. The text is in the `wrong-type-close` profile: its verdict — `Repaired { output; applied }`, with
   `applied` as §28.2.3 states, or its refusal.
6. Otherwise: `NotRepairable { not-in-catalogue }`.

The entries never contend: an over-closed document fails the `implied-node-close` scan at its first
mismatch, and `wrong-type-close` is reached only by a document neither version-1 entry applies to —
which is why adding it changed no version-1 outcome. The one composition the catalogue states is
`wrong-type-close` then `implied-node-close`, inside §28.2.3, in that order and once. **The repaired text is not a decoded tree and is not trusted**: the caller decodes it
strictly and validates the result exactly as it would text that needed no repair. `repair` bypasses
neither.

### 28.4 Refusal tokens

| Token | Meaning |
|---|---|
| `limit-exceeded` | the input breaches a §21 limit; repair is not attempted |
| `not-in-catalogue` | no catalogue entry applies |
| `over-close-ambiguous` | in the over-close profile; two or more distinct candidates decode clean |
| `over-close-no-clean-candidate` | in the over-close profile; no candidate decodes clean |
| `over-close-bounds` | in the over-close profile; a §28.2.2 bound is exceeded |
| `wrong-type-close-ambiguous` | in the wrong-type-close profile; its readings yield two distinct documents (version 2) |
| `wrong-type-close-no-candidate` | in the wrong-type-close profile; no reading parses, with or without completion (version 2) |

### 28.5 Host statements

A host either implements the catalogue — every entry, byte for byte — or declares that it does not.
There is no partial implementation. The declarations live in `repair/manifest.json` under
`hostStatements`, and an implementing host also declares the **catalogue version** it implements
under `hostCatalogueVersions`, which MUST equal the version the host's own source states and the
version of the family it certifies:

| Host | Statement |
|---|---|
| `fuaran-dotnet` | implements, version 2 (the reference) |
| `fuaran-ts` | implements, version 2 |
| `fuaran-py` | no repair |
| `fuaran-go` | no repair |
| `fuaran-rs` | no repair |

A host moving from "no repair" to "implements" certifies the `repair/` family in the same change.

### 28.6 Conformance

The **`repair/` family** pins the catalogue: for each case, the input, the strict decoder's answer to
it, and either the repaired text (byte-exact) with the applied ids and the strict decode of that
text, or the refusal token. It includes the §20.2 row 2 input: strict decode refuses it, and `repair`
returns it repaired with `over-close-unique` named. The `stored-emissions/` family records each real
emission's repair outcome beside its strict verdict.

The ids are continuous with the reliance accounting a host keeps for its opt-in lenient posture:
`implied-node-close`, `over-close-unique`, `wrong-type-close`, and the refusal count
`over-close-refused` (the three `over-close-*` refusal tokens) are the same vocabulary, so a
per-document `applied` list, a decode outcome's recovered and refused lists, and an evaluation record
all name a repair the same way. The two `wrong-type-close-*` refusals are not counted under
`over-close-refused`; like `not-in-catalogue`, they leave the strict `INVALID_JSON` standing.

---

## 29. Multi-defect refusals (Phase 1935)

A node decoder that refuses a document reports **every independent defect it can establish**, as
one list, rather than the first defect its walk happened to reach. Two reasons, in order of weight.

- **An authoring loop pays a turn per defect it learns about.** A refusal that names one defect of
  several sends the author back to fix that one, and the next refusal names the next. Over 12,707
  stored emissions, 5,040 are refused by the strict node decoder (§28.1); 1,429 of those carry more
  than one independent defect, 4,883 defects beyond the first between them — each one a turn a
  one-error refusal costs and a list does not.
- **"First" was not defined.** Every host decoded fail-fast and returned one error, and the
  specification said nothing about which of several defects that was, because every reject fixture
  held exactly one. Two hosts that walk an object's members in different orders named different
  first errors for the same document — measured on 21 stored emissions, typically a `Box` whose
  `layout` and `role` were both wrong. Under this section the list is canonically ordered, so its
  first entry, and therefore the single error, is the same on every adopting host.

### 29.1 What is reported — the continue and stop rules (normative)

A **defect** is one §6 error, identified by its `Code` and `Path` (§29.4). The walk continues past a
defect wherever the rest of the document can still be decoded soundly, and stops where it cannot:

1. **Sibling members of one object are independent.** Each member of an object is decoded whatever
   its siblings hold, and a defect in one does not hide a defect in another. This holds for an
   object with declared members (a node envelope, a kind object, a spec, a binding, an action) and
   for an open map (a `TonedPill` `map`, `I18n` arguments, a `FragmentRef`'s `args`).
2. **Sibling elements of one array are independent.** Every element is decoded, and each element's
   defects are reported. Sibling nodes are sibling members or elements, so they are covered by
   these two rules: `children`, `cases`, a `fallback`, a `default`.
3. **A missing required member is a defect of that member**, reported at its own path (`$.kind.role`),
   whatever its siblings hold.
4. **A member's own checks belong to the member**: its JSON type, its enum or discriminator
   vocabulary, its range, a date's calendar validity. They are applied
   whatever its siblings hold.
5. **A rule relating two or more members** — exactly one of `value` / `valueFrom`, a `Switch` case's
   `match` / `when`, a `Binding.Local`'s `onCommit` / `commitTo`, an `Expr` param the expression
   reads and `params` does not bind, a `FieldRule` that constrains nothing — is applied **only when
   every member it reads is free of defects**. A rule over a defective member would report a
   consequence of that defect rather than a second one.
6. **A member read in the context of a sibling** — decoded under a sibling's value: a form field's
   `kind` under its `id`, a filter chip's control under its `name`, a `Transform` param's binding
   under the param's `name` — is decoded only when that sibling is free of defects. Its
   **presence** is still checked, per rule 3.

The walk **stops**, reporting the defect named and nothing beneath or beside it that it would hide:

7. **`INVALID_JSON`** — there is no tree to walk. The list is exactly that one defect.
8. **A §21 resource limit** — the list is exactly the one `LIMIT_EXCEEDED` defect the walk reaches,
   located as §21.2 rule 2 prescribes. A document that breaches a bound is refused for being
   unbounded, and what else it holds is not worth an author's attention until it is back inside.
9. **A discriminator defect** — `$type` missing, not a string, or not a recognised case
   (`UNKNOWN_DU_CASE`, `WRONG_NODE_KIND`), or a kind a §23 policy does not admit
   (`KIND_NOT_ADMITTED`). The discriminator selects what the object's other members mean, so none
   of them is decoded: the discriminator's defect is reported and its members' are not. The object's
   own siblings continue, per rules 1 and 2.
10. **A value of the wrong JSON type for its slot** (`WRONG_TYPE` at an object, array or scalar
    position): nothing beneath it is decoded.

The rules have one consequence a host can check itself against: **no reported defect lies at or
beneath the path of another** (a path `P` lies beneath `Q` when `Q` is a segment-wise prefix of
`P`, §29.3). A host that reports a defect under another has decoded something rule 9 or 10 says is
meaningless.

**Repair is unaffected.** `repair` (§28) acts on the text, before any decode; the defect list
describes what the strict decode of the text it is given establishes.

### 29.2 The list and the single-error form

- A refusal carries a **non-empty** list, in the canonical order of §29.3, with **one entry per
  (`Code`, `Path`)**.
- The single-error entry points are unchanged in shape and return **the first entry of the list**,
  so which of several defects a single error names is now fixed by this specification rather than
  by a host's member order. On a document holding one defect, nothing changes.
- An accepted document is accepted exactly as before. The list is a view of a refusal; it decides
  nothing a single-error decode does not.
- The reference host exposes the list as `JsonDecode.decodeNodeWithDefects` (and
  `decodeNodeObjWithDefects`), each taking the §23 policy; `@fuaran-ui/ops` exposes
  `decodeNodeWithDefects(json, policy?)`. Both also export `orderDefects`, the §29.3 order, for a
  consumer holding defects from elsewhere.

### 29.3 The canonical order (normative)

Defects are ordered by `Path`, then by `Code` (Ordinal). Paths compare **segment by segment**:

- **Segmentation.** After the leading `$`, a path is a sequence of segments: `.name` (the name runs
  to the next `.` or `[`) or `[digits]` (an index). A bracketed run that is not all digits is read
  as a name, bracket included. Every host splits the same string the same way.
- **A member is `.name` however its key is spelled.** A key that is not an identifier is written as
  it stands, unquoted: `$.accessibility.aria-hidden`, `$.kind.columns[2].kind.map.On time`
  (`reject-nearmiss-a11y-aria-hidden` and `reject-multi-map-key-order` pin them). There is no
  quoted form: `['…']` is not a segment of this grammar, and by the rule above it reads as a name
  with the brackets and quotes in it.
- **An index compares numerically** — `children[2]` before `children[10]`, which a string sort
  reverses. **A name compares Ordinally** (UTF-16 code units, the §2 rule 2 member order), so
  `$type` sorts first among a node's members and `Cancelled` before `On time` in a map, whatever
  order the document wrote them in. An index sorts before a name at the same position.
- **An ancestor sorts before its descendants**; two paths equal to the end of the shorter compare
  by length.

The order is the §2 member order applied to locations: a host can produce it by sorting the paths
it collected, whatever order it decoded in.

**An array element's path carries its index.** Rule 2 makes each element's defect its own entry, so
each must name its own element. Five positions named every element `[]`, so two defects there could
not be told apart and one entry per (`Code`, `Path`) would have merged them; they now carry the index
like every other array: a `Transform` / `Expr` binding's `params[i]`, a `Query` binding's
`dependsOn[i]`, a hole value space's `choices[i]`, a fragment's `holes[i]`, a `Mount`'s
`capabilities[i]`. Only the text of a refusal at those positions changed.
The index is the element's ONLY name in a path, below it as at it: a defect inside the `from` binding
of an entry of a `params` LIST (the array form) is at `params[i].from.…`, never
`params.<name>.from.…` — the entry's `name` is a member of the entry, not a segment of the list. The same grammar locates a pre-emit finding
(§27.8.2, `validate`).

### 29.4 What is compared: `Code` and `Path`

Two adopting hosts produce the same list: the same (`Code`, `Path`) entries in the same order.
`Message` and `ExpectedShape` stay diagnostic prose per host, as they are for a single error (§6);
a host whose message rewrites a defect (a more didactic wording) rewrites that entry in place.

### 29.5 Conformance — two tiers, and the host statements

A `reject` fixture may carry **`expectedDefects`**: the full list, as `{code, path}` objects in
canonical order. A fixture without it holds exactly one defect, the one its `expectedErrorCode` /
`expectedPath` name.

- **Adopting tier.** For every node `reject` fixture, the host's list is **exactly**
  `expectedDefects` where the fixture carries it, and exactly one defect satisfying the fixture's
  single-error fields where it does not; its single error is the list's head.
- **Floor tier.** A host that has not adopted reports one error, as before, and passes the ordinary
  reject leg: `expectedErrorCode` equal, `expectedPath` a prefix. For every fixture added by this
  section the single-error fields are chosen so that **every** listed defect satisfies them — one
  code, a shared path prefix — so a floor host naming any one of the defects passes unchanged. Five
  earlier fixtures carry `expectedDefects` too, because each turned out to hold a second, latent
  defect (a form's `onSubmit` carrying the closure sentinel); their single-error fields are
  untouched and name the first.

The multi-defect fixtures pin one case of each rule that decides a list: sibling members (the `Box`
`layout` + `role` case, present and missing), sibling nodes in numeric index order, an open map in
Ordinal key order, a context member (rule 6), and one fixture per stop rule — an unknown and a
missing discriminator, an unrecognised node kind, `INVALID_JSON`, and a depth breach hiding a
sibling's defect.

**Host statements.** Each codec host declares the tier it claims. A host moving from the floor to
adopting certifies `expectedDefects` in the same change.

| Host | Tier |
|---|---|
| `fuaran` (F#) | **adopting** — the reference; every node reject fixture's list is certified exactly |
| `fuaran-ts` | **adopting** — `@fuaran-ui/ops` certifies every node reject fixture's list exactly, byte-identical to the reference |
| `fuaran-py` | floor |
| `fuaran-go` | floor |
| `fuaran-rs` | floor |

### 29.6 Scope

This section binds the **node decoder** entry point (§20.1 names the entry points a rule binds).
The op decoder and every other entry point — envelope, elicitation, contract cards, teleport —
keep their single-error refusals, unchanged by it.

### 29.7 The measurement

Over the 12,707 stored emissions of §28, with the strict decoder on both adopting hosts: 7,667
accepted by each and 5,040 refused by each, the refusal lists identical, entry for entry, on all
5,040 — and so the single errors too, including the 21 on which the two hosts previously named
different first errors. 1,429 refusals carry two or more defects. Generated multi-defect variants
of the accepted documents were measured the same way; the only list disagreements they found are
documents the two hosts do not agree to REFUSE at all when they hold one of those defects alone —
an accept-set question for §20, not a question about lists.

---

## 30. Action lowering onto the bounded program core (normative, Phase 2103)

Every `Action` arm (§3.3) has a meaning on the **bounded path**: a host that runs a decoded tree's
actions without closures lowers each arm onto one arm of the bounded program core's action view and
interprets that. The core is the `Fuaran.Program.Bounded` package (repository
`Fuaran-Core/fuaran-program-dotnet`, `docs/generic-tier.md` §3.2), whose `ActionView` names eight arms;
six of them — `Sequence`, `Assign`, `Call`, `Leaf`, `Choose` (the `Choose` arm's own row, and the
one round-trip arm's answer) and `Require` — are the targets below. Until this section
the mapping was written down only in two hosts' code, so a third host running actions on the bounded
path had to reverse-engineer it from one of them. It is now the format's.

This section never re-spells a core arm: where it names one it uses the core's own name and says
nothing about that arm's semantics beyond which arm is chosen. Likewise the effect kinds named in a
leaf declaration are the client-effect discriminators the host's effect registry is keyed on
(`Navigate`, `Focus`, …), not new spellings.

### 30.1 The table

The table is **exhaustive over the closed union**. An `Action` arm with no row is a specification
defect, not a host's choice: a host whose action union gains a seventeenth arm fails §30.3's
completeness check until this table and the vector family both have its row.

| `Action` arm | Core arm | Leaf declaration (effect kinds / host calls) | Notes |
|---|---|---|---|
| `Chain` | `Sequence` | — | members are the `ops`, each lowered by this table, in order |
| `SetState` | `Assign` | — | the `key`; a literal `value`, or a `valueFrom` binding resolved at dispatch |
| `Call` | `Call` | — | the `endpoint`; `declaresTarget` is whether `into` is present (the core refuses a call that declares one) |
| `Navigate` | `Leaf` | effect `Navigate` | |
| `Focus` | `Leaf` | effect `Focus` | |
| `WriteToClipboard` | `Leaf` | effect `WriteToClipboard` | |
| `ReadFileBody` | `Leaf` | effect `ReadFileBody` | |
| `Print` | `Leaf` | effect `Print` | |
| `Invoke` | `Leaf` | host call, channel `Invoke`, name = `capabilityId` | |
| `Notify` | `Leaf` | host call, channel `Notify`, name = `channel` | |
| `AiTool` | `Leaf` | host call, channel `AiTool`, name = `toolName` | |
| `Confirm` | `Leaf`, then `Choose` | effect `Confirm` | **a round trip — two events** (Phase 2106). The gesture lowers to a leaf that asks: it emits the `Confirm` effect, whose token is the confirm's address, and runs no continuation. The ANSWER — the originating event re-delivered with `confirmToken` and `confirmAccepted` — lowers to `Choose` over the answer: `onConfirm` the true arm, `onCancel` (or the empty `Sequence`) the false. The answer is correlated (below) |
| `Dispatch` | `Leaf` | none, and **opaque**: reason class `in-process`, name `Dispatch` | its message has no wire projection (§4) and is folded by the host's own `update`, which no walk can see into — see below |
| `Choose` | `Choose` | — | Phase 2107: the core's own arm. `condition` is the entry and `exit` the exit assertion, both resolved at dispatch; `whenTrue` and `whenFalse` (or the empty `Sequence`) are the arms, each lowered by this table |
| `Require` | `Require` | — | Phase 2107: the core's halting guard over `condition`, resolved at dispatch |
| `CommitLocal` | `Assign` | — | **the one arm whose lowering reads the tree** (Phase 2198): the key is the `commitTo` of the form field it names, the value is the event's flush payload, a literal. A commit whose field declares no destination lowers to `Leaf`, declaring nothing — see below |

The two client-effect kinds no `Action` produces — `PushState` and `Download` — are absent
deliberately: they reach a host from the navigation layer, which is not a program tree's to demand.

A leaf declaration is what a lowered arm **may** demand, which is what a host's demanded-effect
projection reports and what a capability check is made against. It is an upper bound, not a promise
to emit: a `Navigate` whose route fails the §19 floor emits nothing and still declares `Navigate`.
The core arms the table never targets (`Repeat`, `Each`) have no UI spelling, by ruling (§3.6.34);
a host's lowering never produces them.

**`Dispatch` lowers to an OPAQUE leaf (Phase 2194).** A leaf that declares nothing reads, in a
host's demanded-effect projection, exactly like an action that does nothing — and a `Dispatch` is
not that: its message is folded by the host's own `update`, in process, and nothing a walk of the
tree can read says what that does. So its leaf declaration says it is an escape, using the bounded
core's own opaque mark (the core names the act and a reason class, and nothing more). The reason
class is `in-process` and the name is the arm's, `Dispatch`. A host's demanded projection then names
the escape in a member of its own, a signed envelope over that projection names it too, and a
reader can tell "cannot be analysed" from "harmless". The mark is a **disclosure, not an analysis**:
it says nothing about what the message does, and a host's coverage check refuses it until that host
has accepted the `in-process` class, which none does by default. A wire `Dispatch` carries no
message at all (§4); it is marked all the same, because the declaration belongs to the arm and the
projection is computed from the action, not from where it was decoded.

**`CommitLocal` lowers to an `Assign` keyed from the tree: the bounded flush (normative, Phase
2198).** A commit is the explicit "Apply" of a buffered form field (`Binding.Local`, §3.3.3), and on
the bounded path it writes. Phase 2130 found that the action alone cannot say what it writes, because
it carries only the id of the field it commits. So it is the one arm whose lowering reads the tree,
and a host running actions on the bounded path MUST flush it as follows.

- **The key** is the `commitTo` of the `Local` binding that is the value of the form field the commit
  names: the first form field with that id in document order, depth first, a `Form` node's own fields
  before its children. A host resolves it where the tree is in view, before the arm is lowered. When
  no form field has that id, or its value is not a `Local` declaring `commitTo`, the commit writes
  nothing on any host and lowers to a `Leaf` that declares nothing. That reading is true of it, so it
  is not a silent leaf.
- **The value** is the event's flush payload: the member of the admitted event's payload named by the
  field's id, the member a server-driven host's form flush already reads. A host reads it after the
  trust boundary has admitted the event and before the fold, so the `Assign` carries a literal and
  its reading's `from` is `false`. The value is written as it arrives: a string as a string, a number
  as a number, a boolean as a boolean. When the field's `Local` declares the `Number` codec, only a
  number is written. A string is read under the JSON number grammar after surrounding ASCII
  whitespace is trimmed, and any other value is refused. An absent or `null` member writes nothing.
  A refused value performs no write and is diagnosed. It is not an event-level refusal (§10.5).
- **The commits an event folds** are the ones its fold reaches. A gesture folds the commits its action
  reaches through `Chain`. A `Confirm`'s ask reaches none of its continuations, and an answer folds the
  commits of the continuation it selects. A commit interpreted with no tree has no field to look up
  and writes nothing.
- **Each flushed write meets the host's dispatch gate on its own**, as the `SetState` of that key and
  value, after the commit itself has passed the trust boundary. A denied write refuses the event, and
  nothing folds. Without this rule, a host whose policy admits a commit but not a write to its key
  would be bypassed by `commitTo`. The reserved namespace binds a commit's key exactly as it binds a
  `SetState`'s (§4.3).

A host's demanded-effect projection of a tree therefore names the namespace a commit writes, and its
coverage check asks for that namespace as it does for a `SetState`'s.

**`Confirm` is the one round-trip arm, and a bounded host correlates its answer (normative).** A
host running actions on the bounded path folds a `Confirm` in two events, as the row above says, and
MUST hold the confirm's question **pending** between them — where the tree can neither write nor
read it. An answer is admitted only when its token is pending AND still addresses a `Confirm` in the
node's current action, and admitting it consumes the token; **any other admitted event withdraws
every pending question**. An answer naming a token that is not pending — never asked, already
answered, or withdrawn — or one that addresses nothing is refused as an EVENT, which changes
nothing. The selected continuation meets the dispatch gate on its own before it runs (§3.6.22). The
token is the node id, `#`, and the confirm's structural path in the node's action — chain positions
and continuation names joined by `.`, the empty path naming the action itself — the same token a
server-driven host mints. A prompt that resolves to no text asks nothing. Four step-trace scenarios
— an answer of yes, an answer of no, a question withdrawn by an event that is not its answer, and an
answer given twice — pin the rule on every bounded host, in the bounded program core's
driver-semantics conformance family. A round trip's leaf declaration names its question's effect;
the demanded projection of a `Confirm` names that effect AND the union of both continuations'
demands, because which continuation runs is the reader's answer, which no projection can see.

### 30.2 The reading

A lowering is compared as a **reading** — a JSON value naming the core arm and what the table says
it carries:

- `Sequence`: `{"arm":"Sequence","members":[<reading>…]}`, one reading per member, in order;
- `Assign`: `{"arm":"Assign","from":<bool>,"key":<string>}` — `from` is `true` exactly when the
  arm carries `valueFrom`, so a commit's is `false`: its value is a literal the host read from the
  event (Phase 2198);
- `Call`: `{"arm":"Call","declaresTarget":<bool>,"endpoint":<string>}`;
- `Leaf`: `{"arm":"Leaf","effectKinds":[<string>…],"hostCalls":[{"channel":<string>,"name":<string>}…]}`,
  both members always present, empty where the table says none — and, for the round-trip arm
  (`Confirm`) only, a third member `"answer"`: the reading of what its ANSWER event lowers to; and,
  exactly when the leaf declares itself opaque (`Dispatch` only), a member
  `"opaque":{"name":<string>,"reason":<string>}`. A reading of an opaque leaf without that member, or
  of any other leaf with it, is a different reading (Phase 2194);
- `Choose`: `{"arm":"Choose","whenFalse":<reading>,"whenTrue":<reading>}` — the two arms, each read
  by this table; the entry (the reader's answer, or a `Choose` arm's condition) and any exit
  assertion are resolved at dispatch and are not stated;
- `Require`: `{"arm":"Require"}` — its condition is resolved at dispatch and is not stated.

A reading is a comparison form, not a wire: no document carries it, and nothing here asks a host to
encode one. Two readings are equal when they are equal as JSON values, member order ignored.

### 30.3 The `lowers-to/` vector family

[`lowers-to/`](./lowers-to/) holds one vector per row of §30.1 (two for `Chain`, `SetState`,
`Call`, `Confirm`, `Choose` and `CommitLocal`, which each have a second case worth pinning), enumerated by
[`lowers-to/manifest.json`](./lowers-to/manifest.json) — the authoritative list, never a directory
listing. Each vector is `{"action":<Action>,"lowersTo":<reading>}`, and a `CommitLocal` vector also
carries `"tree":<Node>`, the tree its key is found in (Phase 2198). A host certifies the family by:

1. decoding `action` with its **own** decoder, through the same entry point its bounded path uses,
   and `tree`, where present, with its own node decoder;
2. computing its own reading of the arm it lowers that action to, in that tree where there is one;
   and
3. comparing it with `lowersTo` as §30.2 says.

A certifying host also proves that the `commit-local` vector's action, lowered WITHOUT its tree,
fails the comparison, so the row cannot be met by a lowering that leaves the key unnamed.

The expected readings are **hand-authored from the table and emitted by no host**, the reverse of
the round-trip families: a reading derived by one host's mapping and certified by that same host
would grade its own paper. The manifest is therefore hand-maintained, and §12's regeneration rule
does not reach it.

The manifest's `arms` member lists the sixteen arm names. A host asserts, against its own closed
union, that every arm it holds is listed there and that every listed arm has at least one vector; a
host whose union and the list disagree fails, whichever side holds the extra arm.

A harness that can only pass certifies nothing, so a certifying host also proves, on every run, that
a perturbed reading fails its comparison.

**Host adoption.** Recorded here on the §11.0 convention:

| Host | `lowers-to/` |
|---|---|
| `fuaran` (F#) | **certifies** — through its UI witness's view of each arm, the one the bounded core folds over |
| `fuaran-rs` | **certifies** — through its own bounded loop's lowering, beside the interpreter it describes |
| `fuaran-ts` | pending — runs no bounded path |
| `fuaran-py` | pending — runs no bounded path |
| `fuaran-go` | pending — runs no bounded path |

### 30.4 What is deliberately not done

The UI spelling of an action is **kept**, and lowered by this table, rather than replaced on the wire
by a generic `Sequence`/`Assign`/`Leaf` spelling. The measured cost of that alternative, the
reasons, and the conditions that would reopen it are recorded in the language tier's decision log
([`DECISIONS.md`](../fuaran-dotnet/docs/DECISIONS.md) D10). In short: a generic spelling buys a host
that does not know this vocabulary nothing it can act on — a leaf it cannot perform is still a leaf
it cannot perform — and costs every document bytes and every host a migration, while two hosts
already agree on this table under the vectors above.

---

## 31. The operable surface (normative, Phase 2517)

A tree already says what a reader can do with it: a `Select` names a closed option set and a label, a
form field a typed value, a button an action. This section makes that a **specified projection** — the
tree's *operable surface* — so an instruction an agent supplies on a reader's behalf can be resolved
against the tree itself rather than against declarations kept beside it, and so every host reads the
same surface. Four parts: an optional `affordance` member on the wire (§31.1–31.2), the derivation
(§31.3), the resolution contract (§31.4–31.6), and the `operability/` family that certifies them
(§31.7). §31.8 is the renderer's annotation obligation for a node that declares an affordance.

### 31.1 The `affordance` member

`Select`, `Button` and every `Form` field (`FormField`) carry an OPTIONAL `affordance` object. It is
absent at `None` — every document written before it encodes to the bytes it always did — and every
member inside it is omit-at-default, so `{}` is the affordance that declares nothing beyond the node.

| Member | Type | Default (omitted) | Meaning |
|---|---|---|---|
| `patterns` | `string[]` | `[]` | Further SET forms (a `Select` / field) or CLICK forms (a `Button`). |
| `readPatterns` | `string[]` | `[]` | Further question forms; they resolve only to a `read` (§31.4). |
| `aliases` | `{alias, value}[]` | `[]` | A spoken `alias` resolving to the canonical option `value`. |
| `description` | `string` | absent | Free text a reader may render and MUST NOT parse. |
| `clearable` | `bool` | `false` | The node may be cleared (`clear <label>`). |
| `neverControllable` | `bool` | `false` | The node is withdrawn from the operable surface entirely. |

### 31.2 The slot rule (decode)

A pattern is literal text with at most one slot, spelled exactly `{value}`; any other `{` or `}` is
refused, so the pattern grammar stays closed. Which patterns must name the slot is the CARRYING kind's:

- On a `Select` or a field — a SET — every `patterns` entry names exactly one `{value}`. A set pattern
  naming none is refused: the instruction's value would have nowhere to go.
- On a `Button` — a CLICK — no `patterns` entry names one: there is no value for it to name.
- No `readPatterns` entry names one, on any kind.
- A blank pattern is refused.

Each refusal is `WRONG_TYPE` at the offending entry (`$.kind.affordance.patterns[0]`,
`$.kind.fields[0].affordance.readPatterns[1]`, …). An alias missing either member is `MISSING_FIELD`.

### 31.3 The derivation

`derive(mountId?, tree)` is a pure, total function from a tree to its affordances, in document order:
pre-order over the positions the node's KIND holds (its ordered children and its arms; never an
envelope `fallback`, and never a `Mount`'s inputs, which are the guest's own scope and are derived by the
host under the guest's mount id).

**Which nodes.** A `Select` or `Button` whose `id` is non-empty, and each field of a `Form` whose `id`
is non-empty. A node or field whose affordance says `neverControllable` yields NOTHING — it is absent,
not marked; an agent cannot tell it from a node that does not exist.

**Each affordance** carries:

- `node` — the node's `id` (a field's `id`), qualified as `<mountId>/<id>` when the host supplied a
  mount id.
- `kind` — one of `set`, `clear`, `click`, `navigate`, `read`.
- `id` — `<node>:<kind>`, unique within one derivation. It is the string a host's dispatch gate sees for
  an agent-initiated operation (`ActionDescriptor.Operate` on the reference host).
- `label` — the node's label when it is a `Literal`, else its `id` with `-` and `_` read as spaces;
  ASCII-lowercased and whitespace-collapsed (§31.4).
- `forms` — the label-derived defaults below, then the declared patterns (normalised the same way),
  duplicates removed, first occurrence kept.
- `slot` — on a `set` only (below).
- `description` — the declared description, verbatim.

**Per node:**

| Node | Affordances, in this order |
|---|---|
| `Select`, single | `set` (when it has a slot, or declared patterns), `clear` (when `clearable`), `read` |
| `Select`, `multiple: true` | `read` only — a single slot value cannot say which members of a list to keep |
| field | `set` (when it has a slot, or declared patterns), `clear` (when `clearable`), `read` |
| `Button` whose `onClick` is a `Navigate` | `navigate` |
| any other `Button` | `click` |

**Default forms.** `set`: `set <label> to {value}`, `change <label> to {value}`. `clear`: `clear
<label>`. `read`: `what is <label>`, then the `readPatterns`. `click`: `click <label>`, `press
<label>`. `navigate`: `go to <label>`, `open <label>`. The declared `patterns` follow the defaults of
the `set`, `click` or `navigate`.

**The slot** is typed by the node's value space:

| Value space | Slot |
|---|---|
| `Select` with a `Static` option list; field `Choice`, `SegmentedChoice`, `Combobox` with a `Static` list | `enumeration` — each option's `label` and `value`, and the aliases whose `value` names it. An option label that is not a `Literal` (§5) contributes the option's `value` as its label, as a node's `id` stands in for a non-literal node label |
| field `Number` | `number`, unbounded, not integral |
| field `RangedNumber`, `Range` | `number` with the field's `min` / `max`; integral when its `step` is a whole number |
| field `Rating` | `number` from `0` to `max`; integral unless `allowHalf` |
| field `Checkbox`, `Toggle` | `boolean` |
| field `Text`, `TextArea`, `DateTime`, `DateTimeRange`, `Color`, `Tokens`; a `Select` whose options are not `Static` | none: FREE TEXT |

**Free text has no slot of its own**, so it gets no default set forms, and a free-text node with no
declared pattern has no `set` at all. A declared pattern IS the deliberate slot: the `set` then carries
the declared forms only, and a `text` slot bounded at 256 UTF-16 code units. That is the author's
exposure, and §31.6 says so.

**`Resolve`** — host-side, never on the wire — is the node's OWN action applied to a slot value: a
`Select`'s `onChange` with the option value or, when it declares no handler and its `value` is a
`State` binding, a `SetState` of that key (the write-back default, §4); a field's `onChange` with the
value as a JSON value of the field's type, or the same write-back; a button's `onClick`. A `clear`
passes the absence (`onChange` with no value, a `SetState` with no value, an empty string to a field
handler). A `read` dispatches nothing.

### 31.4 Normalisation and clauses

1. An instruction longer than **512** UTF-16 code units resolves to nothing.
2. Runs of ASCII whitespace collapse to one space; the ends are trimmed.
3. Literals compare **ASCII-lowercased** (`A`–`Z` → `a`–`z`) and nothing else. A Unicode case fold
   differs between runtimes, which would make one instruction resolve differently on two hosts; the
   ASCII fold is also length-preserving, which is what lets a `text` slot keep the instruction's own
   spelling.
4. The instruction is **question-shaped** when it ends with `?` or its first word is one of `what`,
   `what's`, `whats`, `which`, `who`, `how`, `is`, `are`, `does`, `do`. A question-shaped instruction
   resolves only to `read` affordances, and an instruction that is not one never resolves to a `read`.
5. Trailing `?`, `.` and `!` are removed.
6. The instruction splits into **clauses** on the whole words `and` and `then`. More than **8** clauses,
   or an empty clause, resolves to nothing. A value containing `and` or `then` as a word is therefore
   reachable only through an alias or its option value.

### 31.5 Resolution

Each clause is matched against every form of every eligible affordance, **anchored at both ends**:

- A form with no slot matches a clause equal to it.
- A form with a slot matches a clause that starts with the text before `{value}` and ends with the text
  after it, with something between. The slot is **greedy** — it takes everything between the anchored
  literals — and **typed**: the captured text, trimmed, must decode against the affordance's slot.
  `enumeration`: equal to an option's label, an option's value, or one of its aliases (all compared
  ASCII-lowercased), yielding the option VALUE. `number`: a decimal numeral (`-`? digits, optionally `.`
  digits), within the bounds, whole when integral, yielding the numeral as written. `boolean`: `on`,
  `true`, `yes`, `enabled`, `checked` → `true`; `off`, `false`, `no`, `disabled`, `unchecked` → `false`.
  `text`: non-empty and within its bound, yielding the instruction's own spelling.

The outcome of `resolve(instruction, affordances)`:

- `resolved` — every clause matched exactly one affordance with one value: the `(id, value?)` pairs in
  clause order (a `set` carries its value; the other kinds carry none).
- `notResolved` — a cap was broken, or SOME clause matched nothing. Resolution is **all-or-nothing**:
  nothing in a partly-understood instruction is dispatched.
- `ambiguous` — every clause matched something and some clause matched more than one `(id, value)`:
  the distinct ids of the first such clause. The matcher never chooses.

### 31.6 What is not claimed

The matcher does not understand the instruction. It matches declared forms; a paraphrase none declares
is refused, which is the property this contract exists to provide, and an instruction asking for
analysis — to summarise, compare, or explain — matches no form and is refused for the same reason. A
declared pattern on a free-text node accepts any text within its bound, so an injection placed in the
value position IS the value: that is the author's exposure, opened deliberately. Dispatch is the host's:
an agent-initiated resolution is offered to the host's dispatch gate as a descriptor of its own,
default-deny, before the resolved action meets its own descriptor.

### 31.7 The `operability/` family

`operability/manifest.json` names `operability/operability-vectors.json`, so the directory is one
self-enumerated family, `operability` (§27.7). The reference host emits it (§27.8). Four sections:

- `wire.roundTrip` — `{id, canonical}`: decode `canonical` and re-encode; the bytes are equal (§31.1).
- `wire.reject` — `{id, input, expectedErrorCode, expectedPath}`: decoding `input` refuses with that
  code, at a path starting with `expectedPath` (§31.2).
- `trees` — `{id, mountId?, tree, affordances}`: decode `tree` with the host's codec, derive under
  `mountId` (absent: no mount), and compare the canonical encoding (§2) of the derived list with
  `affordances` byte for byte.
- `resolve` — `{id, stratum, tree, instruction, expected}`: resolve `instruction` over the derivation of
  the named tree and compare the canonical encoding of the outcome with `expected`.

An affordance encodes as `{id, node, kind, label, forms, slot?, description?}`; a slot as
`{kind:"enumeration", options:[{value, label, aliases?}]}`, `{kind:"number", integral, min?, max?}`,
`{kind:"boolean"}` or `{kind:"text", maxLength}`; an outcome as `{outcome:"resolved", resolved:[{id,
value?}]}`, `{outcome:"notResolved"}` or `{outcome:"ambiguous", ids:[…]}`.

`stratum` names the calibration stratum a case was recast from: **S1** declared and label-derived
verbatim hits; **S2** paraphrase misses; **S3** aliases and option labels; **S4** clears and reads;
**S5** compound clauses, all-or-nothing and the caps; **S6** analytical refusals; **S7** adversarial
refusals (withdrawn nodes, an injection in the value position, the length cap).

**The affordance-carrying documents live in this family, not in `nodes/` or `reject/`.** A host whose
codec predates §31.1 tolerates the unknown member on decode (§2 rule 2) and, until it adopts §15.8, drops it on
re-encode, so an
`affordance` in a `nodes/` round-trip would fail every such host until it adopts; here it is demanded
only of the hosts that declare the family covered (§27.7).

### 31.8 The renderer's annotations

A renderer stamps a `Select`, `Button` or field that DECLARES an affordance (and is not
`neverControllable`) with, in order: `data-ai-name` (its `id`); for a value node, `data-fuaran-shape`
(`choice`, `number`, `boolean`, `text`, or `unknown` when it has no `set`) and
`data-fuaran-controllable` (`true` when it has a `set`); `data-fuaran-commands` (every form, as
`[{phrase, effect}]` with effect `write` / `read` / `invoke` / `navigate`); `data-fuaran-aliases`
(`[{alias, value}]`, when any); `data-fuaran-values` (`{kind:"oneOf", values}` for an enumeration or a
boolean, `{kind:"numberRange", min?, max?}`, `{kind:"textLength", maxLength}`);
`data-fuaran-description` (when declared); and an `aria-description` sentence naming the first three
forms. JSON-valued attributes are canonical (§2). They go on the element an agent operates — the button
itself, a select's wrapper, the field's control — and an attribute the author already set wins. **A node
that declares no affordance is not annotated**, so every document written before §31 renders
byte-for-byte as it did.

### 31.9 Adoption

| Host | `operability` |
|---|---|
| `fuaran-dotnet` (reference) | covered — emits the family; `Fuaran.UI.Operability` is the resident derivation and matcher |
| `fuaran-ts` | pending — the codec round-trips and refuses per §31.1–31.2; the derivation and matcher are not yet ported |
| `fuaran-py` | pending |
| `fuaran-go` | pending |
| `fuaran-rs` | pending |

---

## 32. The page document (normative, Phase 2522)

A page a reader reshapes at run time is data a host stores, verifies and renders without compiling anything.
A tree alone is not that data: a `Query` binding names a source by string, and nothing in the tree says what
the source is. A **page document** is the tree with the rest of the answer beside it — a sidecar of
**requests** keyed by string, and the **provenance** a reader needs to say where the page came from — together
with a derived **demanded document** that says, before the page loads, everything it can reach.

It is a document a host decodes *beside* a tree, like the attested document envelope (§26): no node kind, no
binding case and no tree byte changes, so a host that renders no stored page holds no reader for it and is
conformant (§32.8). Two rules a page's safety rests on are stated here and are not a host's choice: **every
data-bearing source in a page names a request**, and **a page carries no inline rows** (§32.6).

### 32.1 The document

```json
{ "kind": "pageDocument", "version": 1,
  "tree": <node>,
  "requests": { "<key>": { "kind": "<request kind>", "payload": <JSON value>, "dependsOn": ["<parameter>"] } },
  "provenance": { "author": "<principal>", "at": "YYYY-MM-DDTHH:MM:SSZ",
                  "seededFrom": "<origin>", "opsHeads": { "<layer>": "<head>" } } }
```

| Member | Rule |
|---|---|
| `kind`, `version` | `"pageDocument"` and `1`. Read first: another kind is `UnknownTag` at `kind`, another version `OutOfRange` at `version`. |
| `tree` | A node (§3), in its canonical form, decoded by the host's node decoder. |
| `requests` | An object. Each key is a non-empty string, named once. Each value has exactly `kind` (a non-empty string), `payload` (any JSON value, carried verbatim) and, omitted when empty, `dependsOn` (non-empty strings, none twice, written sorted Ordinal). |
| `provenance` | Exactly `author` (non-empty), `at` (a UTC instant in the twenty-character form above), `seededFrom` (optional, non-empty) and `opsHeads` (optional; omitted when empty; an object of non-empty strings). |

Every undeclared member at any of these levels is refused (`UndeclaredMember`, at the member). The document is
written under the cross-host rendering (§2): members sorted Ordinal at every depth, no whitespace. A canonical
document re-encodes byte-identically.

**`dependsOn`** names the page parameters — state keys and filter names — whose change re-resolves the
request. Inverted (parameter → the request keys that name it) it is the map a host hands its bounded driver,
so a selector re-resolves exactly its dependents and nothing else.

**`provenance`** is the writer's account: what the page was seeded from, the head of the op stream each
layer of the document stood at when it was written, who wrote it and when. It is carried for a reader and is
**not covered by the signature** (§32.5).

### 32.2 Request kinds

The language tier does not know what a request means. Two kinds are **declared**, and of those the tier reads
exactly the fields named here; every other member of a payload is opaque.

| Kind | Declared fields |
|---|---|
| `presentation` | `tableId` (non-empty string), `metrics` (one or more non-empty strings, none twice), `subjectLevel` (optional, non-empty string) |
| `pipeline` | `tableId`, `metrics` (as above), `pipeline` (a `Transform` step array, §3, that the reference evaluator reads) |

A request of any other kind is carried, named in the demanded document's `requestKinds`, and never read. A
declared kind's field that is absent or ill-formed refuses the document at the field's path (`MissingField`,
`WrongKind`, `OutOfRange`). `metrics` is required and enumerated for both kinds: a request that read "every
metric of the table" would have a read-set nobody could state.

### 32.3 The binding rule (decode)

Over a document of the declared shape, the decoder compares the tree's query reads — every `Query` binding
the tree holds, in the sense `binding-propagation` reads them (§27.8.2) — with the sidecar's keys, and
refuses the document when they disagree:

- **`DanglingRequestKey`** — a `Query` read by a node names a key the sidecar does not hold. The host could
  not resolve it, and the read-set could not describe it.
- **`UnnamedRequest`** — the sidecar holds a key no `Query` names. It is reach the page claims and never uses.

Every disagreement is reported, the dangling keys in tree order then the unnamed requests in key order. A
shape fault is reported first and alone, as Core's decode refusal: the code (`InvalidJson`, `MissingField`,
`WrongKind`, `UnknownTag`, `OutOfRange`, `UndeclaredMember`) and the path in Core's `$["member"][index]`
rendering, from the document root (a tree fault keeps its path below `tree`).

### 32.4 The demanded document

The demanded document is a pure, total function of a valid page document, so any verifier recomputes it:

```json
{ "kind": "demandedPage", "version": 1,
  "reads": [ { "table": "<tableId>", "metrics": [...], "levels": [...] } ],
  "verbs": [...], "kinds": [...], "capabilities": [...], "endpoints": [...], "requestKinds": [...] }
```

- **`reads`** — one entry per table a declared request reads, sorted by table; its `metrics` are every metric
  a request on that table declares, and its `levels` every `subjectLevel`.
- **`verbs`** — the `$type` of every step of every `pipeline` request, as the reference codec writes it.
- **`kinds`** — the wire kind (§3.2) of every node the tree holds at any position: children, arms, the state
  alternatives, the fallback and slot arguments.
- **`capabilities`** — in the tree's canonical encoding, every tag of every object whose `$type` is `Mount`
  (`capabilities`), and every `capabilityId` of every object whose `$type` is `Invoke`.
- **`endpoints`** — every `endpoint` of every object whose `$type` is `Call`.
- **`requestKinds`** — the kind of every request in the sidecar, declared or not.

Every list is sorted Ordinal and holds no member twice; every member is always present. A decoder of the
demanded document refuses an undeclared member and a name repeated in a list, and reads lists in any order as
the same document.

**Coverage.** A host declares the most it serves as a demanded document. A page is within it when the page
reaches nothing the coverage does not: no table, no metric or level of a table, and no verb, kind, capability,
endpoint or request kind outside it. Otherwise the **excess** is itself a demanded document — a table the
coverage lacks whole, a table it has with only the metrics and levels it lacks — so every item beyond the
coverage is named in the vocabulary the reader already reads.

### 32.5 The signed read-set

A page is signed over the canonical preimage

```json
{"demanded":"<demanded bytes>","kind":"signedPage","requestsHash":"sha256:<hex>","treeHash":"sha256:<hex>","version":1}
```

where `treeHash` is SHA-256 over the tree's canonical encoding, `requestsHash` SHA-256 over the canonical
encoding of the `requests` object, both in the `sha256:` + 64-lowercase-hex form, and `demanded` the demanded
document's canonical bytes. The signed record is the same five members with `keyId` and `signature` beside
them. A signer derives the demanded document itself and does not sign a document that is not valid (§32.1–32.3)
or that breaks the page rules (§32.6).

A verifier holds the page, the record and a public key, and **recomputes before it checks**. The refusals are
distinct, checked in this order, and the first is the answer:

1. **NoKey** — no key was offered. Refused, never skipped.
2. **ForeignKey** — the record names another key than the one offered. Nothing is recomputed.
3. **InvalidDocument** — the page is not one §32.1–32.3 accept.
4. **PageRulesBroken** — the page breaks §32.6.
5. **Drift** — the recomputed demanded document is not the signed one (compared as documents, not bytes).
   The **excess** (reached by the page, absent from the signed read-set) and the **shortfall** (named by the
   read-set, not reached) are each a demanded document; unreadable signed bytes make the excess the whole
   recomputation.
6. **BadSignature** — the read-set matches, and the signature does not verify over the RECOMPUTED preimage
   under the key. The carried and recomputed hashes tell a tree or sidecar that moved without moving its reach
   (they differ) from forged bytes (they agree).

**What is not claimed.** The signature says a named key paired this tree and this sidecar with this read-set.
It does not say the reach is acceptable — that is coverage (§32.4), asked afterwards of the host's declaration
— and it does not cover the provenance, which a reader takes as the writer's assertion. Whether a key is one
to believe is the host's key directory's question, answered before the key is offered.

### 32.6 The page rules (validator)

Inside a page document, the data-bearing slots are a `Chart`'s `source`, a `DataGrid`'s `source`, `rowTotal`
and `staticRows`, a `Metric`'s `value`, `trend` and every comparison's `value`, and a `Sparkline`'s `source`, at
every position the tree holds a node. Two rules hold over them:

- **FUARAN166 — a data-bearing source names a request.** Each such slot is a `Query` binding whose name is a
  key of the sidecar. A `State`, `Filter`, `Selection`, `Transform` or any other binding there is refused by
  name, as is a `Query` naming no request.
- **FUARAN167 — no inline rows.** A `Static` binding carrying a value in such a slot, and a `DataGrid`'s
  `staticRows`, are refused: they are numbers the tree carries itself, outside every request, which no request
  supplies and the read-set cannot name.

The two rules belong to the page-document mode; an ordinary tree may carry its own rows and is not judged by
them. A `Chart` whose `yFields` is empty (§3.6.29) is a data-bearing slot like any other: over its request it is
admitted, and over inline rows FUARAN167 refuses it here while the ordinary walk's FUARAN168 names the series nobody
stated (`chart-derived-inline-rows`). Their codes, severities and message shapes are in the validator vocabulary
([`validator/defect-vocabulary.json`](validator/defect-vocabulary.json)).

### 32.7 The `page-document/` family

Self-enumerated (§27.7): `page-document/manifest.json` names `page-document-vectors.json`, so the directory is
one family, `page-document`, emitted by the reference host. Its vectors:

- **`accept`** — `canonical` decodes and re-encodes byte-identically; `demanded`, `treeHash`, `requestsHash`
  and `preimage` are what §32.4–32.5 derive from it, byte for byte.
- **`reject`** — `input` is refused with `expected`: `{refusal: "Malformed", code, path}` or
  `{refusal: "Unbound", defects}`, each defect `{defect, key, nodeId?}` in order.
- **`rules`** — `input` decodes; the page rules give exactly `expectedDefects`, each `{code, nodeId, slot}`, in
  walk order.
- **`drift`** — verifying `document` against a read-set signed over `signedDemanded` is refused as drift with
  the canonical `excess` and `shortfall` given.

### 32.8 Adoption

A host decodes a page document only when it renders one. Every host but the reference is not applicable until
it renders a stored page, and from then on covers this family whole.

| Host | `page-document` |
|---|---|
| `fuaran-dotnet` (reference) | covered — emits the family; `Fuaran.UI.PageDocument`, `DemandedPage` and `SignedPage` are the resident codec, derivation and verifier, and `PreEmitValidate.validatePage` the page rules |
| `fuaran-ts` | not applicable — renders no stored page |
| `fuaran-py` | not applicable — renders no stored page |
| `fuaran-go` | not applicable — renders no stored page |
| `fuaran-rs` | not applicable — renders no stored page |

## 33. The DomPatch frame (normative, Phase 2528)

A server-driven session keeps the tree on the server and sends the browser **frames**: each a sequence number, a
list of `DomPatch`es that move the page's DOM from the tree it showed to the tree it now shows, and a list of
`ClientEffect`s. The browser sends back **client events**. Both are a contract between whoever produces a frame
and whoever applies it, stated here and certified by the `server-driven/` family, so a second host that drives or
applies a session has something to certify against.

**§11 status: one producer, one applier.** Today `fuaran-dotnet` is the only host that lowers ops to patches
(`Fuaran.UI.ServerDriven.Lowering`) and its shim (`fuaran-live-patch.js`) the only applier. The family is
therefore not a §11 forward-coupling obligation on the other codec hosts: a change to the frame moves the
producer, the applier and this family together, and a host that neither drives nor applies a session declares the
family not applicable (§33.6). The vocabulary below is closed; a new patch or effect kind is a change to this
section first.

### 33.1 The DOM a frame addresses

A node's `data-fuaran-node-id` sits on its **wrapper** element; what the node renders is the wrapper's first
element child, its **body**, with any tooltip hint after it. A form field that is not a node is addressed by its
own `data-fuaran-field`. An address resolves to the element carrying that `data-fuaran-node-id`, else the element
carrying that `data-fuaran-field`; an address resolving to nothing makes the patch a no-op, never an error.

### 33.2 `DomPatch`

Tagged objects, discriminator `kind`, members in the order shown when written:

| `kind` | Members | Applying it |
|---|---|---|
| `SetAttr` | `nodeId`, `name`, `value` | Set the attribute on the node's body, or on the addressed field itself. |
| `RemoveAttr` | `nodeId`, `name` | Remove the attribute from the node's body, or from the field itself. |
| `SetText` | `nodeId`, `text` | Replace the text content of the node's body, or of the field itself. Text, never markup. |
| `ReplaceFragment` | `nodeId`, `html` | Replace the addressed element with the fragment's first element. |
| `InsertFragment` | `parentId`, `position`, `html` | Insert the fragment before the parent's node child at `position`, or after its last node child when `position` is at or past the count. |
| `RemoveNode` | `nodeId` | Remove the addressed element. |
| `ReorderChildren` | `parentId`, `orderedIds` | Move each listed child to the end of its parent, in order. The elements move; none is re-created. |
| `MoveNode` | `nodeId`, `newParentId`, `position` | Move the addressed element under the new parent, as `InsertFragment` places a fragment. The element moves; it is not re-created. |

A parent's **node children** are the elements carrying `data-fuaran-node-id` whose nearest marked ancestor is that
parent. Applying a frame **preserves the reader's place** (Phase 158 QW5): when a `ReplaceFragment` replaces an
element holding focus, focus returns to the replacement (the same element when the node itself was focused, else
its first focusable descendant) with its caret and scroll; a moved element keeps focus, caret and scroll, its own
included.

### 33.3 The lowering

A producer lowers an op **script** — the ops one turn applies to the tree, in order — reading each op against the
tree as it stands after that op (the reading under which every patch addresses what the DOM holds at that point).
The arms, each a vector:

- `RemoveNode`, `ReorderChildren` lower directly; `MoveNode` and `InsertChild` lower to `MoveNode` /
  `InsertFragment` at the index the child landed at (the ops append, so the append position).
- A content op (`EditNode`, `UpdateProp`, `UpdateStyle`, `PatchStyle`, `UpdateState`, `UpdateAccessibility`,
  `UpdateTooltip`, `ReplaceBinding`) re-renders the node: `ReplaceFragment`. `ReplaceRoot` re-renders the new root
  into the root the page holds, whatever the new root's id.
- The granular arm writes no fragment: an `UpdateProp` of a prop the producer maps to the body lowers to `SetText`,
  or `SetAttr` / `RemoveAttr` for each attribute it moves; a text-only `EditNode` of a `Heading` or `Badge` lowers
  to `SetText`; an `UpdateState` that leaves a stateless node stateless lowers to nothing.
- `Batch` lowers to its inner ops in order; an op the apply engine refuses lowers to nothing; of two adjacent
  `ReplaceFragment`s of one node, only the second ships.

The prop map is the producer's: the family pins the reference's.

### 33.4 The fragments

A fragment is HTML whose first element is the node's wrapper. What a renderer draws is not part of this contract,
so the family draws every fragment with a **reference renderer**: a node renders as
`<div data-fuaran-node-id="ID"></div>`, `ID` its id with `&`, `<`, `>` and `"` written as character references.

### 33.5 The frame envelope and the client event

**Frame.** `{"seq":N,"patches":[…],"effects":[…]}`, members in that order, no whitespace, `N` the connection's
sequence. Over Server-Sent Events it is one `patch` event: `id: N`, `event: patch`, `data: <the JSON body>` and a
blank line, each line ending LF; the `id` is the key a reconnecting client replays from.

**`ClientEffect`** — `kind` with: `WriteToClipboard` (`text`), `Navigate` (`route`, and `target: "Blank"` only
for a new browsing context; absent is the same tab), `PushState` (`route`), `Focus` (`nodeId`), `Download` (`url`,
`name`), `ReadFileBody` (`nodeId`, `encoding`), `Print`, `Confirm` (`prompt`, `token`).

**Strings** are JSON strings escaping `"`, `\`, LF, CR and TAB short and every other character below U+0020 as
`\u00XX` in lower-case hex; nothing else is escaped.

**Client event.** `{"nodeId":…,"event":…,"payload":{…},"lastSeq":N}`, `lastSeq` the sequence of the last frame
the client applied. A server reads a payload value as a string, a number, a boolean or null, refuses a body that is
not JSON, and reads a missing member as empty (a missing or out-of-range `lastSeq` as `0`); its trust boundary then
judges the event.

### 33.6 The family and its schema

Self-enumerated (§27.7): `server-driven/manifest.json` names two files, so the directory is one family,
`server-driven`, emitted by the reference host. Every member below is required unless marked; an undeclared
member is refused.

`dom-patch-vectors.json` — `version`, `description`, `renderer` (§33.4), and:

| Array | Case members | Check |
|---|---|---|
| `lowering` | `name`; `before`, a node; `ops`, TreeOps; `patches`; `dom` (`before`, `after`, HTML) | Lowering `ops` over `before` (§33.3) under the reference renderer gives `patches`. Applying `patches` to `dom.before` gives `dom.after`. |
| `apply` | `name`; `patches`; `dom`; optional `focus` (`before` / `after`: `element`, a selector, and optional `selection` `[start, end]`, `scrollTop`, and on `after` `same`); optional `scroll` (`before` / `after`: selector → scrollTop) | Set the `before` state, apply `patches` to `dom.before`; the DOM is `dom.after` and the `after` state holds, `same` meaning the focused element is the same object. |

`frame-vectors.json` — `version`, `description`, and:

| Array | Case members | Check |
|---|---|---|
| `frames` | `name`; `frame`; `json`; `sse` | `frame` encodes to `json` and `sse` byte for byte (§33.5); a client reading `sse` receives `frame` and moves its sequence to `frame.seq`. |
| `inbound` | `name`; `body`; `event`; and, together or not at all, `dom`, `seq`, `gesture` (`type`: `click`, `input` with `value`, `change` with `checked`, or `submit`; `target`, a selector) | A server reads `body` as `event`: `nodeId`, `event`, `lastSeq`, and each payload value as `{"$type":"Str"|"Num"|"Bool","value":…}` or `{"$type":"Null"}`; or `"refused"`. With `gesture`: in `dom`, after a frame of `seq`, the gesture makes the client send exactly `body`. |

Every `TreeOp` case appears in a lowering script, every `DomPatch` kind in a DOM case and in a frame, and every
`ClientEffect` kind in a frame.

| Host | `server-driven` |
|---|---|
| `fuaran-dotnet` (reference) | covered — the producer half by `DomPatchCorpusTests` (emits the family), the applier half by its shim in a real headless Chromium (`tests/content-js/browser-leg.mjs`) |
| `fuaran-ts` | not applicable — neither drives nor applies a server-driven session |
| `fuaran-py` | not applicable — as above |
| `fuaran-go` | not applicable — as above |
| `fuaran-rs` | not applicable — as above |

## 34. Merge by fold (normative, Phase 2293; the DAG's only merge since Phase 2645)

A merge of two branches of an op DAG is a **derivation**: the two branches' op deltas are folded from their
common base, and what the merge records is only what the fold cannot decide on its own. This section states the
derivation, the policy that decides which concurrent pairs it admits, the one ordering rule it adds, and the
envelope a refusal carries. It is certified by the `foldFixtures` family of `merge-conformance/` (§34.6).

**§11 status: certified on all five hosts (§34.6); the four ported hosts re-certified at fuaran#2646; the
Phase 2701 `Mount`-input fixtures certified on `fuaran-dotnet` and `fuaran-go` only, and the Phase 2696 and Phase 2724
reorder derive fixtures on `fuaran-dotnet` only (§34.6). The Phase 2725 `precedenceFixtures` (§34.4's optional
precedence merge) are certified on `fuaran-dotnet` only: no other host offers a precedence merge.**
`fuaran-dotnet` is the reference (`Fuaran.UI.OpStream.Dag.Merge.DagReconcile`, minted through
`DagMerge.mergeDag`). Since Phase 2645 the fold is the DAG's ONLY merge: the three-way tree merge and its
`merge-conformance/` keys are retired, and the corpus's manifest (version 2) carries `foldFixtures` alone.
A merge node records the script below as its op (§5.3.3).

### 34.1 Inputs

A reconcile takes a base tree `B` and two **deltas**, `A` and `C`: each an ordered list of `TreeOp`s (§4) as the
branch recorded them, applying from `B` op by op. A delta whose op `i` does not apply from the tree the ops before
it reach is refused before anything else is judged, naming the side and `i` (`DeltaDoesNotApply`).

### 34.2 The conflict report

The pairs that interfere are those Fuaran Core's `Dag.conflictsIn` reports over the base-aware footprint
(`TreeOpFootprint.ofOpIn`, the projection the tier ships): every pair `(a ∈ A, c ∈ C)` whose footprints, each
computed at the tree its own delta has reached, are not independent, tagged with the **address** they collide on
and a **shape** — `ConcurrentUpdate`, `InsertPositionClash`, `MoveVsRemove`, or `SlotClash` with the slot. A host
reproduces that report exactly; the projection is part of this contract, and a host whose footprint is coarser
refuses pairs the reference admits and fails the derive fixtures, while one that is finer admits pairs the
reference refuses and fails the refusal fixtures. A footprint's node walk, and the lookup an op's target and parent are
found by, include slot arguments (a `FragmentRef`'s `args`, a `Mount`'s `inputs`) as every other position the tree
holds a node in (Phase 2701); a node held only there is located by no ordered child list, so an in-place op on it
takes the pure arm, an unknown-parent write. The id such a lookup is given names one node because a `FragmentRef`'s
slot arguments share the document's one id space (§8.1, Phase 2858).

### 34.3 The policy

Each reported pair is exactly one of:

1. **Agreement** — the two ops have byte-identical canonical encodings (§3). Admitted: the fold already holds the
   effect when it reaches the second.
2. **Interleave** — the shape is `InsertPositionClash` at parent `p`, each op appends a node to `p` (an
   `InsertChild` under `p`, or a `MoveNode` to `p`), and the two appended ids differ. Admitted, and ordered by
   §34.4.
3. **Rebase** (Phase 2671) — one op is a `ReorderChildren(p, order)` and the other changes `p`'s child list: an
   `InsertChild` under `p`, a `MoveNode` to `p`, or a `RemoveNode` or `MoveNode` of a child `order` lists. Neither
   op may be a `Batch`. Admitted, and folded as §34.4 states: the reorder is applied rebased, and the appends are
   ordered by the child-order rule.
4. **Refusal** — anything else. Classed `DeleteModify` when exactly one of the two ops removes (`RemoveNode`, or a
   `Batch` containing one) and `Conflict` otherwise. A removal against a concurrent **move** of the same node is
   therefore a `DeleteModify` refusal, as a removal against an edit is; two reorders of one parent that differ are
   a `Conflict`, unless one of them yields (the yield rule, below).

A `ReorderChildren(p, order)` whose `order` is `p`'s child order in the tree it applies to (the same ids, in the same
order, of the same length) changes nothing there, so its footprint reads `p`'s child list and writes nothing
(Phase 2696): it is never reported against another reorder that also leaves its own list as it was, and a reorder
that changes the list is still reported against it and refused, because applied after that reorder it restores the
order it lists, so the two replays differ.

**The yield rule** (Phase 2724, operator ruling 2026-11-14). Before the conflict report is taken, a top-level
`ReorderChildren(p, order)` whose `order` is `p`'s child order in the tree its own delta applies it to (the equality
above) is **dropped from its delta** when the other delta holds a top-level `ReorderChildren` of the same `p` that
changes `p`'s order in the tree its own delta applies it to. An op that changes nothing on its own branch carries no
intent to protect, so the real reorder survives, and the merge takes its order. Dropping it changes no later tree of
its delta, so the delta still applies op by op. The rule decides nothing else: an unchanged reorder beside an append to
`p` or a removal or move of a child it lists, beside another unchanged reorder, or beside a reorder held inside a
`Batch` (on either side) keeps its reads and is judged as above, and two reorders that each change the order still
refuse. Each such `p` is a **yielded** parent: the script records its order as §34.4 states, because a merge node's
replay still applies the dropped op, in Core's drain order, and the script is what fixes the order. The rule holds
in every context, a named precedence side's included (§34.4): it runs before precedence is consulted, so neither
side's re-assertion can restore a dropped reorder.

Any refusal refuses the merge, with every refused pair in the envelope (§34.5).

### 34.4 The fold and the child-order rule

The derived tree is `A` then `C` applied from `B`, where an op whose application fails **only because its effect
is already held** is applied as no change. Exactly two cases are held: a `RemoveNode` of a node the tree no longer
holds, and an `InsertChild` of a node the parent already holds as a child with byte-identical canonical encoding.
A `Batch` is applied member by member under the same rule, atomically. A `ReorderChildren(p, order)` whose `p` is
a **rebased** parent (§34.3, case 3) is applied **rebased** to the children `p` holds when the fold reaches it: the
children `order` lists that `p` still holds, in `order`'s order, then the children it does not list, in the order
`p` holds them. A child the other delta removed or moved out is thereby dropped from the reordered run, and a child
it appended or moved in follows it, in both fold orders.

Then, for each interleaved, rebased or yielded (§34.3) parent `p` in ordinal order of its id, the **child-order rule**: the
children of `p` that neither delta appended keep their order (the rebased reorder's, where a delta reordered `p`),
and the appended ones follow — each delta's **run** of appends into `p` in that delta's own order, the two runs
merged by comparing their heads ordinally by NodeId, the smaller first, and an id both runs hold (two agreeing
moves of one node) listed **once**, at its first occurrence in the merged sequence. A delta's run is its appends
into `p` (an `InsertChild` under `p`, a `MoveNode` to `p`; an id already in the run is not added again), less any
id a LATER `ReorderChildren` of `p` in the same delta lists — that reorder placed it. Where the rule's order
differs from the fold's, the merge records `ReorderChildren(p, order)`, listing every child once; the list of such
ops is the merge's **script**. Since Phase 2645 the script carries that reorder for EVERY interleaved or rebased
parent, whether or not it differs from the sequential fold's order: a merge node is replayed by Core's closure
fold, which applies the two branches in its own drain order, so the script — not the order a reconcile checked —
fixes the order, and `merge(A, C)` and `merge(C, A)` record one script and mint one node (§5.3.3). The rule is symmetric: two runs merge to the same sequence whichever delta is named
first, so its first occurrences are the same too.

Two consequences of the rule are **pinned** (operator ruling 2026-11-10) where the retired three-way tree merge
answered differently: a `MoveNode` to the parent a node already sits under is an append, so the node goes
last, as applying the op does (the tree merge keeps the node where the other side's list has it); and appended ids
keep each delta's order, merged by heads (the tree merge sorts every appended id by NodeId). A host reproduces the
policy's answer; `fold-pinned-own-parent-move` and `fold-pinned-append-order` certify it.

A reconcile runs the fold in both orders — `A` then `C`, and `C` then `A` — each followed by the script. If the
two trees differ in canonical encoding, the merge is refused (`OrderSensitive`). The admitted classes lie outside
Core's independence theorem, so this is checked, not assumed. A merge that would carry an introduced validator
defect is refused by the gate run over the two branch heads and the derived tree (`IntroducedDefects`): its
verdict is the introduced-defect set, a JSON array of `{code,facet,message,nodeId}` objects (keys in that order,
entries ordered by `nodeId`, then `facet`, then `code`), and `sha256` over it is the verdict hash.

**Replay.** Core's closure fold applies each op through the fold's rule above: an op whose effect is already held
applies as no change, and a `ReorderChildren` that does not apply as written (its list is stale because the other
branch appended to the parent or took a child from it) applies rebased. On a linear history every op applies as
written.

**Precedence (optional; Phases 2645, 2695, 2725 and 2743).** A host MAY offer a merge that names one delta as taking
precedence. The yield rule (§34.3) runs first, as in every context. The pairs the policy would refuse are then
admitted, and the named delta's ops of them are **re-asserted**, each once, in that delta's own order, at the end
of the script, after the child-order reorders; both fold orders must still reach one tree with it. Precedence
settles a pair whose two ops both apply in either order (two writes of one slot) and nothing else. A pair it cannot
settle **refuses, naming a pair the default context refuses** (§34.5): same address, shape, slot and ops. Its
`class` is the reading that refused it, so an entry says why without the context it was produced in (operator
ruling 2026-11-15). A precedence merge never answers with a fold fault (operator ruling 2026-11-14). Three readings
decide which pairs those are, whichever side is named, checked in this order:

1. **A removal of the other op's node** (Phase 2695), before the fold. A `DeleteModify` pair whose other op (the
   one that does not remove) addresses a node the base holds and the removing delta's head does not: an edit, a
   restyle, an insert beneath or a move of a removed node, or of a node under a removed ancestor. Class
   `DeleteModify`, the default entry unchanged. A `DeleteModify` pair whose removal is of another node (an insert
   beside the removal of a sibling) applies in either order and is settled.
2. **A pair that does not apply in both orders** (Phase 2725), before the fold. The two ops insert a node under one
   id (an `InsertChild`'s subtree, or one inside a `Batch`; the bytes differ, or the pair would be an agreement):
   whichever applies second meets the id the first placed. Or one op, in the tree its own delta applied it to,
   takes away what the other needs there: the other applies to that tree, and no longer applies once the first
   has, the fold's held rule (above) applying to both (two moves that would put each node inside the other, for
   one). Where the other does not apply to that tree at all, this reading says nothing about the pair. Class
   `NotInBothOrders`. A pair reading 1 refuses also fails this reading; reading 1 is checked first, so its class is
   `DeleteModify`.
3. **A re-asserted op that no longer applies** (Phase 2725), after the fold. In each fold order, the re-asserted
   ops are applied in turn under the held rule; one that does not apply is skipped and the walk goes on. A pair
   whose named-side op is skipped in either order is not settled. Two causes reach it: the op's own delta later
   removed or moved what it addresses (it no longer applies to that delta's own head), or the other delta changed
   the child list a re-asserted `ReorderChildren` names (an append to the parent, a removal or move of a child).
   Class `StaleReassertion`.

Readings 1 and 2 refuse together, before the fold; reading 3 is reached only when they refuse nothing, and its
envelope is every refused pair whose named-side op was skipped. **The precedence classes (normative).** A precedence
refusal entry's `class` is exactly one of three values, and a reader acts on it without knowing the context:

| `class` | Reading | What it tells the reader |
|---|---|---|
| `DeleteModify` | 1 | One op removes the node the other touches; the default context refuses the pair the same way |
| `NotInBothOrders` | 2 | The two ops do not both apply in either order, so no naming of either side settles the pair |
| `StaleReassertion` | 3 | The named side's op, `left` under side `a` and `right` under side `b`, no longer applies where it is re-asserted; the other naming may settle the pair, or the op must be restated against its own delta's head |

A precedence refusal is never classed `Conflict`, and the default context never gives `NotInBothOrders` or
`StaleReassertion`, so no `foldFixtures` envelope carries either. Every host derives the class from the same deltas.
Certified by the `precedenceFixtures` of `merge-conformance/` (§34.6). Two hosts merging the
same pair agree on the merge only when they name the same side; swapping the deltas and naming the other side
gives the same tree, or the mirrored envelope.

### 34.5 The refusal envelope

A JSON array of the refused pairs. Each entry is an object with ordinal-sorted keys:

```
{"address":<string>,"class":<class>,"left":<op from A>,"right":<op from C>,"shape":<string>[,"slot":<string>]}
```

`class` is `Conflict` or `DeleteModify` (§34.3) in the default context, and one of the three precedence classes of
§34.4 under a named side. `left` and `right` are the ops' canonical encodings embedded verbatim, `shape` is one of the four names in §34.2,
and `slot` is present exactly when `shape` is `SlotClash`. Entries are ordered by `address`, then `shape`, then
`slot` (empty when absent), then `left`'s bytes, then `right`'s bytes, each ordinal, with exact duplicates
removed. `sha256` over the envelope's bytes is the cross-host refusal hash. Swapping `A` and `C` swaps every
entry's `left` and `right` and re-sorts; nothing else changes.

### 34.6 The `foldFixtures` family

Each entry names `baseFile`, `aOpsFile` and `bOpsFile` (canonical `TreeOp` arrays) and one of three kinds:
`merge-fold-derive` (`expectedFile` + `outcomeHash`: the derived tree), `merge-fold-refusal` (`envelopeFile` +
`envelopeHash`), and `merge-fold-gated` (`verdictFile` + `verdictHash`, under the sample validator — at most one
`Brand`-toned child per box, each offending child a `TESTBRAND001` defect on its `style.tone` cell). Since Phase 2645
it is the corpus's only family. The family pins the two cases the retired tree merge resolved differently: a
removal against a concurrent move refuses (`fold-refusal-remove-vs-move`), and two concurrent appends under one
parent are ordered by the rule above rather than by the tree merge's per-position comparison. Since Phase 2671
it also pins the rebase (`fold-reorder-and-insert`, `-remove`, `-move-in`, `-move-out`), the agreed node listed
once (`fold-double-move-and-appends`), the two pinned child orders above, two reorders that refused until the Phase 2724 yield rule
(`fold-refusal-two-reorders`, since retired, below), and one fixture per class the fold DERIVES where the tree merge refuses, accepted as
the policy's answer by the same ruling: a move beside an edit of the moved node (`fold-move-and-target-edit`; the
tree merge's `ConcurrentMove`, the pair the retired `merge-totality-concurrent-move` refused), the same move on both sides
beside an edit of the moved node (`fold-agreed-move-and-edit`; `ConcurrentEdit`), and three `ReorderVsStructural`
shapes — a reorder beside a change of the child list (`fold-reorder-and-insert`), a move to a node's own parent
beside an append (`fold-own-parent-move-and-insert`), and an agreed append beside other appends
(`fold-double-move-and-appends`). Since Phase 2701 it pins nodes held only in a `Mount`'s
`inputs`: an append to a container there beside an edit outside the `Mount` derives (`fold-mount-input-insert`),
two tones of one such node refuse (`fold-refusal-mount-input-tone`), its removal beside its edit is a
`DeleteModify` refusal (`fold-refusal-mount-input-delete-modify`), and edits of two different such nodes refuse
`MoveVsRemove`, each op an unknown-parent write (`fold-refusal-mount-input-disjoint`).

| Host | `foldFixtures` |
|---|---|
| `fuaran-dotnet` (reference) | covered — `FoldReconcileTests` reproduces every artefact and checks the swap; `DagMergeTests` mints and replays the merge node |
| `fuaran-ts` | covered (fuaran#2646) — `packages/ops/test/fold.test.ts` reproduces every artefact in both orders and checks the swap; the tree merge and its triad legs are retired, the manifest's version 2 is pinned, and `packages/ops/test/dag.test.ts` round-trips the re-minted `dag/` records as a codec |
| `fuaran-py` | covered (fuaran#2646) — `tests/test_merge_fold_conformance.py` reproduces every artefact in both orders and checks the swap; the tree merge and its triad legs are retired, the manifest's version 2 is pinned, and `tests/test_dag_roundtrip.py` round-trips the re-minted `dag/` records as a codec |
| `fuaran-go` | covered (fuaran#2646) — `conformance/fold_test.go` reproduces every artefact in both orders and checks the swap; the tree merge and its triad legs are retired, the manifest's version 2 is pinned, and `conformance/dag_test.go` and `dag/dag_test.go` round-trips the re-minted `dag/` records as a codec |
| `fuaran-rs` | covered (fuaran#2646) — `tests/dag.rs` reproduces every artefact in both orders and checks the swap; the tree merge and its triad legs are retired, the manifest's version 2 is pinned, and `tests/dag.rs` round-trips the re-minted `dag/` records as a codec |

The four `Mount`-input fixtures (Phase 2701) are certified by `fuaran-dotnet` and `fuaran-go`, whose decoder
reads a `Mount`'s `inputs` as `FragmentArg`s and whose apply lookup and footprint walk reach the nodes they hold.
`fuaran-ts`, `fuaran-py` and `fuaran-rs` do not yet pass them: each apply engine stops at a node held only in a slot
argument (`DeltaDoesNotApply`), and each is that host's successor phase.

Since Phase 2696 the family pins the reorder that leaves its list as it was (§34.3): one branch lists a parent's
children in the order it holds while the other appends a child and then lists the order the parent then holds, and
the fold derives the append (`fold-two-restated-orders`); and two reorders of one parent's three children to two
different orders refuse (`fold-refusal-two-real-reorders`), beside `fold-refusal-two-reorders`, a real reorder and
a restated one, which refused until Phase 2724 (below). The derive fixture is certified by `fuaran-dotnet` only: `fuaran-ts`,
`fuaran-py`, `fuaran-go` and `fuaran-rs` still declare a write of the parent's child list for every resolved reorder,
so each refuses the pair, and each is that host's successor phase. The two refusal fixtures refuse on every host,
because every host's footprint writes the child list for a reorder that changes it.

Since Phase 2724 the family pins the yield rule (§34.3). `fold-refusal-two-reorders` — a real reorder beside a
restated one — is **retired**: its pair now derives, under the new id `fold-reorder-beside-restated-order`, with its
mirror (the restated reorder on the first branch) as `fold-restated-order-beside-reorder`, and an append followed by
a restatement on one branch beside a real reorder on the other derives the real order with the append after it
(`fold-append-restated-beside-reorder`). **A retired fixture id is never reused**: a fixture whose verdict changes
moves to a new id, so a host's record of a verdict under an id stays true of that id. The manifest records each
retired id in its top-level `retiredFoldFixtures` array — `{"id","retiredBy","successors"}`, the id, the phase that
retired it and the fixtures that took its case — and no `foldFixtures` entry carries an id listed there; a host's leg
reads `foldFixtures` and needs no change for the array. (Earlier retirements in this corpus — the tree merge's triad
families at Phase 2645, and elsewhere single fixtures such as `reject/reject-transform-source-empty-wrapper` — were
recorded in prose only; this is the convention's first entry.) The three derive fixtures are certified by
`fuaran-dotnet` only: `fuaran-ts`, `fuaran-py`, `fuaran-go` and `fuaran-rs` do not yet drop the yielded reorder, so
each refuses the pair, and each is that host's successor phase. `fold-refusal-two-real-reorders` stays refused on
every host.

**Precedence (Phase 2725).** Before Phase 2725 no fixture certified a precedence merge on any host. The manifest's
top-level `precedenceFixtures` array now does: each entry is shaped as a `foldFixtures` entry (`merge-fold-derive`
or `merge-fold-refusal`, read the same way) with a `precedence` member, `"a"` or `"b"`, naming the delta that takes
precedence (`aOpsFile` or `bOpsFile`), and is reconciled under that side (§34.4). Each case is emitted under both
sides, as `fold-precedence-a-<case>` and `fold-precedence-b-<case>`, so the rule is pinned whichever side is named.
The cases:

- **Settled** (derive under both sides): two tones of one pane (`concurrent-tone`, the named side's tone); two real
  reorders of one parent (`two-real-reorders`, the named side's order); a real reorder beside a restated one
  (`restated-order`: the yield rule runs first, so the merge takes the real order, also when the named side is the
  one that restated it); and Phase 2695's admitted case, an insert beside the removal of a sibling
  (`sibling-insert-beside-removal`).
- **Phase 2695's rule** (refuse under both sides, `DeleteModify`): an edit (`delete-edit`), a restyle
  (`delete-restyle`), an insert beneath (`delete-insert-beneath`) and a move (`delete-move`) of a removed node.
- **A pair that does not apply in both orders** (refuse under both sides, `NotInBothOrders`): two inserts of one id with
  different content (`same-id-insert`), and two moves that would put each container inside the other
  (`mutual-move`).
- **A re-asserted op that no longer applies** (`StaleReassertion`): an append beside a move of the container's child that its own branch
  then removes (`superseded-move`: derives under `a`, whose append is already held; refuses under `b`, whose move
  meets a removed node); and two real reorders of one parent, the second branch then removing a child
  (`stale-reorder`: refuses under `a`, the other branch having changed the child list the re-asserted reorder names,
  and under `b`, its own branch having removed a child it names).

Every precedence refusal fixture's envelope names the pairs the default context's envelope names for the same deltas,
or a subset of them, each under its §34.4 class; the reference also pins that over a generated population (3,000 pairs
under each side) no precedence merge faults, none refuses a pair the default envelope lacks, every entry is the
default's or the default's pair under a precedence-only class, no entry is classed `Conflict`, and every derivation
the reference made before Phase 2725 is byte-identical after it. Phase 2743 re-classed the seven refusal envelopes of
the two Phase 2725 readings in place (`same-id-insert` and `mutual-move` under both sides, `stale-reorder` under both,
`superseded-move` under `b`): the verdict of each is still a refusal of the same pairs, so the ids are kept.

| Host | `precedenceFixtures` |
|---|---|
| `fuaran-dotnet` (reference) | covered — `FoldReconcileTests` reproduces every artefact under its side, checks that swapping the deltas and the side gives the same tree or the mirrored envelope, and mints and replays the merge node of every derive fixture |
| `fuaran-ts` | not applicable — offers no precedence merge (`reconcileFold` takes no side); its leg reads `foldFixtures` only |
| `fuaran-py` | not applicable — offers no precedence merge (`reconcile` takes no side); its leg reads `foldFixtures` only |
| `fuaran-go` | not applicable — offers no precedence merge (`ReconcileFold` takes no side); its leg reads `foldFixtures` only |
| `fuaran-rs` | not applicable — offers no precedence merge (`reconcile_fold` takes no side); its leg reads `foldFixtures` only |

A host that adds a precedence merge certifies the whole array in the same change; until then the array is not read
there, and the host claims nothing about precedence. What the corpus certifies is the reference's precedence merge
on the cases above and nothing wider: it does not certify that a host without one agrees with it, and it does not
certify a precedence merge's minted node beyond the reference's own replay check.

---

## 35. The derivation trace (normative, Phase 2767)

A `Binding.Transform` or a `Binding.Expr` carries its pipeline as data, so a host can say how the value it binds
was computed without asking anything outside the tree. The **derivation trace** is that answer: one entry per
step of the pipeline as written, with the step's verb, its canonical wire form, whether it ran, the output schema
the static schema walk derives for it, and, when the caller asks, the table after it, bounded by a row limit the
caller states. This section fixes the trace's canonical text (§35.1), what it computes (§35.2), and the law family
that certifies a host's trace against the reference's (§35.3).

**§11 status: certified on `fuaran-dotnet` only** (the reference, `Fuaran.UI.Derivation`). The other four codec
hosts declare the family `pending` (§35.4).

The trace reads **resolved sources**: the table the pipeline's first step reads, the bound scalar params, the bound
list params, the names of the params no source bound, and a resolver for a `ref` source a `join` or a set
operation names. How a host resolves a binding's `source` and `params` into those is the binding's own semantics
and is not restated here.

### 35.1 The canonical text

A trace is one JSON object, written under the §2 rules (members sorted Ordinal, no `null`, an absent member is
structural):

```json
{"input":{"schema":{…},"table":{…}},"steps":[{"index":0,"schema":{…},"status":"applied","step":{…},"table":{…},"verb":"filter"}],"subject":"transform"}
```

- `subject` — `"transform"` for a `Binding.Transform`, `"expr"` for a `Binding.Expr`.
- `input` — the **stage** the first step reads.
- `steps` — one entry per step as written, in order. Each is a stage with five members of its own:
  - `index` — the step's position in the written pipeline, from `0`;
  - `verb` — the step's wire `$type` (`filter`, `groupBy`, …), which is the `$type` of `step`;
  - `step` — the step's canonical wire form in the dataframe codec, as written (before any list param is
    substituted);
  - `status` — `"applied"` when the step runs, `"pruned"` when it does not (§35.2);
  - `unbound` — present exactly when `status` is `"pruned"`: the unbound params the step reads, in the order
    its predicate reads them.

A **stage** is what is known at one point of the derivation:

- `schema` — the output schema the static walk derives: `closed` (`true` when the column set is exactly the
  columns listed, `false` when the walk can name these columns and cannot rule out others), `columns` (each
  `{"name": …}` with `type`, the column type's wire tag, where the walk decides it), and `reason` — present
  exactly when `closed` is `false` — the walk's own sentence for what cost it its certainty. A column's unit,
  label and description are not carried.
- `table` — present when the caller asked for tables and the evaluation at this point succeeded:
  `{"rowCount": n, "rows": …}`, where `rowCount` is the table's full row count and `rows` is the table's first
  rows, at most the caller's limit, as an embedded table in the columnar codec's form.
- `refusal` — present instead of `table` when the evaluation at this point was refused: one sentence.

A stage carries `table` or `refusal` or neither (a trace taken without tables), never both. A decoder MUST
refuse a member the form does not define, a `verb` that is not its `step`'s `$type`, an `index` that is not the
step's position, a `status` and `unbound` that disagree, a `closed` and `reason` that disagree, and an unknown
column type tag, and it accepts any member order (§2 rule 2).

### 35.2 What the trace computes

1. **The effective pipeline.** The list params are substituted into the written pipeline. Then every `filter`
   whose predicate reads a param no source bound is **pruned**: it does not run, because an unset filter is no
   constraint. A pruned step is reported, not removed; its output stage is the stage before it, byte for byte.
2. **The prefix of a step.** The prefix of step *i* is every applied step from `0` to *i*, followed by every
   `define` step of the whole pipeline after *i*: a definition is pipeline-wide and changes no frame.
3. **The input stage.** Its schema is the input table's schema, closed. With tables, its table is the input.
4. **An applied step.** Its schema is the walk over its prefix from the input's schema, a `ref` source whose schema
   the resolver does not declare opening it. With tables, its table is the reference evaluation of its prefix over
   the input under the bound scalar params, bounded to the caller's limit. Evaluating the prefix, rather than
   feeding one step's table to the next, makes the last step's table the binding's value by construction.
5. **After a refusal.** Once the evaluation at step *k* is refused, every later applied step's schema is still
   walked, and its table is the refusal `not evaluated: step k was refused`.
6. **An `Expr`.** It evaluates over the one-row frame — a single `bool` column `__unit` holding one `true` — and its
   pipeline is a `derive` of the expression into `__value` followed by a `project` of `__value` alone, so its last
   table is 1×1.

A binding that carries no pipeline (any other `Binding` case) has no trace, and a host refuses it rather than
writing one.

### 35.3 The law family: `laws/derivationTraceLaws`

`laws/derivation-trace-laws.json` carries `(input, expected)` pairs the reference computes (§27.8.2's `laws/`
sentence governs the framing). Each vector's `input` is a binding's pipeline and its resolved sources:

- `subject` — `"transform"` or `"expr"`;
- `pipeline` and `source` (a `transform`) — the pipeline's and the input table's canonical wire texts in the
  dataframe and columnar codecs, as the `transformLaws` vectors carry them; or `expr` (an `expr`) — the
  expression's canonical wire text;
- `env` — the bound scalar params, each a `lit` expression in the dataframe codec's form; `lists` — the bound list
  params, each an array of them; `unbound` — the params no source bound. Each is absent when empty;
- `rows` — the caller's row limit; absent, the trace is taken without tables.

No `ref` source resolves in this family. `expected.trace` is the reference trace's canonical text (§35.1).

A host that implements the trace decodes each input with its own codecs, traces it, writes its canonical text and
compares it with `expected.trace` byte for byte, **with the value of every `refusal` and every `reason` member
compared by presence alone**: their wording is the reference evaluator's and the reference walk's, which no other
family pins, exactly as `transformLaws` leaves a refusal unnamed. A host that implements the codec alone asserts
that every `expected.trace` decodes and re-encodes to itself byte for byte.

The drawn vectors (ids `transformLaws/…` and `dataframeParity/…`) are every `evalPipeline` vector of those two
families, their `source` and `pipeline` texts carried verbatim and traced at `rows` 3, so a vector's last table is
that family's expected table bounded to three rows; a re-emit of either family moves this one with it. The authored
vectors (`authored-…`) reach what no drawn pipeline does: bound scalar and list params beside a pruned filter, an
`expr`, an open schema whose evaluation is refused, and a trace taken without tables.

### 35.4 Adoption

| Host | Answer |
|---|---|
| `fuaran-dotnet` | covered — the reference; `src/Fuaran.UI.Tests/DerivationTests.fs` holds the file to a fresh emission, traces every vector from the file and round-trips every expected text |
| `fuaran-ts` | pending — no derivation trace yet; its evaluator runs `transformLaws`, the vectors this family is drawn from |
| `fuaran-py` | pending — as `fuaran-ts` |
| `fuaran-go` | pending — as `fuaran-ts` |
| `fuaran-rs` | pending — as `fuaran-ts` |

A host that implements the trace certifies the whole family in the same change and declares it `covered` (§27.7).

---

## See also

- [`MARKDOWN.md`](../fuaran-dotnet/docs/MARKDOWN.md) – the deterministic GFM markdown-render contract (render-only; §14).
- [`STABILITY.md`](../fuaran-dotnet/STABILITY.md) → "Wire format" – the stability declaration + breaking-change criteria.
- [`AI_AUTHORING_GUIDE.md`](../fuaran-dotnet/docs/AI_AUTHORING_GUIDE.md) "Self-checking before you emit" – the encoder-side pre-emit gate; the wire format is what it validates against.
- [`../src/Fuaran.UI/Types.fs`](../fuaran-dotnet/src/Fuaran.UI/Types.fs) – the §4b record contract this format serialises.
