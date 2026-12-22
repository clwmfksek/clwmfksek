# Profile README maintenance

This repository is the public GitHub profile of HyoHwan Shin (clwmfksek).

## Required design

The owner selected the Career Graph design on 2026-12-22. This is the established design, not a disposable template. A request to update profile information does **not** authorize a redesign.

- Keep `career-graph.svg` immediately below the personal introduction and contact links in `README.md`, referenced by a relative path. Do not replace it with a generic capsule banner, typing animation, unrelated card, or another theme.
- Preserve the Git-branch-inspired visual language: chronological year markers, connected round milestone nodes, clean typography, light/dark color schemes, and generous spacing.
- Preserve the three tracks and their meaning: blue = main (education, leadership, career), green = client work, amber = side projects. Add tracks only if the owner requests a change to the visual system.
- Keep the existing color palette and font styling. Do not add a standalone Tech Stack section or technology badge wall; the owner explicitly removed it. Mention specific technologies within experience or project descriptions when relevant. Extend the SVG viewBox or reposition nodes/labels when needed to avoid overlap. Do not squash the whole graphic or reduce text to an unreadable size.
- Maintain visible, clickable Markdown links to the current Notion portfolio, Velog and LinkedIn above the SVG. Preserve useful existing sections and badges unless the owner asks to change them.
- Any change of design direction requires the owner's explicit approval.

## Updating the content

1. Read both `README.md` and `career-graph.svg` before making changes; treat both as parts of one profile.
2. Confirm new dates, names, roles and claims against the owner or an authorized source. Do not invent experience, achievements, metrics, or dates. Do not add private information or proprietary details to this public repository.
3. Update the corresponding Education, Work Experience, Projects, Activities, or Awards section in the README. StartPlan and RegimenHub are client work, not side projects.
4. If a new or changed item is a significant career milestone, update `career-graph.svg` in the same change. Keep timeline order, assign the correct track, and add/reposition nodes while retaining the design. Minor text edits or routine activities do not require new nodes.
5. Keep the graph concise; detailed history belongs in Markdown. When the graph is revised, update its accessible title/description and the README image alt text to match.
6. Validate that the SVG is well-formed, the new milestones and dates match the Markdown, text does not overlap, links resolve, and the visual works in light and dark modes. Prefer one commit for related README and SVG changes. Do not change other files without need.

A content update should look like the existing profile with additional accurate information, not a newly designed profile.
