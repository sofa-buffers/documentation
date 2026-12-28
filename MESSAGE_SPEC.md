# SofaBuffers Message & Marshalling Specification

> The "Marshall Plan": which wire primitive each schema type lowers to, and how
> composite/nested structures are laid out. **Bit-level encoding is not repeated
> here** — see [`CORELIB_PLAN.md`](./CORELIB_PLAN.md) §4 for field headers,
> varints, zig-zag, the `fixlen_word`, and the eight wire types. This document is
> the layer above: schema types → wire structure.

## 0. Scope & layering

```
YAML message definition  ──(this document)──▶  wire structure (CORELIB_PLAN §4)
   (validated by sofabuffers-schema-v1.json)
```

The corelib knows only the eight wire types (CORELIB_PLAN §4.3); it has no notion
of struct, union, enum, bitfield, or "array of structs". Those are schema
concepts that the generated code lowers to wire primitives. Several schema types
share one wire encoding — a struct and a union are both **sequences**; an enum and
a signed int both use the **signed-integer** wire type — and the schema is what
disambiguates them. Defining that lowering is the whole job of this document.

The *authoring* format itself (field attributes, enum/bitfield/union definitions)
and the *validation contract* live in the generator's
[`schema/README.md`](https://github.com/sofa-buffers/generator/blob/main/schema/README.md);
the wire bytes live in [`CORELIB_PLAN.md`](./CORELIB_PLAN.md).

Notation in the layout sketches (read **left to right = wire order**):

- `[id:type] name` — one field. The header comes first (its `id` and wire `type`;
  CORELIB_PLAN §4.3), then its payload. The trailing lowercase `name` is the schema
  field name, shown only for readability — **names are never on the wire**.
- `seq[id]( … )` — a sequence opened by a field with that `id`; `…` are its child
  fields; the closing `)` stands for its sequence-end marker (CORELIB_PLAN §4.9).

So `[0:i32] x` is "field id 0, type i32 (the struct field called `x`)". The exact
header and marker bytes are never spelled out here — that's CORELIB_PLAN's job.

---

## 1. Leaf (scalar) types → wire

| YAML `type` | Wire type (CORELIB_PLAN) | Notes |
|-------------|--------------------------|-------|
| `u8` `u16` `u32` `u64` | unsigned integer (§4.4) | one unsigned-integer wire type carries every width; the declared width is a **normative validity bound** on the value — a wire value outside its range is `INVALID` (§7.1) |
| `i8` `i16` `i32` `i64` | signed integer (§4.5) | zig-zag; the declared width is a **normative validity bound** — a wire value outside its range is `INVALID` (§7.1) |
| `boolean` | unsigned integer (§4.4) | no own wire type; encoded as `0`/`1` via the corelib bool helper. unlike every other integer-backed leaf type the value carries **no** width bound — a decoder reads every non-`0` as `true` and normalizes it (CORELIB_PLAN §4.4, §4.1.2) |
| `enum` | signed integer (§4.5) | no own wire type; carries the member's value. The **declared width is a normative validity bound** — the smallest signed type holding every declared constant, `i8`…`i64`; a value outside its range is `INVALID` (§7.1). A value inside it that names no constant is valid |
| `bitfield` | unsigned integer (§4.4) | no own wire type; flags packed by generated code at their `pos` bits. The **declared width is a normative validity bound** — the smallest unsigned type holding the highest declared `pos`, `u8`…`u64`; a value outside its range is `INVALID` (§7.1). An undeclared bit inside it is valid |
| `fp32` | fixlen, subtype fp32 (§4.6) | |
| `fp64` | fixlen, subtype fp64 (§4.6) | |
| `string` | fixlen, subtype string (§4.6) | UTF-8, no null terminator |
| `blob` | fixlen, subtype blob (§4.6) | opaque bytes |

**Schema attributes that never reach the wire:** `decimals`, `unit`,
`description`, `deprecated` (docs/tooling hints), and `maxlen` (a **normative
validity bound** on string/blob byte length — §7).

**Not reaching the wire is not the same as not binding it.** Three things are
unencoded but binding: an array's `count` (§3), a `string`/`blob`'s `maxlen`, and an
integer scalar's declared **width** — the integer scalars share one unsigned/signed
wire type regardless of width (table above), so the width is not encoded, but it
still constrains what is valid. A wire value outside the declared width's range — a
`u8` carrying > 255, an `i16` outside −32768 .. 32767 — is malformed input, exactly
as an over-`maxlen` string or an over-`count` element count is, and **MUST** be
reported `INVALID` (§7.1). Because over-width is rejected, native-width storage is
always sufficient — the receiver never has to hold a value wider than the field's
declared type, which is the sense in which the width is also a *storage* fact.

**An `enum` is a signed integer of a declared width (normative).** Its bound is not
the set of constants the schema declares but the **width of the smallest signed
integer type that holds every one of them** — `i8`, `i16`, `i32` or `i64`. A wire
value inside that width's range is valid even when the schema names no constant for
it; a value outside it is malformed input and **MUST** be reported `INVALID` (§7.1),
exactly as an over-width `i8` is. An enum `{RED = 1, GREEN = 2, BLUE = 3}` is bounded
as an `i8`: −128 .. 127. One declaring `{1, 2, 300}` is bounded as an `i16`.

The width is **signed whatever the constants are**, because the wire type is (§4.5).
Deriving it from their sign instead — `u8` for an all-non-negative enum — would make
an enum's *wire type* a function of its constants, so adding a negative constant
later would change the encoding rather than only the range.

Two reasons the bound is a width and not the set:

* **The set is not uniformly expressible.** Every other bound in this format is a
  width or a length, and that is what the decode path carries: where an array's
  elements are consumed inside the corelib loop, generated code never sees them
  individually and the bound must be handed over as an interval. A width fits that
  channel; a set does not. (A schema-declared bound is enforced by generated code —
  CORELIB_PLAN §6.3.)
* **Compatibility is carried on one vector, and it is the field id.** Field ids give
  a schema a forward and backward path that both sides can reason about. A value
  domain that narrows with every schema revision would open a second, silent one.

Four consequences follow, all deliberate:

* **Adding a constant is not a breaking schema change** as long as it fits the width
  already declared. It becomes one exactly when it widens the type — `{1, 2, 3}`
  gaining `400` moves the bound from `i8` to `i16`, and a receiver built on the older
  schema rejects the wider value. A schema that wants headroom can reserve it by
  declaring a constant at the width it intends to keep.
* **Storage follows the declared width, not the constants.** A receiver **MUST** hold
  the field in a type that covers the full declared width — `i8` for `{1, 2, 3}`, not
  `u8` — because `−5` is a valid wire value for that field. This replaces the
  narrower allowance a closed enum would have permitted: the format never obliges a
  receiver to reserve more than the declared width, and never less.
* **A target that cannot hold it at exactly that width checks the bound itself.**
  Where a plain `i8` field lands in a narrow native type on its own, an enum usually
  does not — a Java or Kotlin constant set is an `int`, Dart's `int` is 64-bit,
  Python's is unbounded. Such a receiver holds the field wider and **MUST** then
  enforce the declared width as an explicit check, because nothing about its storage
  will. The bound is never satisfied by the storage type happening to be narrow
  enough: §7.1 binds it regardless of the memory model, so that two conformant
  implementations agree on which messages are valid.
* **A value the schema does not name is stored as received.** It is not masked, not
  clamped, and not reported `INVALID` (§7). What it *means* is an application
  question — the format has nowhere to keep an interpretation it was never given
  (CORELIB_PLAN §6.6 — nothing the message chooses is allocated on the receiver).
  A target language whose native `enum` cannot hold an undeclared value (Java,
  Kotlin, Dart, Rust, a strict Python `Enum`) **MUST** materialize the field as the
  declared integer type with named constants beside it, rather than as that language's
  closed enum.

**A field's default must still name a constant.** §2 initializes every field to its
schema `default`, or to *the type's zero value* when none is given, and a sparse
encoder omits the field at exactly that value — so absence reconstructs it on every
receiver. An `enum` field **MUST** therefore either declare a `default` naming one of
the enum's constants, or belong to an enum that declares a constant with the value
`0`. An enum `{RED = 1, GREEN = 2}` whose field declares no `default` is **not** a
valid schema — its fields would initialize to `0`, which the width admits but the
schema gives no meaning to, leaving every receiver with an uninterpretable value it
never received. This is a schema-validity rule (§6), not a decode check. A `bitfield`
needs no counterpart clause — its zero value is the "no flags set" combination and is
always meaningful.

**A `bitfield` is an unsigned integer of a declared width (normative).** Its bound is
the **width of the smallest unsigned integer type that holds its highest declared
`pos`** — `u8`, `u16`, `u32` or `u64`. A bitfield declaring positions 0, 1 and 3 is
bounded as a `u8`: `0 .. 255`. A value inside that range is valid whichever bits it
carries, including undeclared ones; a value outside it is malformed input and **MUST**
be reported `INVALID` (§7.1).

The two consequences of the enum rule hold unchanged here, with `pos` in place of
constants: adding a flag is **not** a breaking schema change while it fits the
declared width and becomes one when it widens the type, and a receiver **MUST** hold
the field in a type covering that full width. A field whose declared positions are
0..3 is bounded `0 .. 255` — the width its declaration implies, not the mask its
flags form.

**Undeclared bits are not masked away on decode**, for the same reason an unnamed
enum value is not: masking would turn malformed-looking input into a *declared*
combination and report it Ok. Whether those bits survive a decode-and-re-encode round
trip is a **storage** question the format deliberately leaves open — a target that
materializes the field as one integer preserves them, one that materializes it as a
set of named booleans does not, and neither is more conformant than the other. A
schema that needs them preserved declares them.

---

## 2. Defaults, omission, and empty-vs-absent

A **message-layer** rule; the wire spec is deliberately unaware of it (CORELIB_PLAN
§4.7 states only neutral wire mechanics).

- **Init to defaults.** A new message has every field at its schema `default` (or
  the type's zero value when none is given; a union holds `default_id` at that
  option's own default).
- **Sparse encoding (mandatory, canonical).** The encoder **MUST** emit a field
  **iff its value ≠ its default** — with exactly two exceptions, the **last element
  of a wrapper array** (table below, §5.1) and the **held option of a union** that
  is not `default_id` (below, §4.2); an omitted field is reconstructed as the
  default. (A `u8` left at default `7` never appears on the wire.) A
  floating-point value (scalar or array element) is compared with its default
  **by bit pattern**, not by IEEE `==`: `-0.0` is not the default `0`, and a `NaN`
  equals only a `NaN` with identical bits — otherwise omission would lose what
  CORELIB_PLAN §4.6 makes every float keep. There is
  **no dense mode** — so every message value has exactly **one** canonical
  encoding. (The same principle reaches the byte level: every varint is emitted in
  its minimal form, and a decoder accepts-and-normalizes a non-minimal one —
  CORELIB_PLAN §4.1.)
- **The ≠-default test is per field — and a `sequence`-typed field is no
  exception.** A `sequence` (a `struct` or `union`, and the wrapper form of a
  composite/dynamic-element array — §5, §6) opens an id scope and *nothing more*
  (CORELIB_PLAN §3), so its value is compared **per child field, recursively** —
  never as a raw byte image. A sequence-typed **field MUST be omitted iff its value
  equals the field's declared `default`**: for a `struct`, the value whose every
  child equals its own declared default; for a `union`, `default_id` held at that
  option's default (§4.2); for an array, the declared `default` (the empty
  collection when none is declared), compared element-wise — `count` is a capacity,
  not a length, so nothing is padded to it (§3). Absence reconstructs exactly this
  default (init rule above), so the omission is value-preserving by construction —
  and it is the same test §3 applies to a compact scalar array, so the two array
  forms agree. A sequence whose value **differs** from that default is **framed**
  with `sequence_begin`/`sequence_end`, its children again subject to the per-field
  rule.

  A `struct` frame framed by this test is therefore never empty: a value differing
  from the field's default differs in at least one child, and the per-field rule
  writes that child. A `union` frame is never empty either, but for a different
  reason. A union whose held option is **not** `default_id` differs from its
  default whatever that option's value, so it is framed — and its frame **MUST**
  carry the held option **even when that option equals its own default**, because
  the child's presence is what selects it:

  - a scalar option is written as its value;
  - a `string`, `blob` or `array` option is written as its value — the empty
    string, the empty blob, or the explicit empty array (§3, §5) — since §4.2
    admits no non-empty default for these;
  - a `struct`/`union` option is written as a **present frame**, empty when every
    child of it is at its own default.

  This is the second exception to the ≠-default rule, besides a wrapper array's
  last element, and it has the same reason: the child's presence carries
  information its absence cannot — here, *which* option is held. Omitting it would
  make the union decode as `default_id`. Only the held option's own presence is
  exempt: inside it, the per-field rule applies unchanged, so a held
  all-default `struct` option costs one empty frame whatever its size. Outside a
  held union option, a conformant encoder **never emits an empty `struct`/`union`
  frame**; every empty frame on the wire is an *array* position or a *held union
  option*.

  **What an empty frame denotes (normative).** A decoder **MUST** accept a
  sequence that is present but carries no child. It always means *everything
  inside it is at its default*; what that value **is** follows from the position
  the sequence occupies, and the positions do not agree:

  | Sequence position | A conformant encoder | *Absent* denotes | *Present but empty* denotes |
  |---|---|---|---|
  | `struct` / `union` **field** (not a held union option) | never emits the empty frame | the declared default — every child at its own default, a union at `default_id` | the **same value** — a non-canonical encoding of the omitted field, which a decoder treats as omitted |
  | **array wrapper** field | emits it **only** where the declared `default` is non-empty, or where the array is a held union option (last row) | the declared `default`, which may be non-empty | the **empty array**, length `0` — the faithful counterpart of JSON `[]` |
  | array **element**, interior (§5.1) | never emits it — the element is omitted, leaving an id gap | the element default | the **same value**, non-canonically |
  | array **element**, last (§5.1) | **MUST** emit it | *nothing* — absence shortens the array | an **all-default element that is present**; its id is what fixes the array's length (*highest present id + 1*) |
  | held union **option** that is not `default_id` (a `struct`/`union` option, or an array option in wrapper form) | **MUST** emit it | — a union without a child holds `default_id` | **that option, held, at its own default** — its id is what selects the option (§4.2, §7.4.1); for an array option, the empty array, which is its default (§4.2) |

  Only the two array rows and the union-option row ever carry an empty frame from a
  conformant encoder, and only in the **last two** rows does presence-versus-absence
  change the decoded *value*: there the frame is load-bearing — a wrapper carries no
  length field (§5.1), and a union carries no tag besides its child's id (§4.2) —
  which is precisely why an all-default **element** or **held option** at that
  position keeps its frame while an all-default **field** never does. Everywhere else the empty
  frame is a non-canonical spelling of the omitted field, and a re-encode
  normalizes it away, exactly as a non-minimal varint (CORELIB_PLAN §4.1) is
  normalized. An encoder that framed every sequence (the pre-uniform behaviour)
  therefore stays readable: every frame it emits that this rule would have omitted
  decodes to the same value.

  **Consequence — an all-default message encodes to zero bytes.** With every
  sequence omitted, a message whose every field equals its default is the **empty
  byte string** (already true today for a schema with no sequence field). It is a
  valid message denoting the all-default value; the decode outcome for a
  zero-length input is CORELIB_PLAN §5.2, and a transport that cannot carry a
  zero-length payload must frame it explicitly.

  *Rationale:* the predicate is the **conjunction of the per-field tests the
  encoder already performs**, never a whole-object byte comparison — struct
  padding and in-memory layout never enter it, and a non-zero nested default is
  handled by the same per-field test as everywhere else. §5.1 already requires
  exactly this composite predicate in order to decide whether an interior
  *sequence-form element* is written at all, so no new machinery is introduced.
  Framing an all-default subtree costs two bytes per sequence node (more for a
  large id — CORELIB_PLAN §4.3) and carries no information: with no presence bit
  (below), *absent* and *present-but-empty* are the same value — except at the
  positions the table above names, where the presence itself is the information.
- **Sparse omission reaches into wrapper-array elements — both element kinds.**
  A wrapper-sequence array (§5) *is* a sequence and its elements *are* its child
  fields (`id = index`, §5.1), so the per-field rule above applies to them with no
  new machinery — to a `string`/`blob` element and to a whole
  `struct`/`union`/nested-array element alike. The exception in the table follows
  from where the length comes from: a wrapper carries no length field, so the
  decoded length is *highest present id + 1* (§5.1) — **nothing that carries the
  length may be elided, and everything else may be.** §5.1 states that rule
  normatively; its consequences:

  `["a", ""]` and `["a"]` are different values with different encodings, and an
  all-default `["", ""]` is written as its final element alone, at id `1` — not as
  the empty array. `[x, default, default]` is written as element `0` plus an
  empty/default element at id `2`; element `1` is the gap.

  A wrapper array is therefore, on the wire, **indistinguishable from a struct
  whose default-valued fields are omitted** — it is the same rule, not an analogy.
  **Scope:** this reaches *only* sequence-form arrays (§5). The compact scalar
  arrays of §3 are serialized linearly and gap-free — their elements carry no
  `(id, type)` header, so per-element id-gap omission never applies to them
  (a compact array carries every element it holds — §3).
- **No presence / is-set bit** (proto3-style). The application gives the zero
  value meaning where needed — e.g. a command enum with `NONE = 0` whose handler
  does nothing.
- **Empty ≠ absent — at the *array* level.** The wire can now carry an explicit
  empty array and an empty sequence (CORELIB_PLAN §4.7, §4.9), so for an array
  field: *absent* → reconstructed as the declared default (which may be non-empty,
  e.g. `default: [3, 4]`); *explicit empty* → the empty collection, overriding that
  default. This holds for **every** array: a declared `count` bounds how many
  elements may be carried, it does not give the array a minimum length (§3). When
  the field's `default` **is** the empty collection the two denote the **same
  value**; the wire forms are interchangeable and the **canonical** one is *absent*
  — the sequence is omitted (≠-default bullet above) — unless the array is a held
  union option, where the explicit empty form is the canonical one (§4.2). The
  distinction is thus observable only for a field whose declared `default` is
  non-empty, and that is what enables a faithful JSON `[]` ↔ SofaBuffers
  round-trip. (For a held union option, what the explicit empty form carries is not
  the distinction from the default but the choice of the option — §4.2.)

  At the **element** level the answer differs by position: a default-valued
  *interior* element is **indistinguishable from an absent one** (both reconstruct
  to the element default), so omitting element 1 of `["a", "", "c"]` is lossless —
  while the **last** element is always written (§5.1), so an array's length
  round-trips exactly and `["a", ""]`, `["a"]` and `[]` are three distinct
  encodings of three distinct values. Those two positions — an array wrapper whose
  declared `default` is non-empty, and a wrapper array's last element — together
  with a held union option that is not `default_id` (§4.2) are the **only** ones
  where present-but-empty and absent differ at all (table above).

---

## 3. Scalar arrays (compact wire forms)

Arrays of **numeric primitives** use the dedicated array wire types
(CORELIB_PLAN §4.7–4.8) — a single count prefix replaces per-element headers,
which is what keeps them compact:

| `items.type` | Wire type |
|--------------|-----------|
| `u8`…`u64`   | array of unsigned integers (§4.7) |
| `i8`…`i64`   | array of signed integers (§4.7) |
| `fp32` `fp64`| array of fixlen values (§4.8) |
| `enum`       | array of **signed** integers (§4.7) — enum → signed integer |
| `boolean`    | array of **unsigned** integers (§4.7) — bool → `0`/`1` |
| `bitfield`   | array of **unsigned** integers (§4.7) — packed flag word per element |

`enum`, `boolean`, and `bitfield` arrays reuse the existing scalar array wire
types — they already lower to a single signed/unsigned int — so there is **no new
wire form** for them; only the schema must permit them as element types.

**`count` is a capacity, not a length (normative).** A field declared `count: N`
may carry **`0 .. N` elements**; `N` is the maximum, and the schema contract
defines it as exactly that (*"Capacity (maximum element count) … the wire may
carry 0 .. count elements"* — the generator's `sofabuffers-schema-v1.json`). It
**never appears on the wire**: it exists so a heap-less target can pre-size a
buffer, and so an over-long array is invalid. `count` is **optional**, exactly like
`maxlen` — omitting it declares a dynamic/unbounded array (§7.2); the two differ
only in whether that bound exists.

**The wire count `M` is the array's length (normative).** `M` **MUST** satisfy
`0 ≤ M ≤ N`; `M > N` is the `INVALID` decode outcome (§7). A decoder materializes
**exactly the `M` elements the wire carries** — the same value on a pre-sized target
and on a growable one; a target pre-sized to `N` leaves the slots at `[M, N)` at
their element default and reports a length of `M`. There is **no fill-to-`N`**:
`M = 3` in a `count: 5` array is a three-element array, and a `count` is not a
promise that five elements exist. `M = 0` is a valid array — the **explicit empty
array**, the explicit-empty form of §2; its exact wire form (including why an empty
fixlen array still carries its `fixlen_word`) is byte-level encoding and lives in
CORELIB_PLAN §4.7–4.8.

**No interior sparsity, and no trailing elision.** A compact scalar array is
serialized **linearly and gap-free**: the `M` elements named by the count prefix are
all present, in order, with no per-element header. A default-valued element stays on
the wire, trailing ones included — `M` is the length, so eliding one would shorten
the array: `[1, 2, 3, 0, 0]` and `[1, 2, 3]` are different values and encode
differently (`M = 5` and `M = 3`). The id-gap omission of §2/§5.1 applies **only**
to wrapper-sequence arrays (string/blob/struct/union elements), never to these
count-prefixed forms. This is the same principle the wrapper form obeys from the
other side (§5.1): nothing that carries the length may be elided.

**Canonical encoding.** Whether the field appears at all is the ordinary ≠-default
test of §2, applied to the array's value; a schema `default` is compared as
declared, never padded to `N` (§6). The one exception is an array that is the held
option of a union: it is written even at its default — `M = 0`, since §4.2 admits no
other default for it (§2). When the field is emitted, the encoder writes
**every** element it holds.

---

## 4. Sequences: the one composite primitive

Everything that is **not** a leaf or a scalar array is a **sequence**
(CORELIB_PLAN §4.9). A sequence opens a fresh ID scope; its schema role is known
only to the generated code. An **empty sequence** — one carrying no child — is
legal; what it denotes depends on the position it occupies (§2).

### 4.1 Struct — `type: struct`

A sequence whose children are its **named fields**, each with its own `id`.
Structs nest arbitrarily (a struct field of `type: struct` is just another
sequence), bounded by `MAX_DEPTH = 255`.

```
somestruct = seq[20](                  # wrapper id 20 = the struct field's id
  [0:u8] nestedint   [1:str] nestedstring
  seq[2]( [0:i32] deepint )             # nestedstruct — a nested sequence at id 2
)
```

### 4.2 Union — `type: union`

A union **holds exactly one option** at all times: it is a tagged sum type, never
a record of its options. A new union holds `default_id` at that option's own
default (§2); selecting another option discards the held one, and the new option
starts from its own default.

On the wire a union is a sequence carrying **at most one** child: the held option,
whose `id` selects it. Indistinguishable on the wire from a one-field struct; the
schema disambiguates. Producers **MUST NOT** emit more than one child. A decoder
**MUST** accept a union frame carrying several children and **MUST NOT** report it
as `INVALID`; §7.4.1 resolves them.

A union holding `default_id` at that option's default is the union's default, the
same value its *absence* yields, so it is canonically **omitted**. Every other
union is framed, and its frame carries the held option **even when that option
equals its own default** (§2) — the child's id is the only tag a union has. A
conformant encoder therefore never emits an empty union frame. A decoder still
accepts one: an empty union sequence carries no option, so it decodes identically
to the omitted field.

A union **option may be any field type** — a scalar, an array, a struct, even
another union — so a union models a tagged sum type with an arbitrary payload.
Nothing special on the wire: the held option is just its normal encoding, placed
as the single child.

```
someunion = seq[21]( [1:str] option2 )   # option2 (id 1) held; the id selects it
someunion = seq[21]( seq[2]() )          # option id 2 (a struct) held, at its own default
```

A union option of type `string`, `blob` or `array` **MUST NOT** declare a non-empty
`default`.

*(Rationale: a held option other than `default_id` is written even at its own
default (§2). An empty string, an empty blob and an empty array each have a wire
form of constant size — a zero length, a zero count, or an empty wrapper frame — so
that costs a few bytes at most. A non-empty default would have to be sent in full,
at a cost that grows with the default. An all-zero array default such as
`[0, 0, 0]` is not empty: it is an array of length 3, and the compact and fixlen
forms (§3) carry every one of its elements. A scalar option's default costs at most
one varint or fixed-width value, and a `struct`/`union` option's default costs one
empty frame, so neither needs the restriction.)*

---

## 5. Nested & composite combinations

The single rule that covers every remaining case:

> **An array of composite (variable-size) elements is a *wrapper sequence* whose
> children are the elements, in order.** Each element is itself self-delimiting —
> a fixlen value (string/blob) or a nested sequence (struct / union / inner
> array) — so element boundaries are unambiguous.

Such a wrapper carries **no count field**: its elements are delimited by the
sequence end, in contrast to the compact scalar arrays of §3, which carry a count
prefix. (Both forms are "arrays"; they differ only in how the length is recovered —
a prefix count vs. a delimiter.)

Why a wrapper sequence and not "the same field id repeated" (protobuf `repeated`):
only the wrapper can represent an **explicit empty** array — the empty wrapper
sequence, which a field whose declared `default` is non-empty needs in order to
override it (§2, §3).

### 5.1 Element identity inside an array wrapper (normative)

A wrapper sequence is an **ordinary sequence**, so **every element is a normal
field with its own `(id, type)` header** — one field header per element, from the
wrapper's `sequence start` to its sequence end. There is **no header-less element
form here**; the only header-less elements are the compact scalar arrays of §3,
which are a different wire type.

**Element id = the 0-based array index.** The first element has id `0`, the second
id `1`, and so on, so on the wire **id ≡ array index**. This keeps the ids unique
within the wrapper scope (the "unique ids per scope" rule holds, no exception), and
the generated code can place each element directly at `dest[id]` without a separate
counter. Elements appear in ascending index order, but the id sequence **may
contain gaps** (below); only the **last** index is never a gap. (Languages with
1-based arrays, e.g. Lua, apply the +1 offset in their binding; the wire is always
0-based.)

Consequences:
- The element header grows with the id: small indices stay compact, larger ones
  cost an extra header byte or two (CORELIB_PLAN §4.3 for the header encoding). Only
  composite/sequence arrays pay this — the compact scalar arrays of §3 carry no
  per-element headers — and since composite elements are already framed, the growth
  is modest.
- Array length is bounded by `ID_MAX` (INT32_MAX), the same range as the schema
  `count`.

The wrapper sequence carries the array field's own `id` in its parent scope;
whether the field appears at all is the ≠-default test of §2.

(Array-of-composite also requires no new decoder machinery in a corelib — an
implementation note in CORELIB_PLAN §4.9. The only bound relevant at this layer is
that skipping/nesting stays within `MAX_DEPTH = 255`.)

**Sparse elements, and the last element (normative).** Elements are child fields, so
§2's per-field rule governs them — with the exception it names for them:

- an **interior** element equal to its element default **MUST NOT** be written: a
  `string`/`blob` value is skipped, a `struct`/`union`/nested-array element is not
  framed. The id sequence then has a **gap** — ids such as `0, 2, 3` are
  well-formed, not an error — and a decoder **MUST** accept it. (A decoder still
  accepts a present, default-valued interior element — a `""` leaf or an empty frame
  — for robustness; a conformant encoder never emits one, so the encoding stays
  canonical and a re-encode normalizes it away.)
- the element at the **highest index MUST be written**, whatever its value and
  whatever its kind — a `string`/`blob` as its (default) value, a sequence as an
  **empty frame** — because it is the only one whose presence the length depends on.
  A decoder correspondingly **MUST NOT** treat a present all-default element at that
  index as absent: that presence is what fixes the length, which is precisely why an
  all-default **element** there keeps its frame while an all-default **field** never
  does (§2). This holds for **every** wrapper array, with or without a schema
  `count`: `count` is a capacity, never a length (§3), so it can never restore an
  elided tail.

Before applying a wrapper array a decoder **MUST** initialise every destination slot
to its element default — a target pre-sized to the schema `count`/`maxlen` on
heap-less profiles, or a fresh buffer sized to the transmission — then write each
present
element at `dest[id]`, leaving absent ids at their default. Where the destination
buffer is supplied by the application, handing it over cleanly initialised is the
application's part of that contract.

**Array length is *highest present id + 1*, for every wrapper array.** The wrapper
carries no length field, so the highest index is what fixes it — exactly, because
that element is never elided; dropping it would shorten the array, and
`[s, default]` and `[s]` are different values on every target, pre-sized or
growable. A schema `count: N` does **not** change this: it is a **capacity** (§3),
so it bounds the array (an element id `≥ N` is `INVALID`, §7) and lets a heap-less
target pre-size, but it never adds elements a decoder did not receive. A target
pre-sized to `N` therefore reports a length of *highest present id + 1* and leaves
the remaining slots at their element default, recovering the same value a growable
target does. An **interior** default element is indistinguishable from an absent one
(§2) — by design, and lossless against the default-initialised destination required
above — but it can never be the one that fixes the length. An array with **no
element at all** is the empty array; the wrapper sequence is then **omitted** by the
≠-default rule of §2 — unless the field's declared `default` is non-empty, or the
array is the held option of a union (§4.2), where the empty wrapper is retained as
the explicit-empty form.

### 5.2 The cases

(`seq[k]` below is the array field itself, at its own id `k`; the children's ids
`0,1,…` are the array indices.)

| Case | Wire structure | Status |
|------|----------------|--------|
| **struct with arrays** | the struct is a sequence (§4.1); a child is a scalar array (§3) or array wrapper (below) | ✅ a struct field can be `type: array` |
| **array of strings/blobs** | `seq[k]( [0:str] [1:str] … )` — elements are fixlen values | ✅ schema routes string/blob items to a sequence |
| **array of structs** | `seq[k]( seq[0](fields…) seq[1](fields…) … )` | ✅ via recursive `items` (§6) |
| **array of unions** | `seq[k]( seq[0](option) seq[1](option) … )` | ✅ via recursive `items` |
| **array of arrays** | `seq[k]( [0:arr] [1:arr] … )` — each child is itself an array (a compact scalar array, or a wrapper if its elements are composite) | ✅ via recursive `items` |
| **map** = `array of struct{ key, value }` | `seq[k]( seq[0]([0:str] key  [1:u32] val) … )` | ✅ a pattern, not a distinct type |

Worked sketch — `points: array of struct{ x:i32, y:i32 }` (3 elements):

```
points = seq[5](                     # the array field, at its own id 5
  seq[0]( [0:i32] x  [1:i32] y )      # element 0 — wrapper-child id 0
  seq[1]( [0:i32] x  [1:i32] y )      # element 1 — wrapper-child id 1
  seq[2]( [0:i32] x  [1:i32] y )      # element 2 — wrapper-child id 2
)
# outer ids 0/1/2 = the array indices; inner ids 0/1 = the struct's own fields x/y
```

Worked byte example — a **sparse `string` element** (the issue-#6 case); byte
values are shown for illustration only (the encoding itself is CORELIB_PLAN §4's
job — normative *here* is only which elements are present vs. omitted). Array
`tags: array of string` at id `5`, element default `""`, value `["A", "", "C"]`;
element 1 equals the default and is therefore omitted:

```
5:seq          2E        sequence start, id 5   = (5<<3)|0b110
  0:str "A"    02 0A 41  elem id 0: header (0<<3)|2 ; fixlen_word (1<<3)|2 ; 'A'
  (1 omitted)            elem id 1 == default "" → not written
  2:str "C"    12 0A 43  elem id 2: header (2<<3)|2 ; fixlen_word (1<<3)|2 ; 'C'
  end          07        sequence end
```

→ `2E 02 0A 41 12 0A 43 07` (8 bytes). The decoder restores `dest[1] = ""` from the
element default; the recovered array is `["A", "", "C"]`. Only element 1 qualifies:
element 2 is the array's **last**, so it would be written even if it also equalled
`""` — that is what fixes the recovered length at 3 (§5.1, last-element rule).
Writing element 1 densely instead would cost its header plus an empty `fixlen_word`
(two bytes) and denote the same value — the non-canonical form a decoder accepts and
a re-encode normalizes away (§2).

### 5.3 General recursion

Any element type composes the same way: encode the element exactly as it would be
as a standalone field (leaf, scalar array, or sequence) and place it as a child of
the array's wrapper sequence, at the child id equal to its array index (§5.1). Each
nesting level adds one sequence depth; the total stays within `MAX_DEPTH = 255`.
There is no special case beyond "leaf / scalar-array vs. sequence."

### 5.4 Maps; no recursive types

**Map** — there is no distinct map type; a map is `array of struct{ key, value }`
(a wrapper sequence of two-field structs), so §5.1 applies unchanged: entries are
delimited by the sequence end rather than a length field, each at its index id, the
interior is sparse, the last entry is always written, and the entry count is
*highest present id + 1*. Schema `count` is a **capacity** (§3): a heap target omits
it for an unbounded map; a heap-less target declares it to pre-size, which bounds
the map at `N` entries without asserting that `N` exist — the unused slots of a
pre-sized target stay at their all-default value (the natural "empty slot" sentinel
for a fixed-capacity map).

**No recursive types** — a definition may not refer to itself, directly or through
other definitions (a `$ref` cycle, across files included). A generator **MUST**
refuse such a schema. A recursive value member has no finite size, so a heap-less
target cannot hold it inline, and every generated walker (defaults, equality, copy,
decode, encode) would need its own depth guard. A tree or graph is expressed as a
flat array of nodes that refer to each other by index:

```
tree = struct{ nodes: array of struct{ value: i32, parent: u32 } }
```

The wire is unaffected: nesting depth stays bounded by `MAX_DEPTH = 255`
(CORELIB_PLAN §4.9), which every decoder enforces whatever the schema. This is not
the nesting of §5.3 — an array element that is itself a struct, union or array
composes freely; only a type that contains itself is ruled out.

---

## 6. Schema implications

The wire model supports unbounded nesting; the YAML schema must be able to
**express and validate** it. The proposed extension to
`sofabuffers-schema-v1.json` makes the array element definition (`items`)
**recursive** — effectively a field definition without a schema `id` (the element's
wire id is its array index, §5.1) — so every type can be an array element:

- leaf elements: `u8…u64`, `i8…i64`, `fp32`/`fp64`, `string`, `blob`, **`enum`**,
  **`boolean`**, **`bitfield`** (the last three reuse the scalar array wire forms);
- composite elements: **`struct`** (`fields`), **`union`** (`oneof` / `default_id`),
  **`array`** (nested `items`) — the recursion that yields matrices, lists of
  records, and lists of variants;
- a `$ref` to a predefined `$defs` struct/union, which may not form a cycle (§5.4).

The schema requires the matching sub-definition per element type
(`struct → fields`, `union → oneof`, `array → items`, `enum → enum`,
`bitfield → bits`) and rejects mismatches (e.g. `maxlen` on a struct element, or
`fields` on a scalar). **The deeper the nesting allowed, the larger and more
conditional the schema — but it buys arbitrary composition under one uniform wire
rule (§5.3).**

Two consequences of `count` being a capacity (§3):

- `items.count` is **optional** (like `maxlen`): present → the array is **bounded
  at `N`**, and heap-less targets pre-size from it; omitted → dynamic/unbounded.
  Either way it never appears on the wire.
- the array `default` may be **shorter than, or empty relative to,** `count`
  (`minItems` dropped; `maxItems ≤ count` kept), so an explicit `default: []` can
  override a non-empty default (§2). A shorter `default` stands for itself — it is
  not padded to `count`.

One consequence of a union holding one option (§4.2): a union option of type
`string`, `blob` or `array` declares no non-empty `default`, and the schema rejects
one that does.

Deliberately left for later (cheap to add): deep `default`-value validation for
composite-element arrays (currently a generic array bounded by `count`).

### 6.1 Names (normative)

Three rules bind every name a schema declares: messages, `$defs` entries, fields,
union options, enum constants and bitfield flags. A generator **MUST** refuse a
schema that breaks one, whatever its target language.

1. **Shape.** A name matches `^[A-Za-z][A-Za-z0-9]*(_[A-Za-z0-9]+)*$`: ASCII letters
   and digits, starting with a letter, with single underscores between them. There is
   no `__` and no trailing `_`.
2. **Distinct within a scope.** Two names of one scope **MUST** differ in more than
   case and underscores: lower-cased and with every `_` removed, they are still
   different. `foo_bar` and `fooBar` cannot be siblings, nor can `x` and `X`. A
   payload, a struct, a union's options, an enum's constants and a bitfield's flags
   are one scope each. The same name in two different scopes is allowed.
3. **One top-level scope.** Messages and the entries of every `$defs` category share
   a single scope, so rule 2 holds between a message `Point` and a struct `point`. It
   spans every file of the schema, imported definitions included. Reaching the same
   definition twice, or repeating an identical one under the same name and in the same
   category, declares one type and is not a clash.

The rules exist because targets spell names by their own conventions, and `foo_bar`
and `fooBar` both become `FooBar`. With them, every valid schema generates for every
target without two identifiers colliding, on case-insensitive file systems too. A
name that is a reserved word in some target language is still valid: escaping it is
the generator's job.

Names never appear on the wire, where a field is identified by its id alone, so these
rules restrict schemas, not messages. A decoder has nothing to check.

---

## 7. Decode outcomes — what generated code must do

The three-valued decode outcome — `COMPLETE` / `INCOMPLETE` / `INVALID`, the rule
that `INCOMPLETE` is a first-class non-error, the precedence of `INVALID` over
`INCOMPLETE` when input is both malformed and truncated, and the no-finalize /
caller-owns-end-of-input contract — is the **corelib's API contract**, defined
normatively in [`CORELIB_PLAN.md`](./CORELIB_PLAN.md) §5.2 (error codes: §6.3).
This document adds only the obligations on **generated code**:

- **Return the corelib's status verbatim.** A generated `deserialize` / decoder
  `feed` neither invents a finalization gate nor downgrades `INCOMPLETE` into a
  `COMPLETE` or an `INVALID` on the caller's behalf. Whether a trailing
  `INCOMPLETE` is a truncation error is the *application's* framing decision,
  exactly as it is for direct corelib use.
- **Bind incrementally.** A generated decoder is driven by the corelib `feed` and
  binds each field the moment it completes, so an object larger than any buffer
  still assembles across chunk boundaries (CORELIB_PLAN §6.1).
- **Enforce schema bounds as `INVALID`.** The corelib cannot know the schema, so
  schema-bound violations are detected — and reported — by generated code: a wire
  element count `M > N` on a `count`-bounded array (§3), a wrapper-array element id
  `≥ N` (§5.1), a `string`/`blob` whose wire byte length exceeds its schema
  `maxlen` (§1), or an **integer scalar whose wire value exceeds its declared
  width** — including an `enum` or a `bitfield`, each bounded by the width its
  declaration implies (§1). Each is malformed input and **MUST** be reported as
  `INVALID`, the same terminal outcome as the corelib's own (CORELIB_PLAN §5.2) —
  never as `INCOMPLETE`, never silently truncated to the bound, and never silently
  masked: neither a scalar nor a bitfield to its declared width.
  §7.1 states how far that binds.

### 7.1 A declared bound binds every target (normative)

A schema `count: N` on an array, a `maxlen: L` on a `string`/`blob`, the **declared
width** of an integer scalar (`u8`…`u64`, `i8`…`i64` — §1), and the **declared
width** an `enum` or a `bitfield` implies (§1) are **wire-validity
bounds**, not sizing hints. They bind **every implementation, regardless of its
allocation strategy**: a heap-less target that pre-sizes a buffer from the bound and a
heap target that allocates per message **MUST both reject** input that exceeds it, with
the same `INVALID` outcome.

A decoder **MUST NOT** accept an over-bound value merely because its storage happens
to be able to hold it — a `u8` field whose value arrives as `16383` is rejected even
though the corelib's ≥64-bit varint accumulator (CORELIB_PLAN §4.1) can hold it, and
an `enum` held in a language's 32- or 64-bit integer is rejected outside the width its
constants declare (§1),
exactly as an over-`maxlen` string is rejected on a heap target that could store it. Whether the bound is enforced must not be an emergent property
of the memory model — two conformant implementations of the same schema **MUST** agree
on which messages are valid.

*(Rationale: a bound that only heap-less profiles honour is not a contract — it makes
the same bytes valid on one implementation and invalid on another, which is precisely
the silent interop failure a shared wire format exists to prevent. `count` already
binds every target for the analogous reason: §3, §5.1.)*

### 7.2 Omitting a bound declares an unbounded field (normative)

A `string`/`blob` without `maxlen`, or an array without `count`, is **unbounded**: the
receiver **MUST** materialize as much as the received message specifies. An unbounded
field has no schema bound to violate, so its length alone can never yield `INVALID` —
the format-wide ceilings of CORELIB_PLAN §6.2 still apply.

This form is available only to targets that allocate dynamically. A heap-less profile
requires the bound in order to pre-size, so a schema intended for one **MUST** declare
it.

Because an unbounded field lets the **sender** dictate the **receiver's** allocation,
an implementation **MUST** additionally carry generic, schema-independent receiver
limits — a **policy** mechanism deliberately distinct from schema-bound validity.
Unbounded is a statement about the *message*, never about the receiver: a field the
schema leaves open is still capped by the receiver, and the two answer different
questions. See CORELIB_PLAN §6.2.1.

### 7.3 A header wire type that contradicts the schema (normative)

Every declared type maps to exactly one wire type (§1); a `fixlen` type maps additionally
to exactly one subtype (`fp32`, `fp64`, `string`, `blob`). A field whose header carries a
different wire type — or, for `fixlen`, a different subtype — than the one its declared
type maps to **MUST** be **skipped**, exactly as a field with an unknown id is skipped
(CORELIB_PLAN §5.2). A decoder **MUST NOT** report such a field as `INVALID`, and **MUST
NOT** decode its payload into the declared field.

The check reaches exactly as far as the wire format distinguishes, and no further: `u8`,
`u16`, `u32`, `u64`, `boolean` and `bitfield` all map to the unsigned-integer wire type,
so a header carrying that type is well-formed for every one of them; an `enum` maps to
the **signed**-integer wire type (§1, §4.5) and is well-formed for that one. Value-range
conformance — including a scalar value that exceeds its declared width — is not a
wire-type question and is outside this clause; it is a schema-bound validity check,
handled as `INVALID` under §7.1.

**It reaches only subtypes the format admits.** A **fixlen array** whose `fixlen_word`
subtype is `string` or `blob` is not a mismatch this clause can resolve: CORELIB_PLAN §4.8
admits no such field, so there is no declared type it could contradict and no schema that
could have asked for it. Those bytes are malformed regardless of the schema — `INVALID`
per CORELIB_PLAN §5.2.2, decided before this clause is reached (CORELIB_PLAN §4.8.1 step
3). A **format** violation is never routed to the skip; only a well-formed field of the
wrong declared type is.

**Against a schema bound, this clause wins.** For a **fixlen array** the element count
sits on the wire *before* the element subtype (CORELIB_PLAN §4.8), so a decoder that
enforced its schema `count` (§7.1) as it read the count word would reject a field this
clause says to skip — making the verdict depend on the count of a field that is not the
declared field's value. The subtype is therefore decided first and the schema bound
applied only to a field that survives it; CORELIB_PLAN §4.8 states the decode order, the
format ceilings that still apply meanwhile, and the resulting `INCOMPLETE`-not-`INVALID`
outcome for a message truncated between the two words.

*(Rationale: a decoder must already have a path for a field it cannot use — the unknown-id
skip. A field whose wire type contradicts the schema is the same situation, so it takes the
same path; reporting `INVALID` instead would create a second, divergent handling of "a
field this decoder cannot consume" where one is already specified. Because the mismatch is
detected against the schema, generated code is what detects it — the corelib is
schema-agnostic (§7). This clause nevertheless constrains the observable outcome, not which
layer produces it: an object-API profile that hands the schema to the corelib as a
descriptor table and checks there is equally conformant.)*

### 7.4 A field id repeated within one scope (normative)

Ids are unique within a sequence scope (CORELIB_PLAN §3), so an encoding that repeats one
is **not well-formed** and producers **MUST NOT** emit it. A decoder **MUST** nevertheless
process it deterministically, and **MUST NOT** report it as `INVALID`.

For each field id in a scope, the **last** occurrence applies. The rule binds **per field
id, not per sequence**: a sequence opened again **continues** its scope, because a sequence
opens an id scope *and nothing more* (CORELIB_PLAN §3) and so carries no value of its own.
Children set by an earlier opening whose ids do not recur in a later one **are retained**.
This covers structs (§4.1); a union scope holds one option, and §7.4.1 adds the rule for it.

An **array wrapper is the exception**: the wrapper *is* the value of its array field — that
is why arrays are carried in a wrapper rather than by repeating one id, and how an
explicitly empty array is represented (§5). A later occurrence therefore **replaces** the
array, discarding elements from earlier occurrences.

An occurrence skipped under §7.3 is **not** an occurrence for this clause: a correctly
typed earlier occurrence survives a mis-typed later one.

```
seq[10]( [3:blob] x )  seq[10]( [1:fp64] y )   →  nested{ bytes_field = x, f64 = y }
```

*(Rationale: "the last occurrence wins" is already the universal behaviour for a repeated
scalar; this clause extends the same rule to nested scopes by applying it where a value
actually lives — per field id within a scope, and to an array wrapper as a whole. Neither
case is `INVALID`, because rejecting a repeated id would oblige every decoder to track
which ids it has already seen at every level of nesting, up to `MAX_DEPTH`. The rule above
is the one a streaming decoder follows with no bookkeeping at all.)*

#### 7.4.1 A union scope holds one option (normative)

A union holds exactly one option (§4.2). Within a union scope, the held option is the
**last correctly-typed occurrence of any option id**:

- a child naming an option **other than** the held one **replaces** it: the held option is
  discarded, and the new one starts from its own default before its payload is applied;
- a child naming the **held** option continues it under §7.4 — a scalar is replaced, a
  `struct`/`union` option continues its scope, an `array` option is replaced.

This holds within one frame and across a re-opened frame alike. An occurrence skipped under
§7.3, and a child whose id names no option (skipped as an unknown id), is **not** an
occurrence: it neither switches nor discards the held option. Like the rest of §7.4, none
of this is `INVALID`.

```
seq[21]( [0:u16] 7  [1:str] "x" )                            →  option 1 = "x"
seq[21]( seq[2]( [0:i32] 1 ) )  seq[21]( seq[2]( [1:i32] 2 ) )   →  option 2 = { x = 1, y = 2 }
seq[21]( seq[2]( [0:i32] 1 ) )  seq[21]( [0:u16] 5 )  seq[21]( seq[2]( [1:i32] 2 ) )
                                                             →  option 2 = { x = 0, y = 2 }
```

In the last line, option 2 is discarded by option 0 and starts again from its default when
it returns; its earlier `x = 1` does not survive.

*(Rationale: a union has no tag besides its child's id, so the held option is simply the
one that arrived last — the same "last occurrence wins" as §7.4, applied to the union as a
whole instead of per id. It needs exactly one piece of state, the held option's id, which
the destination holds anyway; no decoder has to remember which ids it has seen, so the
clause keeps §7.4's property of needing no bookkeeping. Retaining an earlier option instead
would give a decoded union two options, a value no union can hold. This is also the rule
protobuf applies to a `oneof`.)*

---

## 8. String validity: UTF-8

A `string` value is **UTF-8** (§1), length-framed on the wire — no other
encoding, no BOM, no terminator. `blob` (§1) is the type for opaque byte
sequences. That is the whole type distinction: `string` means *UTF-8 text*, and
producers — hand-written or generated — **MUST NOT** emit non-UTF-8 bytes in a
`string`; put arbitrary bytes in a `blob`.

**Representation is the language's business, not the format's.** A
byte-container string type (C `char[]`, C++ `std::string`, Go `string`, Zig
`[]const u8`) stores the wire bytes verbatim — no transcoding, zero-copy
allowed; interpreting code points (iterating, rendering, normalizing) is the
application's job, not SofaBuffers'. A Unicode string type (Java/C# `string`,
JavaScript strings, Python `str`, Rust `String`) transcodes at the boundary
using its **strict** converters.

**No silent replacement, ever (normative).** An implementation **MUST NOT**
substitute `U+FFFD` (or otherwise mutate, truncate, or empty) an invalid-UTF-8
`string`, in any mode, in either direction: invalid bytes are either preserved
verbatim (byte-container types, check OFF) or rejected. Lossy replacement is a
data mutation — it breaks the byte-exact round-trip the conformance vectors
require and silently rewrites payloads in any decode→re-encode relay.

**Embedded U+0000 is permitted** in a `string`: it is valid UTF-8 and the wire
is length-framed. Producers whose consumers use NUL-terminated conventions
SHOULD avoid embedded NUL or use `blob` (interop note in
[`CORELIB_PLAN.md`](./CORELIB_PLAN.md) §6.4).

Whether and when UTF-8 validity is *checked* — the **`SOFAB_STRICT_UTF8`**
option (byte-container targets; Unicode-string targets are always strict), its
**ON** default, its symmetric encode-and-decode enforcement (`INVALID` on
decode, `InvalidArgument` on encode), the pinned OFF behavior (*raw or reject,
never silent lossy*), the skip exemption (skipped fields are never validated —
wire validity of unread content is the producer's responsibility), cross-chunk
semantics, and the compile-out allowance for footprint profiles — is corelib
behavior, defined
normatively in [`CORELIB_PLAN.md`](./CORELIB_PLAN.md) §6.4. The option is a
**validation policy, never a wire-format switch**: it decides accept-vs-reject
and never changes how valid data is encoded, so peers with different settings
interoperate on all valid data. Conformance testing and the SofaBuffers
differential fuzzer run with the check **ON** — which is also the shipped
default — so cross-implementation interop requires it on.
