# Templates and abbreviations

This page covers ChemDraft’s original ring templates, chemically defined abbreviation labels, generic labels, and reusable drawing-settings templates.

ChemDraft’s template library is original. Its fragments, abbreviations, superatoms, templates, and style presets are maintained as ChemDraft data rather than copied from another product’s library.

## Ring templates

The template tools place editable native structures. The available ring templates include cyclopropane, cyclobutane, cyclopentane, cyclohexane, cycloheptane, cyclooctane, benzene, and two chair cyclohexane orientations. Select a template tool, then click on an empty page to place a standalone ring. When a suitable atom or bond is targeted, the placement workflow can attach or fuse the ring instead.

The template preview shows the planned placement before you commit it. If a fusion cannot be made safely at the target, ChemDraft reports the reason or places the requested template separately as appropriate; it does not quietly change the requested chemistry.

![A gallery of common ring and fused-ring structures.](images/rings-gallery.png)
Caption: Ring templates provide editable starting structures for common cyclic frameworks.

Templates are a fast starting point, not a substitute for checking your structure. After attaching or fusing a ring, confirm bond orders, charge, stereochemistry, and the intended point of attachment. [Rings and Chains](Rings-and-Chains) explains drawing and editing these structures in more detail.

## Abbreviation labels

An abbreviation is a label such as `OMe`, `Ph`, or `Boc` that represents a defined group. The library records each group’s structure, formula, attachment valence, and normalized two-dimensional layout. It is therefore more than a decorative text replacement.

Spelling matters. Abbreviations are case-sensitive: `OMe` is recognized, while `Ome`, `OME`, and `ome` are not. Some groups also have a right-to-left alias, such as `MeO` for the same methoxy group. If a spelling is close but invalid, ChemDraft can suggest the intended spelling; it does not silently substitute it.

Elements take precedence over an abbreviation of the same spelling. There are carefully defined bonded-label exceptions for labels chemists commonly use on a bond: for example, bonded `Ac`, `Pr`, and `Ts` are recognized as group labels, while the same unbonded labels retain their element meanings. This context matters, so treat an unexpected label warning as a prompt to verify the intended structure.

Generic labels such as R, R′, R1–R99, X, A, Q, M, Nu, E, LG, PG, `?`, and `*` are deliberate placeholders. They are not a claim of a fully specified molecular structure.

## Drawing-settings templates

The Molecule Inspector can export the settings of a selected molecule as a ChemDraft `.template` file and import one later. It can also import compatible `.cds` drawn-structure settings, converting supported metadata into a native style preset. These settings templates apply appearance and drawing parameters; they are not complete structure or page files.

Importing a settings template can rescale a selected molecule if its bond length differs. Review the result, especially in a multi-panel figure. For appearance choices such as ring shading and the sketch effect, see [Publication Figures and Style Presets](Publication-Figures-and-Style-Presets).

## Next

- [Rings and Chains](Rings-and-Chains)
- [Atoms and Labels](Atoms-and-Labels)
- [Publication Figures and Style Presets](Publication-Figures-and-Style-Presets)
