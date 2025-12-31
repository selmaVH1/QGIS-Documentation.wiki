# QGIS Documentation Writer’s Handbook

> Internal working guidelines for full-time QGIS documentation writers.  
> This handbook explains how to work consistently with QGIS documentation, covering versions, UI, cross-references, tools, workflows, and best practices.

---

## Purpose

This handbook provides guidance for writers to ensure that all QGIS documentation is accurate, consistent, and user-focused. It helps writers make informed decisions about version scope, UI changes, bug reporting, cross-references, and the use of documentation tools. Following these guidelines reduces errors and maintains clarity across all chapters.

---

## Changelog

Documentation writers should consult the QGIS changelog regularly to understand what has changed in each release. Reviewing the changelog helps identify **new features** and distinguish them from **bug fixes**. It also provides a reliable overview of what has changed for a specific version and supports planning updates. By following the roadmap, writers ensure that documentation accurately reflects QGIS features and behaviour.

**Key points to remember:**
- Identify new features versus bug fixes.  
- Use the changelog to plan documentation updates.  
- Ensure that documentation reflects the development roadmap.  

---

## LTR vs Testing Documentation

QGIS documentation uses a branching model to separate content for long-term release (LTR) from Testing (latest development version). All pull requests (PRs) are merged into the `master` branch, which represents Testing documentation. Release branches are used mainly for bug fixes and updates relevant to LTR versions.

**Important guidelines:**
- All PRs go to `master` by default (Testing docs).  
- Use release branches only for LTR content that is missing or corrected.  
- Add a **backport label** if a change applies to LTR; this automatically creates a backport PR.  
- Always ensure changes are consistent across Testing and LTR when relevant.  

**Common mistakes to avoid:**
- Updating LTR documentation without updating Testing.  
- Documenting features that exist only in Testing in the LTR branch.  

---

## Bug Reports

Writers often encounter features early and are in a unique position to spot inconsistencies or unexpected behaviour. When a feature behaves differently than expected, writers should open a bug report in the main QGIS repository. This helps developers address issues promptly and ensures documentation remains accurate.

**Guidelines for bug reporting:**
- Report unexpected behaviour or inconsistencies.  
- Clearly describe steps to reproduce the issue.  
- Include relevant screenshots or examples if helpful.  

---

## UI Fixes

Sometimes writers notice UI text that is unclear, misleading, or grammatically incorrect. When they know how to fix the issue, it is appropriate to open a PR in the main QGIS repository to correct the UI text. This ensures that the documentation does not compensate for UI issues.

**Best practices:**
- Fix grammar or clarity issues in the UI directly.  
- Avoid documenting workarounds for unclear UI.  
- Verify that updates reflect what users actually see.  

---

## Cross-References

Cross-references maintain the flow and consistency of the documentation. When renaming or moving sections, writers must check all references and update them as needed to prevent broken links and inconsistencies.

**Key steps:**
- Review all affected cross-references when changing section titles or structure.  
- Ensure that all anchors and links remain functional.  
- Confirm that updates do not introduce duplicated content.  

---

## Tools and Technologies

QGIS documentation uses a range of tools to maintain quality and consistency. Writers should be familiar with these tools and their purposes.

**Core tools:**
- **reStructuredText (reST):** Documentation language for structuring content.  
- **Sphinx:** Build system that compiles docs into HTML and PDF formats.  
- **Git & GitHub:** Version control, PRs, and issue tracking.  
- **CI pipelines:** Validate builds, detect warnings, and prevent broken links.  

**Tip:** Writers do not need to know internal implementations in detail, but understanding these tools helps avoid common mistakes.

---

## Text Updates and Screenshots

When updating documentation, writers must consider the surrounding context. Each section should remain consistent with preceding and following content, and screenshots should accurately reflect default QGIS behaviour.

**Text updates:**
- Check that the updated text fits the context of surrounding sections.  
- Verify that instructions remain accurate and clear.  
- Confirm consistency with LTR or Testing versions.  

**Screenshots:**
- Match the documented QGIS version.  
- Use default settings and avoid showing non-standard plugins.  
- Utilize dedicated user profiles; maintain at least one clean profile for consistent screenshots.  

---

## Documentation Style and Tone

QGIS documentation should be neutral, concise, and instructional. Writers should avoid personal opinions or overly verbose explanations. Headings, lists, and notes should structure content clearly, enabling readers to scan and navigate efficiently.

**Style guidelines:**
- Use short, actionable sentences.  
- Maintain consistent terminology.  
- Highlight important notes, warnings, or tips.  

---

## Pull Request Workflow

When submitting documentation PRs, clarity and completeness are essential. PR titles should reflect the content, such as `DOC: Update description for XYZ`. Always reference related issues or feature PRs.

**PR checklist:**
- Include relevant screenshots or code examples.  
- Resolve CI warnings and broken links.  
- Add backport labels if changes apply to LTR.  
- Ensure text and screenshots match the intended QGIS version.  

---

## Common Pitfalls

Writers should avoid documenting unreleased features, mixing Testing and LTR screenshots, ignoring context, or neglecting cross-references. Attempting to fix UI issues solely through documentation is another frequent mistake.

**Frequent mistakes to avoid:**
- Documenting features that are not yet released.  
- Mixing Testing screenshots with LTR documentation.  
- Overwriting UI text instead of fixing the source.  
- Forgetting to update cross-references or anchors.  

---

## Testing and Verification

Before submitting changes, writers should verify updates in QGIS using clean profiles and both LTR and Testing versions. Previewing the documentation build with Sphinx ensures that references, formatting, and links are correct.

**Verification steps:**
- Test features in QGIS.  
- Use clean user profiles with default settings.  
- Preview builds locally and check for warnings or broken references.  

---

## Reusable Snippets and Templates

To maintain consistency, writers should use predefined patterns for notes, warnings, and tips. Templates for UI instructions, cross-references, and screenshot updates improve readability and efficiency.

**Examples:**
- `.. note::` for clarifications.  
- `.. warning::` for potential pitfalls.  
- `.. tip::` for productivity hints.  

---

## Glossary and Terminology

Consistent use of terminology is critical. Writers should use standard abbreviations such as LTR (Long Term Release), CRS (Coordinate Reference System), and PR (Pull Request). The official QGIS glossary is a useful reference to maintain uniformity across chapters.

---

## References

Writers should keep easy access to important references, including the changelog, QGIS roadmap, repository links, testing guides, and style guides. Reliable sources help maintain accuracy and speed up the documentation process.

---

