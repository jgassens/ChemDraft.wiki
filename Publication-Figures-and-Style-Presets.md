# Publication figures and style presets

This page shows how to use ChemDraft’s native styling system to make a readable figure while keeping the chemistry editable.

Styles are drawing choices. They can change ring fills, colours, line weight, label treatment, and effects without changing a molecule’s atoms, bonds, formal charge, isotopes, radicals, or stereochemistry. Keep the editable document as the source figure; export a copy for submission or slides.

## Build the figure before styling it

1. Draw or import the structures and make the reaction or comparison unambiguous.
2. Arrange the objects and add labels, arrows, or captions.
3. Select the molecule or graphic and use its relevant style controls.
4. Export at the required dimensions and inspect the result at its intended size.

This order prevents a visual edit from hiding an unresolved chemistry or layout problem. For multi-object pages, see [Compound Layouts](Compound-Layouts). For output formats, see [Exporting](Exporting).

## Native visual treatments

ChemDraft supports more than a single black-line presentation. The following treatments are native, editable document styling:

| Treatment | Practical use |
| --- | --- |
| Coloured or shaded ring interiors | Distinguish rings in a fused scaffold |
| Ring letters | Label rings with separate text objects |
| Highlighted substructures | Use targeted bond/atom colour and weight, optionally with a panel behind the region |
| Colour-coded atoms | Make selected elements or functional-group atoms easier to follow |
| Per-bond colour and width | Emphasize a transformation site or fusion bond |
| Shadow and glow | Separate a key element from a dense figure |
| Sketch effect | Give lines and structures an intentionally uneven, hand-sketched look |

![A ring system using vivid coloured and shaded ring treatments.](images/styled-rings.png)
Caption: Ring fills and labels can distinguish parts of a fused structure without changing its chemistry.

For ring interiors, choose sufficiently distinct fills for adjacent rings and ensure the letter colour has good contrast. A ring label is an editable text object, so it can be positioned independently of the molecule. Highlight a substructure by targeting just the relevant bonds and atom labels rather than recolouring an entire structure without a key.

![A structure rendered with uneven hand-sketched strokes.](images/sketched-style.png)
Caption: The sketch effect is an editable visual effect, not a change to the chemical structure.

## Reusable drawing styles

The Molecule Inspector can import a compatible `.cds` drawn-structure settings file and convert supported metadata into a native style preset. It also exports a ChemDraft `.template` settings file from a selected molecule. Importing a settings template applies the drawing settings to selected molecules; a template may rescale geometry when its bond-length setting differs, so review the result before using it in a final figure.

The compatibility boundary handles style metadata, not molecules, reactions, pages, or documents. It is therefore not a route for importing a complete drawing. Use [File Formats and Compatibility](File-Formats-and-Compatibility) for that job.

The repository also contains README-only placeholders for advanced and journal style packs. Do not treat those placeholders as installed or shipped presets. Use the live native controls and imported compatible settings that are available in the application.

## A practical visual checklist

- Use one visual vocabulary across a figure: related arrows, labels, and emphasis marks should share a treatment.
- Keep text readable in grayscale if the figure may be printed without colour.
- Leave enough whitespace around arrows and conditions.
- Use a highlight to answer a specific question, then explain it in a caption or key.
- Reopen the saved document after export if the figure will be revised; the editable page, not a flattened image, is the working source.

## Next

- [Art Objects and Styling](Art-Objects-and-Styling)
- [Templates and Abbreviations](Templates-and-Abbreviations)
- [Exporting](Exporting)
