# AGENTS.md

## 1. Purpose and audience

This repository contains the personal and academic website of Zane Frey, a researcher at the University of Utah working at the intersection of atmospheric turbulence, wind energy, computational fluid dynamics, cloud dynamics, and large-eddy simulation (LES).

The website should communicate a coherent scientific identity while combining the qualities of an academic website, a personal research blog, and a creative visual portfolio. It should remain useful as Zane's research evolves.

Primary audiences are academic collaborators, prospective employers, and researchers in related disciplines. The website must also be approachable to scientifically curious readers who are unfamiliar with Zane's specific research.

Prioritize professional credibility, scientific accuracy, clear communication, visual storytelling, accessibility, and long-term maintainability.

## 2. Scope and information architecture

Maintain or develop these core sections, as applicable to the task:

- **Home:** A concise introduction, professional affiliation, featured research, and a visually compelling entry point.
- **About:** Biography, research interests, and relevant professional and academic background. This may initially be integrated into the homepage instead of requiring a separate route.
- **Research:** A visual portfolio of individual research projects organized by both scientific themes and project.
- **Publications:** Verified publications and preprints, with appropriate bibliographic information and links.
- **Presentations:** Conference presentations, posters, and other relevant academic outputs. May be grouped with publications if navigation would otherwise become cluttered.
- **CV:** A professionally presented curriculum vitae and downloadable, up-to-date PDF when supplied.
- **Research Notes:** Accessible, generally nontechnical articles about research, scientific ideas, and related interests.
- **Photography:** An external navigation link to https://zanefrey.com/ while that domain hosts the existing photography portfolio.

Research project pages must remain distinct from publication entries. Link related papers and presentations from the relevant project and vice versa where helpful.

Do not create a standalone software section or contact page. Relevant software contributions and repository links may appear contextually within research projects, publications, or the CV. Do not introduce additional sections without a clear purpose and owner approval.

Do not change the photography destination or domain configuration unless explicitly authorized. A future migration to a photography subdomain is possible but has not been approved or performed.

## 3. Visual identity and interaction

### Design direction

Combine scientific editorial design with a visual portfolio. Thomas DeWitt's personal site (https://thomasddewitt.com/index.html) is a conceptual reference for integrating professional research, scientific communication, visuals, and individuality; develop an original visual identity rather than reproducing the reference site's implementation, styling, or assets.

- Favor a modern, clean, understated design with meaningful visual emphasis on scientific figures, visualizations, and photography.
- Use sans-serif typography with a clear hierarchy and comfortable reading widths.
- Choose a restrained, cohesive light-mode palette, with sufficient contrast and deliberate accent colors.
- Use whitespace, consistent alignment, and purposeful image placement.
- Avoid generic corporate landing pages, stock academic templates, decorative clutter, oversized marketing language, and unnecessary interface elements.
- Keep primary navigation at the top, with a usable compact/mobile version. Make the active page apparent.
- Design component styles and tokens so that a future dark mode is straightforward. Do not implement a theme switcher until requested.
- Treat desktop and mobile layouts as first-class experiences.

### Homepage

The desired homepage centerpiece is a real scientific visualization, ideally a looping animation of a turbulent flow field. Use the animation to communicate the research identity, not simply as decoration.

- Preserve sufficient contrast and legibility for overlaid text through placement, gradients, scrims, or other unobtrusive treatments.
- An animation should be muted, loop seamlessly when practical, and avoid distracting movement.
- For video, use suitable browser attributes such as muted, loop, playsinline, and autoplay where appropriate; provide a static poster image and a working fallback if playback fails.
- Respect prefers-reduced-motion. Provide a readily accessible way to pause continuous nonessential movement.
- Use an efficient web-ready video or image format. Do not load an enormous raw simulation output in the initial page view.
- Do not fabricate a simulation or present generic/generated imagery as Zane's research. Until an approved asset is supplied, use a clearly identified development placeholder or static fallback.
- Feature selected research and clear paths to deeper content. Include only meaningful introductory text and navigation.

### Research visuals

Treat scientific figures and animations as primary content. Preserve meaningful axes, units, colorbars, labels, captions, and scientific context; do not crop or recolor them in ways that alter interpretation. Provide explanatory captions and appropriate alternative text. Use responsive media and avoid unnecessary full-resolution loading on mobile.

Use owner-provided or appropriately licensed assets. Credit external images where required. Do not publish confidential, unpublished, or third-party visuals without suitable permission.

## 4. Research and editorial standards

Organize projects using structured scientific themes and individual project pages. Themes may evolve; examples include wind energy, atmospheric turbulence, cloud dynamics, numerical modeling, and boundary-layer dynamics. Do not create separate "ongoing" and "completed" classifications.

Where material is supplied, a project page should contain:

- Accurate title and a concise plain-language overview.
- Scientific motivation and research questions.
- Relevant methodology and computational approach.
- Selected approved visualizations, with captions and context.
- Publicly released findings only, with appropriate qualifications.
- Links to verified related publications, presentations, or repositories.

Do not publish preliminary research results other than approved illustrative research visualizations. This exception does not authorize releasing unpublished numerical findings, interpretations, proprietary datasets, or confidential material. Label illustrative or preliminary visuals honestly when appropriate and obtain approval before public deployment if their release status is uncertain.

Research Notes should generally be nontechnical and intelligible to a broader audience. Explain specialized terms when necessary, use visuals to convey scientific ideas, and provide links or citations for claims where appropriate. Maintain optional support for equations, code, and more technical material when a specific article benefits from it.

Use a professional, clear, grounded voice. Avoid unsupported superlatives, exaggerated research significance, fabricated citations, invented academic credentials, or speculative claims presented as results. Do not silently infer publication status, authorship, affiliation, dates, or accomplishments. Ask or use explicitly marked draft placeholders when facts are unavailable.

## 5. Technology and project architecture

### Core stack

- Astro, using static site generation.
- TypeScript and reusable Astro components.
- Vanilla CSS with CSS custom properties for design tokens.
- Markdown and Astro content collections for repeatable editorial content.
- Structured YAML or JSON data for metadata-driven sections.
- Git for version control and GitHub Pages for hosting through the existing GitHub Actions workflow.

Prefer Astro's native features and minimal dependencies. Do not introduce React, Tailwind, a backend, a database, a CMS, analytics, or other substantial dependencies without a concrete requirement and explicit approval.

Inspect the actual repository, installed Astro version, package.json, lockfile, and existing conventions before changes. Follow those conventions where compatible with this file. Do not restructure working code merely to match the suggested layout below.

### Target content architecture

```text
src/
  components/            # Reusable UI and content components
  layouts/               # Shared page and article layouts
  pages/                 # File-based routes
  content/
    research/            # Individual project Markdown content
    notes/               # Research Notes Markdown content
  data/
    publications.yaml    # Explicitly maintained publication metadata
    presentations.yaml   # Talks, posters, conference outputs
    cv.yaml              # Structured CV data, when useful
  styles/
    global.css           # Shared styles and design tokens
public/
  images/                # Static media, as appropriate
  videos/                # Optimized approved media, as appropriate
  cv.pdf                 # Owner-supplied CV, when available
```

This is a target convention, not a claim about files that already exist. Choose compatible filenames and locations based on the existing project.

Use validated content schemas and shared templates when implementing collections. Keep one authoritative source for each piece of content; avoid duplicating entries across page components.

Provide fields such as title, summary, theme tags, representative image, image alt text, captions, and related output references where relevant. Use consistent stable slugs and links between projects and publications. Keep draft or unapproved content out of public listings and builds rather than merely hiding it from navigation.

For now, maintain publications as verified structured records. Do not generate a central BibTeX bibliography, add automatic publication synchronization, or create a citation ingestion pipeline. Preserve the ability to introduce BibTeX later if requested.

For verified publications and presentations, maintain accurate authors, titles, dates, venues, DOI or official URL, and optional publicly shareable PDF/poster links as available. Keep citation entries distinct from accessible project summaries.

## 6. Implementation conventions

- Reuse components for navigation, footer, page layout, project cards, metadata, media with captions, and repeated publication/presentation entries.
- Keep route-specific content separate from shared styles and component logic.
- Use semantic HTML, accessible landmarks, heading hierarchy, and descriptive link text.
- Use JavaScript only where it adds necessary functionality. Prefer native HTML/CSS for ordinary interactions.
- Keep CSS maintainable and responsive with shared tokens; avoid unnecessary one-off overrides.
- Make navigation and controls keyboard-accessible with visible focus states. Target WCAG 2.2 AA; do not claim conformance without a proper audit.
- Give images dimensions or aspect ratios to reduce layout shift; use suitable responsive sizing and lazy loading for noncritical media.
- Optimize scientific media for web viewing without sacrificing legibility or scientific meaning. Before adding large files, assess repository, build, and hosting implications; discuss external hosting if warranted.
- Preserve document metadata, descriptive page titles, canonical URLs, and social-sharing previews. Add sitemap support if appropriate using an approved approach.
- Avoid unnecessary tracking, external scripts, and third-party services. No analytics by default.
- Never commit secrets, credentials, private data, unapproved datasets, or sensitive CV information.
- Do not manually edit dist/ or other generated build artifacts. Do not commit generated build output unless the existing approved deployment workflow expressly requires it.

## 7. Routing and GitHub Pages

The current published site is https://zanefrey.github.io/zanefrey-website/, with the repository subpath /zanefrey-website/. Preserve working deployment behavior.

- Inspect astro.config.mjs and the existing GitHub Actions workflow before editing routing or deployment-related code.
- Use Astro-compatible base-path handling for internal pages, static asset URLs, CV links, and collection links. Do not hardcode domain-root paths that break deployment under a repository subpath.
- Use absolute URLs for external destinations, including photography.
- Keep URL and trailing-slash conventions consistent with the configured site.
- Verify both local development and production-build previews; local success alone does not prove subpath deployment works.
- Do not change deployment source, Actions workflow, custom domain, DNS, or repository hosting settings without explicit permission.
- Keep domain-specific settings centralized so a future move to zanefrey.com does not require widespread edits.

## 8. Codex autonomy and workflow

Before implementation, inspect relevant files, existing changes, and applicable instructions. Preserve unrelated work, existing functionality, and user-authored content. Do not overwrite or revert unexpected changes.

| Action | Policy |
|---|---|
| Edit existing source files, create components and pages | Allowed within the task scope |
| Improve responsive design, accessibility, and local functionality | Allowed within task scope |
| Run existing local build, preview, lint, and test commands | Allowed |
| Refactor components | Allowed when justified and scoped |
| Install new dependencies or integrations | Explain the need and obtain approval first |
| Substantially change architecture, visual direction, or content model | Propose a plan and obtain approval first |
| Remove existing content or important functionality | Obtain approval first |
| Publish unapproved research material or visuals | Obtain explicit approval first |
| Commit changes or push to GitHub | Only when explicitly requested |
| Change deployment, DNS, custom domains, or production settings | Obtain explicit approval first |

Use local development as the primary workflow. Prefer focused changes and incremental visual review over large unsolicited rewrites. For substantial tasks, present a brief implementation plan before modifying the project. Use a dedicated branch for substantial approved work when appropriate; do not create or switch branches without coordination if that could affect existing work.

The owner should be able to review the website locally using npm run dev and inspect changes through Git. Keep the main branch and public site unchanged unless publication is explicitly authorized.

## 9. Verification and handoff

After meaningful source changes:

1. Inspect the affected files and review the Git diff.
2. Run **npm run build**. Use the repository's existing type-checking, linting, or testing commands if present and relevant. Ask before installing additional verification dependencies.
3. Check affected navigation, internal and external links, static-media paths, and the GitHub Pages base path.
4. For UI changes, preview at desktop and mobile sizes. Check readability, navigation, layout overflow, keyboard access, focus, reduced motion, broken assets, and browser-console errors as applicable.
5. Verify that claims, publication details, imagery, and output-release status are consistent with the approved content.
6. Correct errors introduced by the changes; do not silently bypass failing checks.

In the final handoff, state:

- What changed and the relevant files.
- Which checks actually ran and their results.
- Any assumptions, unresolved issues, unverified behavior, or placeholder content.
- Any owner action or supplied material still required.

Do not claim a test, visual verification, deployment, or publication succeeded unless it was actually performed and verified. A successful local build is not a successful public deployment.

## 10. Keeping these instructions current

This file contains standing project conventions, not a temporary task checklist. Maintain a separate roadmap or plan for milestones when useful. If repository conventions or owner preferences change, propose an update to this file rather than silently disregarding it. Follow the owner's latest explicit task instructions and seek clarification when they conflict with standing project conventions.
