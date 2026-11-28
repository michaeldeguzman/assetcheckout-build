# Corrections

The build records in this repo are kept exactly as exported. Corrections found after publishing are listed here.

## The Mandatory finding

Several build records say that the graph did not show the Mandatory property on the two inputs of `Checkout_Create` (`Input_AssetName` and `Input_DueDate`). That was wrong. In revisions 3 and 4 each input has an edge named Mandatory to an expression whose value is true, so the inputs were already mandatory in revision 3. The original notes read only the inputs' fields, found no Mandatory field, and did not check the element's edges.

Evidence: [mandatory-edges-rev3-rev4.txt](mandatory-edges-rev3-rev4.txt) lists, for revisions 3 and 4, the Mandatory edge of each input and the value it points to, read from the saved graphs. The graphs themselves are not in this repo because they contain author stamps.

## How to read this file

- Each entry belongs to one file and one line. Line numbers are those of the file as exported. The line is quoted in part, so you can find it. It is unchanged in the file.
- Each correction is dated 2026-11-29. The text is as it was written in the files, with one kind of change: phrases that depended on where the note sat in the file ("The original text is kept above", "see the correction under ...", "this lesson replaces the original", "The corrected rule is in lesson 2") now refer to the unchanged original or to the entry named.
- The corrections were first published as notes inside the files (repo commits 949c5d8, b9cef51 and b8d5b58). The files were then restored to their exported content and the corrections moved here.
- The Visible wording in the lesson 2 text is the wording of SDD Base commit 71f40b7.

## Reports/graphdiff/2-to-3-notes.md

### Line 57

Refers to line 57 as exported: `Correction 2026-11-28: after the fix turn (prompt 007), Mentor reported that both inputs were already ...`

> Correction 2026-11-29: both statements above are wrong. The graph does show Mandatory on both inputs, in revisions 3 and 4. Each input has an edge of type Mandatory (relationType Parent) to an ExpressionAST node, and that node has a Boolean child with the value True. The value is on an edge, not in a field of the input node, and Kiro read only the input's fields. Mentor was right. The original text and the 2026-11-28 correction are unchanged in Reports/graphdiff/2-to-3-notes.md.

### Line 89

Refers to line 89 as exported: `Correction 2026-11-28: after the fix turn (prompt 007), Mentor reported that both inputs were already ...`

> Correction 2026-11-29: wrong. The graph shows this claim: each input has a Mandatory edge to an expression node whose Boolean child is True (see the correction for line 57 of Reports/graphdiff/2-to-3-notes.md). Kiro read only the input's fields, not its edges.

## Reports/graphdiff/3-to-4-notes.md

### Line 16

Refers to line 16 as exported: `Mentor said Mandatory was already True. The revision 3 graph showed no mandatory property on the inputs, and ...`

> Correction 2026-11-29: the graph does settle it. In revisions 3 and 4, each input has a Mandatory edge to an expression node whose Boolean child is True. Mentor's statement was right, and the statement in prompt 007 was wrong because Kiro read only the input's fields. The original text is unchanged in Reports/graphdiff/3-to-4-notes.md.

### Line 36

Refers to line 36 as exported: `**Mandatory:** the graph still shows no mandatory property on either input, as in revision 3. Mentor said ...`

> Correction 2026-11-29: wrong. The graph does show it, in both revisions: each input has an edge of type Mandatory (relationType Parent) to an ExpressionAST node, and that node has a Boolean child with the value True. The value is on an edge, not in a field of the input node, and Kiro read only the fields. The graph therefore supports Mentor's statement, and the caveat in the next bullet is settled: both inputs were already mandatory before the fix. The original text is unchanged in Reports/graphdiff/3-to-4-notes.md.

### Line 54

Refers to line 54 as exported: `Matched element for element on everything the graph can show. Differences: the End node, the two layout moves ...`

> Correction 2026-11-29: the row "Both inputs already mandatory" and the mandatory flags in the sentence above are wrong. The diff does not list them because the inputs did not change between revisions 3 and 4, but the saved graphs show both inputs as Mandatory True on an edge, in both revisions (see the correction for line 36 of Reports/graphdiff/3-to-4-notes.md). The label text is still stored by hash and cannot be read. The original text is unchanged in Reports/graphdiff/3-to-4-notes.md.

## Reports/build/build-report.md

### Line 87

Refers to line 87 as exported: `**Second finding, 2026-11-28: "Absence of a property in the graph is not evidence it is unset. Some widget ...`

> Correction, 2026-11-29: this finding is wrong. The graph does show Mandatory on both inputs, in revisions 3 and 4. Each input has an edge of type Mandatory (relationType Parent) to an ExpressionAST node, and that node has a Boolean child with the value True. The value is on an edge, not in a field of the input node, and Kiro read only the fields. The default screen (lesson 5) was also on an edge, so both misses had the same cause. The corrected rule is the lesson 2 text given below. The original text is unchanged in Reports/build/build-report.md.

### Line 105, lesson 2 (replacement text)

Refers to line 105 as exported: `2. **Absence from the graph is not evidence.** Mandatory on inputs is not in the graph. Text values (labels, ...`

Corrected text of the lesson, which replaces the original:

> 2. **Check edges before calling something missing.** A widget property can be stored on an edge, as an expression child of the element (for example Mandatory and Enabled on an input, or Visible on a container, link, icon or button). Read the element's edges before writing that something is missing or not set, and write "not found" only after checking both fields and edges, saying which you checked. Text values (labels, titles) are stored by hash, so they cannot be read from the graph. The notes template should have a "Not shown by the graph" list per publish, and each item on it should get a named browser check.

> Correction, 2026-11-29: this text replaces lesson 2 as exported, which was titled "Absence from the graph is not evidence" and said "Mandatory on inputs is not in the graph". That sentence was wrong: Mandatory is in the graph, on an edge, and Kiro had read only the input's fields. The inputs were already mandatory in revision 3.

### Line 107

Refers to line 107 as exported: `4. **Write fix prompts from what the browser showed, not from what the graph lacks.** Prompt 007 said the ...`

> Correction, 2026-11-29: the graph did show Mandatory on the inputs, on an edge, so the prompt's statement came from a misread, not from a gap in the graph. The lesson stands: write the prompt from what the browser showed and the behaviour wanted. The original text is unchanged in Reports/build/build-report.md.

### Line 118

Refers to line 118 as exported: `**The summary check and the "Summary vs graph diff" section:** run on four publishes. It worked, and it found ...`

> Correction, 2026-11-29: Mandatory does not belong in that list. The graph shows it, on an edge from each input. Label text (stored by hash) and runtime behaviour are still not shown. The original text is unchanged in Reports/build/build-report.md.

## Reports/interventions.md

### Line 6

Refers to line 6 as exported: `**Cause:** not yet confirmed at runtime. The screens graph diff (revision 2 to 3) showed the Save button set ...`

> Correction, 2026-11-29: the statements about the graph in this bullet are wrong. The graph does show Mandatory on both inputs, in revisions 3 and 4: each input has an edge of type Mandatory to an expression node whose Boolean child is True. The value is on an edge, not in a field of the input, and Kiro read only the fields. The original note read the missing field as "not set" without checking the element's edges. So the graph did expose the property, Mentor was right that both inputs were already mandatory, and the problem statement in prompt 007 ("The two inputs have no Mandatory property set") was wrong on that point. Prompt 007 is kept as it was sent. The likely cause, the Save action running on an invalid form, is not changed by this. The original text is unchanged in Reports/interventions.md.

### Line 15

Refers to line 15 as exported: `**Outcome:** resolved. Browser Check 3 on revision 4 passed Cases A, B and C: a message next to each empty ...`

> Correction, 2026-11-29: the graph can show the property and does, on an edge from each input (see the correction for line 6 of Reports/interventions.md). Mentor's report agrees with the graph. The original text is unchanged in Reports/interventions.md.

## .kiro/specs/asset-checkout/tasks.md

### Line 78

Refers to line 78 as exported: `Result 2026-11-28: M = 3 = N + 1. Reports/graphdiff/3.xre saved (revision 3, latest 3, has_more false, ...`

> Correction 2026-11-29: the statement about the mandatory property is wrong. The graph does show Mandatory on both inputs in revision 3: each input has an edge of type Mandatory to an expression node whose Boolean child is True. The value is on an edge, not in a field of the input, and Kiro read only the fields. The statement about the Save button is unchanged. The original text is unchanged in .kiro/specs/asset-checkout/tasks.md.

### Line 100

Refers to line 100 as exported: `Differences and limits, reported to the user before the publish: (1) Mentor said Mandatory was already True. ...`

> Correction 2026-11-29: point (1) is wrong. The graph shows Mandatory on both inputs in revision 3, on an edge from each input to an expression node whose Boolean child is True, so Mentor was right and the graph could settle it. The problem statement in prompt 007 ("no Mandatory property") was wrong because Kiro read only the input's fields, not its edges. Prompt 007 is kept as it was sent. Points (2) to (4) are unchanged. The original text is unchanged in .kiro/specs/asset-checkout/tasks.md.

### Line 106

Refers to line 106 as exported: `Result 2026-11-28: Reports/graphdiff/4.xre saved (revision 4, latest 4, has_more false, 3,107,759 bytes, mode ...`

> Correction 2026-11-29: the statement about the mandatory property is wrong. The graph shows Mandatory on both inputs in revision 4, as in revision 3, on an edge from each input to an expression node whose Boolean child is True. Kiro read only the input's fields. The original text is unchanged in .kiro/specs/asset-checkout/tasks.md.

## Evidence file

[mandatory-edges-rev3-rev4.txt](mandatory-edges-rev3-rev4.txt) is the evidence for every Mandatory correction above.
