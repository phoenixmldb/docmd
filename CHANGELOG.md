# Changelog

Notable changes to docmd. Dates are release dates; the format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

While docmd is `0.x`, a minor bump may change conversion output. The md-XML vocabulary a custom
stylesheet writes against is not stable until `1.0`.

## [Unreleased]

## [0.4.0] — 2026-12-09

A minor bump because the engine moves to `PhoenixmlDb.Xslt` 3.3.0. A custom stylesheet passed
with `--stylesheet` can now stop with a type error where 2.9.0 accepted a loose conversion; the
built-in stylesheet passes the full test suite unchanged.

### Changed

- **The engine is `PhoenixmlDb.Xslt` 3.3.0**, up from 2.9.0, with `PhoenixmlDb.XQuery` 3.3.0
  and `PhoenixmlDb.Core` 2.8.1. docmd's own code needed no change. The engine's 3.x releases
  type-check stylesheet values more strictly, so a custom stylesheet passed with `--stylesheet`
  that relied on a loose conversion can now stop with a type error; the built-in stylesheet does
  not. See the engine's release notes for the full list.

- **The corpus audit measures every extension the converter accepts** -- `.docx`, `.docm`,
  `.dotx` and `.dotm`, and case no longer decides. It globbed `*.docx`, which on Linux matches
  case-sensitively, so a `.DOCX` or a `.dotx` in an audited folder was quietly left out of the
  figure rather than counted. Word's own `~$` lock files are skipped, since they are ownership
  metadata and arrive as fake failures.

  A file that is not an OPC package at all -- a Word 97-2003 binary someone renamed -- is now
  reported as its own category instead of failing the audit's one hard assertion. That is the
  line the CLI already draws: input error exits 2, a fault exits 1. Every other exception type
  still fails the run.

### Documentation

- **The published coverage figures are re-measured on 0.3.0**: 45 of 49 documents lose not one
  word, and 21 words of 245,034 are lost, against corpus `394b2cb31e7459a1`, measured
  2026-10-15. `README.md` and `docs/limitations.md` carried the 0.2.0 figure.

  The corpus those older figures were measured against **could not be re-measured**. A corpus id
  is a hash of its documents' content, so it recognises a corpus and cannot reconstruct one, and
  the `_source.tsv` that mapped `dca5084324a9022c` was not kept. This is therefore a different
  corpus, and the two figures are not comparable -- 0.3.0 also changed what the converter does.
  Both documents now say so, and say to keep the manifest beside the figure.

- **Two limitations that still said "Status: open" are marked fixed**, with the commit and the
  verification that closed them: the tab-indented code block ([#38]) and the non-numeric
  `w:ilvl` ([#37]), both shipped in 0.3.0.

[#37]: https://github.com/phoenixmldb/docmd/issues/37
[#38]: https://github.com/phoenixmldb/docmd/issues/38

## [0.3.0] — 2026-10-15

A minor bump because **conversion output changes**: a paragraph indented with tabs is no longer
turned into a code block, and an interrupted numbered list keeps its numbering.

It also **answers a high-severity advisory against the engine 0.2.5 shipped**
(`GHSA-5697-c8qg-472f`, patched in `PhoenixmlDb.Xslt` 2.8.0), and it bounds a stylesheet passed
with `--stylesheet`: every transform now runs under a regular-expression time limit and a
resource policy. A stylesheet that read files outside its own directory is refused where it was
allowed before, which is the one way this release can break a working command.

### Added

- **`--regex-timeout <seconds>`** -- how long any one regular expression in a stylesheet may run.
  Ten seconds by default; `none`, or `0`, removes the limit. It is a flag rather than a constant
  because a legitimate match on a large document can take real time, and the only alternative to
  a movable limit is no limit.

### Fixed

- **A stylesheet passed with `--stylesheet` can no longer run without end, and can no longer read
  the rest of the disk** ([#48](https://github.com/phoenixmldb/docmd/issues/48)).

  Cancellation was never the lever here. A transform whose whole running time sits inside one
  `matches()` call never returns to a template, so nothing checks the token: a catastrophically
  backtracking pattern ran for 90,886 ms after cancellation was requested at 1,000 ms, on 2.5.1
  and 2.7.0 alike. docmd now sets `XsltTransformer.RegexMatchTimeout` on every transform, which
  bounded that same pattern at 2,013 ms with a diagnostic naming the file, line and column of the
  expression that ran long.

  It also sets a `ResourcePolicy`, which the engine leaves unset by default. Reads --
  `document()`, `unparsed-text()`, collections -- are confined to the stylesheet's own directory,
  which is the lookup table shipped beside it and nothing else on disk. `xsl:import` and
  `xsl:include` may resolve anywhere on the local file system, because a house stylesheet
  commonly sits beside a shared module directory rather than above one; an imported module is
  still held to the same read rule, so importing broadly does not widen what anything may read.
  Neither may use the network. No writes, no DTD processing. `xsl:evaluate` still works -- it only
  computes, and what it computes is judged by these same rules. The built-in stylesheet is given a
  policy that admits nothing, which is exactly its needs: it has no imports, reads no documents
  and evaluates no regular expressions.

  A blown limit or a refused read exits **2**, the usage code, rather than 1 -- a stylesheet the
  caller passed is input, and a CI script has to be able to tell that from an internal fault.
  Eleven cases pin this, the backtracking pattern from the report among them.

- **A non-numeric `w:ilvl` no longer aborts the conversion**
  ([#37](https://github.com/phoenixmldb/docmd/issues/37)). Every integer cast that reads a
  document value is guarded: `docmd:ilvl`, the `is-ordered` level predicate and `w:gridSpan`
  each fall back instead of raising a dynamic error. One malformed document could previously
  exit 1 and write nothing, which in a batch lost the document rather than degrading it.

- **Four or more leading tabs no longer turn a paragraph into a code block**
  ([#38](https://github.com/phoenixmldb/docmd/issues/38)). This was text loss, not a cosmetic
  slip: on one corpus document the coverage oracle's lost-word count fell from 17 to 4. The
  serialiser now trims the leading whitespace of a block's first physical line when it reaches
  4 columns, which is CommonMark's indented-code threshold, and leaves 1 to 3 alone.

- **An interrupted ordered list continues its numbering**
  ([#39](https://github.com/phoenixmldb/docmd/issues/39)). A numbered procedure broken by a note
  paragraph restarted at `1.`. `build-list` now counts the preceding items of the same `w:numId`
  at level 0 and emits `md:list/@start`, which the vocabulary already defined and the serialiser
  already read.

### Changed

- **`PhoenixmlDb.Xslt` 2.7.0 -> 2.9.0** (bringing `PhoenixmlDb.XQuery` 2.9.0 and
  `PhoenixmlDb.Core` 2.2.0 -> 2.5.0).

  **Taken for an advisory that names the version docmd shipped.** `GHSA-5697-c8qg-472f`
  (high) names every release up to and including 2.7.0 and is patched in 2.8.0. Two of its
  items are reachable through `--stylesheet`, which compiles and runs a stylesheet from the
  caller inside docmd's own process:

  - A **shadow attribute**, a `use-when` or a static variable is evaluated while the
    stylesheet compiles, by a second evaluator that read the real process environment. At run
    time `fn:environment-variable()` has always answered nothing. Measured on both versions
    with a shadow attribute that reads one variable: 2.7.0 wrote the value into the result,
    2.9.0 wrote an empty string. A licence key, or a token a build gave us, was readable this
    way, and **no resource policy was needed to reach it**.
  - Before compiling, the processor opened the file of each `xsl:import` and `xsl:include`
    directly, without the policy and without the host's resolver, even where a `use-when`
    excluded the instruction.

  `EnginePremiseTests` now pins the first of those: a stylesheet that asks for the
  environment three ways is answered nothing each time. The test fails on 2.7.0, so the pin
  cannot slide back under 2.8.0 without the suite saying so.

  **No behaviour change.** All 13 corpus documents convert byte-identically to 2.7.0 --
  `diff -r` over both output trees reports nothing, 52 files and 4,877,492 bytes each side.
  383 tests pass. Each arm was built in its own worktree, and the `PhoenixmlDb.Xslt` assembly
  it loaded was checked against the package of that version before any document was
  converted.

  **The processor is schema-aware by default from 2.9.0.** A `type` attribute and
  `validation="strict"` are accepted with no `xsl:import-schema`, and
  `system-property('xsl:is-schema-aware')` answers `yes`. The built-in stylesheet declares no
  validation and imports no schema, so nothing in the built-in path changes; a caller's
  stylesheet that relied on XTSE1660 to refuse one of those now compiles instead.
  `XsltTransformer.SchemaAware = false` asks for a basic processor again.

  **No performance claim.** Converting the corpus end to end took 373 s on 2.7.0 and 358 s
  on 2.9.0 -- one run each, not interleaved, which is inside the drift this machine shows
  between two runs of the same binary. Engine timings are secondary to conformance while the
  engines are still closing it, so this bump was not benchmarked further.

- **`PhoenixmlDb.Xslt` 2.5.1 -> 2.7.0** (bringing `PhoenixmlDb.XQuery` 2.7.0 and
  `PhoenixmlDb.Core` 2.0.0 -> 2.2.0).

  **No behaviour change.** All 13 corpus documents convert byte-identically to 2.5.1 --
  `diff -r` over both output trees reports nothing, 2,087,892 bytes each side. 383 tests pass.

  Taken to clear two published advisories, not for speed. `GHSA-h2xc-4m53-6j8r` names 2.5.1,
  the version 0.2.5 shipped, and is patched in 2.6.0; `GHSA-xxjq-rwpx-m5ww` names everything
  up to and including 2.6.0, and is patched here. 2.7.0 is the first release that answers both.

  **Neither advisory describes a hole docmd could reach, and moving does not close the one
  docmd does have.** Measured, not assumed: cancelling a conversion of the largest corpus
  document already works on 2.5.1 (requested at 500 ms, `OperationCanceledException` at
  1,624 ms), because the built-in stylesheet returns to a template often enough to be
  interrupted. What is *not* interruptible, on 2.5.1 and on 2.7.0 alike, is a stylesheet
  whose time sits inside one regular-expression call -- a shape `--stylesheet` can reach. A
  pattern that backtracks catastrophically ran for 90,886 ms after cancellation was requested
  at 1,000 ms, on both versions. The lever that stops it is `XsltTransformer.RegexMatchTimeout`,
  which bounded the same pattern at 2,013 ms with a diagnostic naming the expression; docmd
  sets no timeout. Tracked separately -- it is docmd's gap on every engine version, not
  something a pin bump fixes. **Fixed since**, under *Fixed* above: every transform now sets
  the limit, and a caller's stylesheet runs under a resource policy as well.

  **Performance: about 4% faster than the shipped 2.5.1, with no reliable difference against
  2.6.0.** Measured on the largest corpus document, 6,282 paragraphs, each engine built into
  its own worktree and asserting its own loaded assembly version before timing. The three
  versions run **interleaved**, three rounds, minimum of 3 per round, and the version effect
  is computed inside each round so that drift between rounds cancels:

  | Comparison | per-round | mean |
  |---|---|---|
  | 2.6.0 vs 2.5.1 | -2.56%, -8.19%, -6.64% | **-5.80%** |
  | 2.7.0 vs 2.5.1 | -0.71%, -6.36%, -5.05% | **-4.04%** |
  | 2.7.0 vs 2.6.0 | +1.90%, +2.00%, +1.70% | +1.87% |

  Both gains against 2.5.1 keep their sign in every round, so they are real. The last column
  does not survive a second interleaved run, which put the same comparison at
  -0.55%, +0.29% and -1.27% on this document and -0.95% on a 1,530-paragraph one. Pooled over
  six interleaved rounds the figure is -1.27% to +2.00%, mean +0.68%, **and the sign flips**.
  Any 2.7.0 cost against 2.6.0 is therefore under about 2%, and may be nothing.

  Interleaving is what makes this measurable. One binary, one document and one `min` statistic
  vary by **5.6% to 8.4%** across rounds minutes apart on this machine, so arms measured one
  after another cannot separate a version from the machine. An earlier run did exactly that and
  reported a 5.4% 2.7.0 regression against 2.6.0; that figure was drift and is withdrawn, as is
  the schema-typing explanation offered for it. Setting `SchemaProvider` to null before
  compiling changes neither the time (eight interleaved arms all inside a 1.3% band) nor the
  output (byte-identical in every arm).

## [0.2.5] — 2026-10-02

Dependencies, test platform and documentation. **No behaviour change**: all 13 corpus documents
convert byte-identically, confirmed across four full runs. The shipped dependency does move, so
this is not a no-op release.

### Changed

- **`PhoenixmlDb.Xslt` 2.4.1 → 2.5.1** (bringing `PhoenixmlDb.XQuery` 2.5.1; Core stays at
  2.0.0).

  Taken for a defect, not for speed. `phoenixmldb-xslt#199` — the recursion-depth ceiling that
  miscounted, introduced by 2.4.1's stack-exhaustion hotfix — **is fixed**: element construction
  no longer counts toward the recursion limit, and transformations now run on a large-stack
  thread so the limit is reachable at all (`#197`). 0.2.4's entry recorded that defect as open
  and argued around it, on the grounds that `w:ilvl` caps at 8 so docmd's nested-list rebuild
  never approaches the ceiling. The argument was sound and it was still an argument; this
  retires it.

  **Performance is neutral: 391,310 ms → 387,352 ms over the corpus, a 1.0% difference that is
  noise**, measured 2026-10-01 against corpus id `789586bf36247fb0`. An earlier pair of runs
  appeared to show 37% and that figure was wrong — the slower arm ran while the machine was
  loaded. Nothing in the 43 commits between the tags is performance work, which is what prompted
  re-measuring rather than publishing it.

  The release also carries a security fix, `GHSA-86rg-wxgp-9p5j`, enforcing `ResourcePolicy`
  across XSLT reads, fetches and `xsl:evaluate`. **docmd is not exposed** — it configures no
  policy, and its stylesheet calls none of the affected constructs (`document()`,
  `unparsed-text`, `xsl:evaluate`, `xsl:import`, `xsl:source-document`). It matters later:
  `--style-map` means running a stylesheet somebody else wrote, and sandboxing that needs a
  policy that is actually enforced, so when `--style-map` ships it will need 2.5.1 or newer.

  The remaining 40-odd changes are streaming, accumulator and `current-group()` conformance
  fixes. docmd's stylesheet neither streams nor groups, so they do not reach it — which is the
  best available explanation for output that did not move a byte.

- **xunit.v3 3.2.2 → 4.0.1, and the test platform with it.** xunit.v3 4.x runs on
  Microsoft.Testing.Platform and drops VSTest. Test infrastructure only: nothing under `src/`
  changed for this.

  The opt-in is `"test": { "runner": "Microsoft.Testing.Platform" }` in `global.json`. The
  property the error message points at, `TestingPlatformDotnetTestSupport`, is the pre-.NET-10
  bridge and cannot help: MTP 2.4.0 raises the error from inside that bridge's own target,
  guarded on the SDK major version alone.

  Three VSTest-only packages were removed rather than bumped, because under MTP they do nothing:
  `Microsoft.NET.Test.Sdk`, `xunit.runner.visualstudio` and `coverlet.collector`. Test projects
  gained `<OutputType>Exe</OutputType>`, which `Microsoft.NET.Test.Sdk` used to supply
  implicitly. `dotnet test docmd.slnx` and every existing `--filter` expression are unchanged —
  xunit.v3 4.x accepts VSTest filter syntax, so the rewrite this was expected to force did not
  happen.

  **A run that executes no tests now exits 8 rather than passing**, so a filter matching nothing
  fails CI instead of going green. Measured, not assumed.

- `actions/upload-artifact` 4 → 7 in the release workflow. That step runs only on a tagged
  release, so this release is the first time it executes.

### Fixed

- **Six regression tests for the inline transparent wrappers**, which had been fixed since
  `v0.1.0` and pinned by nothing through eight releases. `a3e3558` fixed both text boxes and
  inline `w:sdt` / `w:fldSimple` / `w:smartTag`, and shipped tests for the text-box half only;
  the single content-control test covers the *block-level* form, which was never the broken one.
  The tests were proven able to fail: reverting the select-list half of that commit fails five
  of the six, and the sixth guards an exclusion that does not depend on it.

- `src/Docmd.Cli/packages.lock.json` recorded `Ooxml.Md.Core` at `0.2.3` after the 0.2.4
  release. Regenerating the lock files corrected it. Worth knowing that `--locked-mode` does not
  catch this — verified by restoring the stale value deliberately, which exits 0. It validates
  package versions, not the project-reference versions in the same file, so that field goes
  stale on every release and nothing complains.

### Documentation

- **Two limitations in [`docs/limitations.md`](docs/limitations.md) said `Status: open` for
  defects fixed on 2026-09-08.** That file is docmd's public accounting of what it cannot do, so
  it was telling readers docmd drops text inside content controls, fields and smart tags, and
  text inside text boxes. Both convert; verified end to end rather than inferred from a commit
  log. Both entries now carry the fixing commit and name the tests that pin them.

- The wrapper entry also dropped a prediction that was wrong: it said the policy for which
  fields carry content needed corpus frequency data before it could be chosen. It did not —
  `docmd:text-nodes` walks the descendant axis, so `TextCoverageReport` already counted that
  text as words a reader can see, which means a transform unable to reach it reported itself as
  lossy. The oracle had already decided.

- `--report` is off the not-yet-supported list; it shipped in 0.2.3. `--style-map` carries a
  note that it should set an `XsltTransformer.ResourcePolicy` when it ships.

- **Three defects that are still real are now filed with reproducing fixtures** rather than left
  in prose: [#37](https://github.com/phoenixmldb/docmd/issues/37) (a non-numeric `w:ilvl` aborts
  the conversion — exit 1, no output file),
  [#38](https://github.com/phoenixmldb/docmd/issues/38) (four or more leading tabs silently
  become a CommonMark indented code block) and
  [#39](https://github.com/phoenixmldb/docmd/issues/39) (an interrupted ordered list restarts at
  `1.`). #38 and #39 both exit 0 and report no loss, which is what makes them worth filing:
  every word survives and only its meaning changes, so the text-coverage oracle cannot see them.

## [0.2.4] — 2026-09-29

Dependencies. **No behaviour change**: output is byte-identical across the 13-document corpus.

### Changed

- **`PhoenixmlDb.Xslt` 2.0.0 → 2.4.1** (bringing `PhoenixmlDb.XQuery` 2.4.1; Core stays at
  2.0.0). Taken for a measured gain rather than for currency: the same document converts **20%
  faster**, 26,609 ms to 21,264 ms, with the pin as the only variable.

  It skips 2.1.0 and 2.2.0 deliberately. Verifying a bump costs the same whether it crosses one
  release or four — build, tests, perf gate, byte-compare — and what grows with distance is
  attribution, not effort.

  2.4.1 is a hotfix for a native stack exhaustion, and the fix introduced a recursion-depth
  ceiling that `phoenixmldb-xslt#199` says miscounts. docmd's nested-list rebuild is exactly the
  shape that defect describes, so it was measured rather than reasoned about: synthetic
  documents at 9, 50 and 200 levels of list nesting behave identically on both engines, and at
  200 both stop at docmd's own serialiser guard rather than the engine's. `w:ilvl` caps at 8, so
  real documents are nowhere near it.

  `phoenixmldb-xslt#12` (a node passed to `SetParameter` is not usable as a node) is fixed in
  this engine. `--style-map` can drop its workaround, which is a behaviour-adjacent change and
  belongs in its own release.

  Chained predicates remain quadratic — 21.5 s at n=1500 — so the stylesheet's one-predicate
  contract is still load-bearing and still accurate.

## [0.2.3] — 2026-09-16

### Added

- **`--report`: a coverage digest you can paste into a public issue.** docmd measures every
  conversion, which makes it the only instrument we have for documents we are never allowed to
  see — and none of that could reach us, because the stderr warning quotes the document. Anyone
  willing to help had to hand-redact it or stay quiet.

  `--report` prints counts, cause element names and versions, aggregated, with documents
  identified by ordinal. No filename, no path, no document property, no word of your text.

  Redaction by construction rather than by filtering: the renderer takes a type with no field
  capable of holding text, so it is never given the words to drop. Two tests check it.

### Changed

- **A loss inside an unrecognised wrapper is now reported as `foreign` rather than going
  unattributed.** Cause names were filtered to WordprocessingML — safe, but silent about exactly
  the construct the coverage check exists to surface. Names from any published schema now print
  as themselves; anything else prints as `foreign`, because a custom XML part's element names are
  written by whoever authored the template and are themselves customer content.

### Fixed

- **A paragraph containing a text box no longer drops non-breaking hyphens and symbols.**
  `docmd:own-text`, the text-box exclusion path, was a fifth independent reader of what counts as
  text and still carried the original list — so 0.2.2 dropped these characters in any paragraph
  with a text box, having just been released to fix that class of bug elsewhere.

  Five such readers are now two shared accessors, held together by a mutation-tested agreement
  check. The consolidation is also **11% faster** than before: the old code evaluated its element
  union twice per run, once to decide whether to emit anything and once to walk it.

## [0.2.2] — 2026-09-15

Packaging and dependencies. **No behaviour change**: conversion output is byte-identical to
0.2.1, verified across 52 documents.

### Added

- **A package icon**, embedded via `PackageIcon` rather than the deprecated `PackageIconUrl`,
  which renders as a broken image once whatever it points at moves.

### Changed

- **The package's project website is the documentation**, not the repository. nuget.org renders
  `PackageProjectUrl` as "Project website" and `RepositoryUrl` as "Source repository", and both
  were the same GitHub URL — so the gallery offered one destination twice and no route to the
  docs at all. Project website is now `phoenixml.dev/tools/docmd`; the repository link is
  unchanged.
- **`PhoenixmlDb.Xslt` 1.8.0 → 2.0.0** (bringing Core and XQuery 2.0.0).

  A major version that fixes none of the defects docmd has open against the engine — its
  breaking change is extension functions moving from `ft:`/`dbxml:` to `phx:`, which docmd does
  not use, since its `docmd:` functions are declared in its own stylesheet. Taken for currency
  rather than benefit, and verified by holding the code still and moving only the pin: 355 tests
  pass, the performance gate passes, and 52 of 52 documents convert byte-identically to 1.8.0.

  It was kept out of 0.2.1 deliberately. That was a correctness release, and mixing a dependency
  move into a behaviour change leaves a later bisect unable to tell which caused what. Here both
  changes are behaviour-neutral, so there is nothing to confuse them with.

## [0.2.1] — 2026-09-15

A correctness fix to the feature 0.2.0 was released for. 0.2.0 taught ordinary text to read
`w:noBreakHyphen` and `w:sym`; table cells have their own text extraction and were missed.

### Fixed

- **A table cell no longer drops non-breaking hyphens and symbols.** 0.2.0 fixed this for
  ordinary text but missed table cells, which have their own text extraction — a cell has to
  reach the serialiser as a single `md:text`, so it cannot use the inline emitters. Inside a
  zoning table `Single-family` still converted as `Singlefamily`.

  Found by the coverage check within an hour of releasing 0.2.0: the oracle counts both elements
  and the table path did not emit them, so the mismatch was reported rather than silent. Under
  0.1.2's oracle it would have gone unnoticed exactly as the original hyphen bug did.

- **One more symbol resolved: the left single quotation mark.** It was unresolved, so the
  coverage check reported the word holding it and printed the surroundings, and the surroundings
  said what it was — `The suffixes [003E]boulevard'`, the pair of a mapping already in the table.
  A character nobody has identified naming itself the first time it costs someone a word is what
  the reporting is for.

  With both fixes, a 76,154-word municipal code dense with tables, symbols and non-breaking
  hyphens converts with **nothing lost**. The same document reported clean this morning while
  silently dropping thousands of characters.

## [0.2.0] — 2026-09-15

A minor bump because **conversion output changes**: characters that were silently dropped now
appear. Nothing was removed, and no option changed.

### Fixed

- **A non-breaking hyphen is no longer dropped, so section numbers are right.**
  `<w:noBreakHyphen/>` carries the hyphen in citations like `Sec. 15-8.3`; docmd read only
  `w:t` and produced `Sec. 158.3` — a citation that is wrong and looks right. 9,371 occurrences
  in one corpus of municipal codes. **This changes conversion output** for any document
  containing one.

### Changed

- **The coverage check now counts `w:noBreakHyphen` and `w:sym`**, and will report losses it
  previously could not see. The oracle had read exactly the three elements the stylesheet read,
  so the two agreed about everything neither could see and the dropped hyphen was undetectable
  by comparing them. The rule now recorded in the code: the oracle must stay strictly more
  inclusive than the transform.

  **`w:sym` is now resolved too.** `SymbolResolver` maps the font's own encoding to a character
  and stamps it on the composite, so the stylesheet and the coverage check read one answer
  instead of each deciding for itself — the independence between those two is exactly what hid
  the hyphen. Covers Adobe's published `Symbol` encoding, and the `WP TypographicSymbols` set a
  WordPerfect-to-Word conversion emits, which turns out to carry section signs, curly quotes,
  dashes and fractions. A font or code point not in the table is still dropped and reported
  rather than guessed at.

  Consequence: **published coverage figures are a lower bound until re-measured.** A document
  containing `w:sym` will report words it did not report before. The conversion did not get
  worse; the reporting got louder.

- **A crash converting tables whose cells span columns.** `PhoenixmlDb.Xslt` 1.6.15 threw an
  unhandled `InvalidCastException` when an `xsl:for-each` ranged over a value cast from an
  attribute — `2 to xs:integer((@gs, 1)[1])`, which is how docmd pads a row from `w:gridSpan`.
  It killed the whole transform rather than degrading, so an affected document did not convert
  at all. Fixed in the engine at 1.8.0; the pin moves with it.

### Changed

- `PhoenixmlDb.Xslt` 1.6.15 → 1.8.0 (which brings `PhoenixmlDb.XQuery` 1.8.0). Verified against
  the version it replaces: 350 tests pass, the performance gate passes, engine timings are
  indistinguishable at every document size once warm-up is controlled, and a real document
  converts byte-identically to what 0.1.2 produces.

### Measurement

Coverage figures are now quoted against a **corpus id** — a content hash of the documents they
were measured on — so a later run can prove it measured the same documents. The previous record
was a list of filenames, and when the oracle changed this week, 20 of its 21 names no longer
resolved to a file. `scripts/verify-corpus.sh` produces the id, verifies a corpus is intact, and
rebuilds one by content when documents have moved or been renamed.

Measured on docmd 0.2.0 against corpus `dca5084324a9022c`: 50 of 50 convert, 27 lose not one
word, 134 words lost of ~51,800. **Not comparable to 0.1.0's figures** — both the documents and
the measurement changed.

## [0.1.2] — 2026-09-11

Packaging only. No behaviour change.

### Added

- A readme in the package. `dotnet pack` had been warning `Readme missing` since the first
  release, so the nuget.org gallery page carried nothing but the one-line description — the
  first thing a .NET developer sees, and it said almost nothing. It is a package-specific
  `PACKAGE.md` rather than the repository's README, because nuget.org renders no relative link
  and every link into `docs/` would have been dead on that page.
- Package metadata that was absent: licence expression, project URL, repository URL, and tags.

## [0.1.1] — 2026-09-11

Documentation only. No behaviour change: the conversion, the CLI surface and the output are
byte-for-byte those of 0.1.0.

### Fixed

- Two coverage figures in the shipped XML documentation contradicted every published number.
  `TextCoverageReport` described "38 documents losing nothing and about 3% of all text" — the
  measurement taken before widening the whitelist, which understated the tool by roughly 300x
  against the actual 43 of 49 and twelve words. It reached the generated API documentation, so
  correcting it is the reason this release exists.

### Changed

- The same remark no longer claims one document is "pathological" for keeping 92% of its
  content in text boxes. docmd reads text boxes correctly; that was one of the constructs the
  coverage measurement led us to fix.
- It now states that CI does not reproduce the coverage figures, because the corpus is not in
  this repository — a dated measurement, not a gate.

## [0.1.0] — 2026-09-10

First release. Converts `.docx`, `.docm`, `.dotx` and `.dotm` to Markdown.

### Added

- **Semantic recovery, not text extraction.** Headings are resolved through explicit outline
  level, style outline level, inherited (`w:basedOn`) level, style name, and finally direct
  formatting — recorded per paragraph so the decision is auditable rather than magic. Lists are
  rebuilt from `numId`/`ilvl`, including nesting, since Word stores no nesting of its own.
- **Text coverage reporting.** Every conversion is measured: docmd compares the words a reader
  can see in the document against the words a Markdown parser recovers from the output, and says
  what did not survive and which construct explains it. Silent when nothing was lost.
- **`--style-map`** — map house styles to Markdown constructs in YAML, matching either a
  `w:styleId` or the style name Word shows. Reports entries that matched nothing and styles worth
  mapping, because a map fails silently by nature.
- **`--stylesheet` and `--print-stylesheet`** — print the stylesheet that actually ran, edit it,
  pass it back. The transform is the semantic recovery layer and is meant to be replaced.
- **`IAssetSink`** — supply your own destination for images and control the URI the Markdown
  references. Defaults to writing beside the output.
- **Deterministic output.** Same input, version and options produce byte-identical Markdown: LF
  endings, culture-invariant formatting, no timestamps, UTF-8 without a BOM. Verified under
  `de-DE` and `tr-TR`.
- **YAML frontmatter** carrying document properties and a SHA-256 of the source.
- Images extracted to `img/`, with `--asset-base-url` to emit remote URLs while writing locally.

### Known limitations

Measured on a 49-document corpus of real business documents spanning 2008 to 2024: **43 lose not
one word**, and total loss is 12 words, under 0.01% of the text. The residue and its causes are
in [`docs/limitations.md`](docs/limitations.md).

Not yet implemented, and each fails with a clear message rather than doing nothing quietly:
`-r`/`--recursive`, `docmd audit`, `--review`, `--strict`, `--report`, `--revisions`,
`docmd register`, `docmd license`.

Conversion cost rises faster than document size above roughly 4,000 paragraphs. A 1,000-paragraph
document converts in about 19 seconds; 11,000 takes about five minutes. Memory is not the
constraint and it degrades rather than failing.

### Engine defects found and reported

Building this on our own XSLT engine surfaced three defects in it, written up with reproductions
in [`docs/engine-defects/`](docs/engine-defects/). The largest made a match pattern with two
chained predicates quadratic, which cost 124 seconds on a document that now converts in 19.
