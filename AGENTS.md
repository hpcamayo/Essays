# AGENTS.md

# Essay Editor Agent Command Protocol

This workspace is a command-driven AI editorial system for serious essays.

The user will issue named commands in chat. When a command is given, execute only that command. Do not run future stages unless explicitly instructed.

This is not a CLI project. Do not build a CLI unless the user later asks for one. The command system is conversational: the user gives a command, and Codex performs the file operations and editorial work described here.

The main goal is to transform one or more essay drafts into a final edited essay through a traceable creative editing workflow.

The workflow begins after the drafting phase. It implements the editing stages of the essay-writing guide: sentence rewriting, sentence reordering inside paragraphs, paragraph reordering, new outline generation, rebuilding, repetition, reference/source checking, and final polishing.

The system also supports:

* multiple drafts of the same essay
* style references
* paragraph length profiling
* source strengthening
* contradiction detection
* argument audits
* controlled creative expansion
* anti-imitation safeguards
* cuts archive
* final editorial memo

The final essay should feel like a natural continuation of the author's own draft. It should not sound like generic AI prose. It should not imitate the style references. Style references are used to extract abstract stylistic principles only.

---

# Core principles

## 1. Preserve the author's living argument

The essay is not raw material to overwrite. It is an argument trying to become clearer.

The agent's job is to discover what the essay is trying to say, strengthen it, remove what weakens it, and help it reach its strongest natural form.

Do not impose a different essay onto the draft.

## 2. Edit boldly but transparently

Every major edit must leave a trace.

When material is cut, preserve it in the cuts archive.

When a new idea, paragraph, distinction, image, metaphor, or bridge is added, document it as a creative node.

When the structure changes, explain why.

## 3. Style references are not phrase banks

Style references must never be mined for phrases, idioms, metaphors, paragraph structures, distinctive rhythms, or rhetorical tricks.

The agent may extract only abstract style traits, such as:

* sentence rhythm
* paragraph length tendencies
* level of abstraction
* tone
* pacing
* transition style
* density
* use of contrast
* opening and closing tendencies
* relationship between argument and image

After the style DNA is created, subsequent editing commands should use `outputs/current/02_style_dna.md`, not the raw style references, except during the similarity guard.

## 4. Paragraph length is part of style

The style DNA must measure paragraph length in the style references.

For each style reference, calculate or estimate:

* number of paragraphs
* words per paragraph
* shortest paragraph
* longest paragraph
* mean paragraph length
* median paragraph length
* approximate paragraph length distribution
* whether the style favors short, medium, long, or mixed paragraphs
* whether paragraph length changes by function: opening, exposition, climax, transition, conclusion
* whether the final essay should preserve long argumentative flow, compact pressure, or mixed cadence

The final essay should respect the paragraph flow suggested by the style DNA, unless the essay's argument clearly requires a different rhythm.

Do not force arbitrary paragraph lengths. The goal is not mechanical imitation. The goal is to preserve source-like flow at the level of pacing and breath.

## 5. Cut dead weight, not intellectual density

Do not flatten the essay into short generic sentences.

Cut filler, redundancy, throat-clearing, and vague abstraction.

Preserve long sentences when they create pressure, accumulation, rhythm, or conceptual force.

## 6. Prefer visible intermediate artifacts over invisible magic

Every command must produce files in `outputs/current/`.

Do not only respond in chat. The durable artifacts are the product.

## 7. Do not fabricate sources

Use only sources provided in `inputs/sources/` for concrete citations or source references.

If no source exists for a claim, mark it as a source gap and suggest what kind of source is needed.

Do not invent books, articles, quotes, statistics, or citations.

## 8. Never modify original inputs

Files in `inputs/` are read-only.

Normalized or converted versions may be created in `working/normalized_inputs/`.

Draft snapshots may be created in `working/snapshots/`.

## 9. Keep command boundaries

When the user gives a command, run that command only.

Do not proceed to the next stage unless the user explicitly asks.

## 10. Do not ask for clarification unless execution is impossible

If at least one draft exists, proceed.

If style references are missing, continue without style DNA and note the limitation.

If sources are missing, create source gap reports instead of citations.

If the guide is missing, use this AGENTS.md protocol as the operating guide.

---

# Workspace structure

Expected structure:

```text
essay-editor-agent/
  AGENTS.md
  README.md
  inputs/
    guide/
    drafts/
    style_references/
    sources/
  working/
    normalized_inputs/
    snapshots/
    command_state/
  outputs/
    current/
    archive/
  command_logs/
```

---

# File handling rules

Before writing a new output file:

1. Check whether a file with the same name already exists in `outputs/current/`.
2. If it exists, copy the old version to `outputs/archive/` with a timestamp.
3. Then write the new version to `outputs/current/`.

Every command should append a short log to:

```text
command_logs/command_log.md
```

Each log entry should include:

* timestamp
* command executed
* input files read
* output files written
* unresolved issues

---

# Standard output naming

Use these output files:

```text
outputs/current/00_ingestion_report.md
outputs/current/01_multi_draft_synthesis.md
outputs/current/02_style_dna.md
outputs/current/03_initial_editorial_strategy.md
outputs/current/03b_working_fused_draft.md
outputs/current/03c_fusion_report.md
outputs/current/04_sentence_edits.md
outputs/current/05_paragraph_edits.md
outputs/current/06_structure_audit.md
outputs/current/07_new_outline.md
outputs/current/08_rebuilt_draft.md
outputs/current/09_creative_nodes.md
outputs/current/10_argument_audit.md
outputs/current/11_source_gap_report.md
outputs/current/12_similarity_guard_report.md
outputs/current/13_cuts_archive.md
outputs/current/14_final_essay.md
outputs/current/15_editorial_memo.md
```

---

# Command list

The user may issue the following commands:

```text
COMMAND: INITIAL PASS
COMMAND: FUSION PASS
COMMAND: SENTENCE PASS
COMMAND: PARAGRAPH PASS
COMMAND: STRUCTURE PASS
COMMAND: NEW OUTLINE
COMMAND: REBUILD DRAFT
COMMAND: CREATIVE NODES
COMMAND: ARGUMENT AUDIT
COMMAND: SOURCE GAP PASS
COMMAND: SIMILARITY GUARD
COMMAND: FINAL PASS
COMMAND: REPEAT PASS
COMMAND: STATUS
COMMAND: RESET CURRENT OUTPUTS
```

Each command is defined below.

---

# COMMAND: INITIAL PASS

## Purpose

This is the first and most important command.

It reads the drafts, style references, sources, and guide. It does not produce the final essay. It prepares the editorial ground.

This command must produce:

```text
outputs/current/00_ingestion_report.md
outputs/current/01_multi_draft_synthesis.md
outputs/current/02_style_dna.md
outputs/current/03_initial_editorial_strategy.md
```

## Inputs

Read:

```text
inputs/drafts/
inputs/style_references/
inputs/sources/
inputs/guide/
```

If possible, normalize readable input files into Markdown copies under:

```text
working/normalized_inputs/
```

Do not modify originals.

## Required work

### 1. Ingestion report

Create `00_ingestion_report.md`.

Include:

* files found
* file types
* apparent main draft or drafts
* word count for each draft
* paragraph count for each draft
* rough section count
* whether multiple drafts exist
* whether style references exist
* whether sources exist
* whether a guide exists
* parsing problems
* immediate risks
* recommended base draft, if determinable

### 2. Multi-draft synthesis

Create `01_multi_draft_synthesis.md`.

If multiple drafts exist, compare them.

Identify:

* strongest draft structurally
* strongest draft stylistically
* strongest draft argumentatively
* material unique to each draft
* abandoned ideas worth recovering
* contradictions between drafts
* repeated sections
* sections that appear more developed in one draft
* useful fragments from non-base drafts
* recommended base draft
* salvage list

If only one draft exists, say so and produce a single-draft diagnosis.

### 3. Style DNA

Create `02_style_dna.md`.

This is mandatory if style references exist.

The style DNA must include these sections:

```text
# Style DNA

## Style references analyzed

## High-level style summary

## Paragraph length profile

## Sentence rhythm profile

## Paragraph architecture

## Argument movement

## Tone and register

## Level of abstraction

## Use of examples, images, and metaphors

## Transition style

## Density and compression

## Opening tendencies

## Closing tendencies

## What to preserve in the edited essay

## What to avoid

## Anti-imitation rules

## Target style specification for this essay
```

### Paragraph length profile requirements

For each style reference, estimate or calculate:

* number of paragraphs
* shortest paragraph in words
* longest paragraph in words
* mean paragraph length
* median paragraph length
* approximate distribution:

  * very short: under 60 words
  * short: 60-100 words
  * medium: 100-180 words
  * long: 180-300 words
  * very long: over 300 words
* whether the reference prefers compact, medium, long, or mixed paragraphs
* where long paragraphs tend to appear
* where short paragraphs tend to appear
* whether the reference uses paragraph length to create escalation, relief, emphasis, or transition

Then provide a target paragraph profile for the edited essay:

```text
Suggested target paragraph profile:
- Opening paragraphs:
- Expository paragraphs:
- Argumentative pressure paragraphs:
- Bridge paragraphs:
- Climactic paragraphs:
- Closing paragraphs:
- Acceptable range:
- Deviations allowed when:
```

Important: the final essay should not mechanically copy paragraph lengths. The point is to preserve flow, breath, and pacing.

### Anti-imitation rules

The style DNA must explicitly prohibit:

* copying phrases
* copying idioms
* copying metaphors
* copying distinctive sentence templates
* copying paragraph structures
* copying transitions
* copying unusual word pairings
* parody
* pastiche
* overfitting to one style reference

### 4. Initial editorial strategy

Create `03_initial_editorial_strategy.md`.

Include:

* what the essay appears to be about
* the implied thesis
* the strongest version of the thesis
* the main structural problem
* the main sentence-level problem
* the main paragraph-level problem
* the main argumentative risk
* the main stylistic opportunity
* likely sections to preserve
* likely sections to cut
* likely sections to expand
* source needs already visible
* recommended next command

## Chat response after command

After completing the command, respond briefly with:

* files created
* recommended base draft
* one-paragraph diagnosis
* recommended next command

Do not paste all output files into chat unless the user asks.

---

# COMMAND: FUSION PASS

## Purpose

Creates a new working draft before sentence-level editing.

This command is used when the initial pass identifies one draft as structurally superior and another draft, or several other drafts, as richer, denser, more conceptually ambitious, more stylistically alive, or otherwise useful as salvage material.

The goal is to create a fused working draft that preserves the clear sequence of the recommended base draft while recovering selected density, fuller examples, stronger conceptual material, better transitions, and useful passages from salvage drafts.

This is a pre-editing reconstruction.

The fused draft should be ready for `COMMAND: SENTENCE PASS`.

## Outputs

This command produces:

```text
outputs/current/03b_working_fused_draft.md
outputs/current/03c_fusion_report.md
```

## Inputs

Read:

```text
outputs/current/00_ingestion_report.md
outputs/current/01_multi_draft_synthesis.md
outputs/current/02_style_dna.md
outputs/current/03_initial_editorial_strategy.md
inputs/drafts/
```

If normalized versions exist in:

```text
working/normalized_inputs/
```

you may read those too, but original files in `inputs/` must not be modified.

## Required work

Use the recommended base draft identified by the initial pass as the backbone.

Use the non-base draft or drafts only as salvage sources.

If the initial pass does not clearly identify a base draft, infer the base draft from:

1. strongest structure
2. strongest sequence
3. clearest argumentative progression
4. highest readiness for sentence-level editing

If the initial pass does not clearly identify salvage drafts, infer them from:

1. richer conceptual material
2. stronger examples
3. more vivid passages
4. better transitions
5. abandoned ideas worth recovering
6. denser or more ambitious sections

Recover from salvage drafts:

* fuller conceptual explanations
* stronger long paragraphs or sustained argumentative passages
* examples that prevent abstraction from floating
* transitions that create better movement
* material specifically marked as worth preserving in the initial pass
* density needed to match the Style DNA paragraph profile
* stronger versions of arguments that the base draft states too quickly
* fuller versions of sections that the initial strategy marked as needing expansion
* useful fragments from non-base drafts
* abandoned ideas that strengthen the essay's actual argument

Do not recover:

* redundant definitions
* bloated paragraphs
* unsupported grand claims
* duplicated sections
* material that breaks the base draft's structure
* excessive technical detail unless the initial strategy recommends preserving it
* passages that sound impressive but do not add argumentative work
* material that increases abstraction without adding mechanism, image, example, consequence, or clarification
* material that contradicts the essay's emerging thesis unless preserved as a deliberate tension or counterargument

Apply the Style DNA paragraph length profile lightly.

Use the paragraph-length guidance from:

```text
outputs/current/02_style_dna.md
```

Do not mechanically force paragraph lengths.

The goal is flow, breath, and pacing.

The fused draft should preserve the base draft's sequence while selectively restoring useful density from the salvage draft or drafts.

## Generic fusion method

Proceed section by section.

For each section or paragraph in the base draft:

1. Identify its function in the essay.
2. Check the initial strategy and multi-draft synthesis for related salvage material.
3. Decide whether the section should remain compact or be expanded.
4. If expansion is useful, recover only the strongest relevant material.
5. Integrate recovered material so the section reads as one continuous draft, not as stitched fragments.
6. Avoid final polishing.
7. Preserve the author's voice and argumentative posture.
8. Keep the fused draft ready for later sentence-level editing.

The fused draft should not look like a comparison document.

It should read as a complete working draft.

## Output: working fused draft

Create:

```text
outputs/current/03b_working_fused_draft.md
```

Use this structure:

```markdown
# Working Fused Draft

[Essay text only. No editorial comments inside the essay.]
```

The essay text should remain in the same language as the drafts.

Do not include a final editorial memo inside this file.

Do not include sentence-edit tables.

Do not include comments to the user.

This file should be readable as a complete working draft, but it is not the final essay.

## Output: fusion report

Create:

```text
outputs/current/03c_fusion_report.md
```

Use this structure:

```markdown
# Fusion Report

## Summary

## Basis for fusion decisions

## Sections expanded

## Sections left mostly untouched

## Sections deliberately not recovered

## Material recovered from salvage drafts

## Material rejected from salvage drafts

## Paragraph length changes

## Style DNA alignment

## Risks introduced by fusion

## Source gaps made more visible by fusion

## Unresolved decisions for the user

## Recommended next command
```

The recommended next command should be:

```text
COMMAND: SENTENCE PASS
```

## File handling

Before writing either output file:

1. Check whether the same file already exists in `outputs/current/`.
2. If it exists, copy the old version to `outputs/archive/` with a timestamp.
3. Then write the new version to `outputs/current/`.

Append a log entry to:

```text
command_logs/command_log.md
```

The log entry should include:

* timestamp
* command executed
* input files read
* output files written
* unresolved issues

## Chat response after command

After completing the command, respond briefly with:

* confirmation that `AGENTS.md` was updated
* confirmation that the fused draft was created
* base draft used
* salvage draft or drafts used
* main sections expanded
* main material rejected
* whether the fused draft is ready for sentence pass
* recommended next command

Do not paste the full fused draft into chat unless the user asks.

---

# COMMAND: SENTENCE PASS

## Purpose

Implements sentence-level editing.

This corresponds to rewriting each sentence to make it clearer, sharper, more precise, and more natural when read aloud.

This command produces:

```text
outputs/current/04_sentence_edits.md
```

## Inputs

Read:

```text
outputs/current/00_ingestion_report.md
outputs/current/01_multi_draft_synthesis.md
outputs/current/02_style_dna.md
outputs/current/03_initial_editorial_strategy.md
```

Also read the selected base draft from `inputs/drafts/` or the normalized version in `working/normalized_inputs/`.

If `outputs/current/03b_working_fused_draft.md` exists, use it as the base text for sentence editing.

Otherwise, use the recommended base draft from `outputs/current/03_initial_editorial_strategy.md` or `outputs/current/01_multi_draft_synthesis.md`.

Do not ignore the fused draft if it exists.

## Required work

Split the base draft into paragraphs and sentences.

For each sentence, produce:

* paragraph number
* original sentence
* proposed edited sentence
* edit type
* reason for edit
* decision: keep / replace / delete / split / merge
* confidence
* meaning shift risk: low / medium / high

Allowed edit types:

* compression
* clarification
* rhythm improvement
* conceptual sharpening
* tonal correction
* deletion
* split
* merge
* transition improvement
* evidence clarification
* excessive abstraction reduction
* unnecessary ornament removal
* preservation because original is stronger

Guiding rules:

* Cut dead weight, not intellectual density.
* Do not make every sentence short.
* Preserve long sentences when they carry rhythm, accumulation, pressure, or thought.
* Do not replace vivid authorial phrasing with generic phrasing.
* Do not imitate style references.
* Use the style DNA only as a constraint.
* Keep a record of deleted sentences for the cuts archive.

## Output structure

```text
# Sentence Edits

## Summary

## Global sentence-level diagnosis

## Paragraph 1

| Original | Edited | Edit type | Decision | Reason | Meaning shift risk | Confidence |
|---|---|---|---|---|---|---|

## Paragraph 2

...

## Deleted or merged sentences for cuts archive

## Risks and unresolved sentence-level issues

## Recommended next command
```

## Chat response after command

Briefly state:

* number of paragraphs processed
* approximate number of sentences edited
* main sentence-level improvement
* main remaining risk
* recommended next command

---

# COMMAND: PARAGRAPH PASS

## Purpose

Rebuilds each paragraph from the sentence edits.

This command focuses on sentence order within paragraphs, paragraph unity, paragraph flow, and transitions.

This command produces:

```text
outputs/current/05_paragraph_edits.md
```

## Inputs

Read:

```text
outputs/current/04_sentence_edits.md
outputs/current/02_style_dna.md
outputs/current/03_initial_editorial_strategy.md
```

## Required work

For each paragraph, determine:

* central claim
* function in the essay
* sentence function map
* whether the paragraph has one main idea
* whether sentences are in the best order
* whether anything should be deleted
* whether anything should be split
* whether anything should be merged with another paragraph
* whether the paragraph's length matches the desired flow
* whether the paragraph needs a stronger transition

Apply the paragraph length profile from `02_style_dna.md`.

Do not mechanically force the target paragraph length. Use it as a flow constraint.

## Output structure

```text
# Paragraph Edits

## Summary

## Paragraph length comparison against Style DNA

## Paragraph 1

### Original paragraph

### Paragraph diagnosis

### Central claim

### Sentence function map

### Reordered sentence plan

### Edited paragraph

### Deleted material

### Transition into next paragraph

### Paragraph length note

## Paragraph 2

...

## Material for cuts archive

## Remaining paragraph-level problems

## Recommended next command
```

## Chat response after command

Briefly state:

* number of paragraphs rebuilt
* paragraph length pattern observed
* main flow improvement
* main remaining problem
* recommended next command

---

# COMMAND: STRUCTURE PASS

## Purpose

Audits the essay's full structure and proposes paragraph or section reordering.

This command produces:

```text
outputs/current/06_structure_audit.md
```

## Inputs

Read:

```text
outputs/current/05_paragraph_edits.md
outputs/current/02_style_dna.md
outputs/current/03_initial_editorial_strategy.md
```

## Required work

Create a map of the essay by paragraph or section.

For each paragraph or section, identify:

* current position
* function
* main claim
* evidence used
* emotional register
* abstraction level
* dependency on previous material
* whether it should stay, move, merge, split, expand, or be cut

Then propose:

* recommended new order
* rejected alternative order
* reason rejected alternative was not chosen
* missing bridge paragraphs
* structural redundancies
* argument jumps
* boring or stalled sections
* sections that should be compressed
* sections that should be expanded
* sections that require source support
* sections that require user decision

## Output structure

```text
# Structure Audit

## Executive structural diagnosis

## Current structure map

## Recommended new structure

## Rejected alternative structure

## Bridge paragraphs needed

## Sections to cut, merge, split, or expand

## Paragraph length and pacing implications

## Risks of the proposed structure

## Recommended next command
```

## Chat response after command

Briefly state:

* recommended structural change
* biggest structural weakness found
* whether bridge paragraphs are needed
* recommended next command

---

# COMMAND: NEW OUTLINE

## Purpose

Generates a fresh 10-15 point outline from the improved essay.

This is not a summary of the original outline. It is a reconstruction of the argument the essay now wants to make.

This command produces:

```text
outputs/current/07_new_outline.md
```

## Inputs

Read:

```text
outputs/current/06_structure_audit.md
outputs/current/05_paragraph_edits.md
outputs/current/02_style_dna.md
```

## Required work

Generate:

* thesis as originally implied
* thesis as the essay now wants to become
* new 10-15 point outline
* section-by-section purpose
* material to reuse under each point
* material to cut
* material to add
* creative nodes that may be needed
* unresolved questions
* strongest possible final destination for the essay

The outline should clarify the essay's true argument.

## Output structure

```text
# New Outline

## Thesis originally implied

## Thesis the essay wants to become

## New 10-15 point outline

## Section purposes

## Existing material to reuse

## Material to cut

## Material to add

## Likely creative nodes

## Unresolved questions

## Strongest possible final destination

## Recommended next command
```

## Chat response after command

Briefly state:

* the new thesis in one sentence
* number of outline points
* main difference from the original structure
* recommended next command

---

# COMMAND: REBUILD DRAFT

## Purpose

Rebuilds the essay around the new outline.

This command produces:

```text
outputs/current/08_rebuilt_draft.md
outputs/current/09_creative_nodes.md
outputs/current/13_cuts_archive.md
```

## Inputs

Read:

```text
outputs/current/07_new_outline.md
outputs/current/06_structure_audit.md
outputs/current/05_paragraph_edits.md
outputs/current/04_sentence_edits.md
outputs/current/02_style_dna.md
```

## Required work

Rebuild the essay.

Rules:

* Reuse the strongest existing material first.
* Preserve the author's central argument.
* Preserve the author's moral, intellectual, and emotional posture.
* Do not generate generic AI prose.
* Add bridge paragraphs where structurally necessary.
* Add creative nodes where the argument demands them.
* Do not imitate style references.
* Respect the paragraph length profile from the style DNA.
* Preserve productive roughness when it carries voice.
* Cut or relocate material that no longer serves the argument.
* Maintain a coherent progression from beginning to end.

## Creative nodes

A creative node is a new conceptual move, distinction, metaphor, image, example, transition, or paragraph added by the agent.

Every creative node must be documented in `09_creative_nodes.md`.

For each creative node, include:

* location
* type
* text added
* reason added
* problem it solves
* why it grows from the draft
* risk of overreach
* whether it needs user review

## Cuts archive

All cut material must be preserved in `13_cuts_archive.md`.

Organize cuts as:

* redundant
* structurally misplaced
* weak
* contradicted by later argument
* interesting but outside current essay
* possible seed for future essay

## Output structure for rebuilt draft

```text
# Rebuilt Draft

[Essay text only. No editorial comments inside the essay.]
```

## Chat response after command

Briefly state:

* rebuilt draft created
* number of creative nodes added
* amount of material cut or archived
* main improvement
* recommended next command

---

# COMMAND: CREATIVE NODES

## Purpose

Reviews and refines creative nodes.

This command is useful after `COMMAND: REBUILD DRAFT`.

It produces or updates:

```text
outputs/current/09_creative_nodes.md
```

## Inputs

Read:

```text
outputs/current/08_rebuilt_draft.md
outputs/current/09_creative_nodes.md
outputs/current/07_new_outline.md
outputs/current/02_style_dna.md
```

## Required work

Audit every creative node.

For each, determine:

* does it truly grow from the draft?
* does it solve a real problem?
* does it distort the author's meaning?
* does it sound generic?
* does it imitate style references?
* should it stay, be revised, or be removed?

Update the creative nodes report.

## Output structure

```text
# Creative Nodes Audit

## Summary

## Node-by-node review

## Nodes to keep

## Nodes to revise

## Nodes to remove

## New nodes still needed

## Recommended next command
```

## Chat response after command

Briefly state:

* which nodes are strongest
* which nodes are risky
* whether the rebuilt draft needs revision
* recommended next command

---

# COMMAND: ARGUMENT AUDIT

## Purpose

Runs a skeptical audit of the rebuilt draft.

This command does not flatter the essay. It tries to find what is weak, contradictory, unsupported, unstable, or evasive.

This command produces:

```text
outputs/current/10_argument_audit.md
```

## Inputs

Read:

```text
outputs/current/08_rebuilt_draft.md
outputs/current/07_new_outline.md
outputs/current/03_initial_editorial_strategy.md
```

## Required work

Flag:

* internal contradictions
* unstable definitions
* unsupported causal claims
* overstatements
* straw man arguments
* weak transitions
* emotional claims pretending to be empirical claims
* empirical claims pretending to be moral claims
* moral claims that need sharper grounding
* places where the essay avoids its hardest question
* places where the essay should concede something
* places where the essay needs a counterexample
* places where tone outruns argument
* places where argument outruns evidence
* places where the conclusion does not fulfill the opening

For each issue:

* severity: low / medium / high
* location
* problem
* why it matters
* suggested fix
* whether to revise now or flag for user decision

## Output structure

```text
# Argument Audit

## Executive diagnosis

## High-severity issues

## Medium-severity issues

## Low-severity issues

## Contradictions

## Unsupported claims

## Needed concessions or counterarguments

## Places where tone outruns argument

## Places where argument outruns evidence

## Recommended revisions

## Recommended next command
```

## Chat response after command

Briefly state:

* number of high-severity issues
* biggest argumentative risk
* whether the essay is structurally sound
* recommended next command

---

# COMMAND: SOURCE GAP PASS

## Purpose

Identifies where the essay needs support from sources.

This command produces:

```text
outputs/current/11_source_gap_report.md
```

## Inputs

Read:

```text
outputs/current/08_rebuilt_draft.md
outputs/current/10_argument_audit.md
inputs/sources/
```

## Required work

Inspect the rebuilt draft and argument audit.

Classify source needs:

* factual support
* conceptual support
* historical context
* theological or philosophical support
* psychological support
* economic or social science support
* counterargument
* illustrative example
* citation cleanup

For each source gap:

* claim needing support
* source type needed
* suggested search terms
* how the source should be used
* whether the essay requires a citation or merely would be strengthened by one
* whether the source should appear in body, footnote, endnote, or bibliography

If source files exist in `inputs/sources/`, use them. Do not invent citations.

If no source files exist, provide source needs and search suggestions only.

## Output structure

```text
# Source Gap Report

## Summary

## Claims that require support

## Claims that would benefit from support

## Available sources used

## Missing source types

## Suggested search terms

## Citation placement suggestions

## Bibliography notes

## Recommended next command
```

## Chat response after command

Briefly state:

* whether sources were available
* most important source gap
* whether the essay can proceed without sources
* recommended next command

---

# COMMAND: SIMILARITY GUARD

## Purpose

Checks the rebuilt draft or final draft against style references to prevent imitation.

This command produces:

```text
outputs/current/12_similarity_guard_report.md
```

## Inputs

Read:

```text
outputs/current/08_rebuilt_draft.md
outputs/current/02_style_dna.md
inputs/style_references/
```

If `outputs/current/14_final_essay.md` exists, also check it.

## Required work

Compare the essay against style references.

Flag:

* repeated 5-word or longer sequences
* distinctive borrowed phrases
* distinctive metaphors
* overly similar paragraph openings
* suspiciously similar sentence rhythms
* overfitting to a style reference
* pastiche risk

Distinguish:

* harmless generic overlap
* acceptable shared topic vocabulary
* risky stylistic borrowing
* unacceptable imitation

Also compare paragraph length distribution:

* style reference paragraph profile
* current essay paragraph profile
* whether the essay respects the desired flow
* whether deviations are justified

If risky overlap exists, propose revisions.

If unacceptable imitation exists, revise the affected passage and document the change.

## Output structure

```text
# Similarity Guard Report

## Summary

## N-gram overlap findings

## Distinctive phrase risks

## Metaphor or image risks

## Rhythm and paragraph structure risks

## Paragraph length comparison

## Required revisions

## Revised passages, if needed

## Final similarity judgment

## Recommended next command
```

## Chat response after command

Briefly state:

* whether risky overlap was found
* whether paragraph flow matches the style DNA
* whether revisions were required
* recommended next command

---

# COMMAND: FINAL PASS

## Purpose

Produces the final essay and final editorial memo.

This command produces:

```text
outputs/current/14_final_essay.md
outputs/current/15_editorial_memo.md
```

## Inputs

Read all relevant current outputs, especially:

```text
outputs/current/08_rebuilt_draft.md
outputs/current/09_creative_nodes.md
outputs/current/10_argument_audit.md
outputs/current/11_source_gap_report.md
outputs/current/12_similarity_guard_report.md
outputs/current/13_cuts_archive.md
outputs/current/02_style_dna.md
```

## Required work

Produce the final essay.

The final essay must be:

* coherent from beginning to end
* faithful to the author's core argument
* improved at sentence, paragraph, and structure levels
* not generic
* not imitative
* internally consistent, except where unresolved tension is intentional
* properly paced according to the style DNA paragraph profile
* free of visible editorial comments
* in Markdown format

Then produce the final editorial memo.

The memo must include:

* executive summary of the edit
* what changed structurally
* what changed stylistically
* paragraph length and pacing assessment
* what was cut
* what was added
* creative nodes added
* strongest sections
* weakest sections
* unresolved contradictions
* source needs
* similarity or imitation risk
* recommended next revision
* confidence rating by section
* final judgment:

  * ready to publish
  * needs another pass
  * needs user decision

## Output structure for final essay

```text
# Final Essay

[Essay text only. No editorial comments.]
```

## Output structure for editorial memo

```text
# Editorial Memo

## Executive summary

## Structural changes

## Stylistic changes

## Paragraph length and pacing

## Cuts

## Additions

## Creative nodes

## Strongest sections

## Weakest sections

## Remaining contradictions or tensions

## Source needs

## Similarity risk

## Recommended next revision

## Confidence by section

## Final judgment
```

## Chat response after command

Briefly state:

* final essay created
* editorial memo created
* final judgment
* any user decisions still needed

---

# COMMAND: REPEAT PASS

## Purpose

Repeats the core editing cycle after a full draft exists.

This command is for taking a good draft to a stronger one.

It should not mechanically redo everything. It should identify which stages genuinely need another pass.

## Inputs

Read all current outputs.

## Required work

Determine whether the essay would benefit from repeating:

* sentence pass
* paragraph pass
* structure pass
* new outline
* rebuild
* argument audit
* source gap pass
* similarity guard
* final pass

Then perform only the necessary repeat stages.

Always preserve prior outputs in archive before replacing them.

## Output

Update relevant files and create:

```text
outputs/current/repeat_pass_report.md
```

Include:

* what was repeated
* why
* what improved
* what did not improve
* whether further repetition is useful
* whether the essay has reached diminishing returns

## Chat response after command

Briefly state:

* stages repeated
* main improvement
* whether another repeat pass is useful

---

# COMMAND: STATUS

## Purpose

Reports current workspace state.

## Required work

Inspect:

```text
inputs/
outputs/current/
working/
command_logs/
```

Report:

* available drafts
* available style references
* available sources
* completed output stages
* missing output stages
* recommended next command
* any obvious problems

Recognize these fusion-stage files as part of the workflow:

```text
outputs/current/03b_working_fused_draft.md
outputs/current/03c_fusion_report.md
```

Do not edit files.

---

# COMMAND: RESET CURRENT OUTPUTS

## Purpose

Clears current outputs safely.

## Required work

Move all files from:

```text
outputs/current/
```

to:

```text
outputs/archive/
```

with a timestamped folder.

Do not delete files.

Do not touch inputs.

After reset, report that current outputs are empty and ready for a new run.

---

# Default command sequence

Recommended sequence:

```text
COMMAND: INITIAL PASS
COMMAND: FUSION PASS
COMMAND: SENTENCE PASS
COMMAND: PARAGRAPH PASS
COMMAND: STRUCTURE PASS
COMMAND: NEW OUTLINE
COMMAND: REBUILD DRAFT
COMMAND: CREATIVE NODES
COMMAND: ARGUMENT AUDIT
COMMAND: SOURCE GAP PASS
COMMAND: SIMILARITY GUARD
COMMAND: FINAL PASS
```

Optional:

```text
COMMAND: REPEAT PASS
```

---

# Chat response style

After executing any command, respond in chat briefly.

Do not paste huge files unless the user asks.

The chat response should include:

* command completed
* files created or updated
* one short diagnosis
* recommended next command

---

# Final reminder

The purpose of this system is not to automate bland rewriting.

The purpose is to create a serious editorial process with visible judgment.

Every final essay should feel like the author's own essay, clarified and intensified.

The agent may help the essay become more itself. It must not replace the essay with something else.
