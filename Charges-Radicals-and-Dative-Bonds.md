# Charges, Radicals, and Dative Bonds

This page explains charge marks, radical tools, lone pairs, and ChemDraft’s chemical interpretation of dashed single bonds.

The charge-and-electron tool group includes Positive Charge, Negative Charge, plain positive and negative charge variants, Radical Cation, Radical Anion, Radical, Lone Pair, and electron-pushing arrows. Positive Charge has shortcut `+`; Negative Charge has shortcut `-`. These are drawing tools, while the hover actions target an atom when one is under the pointer.

## Charges and radicals

Repeated charge actions stack into one mark instead of overlapping symbols. For example, applying positive charge to an atom already marked positive gives a `2+` mark; applying negative charge steps it back toward zero and removes the mark at zero. Charge marks are capped at magnitude 9. The app renders multi-magnitude marks as actual `2+` or `3−` glyphs in the selected mark style.

Radicals matter to valence. An unpaired electron occupies a bonding slot for valence checks, so it is included when ChemDraft decides whether a new covalent bond can be placed. This is why a convenient drawing operation may be refused: it protects the structure instead of hiding an impossible valence behind a visual mark.

Valence feedback can be suppressed for a particular atom through **Clear Warning** in that atom’s context menu, and restored through **Restore Warning**. Suppression affects the warning display and stored warning state; it does not change the molecule’s bonds, charge, radical, or formula.

## Dative bonds are dashed single bonds

In ChemDraft a dashed single bond depicts a dative or partial interaction. Common examples include a coordination bond to a metal, a hydrogen bond, or a forming/breaking interaction. It is not a hashed stereo wedge.

A dative bond contributes no covalent valence slot to either endpoint. Thus a pyridine nitrogen with three covalent bonds can coordinate to zinc with a dashed bond without receiving a covalent-valence badge. A fourth covalent bond on neutral nitrogen still requires the appropriate charge. Dashed display is meaningful only on a single bond; it is not a generic pattern that can be combined with double or triple bond chemistry.

Metals are handled differently from ordinary main-group valence calculations. Their variable oxidation states mean ChemDraft does not label them hypovalent merely for being unbonded or having few bonds. It checks coordination ceilings instead. This preserves a useful warning without pretending every metal complex has a simple octet interpretation.

## Electron marks and mechanism notation

Lone-pair and radical marks can be anchored to atoms, so they travel with their molecular target through supported edits. Electron-pair and radical-push arrows are mechanism objects with atom or charge targets rather than opaque drawing strokes. For placement and editing of those arrows, see [Arrows and Mechanisms](Arrows-and-Mechanisms). Their presence does not license a change to the underlying atom, bond, charge, or radical unless you make that structural edit separately.

## Interchange cautions

When writing and reading interchange formats, ChemDraft preserves dative meaning where the format can represent it. CTfile coordination bond type 9 is read as a dashed dative single bond. A format that cannot preserve a chemical distinction produces a warning rather than a quiet substitution. Consult [Copy, Paste, and Clipboard](Copy-Paste-and-Clipboard) and [File Formats and Compatibility](File-Formats-and-Compatibility) before exchanging coordination structures.

## Next

- [Bonds and Stereochemistry](Bonds-and-Stereochemistry)
- [Arrows and Mechanisms](Arrows-and-Mechanisms)
- [Chemistry Guarantees](Chemistry-Guarantees)
