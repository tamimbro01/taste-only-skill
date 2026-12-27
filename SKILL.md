---
name: taste-design
description: Help coding agents design, build, and refine distinctive, polished web interfaces with deliberate visual direction, clear content, and careful interaction details. Use for new sites, product pages, dashboards, portfolios, redesigns, or UI that feels generic.
---

# Tasteful interface design

Create interfaces that feel considered, specific to their subject, and easy to use. Treat visual design, copy, behavior, and implementation as one connected problem. Do not equate polish with decoration or novelty.

## Start with the brief

Before changing code, identify the intended user, the page's main purpose, the primary action, the supplied brand or visual constraints, and the project's existing framework and conventions. Read the relevant files and inspect the current experience when available. Preserve required behavior, content, and accessibility.

If the brief leaves a decision that would substantially change the result, ask one focused question. Otherwise state a sensible design assumption briefly and proceed. Never invent product claims, customer names, metrics, prices, endorsements, or capabilities. Label any necessary sample content as sample content.

## Choose a visual direction

Make design choices because they fit this product and audience, not because they are fashionable or easy to generate. Decide on a compact set of visual ingredients before implementation:

- A palette with a clear background, foreground, surface, and purposeful accent roles.
- A small type system with readable body text and a headline voice suited to the subject.
- A spacing and layout rhythm that gives the most important content room to lead.
- A distinct visual motif, material, image treatment, or interaction that gives the page its identity.

Use the brief's existing brand when present. When visual references are supplied, study their structure and qualities, then create an original result rather than copying their exact composition or assets. Without references, draw direction from the real subject matter. Avoid applying the same palette, oversized hero, card grid, gradients, labels, or motion to every project.

## Design the experience

Give the opening view a clear subject and make the value and next useful action understandable. Establish hierarchy through scale, position, contrast, and grouping. Use varied section compositions when the content calls for them; do not turn every item into an interchangeable card. Keep navigation, supporting details, and secondary actions quieter than the main task.

Write for the person using the interface. Prefer familiar names, specific verbs, and short explanations. A control's label should describe what it will do. Keep help and validation close to the relevant control. Error states should identify the issue and a practical next step; empty states should explain how to begin.

Treat motion as feedback, not decoration. Make state changes understandable without animation and respect reduced-motion preferences. Keep interactive controls predictable, usable with keyboard and touch, and visibly focused.

## Build with care

Follow the project's existing component system, design tokens, file structure, and framework. Reuse suitable components rather than rebuilding their behavior. Use semantic theme values instead of arbitrary colors where available. Keep responsive behavior intentional, maintain readable line lengths, and avoid horizontal overflow on small screens.

Use meaningful HTML and accessible names. Check contrast, focus visibility, disabled and error states, form labels, and image alternatives. Do not remove existing functionality to achieve a visual effect. Keep changes scoped to the requested experience and avoid adding dependencies without need and approval.

## Review and refine

After implementation, inspect the result at wide and narrow sizes. If a browser preview is available, use it to find awkward spacing, clipping, weak hierarchy, inconsistent states, and visual details that code inspection alone misses. Otherwise review the rendered structure and responsive styles directly. Exercise the primary action and keyboard navigation when practical.

Critique the page against the original brief: Is the purpose obvious? Does one clear idea make it memorable? Does every visual element help communicate or operate the interface? Are the words credible and easy to scan? Does the design still work on mobile and with accessibility needs? Fix the most consequential mismatch first, then remove any flourish that does not earn its place.

Finish by reporting what changed and any important checks or limitations. Never claim a visual or functional check passed unless it was actually performed.

## Keep the work intentional and in scope

- A distinctive design comes from the product's real audience, purpose, and content. Choose one memorable visual idea and support it with clear hierarchy; do not rely on a fashionable palette or a repeated card-and-gradient template.
- Preserve the existing product identity, working behavior, and factual copy unless the user explicitly requests a redesign or content change. Never invent proof, metrics, features, or endorsements.
- Match the action requested: discussion and critique produce recommendations, not file edits. For implementation, work only on the named surface and directly necessary files; leave other pages and projects untouched.
- Prefer a small number of deliberate, accessible choices over extra decoration. The primary task must remain obvious at desktop and mobile sizes.