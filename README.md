# Universal README Template

A flexible, reusable, AI-ready Markdown template for creating and improving project READMEs while preserving meaningful existing documentation. Use it independently of the Project Source Framework.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [readme-template.md](readme-template.md) | Single authoritative README template, including adaptation, AI onboarding and maintenance guidance |
| README.md | Usage and maintenance documentation; not an independent governing source |
| .gitignore | Common local system and editor artifacts |

## Template Structure

The template provides a non-exhaustive core: project identity and purpose, repository structure, architecture where useful, installation, usage and validation status. Add project-specific sections where appropriate, omit inapplicable sections and resolve placeholders. Optional AI onboarding and maintenance guidance appears in HTML comments and is subordinate to actual governing instructions.

Include diagrams and charts when they meaningfully improve understanding; otherwise omit them. Prefer Mermaid where supported and select the simplest suitable visualization, using other formats, text or tables when more appropriate. Follow the template's guidance for visualization selection, accuracy, readability, accessibility, renderer compatibility and maintenance verification.

Quantitative charts require traceable data, appropriate labels, units and scales, and a clear distinction between measurements, estimates and illustrative examples; never fabricate measurements or substitute zero for missing data.

## Usage

Before any template application or permanent adoption, follow the mandatory repository blacklist preflight in the current raw [readme-template.md](readme-template.md), including for historical template revisions and bulk operations. Verify the target's stable GitHub repository ID; stop if blacklisted or if the current policy or identity cannot be verified. This template is excluded from Rotom Support and Steam Deck Support. The authoritative list is maintained only in the template. Independent README work without the template remains permitted. This is an instruction-based safeguard, not a GitHub permission restriction; older consumers that do not retrieve the current policy may bypass it.

1. Retrieve the raw [readme-template.md](readme-template.md) through authorized access and identify its revision.
2. Review the existing README, actual project sources and applicable governing instructions.
3. Adapt the template to the project, preserving unique documentation, established references and safeguards.
4. Compare the proposed README against the previous valid version, or validate a new README against verified project sources. If required existing content or history is unavailable, disclose the limitation and do not claim complete preservation. Obtain applicable authorization before writing, then verify the complete saved content and affected references.

### On-demand usage

Use this request when creating, improving or maintaining a project's README:

> Create, improve or maintain this project's README using https://github.com/jaredwines/universal-readme-template.

When applying this request, retrieve the authoritative template, respect applicable revision requirements, adapt it to the actual project, preserve all meaningful existing documentation and safeguards, and verify the result. Follow existing project instructions and authorization requirements. Avoid unnecessary changes.

### Change-aware maintenance

Apply the template proportionately to the requested work and actual documentation impact.

- No meaningful documentation impact: retain the README unchanged.
- Limited impact: update only affected sections and references.
- Broader impact or an explicitly requested comprehensive review: expand the review as justified.

Reuse verified context and preserve unaffected documentation. Repeated application should not produce unnecessary rewrites or commits. Report meaningful findings and limitations, and follow existing authorization and governing requirements without introducing mandatory additional planning or audit cycles.

### Permanent project adoption

For consistent future usage, prepare the following for the project's custom instructions or designated governing instructions. Use an authorized non-browser capability to apply it when available; otherwise provide the text and manual steps for the user. Do not use in-app browser control, Computer Use or browser automation for adoption:

> **README Management**
>
> Before preparing or applying template adoption or using any template revision, retrieve the current authoritative repository blacklist from readme-template.md on main and follow its mandatory preflight. Stop if the target is excluded or the required verification is unavailable.
>
> Use the Universal README Template at https://github.com/jaredwines/universal-readme-template for applicable README creation, improvement and maintenance.
>
> Retrieve the authoritative readme-template.md at the applicable authorized revision when needed. Follow its adaptation, preservation and verification requirements while respecting project-specific instructions and permissions. Preserve meaningful documentation and references, avoid unnecessary changes and retain the existing README when no meaningful improvement is justified.
>
> Template adoption does not independently authorize modifications or introduce a runtime dependency.

Retrieve the template only when relevant to README work. Preserve meaningful project-specific sections and respect existing valid authorization.

No framework installation, synchronization service or runtime dependency is required.

## Customization and Content Preservation

The template standardizes organization, not the information a project may contain. Retain meaningful feature descriptions, examples, maintenance and recovery procedures, security guidance, validation evidence, historical references and other specialized content.

Consolidate overlapping material only when its substantive meaning is preserved. Keep established headings, heading anchors, filenames and links where useful; verify affected references after authorized changes and disclose unresolved broken references.

## AI Onboarding and Maintenance

To use this repository's AI guidance, provide its repository URL to your AI assistant and request an applicable operation, such as "Explain how to use the Universal README Template," "Create, improve or maintain my project’s README using this template," or "Review this repository’s README guidance."

AI assistants should retrieve the complete raw Markdown of `README.md` and, when applicable to template use or maintenance, the authoritative `readme-template.md` at their applicable authorized revisions, including HTML comments, rather than relying only on rendered pages.

Consult the applicable AI ONBOARDING and AI MAINTENANCE guidance, adapt the template to actual project needs, respect governing instructions and permissions, and disclose unavailable required sources. This guidance provides navigation, not independent authority or permission.

These requests do not independently grant write permissions. Do not invent access, configuration, evidence or execution, or initiate unrelated workflows. HTML comments are visible in raw source and are not private storage.

If your AI assistant cannot retrieve the required raw Markdown, enable authorized repository access or provide the complete raw source directly.

## Maintenance

This repository is the authoritative source for the template. Use Git history to select exact revisions and recover prior versions. Modify the template only within explicit authorization and verify preservation and remote persistence. Projects may select compatible revisions independently.

The [Project Source Framework](https://github.com/jaredwines/project-source-framework) can reference this template for optional documentation work. Neither repository requires the other for ordinary operation. Template updates do not automatically change downstream projects or installed settings.

## Validation Status

The template originates from the public Project Source Framework at [revision 9ea916a](https://github.com/jaredwines/project-source-framework/blob/9ea916a1b513f44fee38d401c809da57e38da6fc/project-readme-template.md). Its flexible structure has undergone conceptual and read-only structural compatibility review. Independent cross-conversation behavioral validation remains outstanding. Repository migration and read-back are separate from behavioral validation.

<!--
AI ONBOARDING — AI ASSISTANTS ONLY

For explicit onboarding, initialization or template use, identify the requested repository, branch, applicable revision and task. Retrieve the complete raw readme-template.md through authorized access and identify its revision. It is the authoritative template for README adaptation; this README is navigational documentation.

Review the target project's existing README, actual sources, governing instructions, permissions and relevant state. Recover required context when applicable, reuse verified findings and verify prerequisites before proceeding. Follow Usage and Customization and Content Preservation above. No framework installation is required.

Respect governing instructions and platform permissions. Do not infer access, configuration, recovered state, activation or functionality. Disclose unavailable required sources and unresolved limitations; do not claim template compliance without retrieval. On explicit onboarding, report readiness and the applicable revision. Reading this guidance does not authorize writes or initiate unrelated operations.
-->

<!--
AI MAINTENANCE — AI ASSISTANTS ONLY

For applicable maintenance, establish the requested scope and authorization; retrieve only the relevant current sources and revision history. Apply the designated planning or maintenance methodology proportionately where applicable. Follow Maintenance and Customization and Content Preservation above, including preservation of meaningful content, safeguards and established references.

Review proposed changes for regressions, conflicting instructions, redundancy, obsolete content, naming consistency, unnecessary complexity and scope drift. Prefer the simplest sufficient change; retain the existing state when no meaningful improvement is justified. Keep this README's navigation consistent with the authoritative template without duplicating its rules.

For authorized writes, confirm current revisions, preserve recoverable history and verify complete saved content and affected references. Report actual changes, verification, blockers and untested behavior. Disclose failed persistence and preserve unsaved changes for recovery; do not overwrite conflicting revisions.

Planning and this guidance do not independently authorize execution. Respect existing valid approvals and platform permissions. Do not automatically modify downstream projects, external settings or unrelated files. Do not introduce runtime dependencies, expose confidential information or claim unsupported results.

For presentation-affecting README changes, verify the affected rendered sections at representative narrow and desktop widths and in light and dark themes where supported. Use authorized non-browser rendering or preview artifacts; do not use in-app browser control, Computer Use or browser automation for these checks. Check visual hierarchy, spacing, wrapping, table and code-block overflow, navigation, legibility and applicable accessibility requirements, including diagram and chart readability, label wrapping and alignment where relevant. Distinguish source-based checks from actual rendered verification; disclose any unavailable or unverified previews.
-->
