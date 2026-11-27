---
name: migration-document
description: Create or edit migration documents. Use whenever the user asks to create, draft, revise, update, or complete a migration document, migration plan, or similarly named Word deliverable, and when the user asks to create, update or regenerate software design or solution architecture diagram. 
---

# Migration Document

Immediately confirm activation with this exact standalone message:

> 🟨 **MIGRATION DOCUMENT SKILL ACTIVATED** (enter 'cancel' do deactivate the skill) 🟨

If user says 'cancel' give a confirmation message and deactivate the skill.

Document format Microsoft Word.
The document must be concise and precise. Maintain a professional style..
Document text, questions, headings, captions, tables, and diagrams must be in English, even when the user's request is in another language.

## Required inputs

Collect missing inputs one at a time. Use the host's structured question tool when one is available.

1. Resolve the output location:
   - Store the per-user default path to document in `~/.copilot/state/migration-document/default-path.txt`.
   - Ask the user `Migration document path-name` suggesting stored path as default.
   - Normalize supplied path, use it, and replace the saved default.

2. Obtain Azure DevOps work item links:
   - Create Azur work items list mentioned in the active chat
   - Show the list to the user and ask if user wants to add more
   - Suggest the list to user to add or remove work items.
   - Confirm the list with user changes
   - Do not treat a bare work item number as a link unless the user confirms the Azure DevOps organization and project.

3. Ask only for additional information that cannot be obtained from the work items, repository, existing document, template, or reference documents.

## Path behavior

- A full `.docx` path identifies the document to create or update.
- A folder path identifies the destination. If one clearly matching migration document exists, update it. Otherwise create `<PrimaryWorkItemId>_MigrationDocument.docx`; use `MigrationDocument.docx` when there is no single primary work item.
- Never overwrite an unrelated Word document.
- Write through a temporary file in the destination folder, validate it, and then replace the destination so a failed operation does not corrupt the existing document.

## Source gathering

- Open every provided Azure DevOps work item and use its title, type, description, acceptance criteria, discussion, attachments, parent/child/related links, and relevant commits or pull requests when accessible.
- Trace relevant implementation and tests in the repository. Prefer evidence from source code, diffs, logs, tests, and linked artifacts over assumptions.
- Clearly mark unknown or unverified details. Never invent work item content, implementation status, test results, dates, owners, or links.
- Use 'references/MigrationPlanTemplate.docx' as template with style and structure references. See more examples in `references/doc-examples/`. Never modify these files.
- Do not include links to any local path in the document

## Document workflow

1. If the destination document exists: 
  - ask the user if he wants to edit the document
  - ask what to edit
  - before editing, check whether the destination file may have changed since the assistant last read/wrote it (e.g. compare last-modified timestamp, or reopen and re-read current content) — the document may have been edited by the user (e.g. manually in Word) or by another user/process since this session last touched it. Never assume the last version this session produced is still the current one; always re-read the actual current file content immediately before editing it.
  - make a backup copy of the current (just re-read) destination file
  - keep the backup copy until the user confirms the update is satisfactory; never delete or overwrite it as part of routine cleanup
  - edit it in place conceptually: preserve its useful content, styles, section order, headers, footers, tables, diagrams, links, and document properties unless the request requires a change.
  - edit surgically: open the existing destination document itself and insert/update only the specific section(s) the request targets (e.g. append one new "Bug NNNNNNN" sub-section), leaving all other paragraphs, tables, headings, images, and manual edits untouched. Never regenerate the whole document from a template/script when updating an existing document, since that discards any manual edits made directly in the document (e.g. in Word) since it was last generated.
  - if a full script-based generator was used to originally create the document, do not rerun it against an existing, possibly manually-edited destination; instead adapt the generator (or write a small targeted patch) that opens the current destination file and only adds/modifies the requested section(s).
  - when editing an existing document with Microsoft Word automation, record changes as Word Track Changes (revisions) rather than silent edits: before editing, save the current `Application.UserName`/`UserInitials`, temporarily set `UserName` to `"<current user name> [copilot]"` (append the suffix, do not replace the real user's name) so reviewers can see the edit was AI-assisted, enable `Document.TrackRevisions = True`, make the edits, then restore the original `UserName`/`UserInitials` (leave `TrackRevisions` enabled). Skip Track Changes only if the user explicitly asks for a clean (non-tracked) edit.
2. If creating a document, use the template and examples. Keep document structure and visual conventions.
3. Prefer an installed document/Word tool. On Windows, Microsoft Word automation is preferred for high-fidelity edits. Use a DOCX library such as `python-docx` only when it will preserve the required document features.
4. Keep the content concise, technical, evidence-based, and suitable for engineering review.
5. Use descriptive link text for Azure DevOps work items and preserve clickable hyperlinks.
6. Add or update only applicable sections. A typical structure is:
   - Purpose of this document
   - Requirements
   - Investigation and Root Cause Analysis
   - Planned Changes or Suggested Fix
   - UX/UI Design
   - Software Design
   - Solution Architecture
   - QA Considerations
   - Documentation Considerations
   - AI Assisted Delivery Approach
7. Do not claim that migration, implementation, or validation is complete unless the available evidence proves it.
8. After finishing with document ask the user if he wants to create Software Design and Solution Architecture Diagram and proceed if required 

## Software Design Diagram

1. Collect all relevant classes from the session
2. Suggest to user to add or remove classes
3. Confirm the list after changes
4. Create class diagram in destination folder in CmapTools CXL format. Name the file <SoftawareDesign>_NNN.cxl. Always create new file, do not overwrite existing.
5. Use template 'references\SoftwareDesignTemplate.cxl' and follow the examples in 'references/SoftwareDesign-examples/' folder 
6. Do not include link to editable CmapTools source to the migration document but insert as picture


## Solution Architecture Diagram

1. Collect all relevant modules (dll) from the session
2. Suggest to user to add or remove module
3. Confirm the list after changes
4. Create class diagram in destination folder in CmapTools CXL format. Name the file <SolutionArchitecture>_NNN.cxl. Always create new file, do not overwrite existing.
5. Use template 'references\SolutionArchitectureTemplate.cxl' and follow the examples in 'references/SolutionArchitecture-examples/' folder 
6. Do not include link to editable CmapTools source to the migration document but insert as picture

## Validation

Before reporting success:

- Confirm the output is a readable `.docx` package and is not zero bytes.
- Reopen the produced document with the available Word/document tool.
- Confirm required headings, work item links, tables, images, and captions are present.
- Confirm no unresolved placeholders remain unless they are deliberately marked as pending.
- Confirm an update did not remove unrelated existing content or formatting.
- When updating an existing document, diff the new version against the pre-edit backup copy (e.g. compare paragraph/heading/table counts and spot-check text) to confirm only the intended section(s) changed and nothing else was lost.

Finish with the full output path and a short statement of what was created or updated.

