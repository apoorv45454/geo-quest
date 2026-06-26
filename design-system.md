# TerraPeek Frontend Design System

Version: 2.0

Document Type: Engineering Design Specification (EDS)

Status: Active

Last Updated: YYYY-MM-DD

---

# 1. Purpose

This document defines the design philosophy, user experience principles, interaction patterns, accessibility standards, and visual language of TerraPeek.

It is **not** responsible for defining colors, typography values, spacing values, shadows, breakpoints, or other implementation details. Those belong exclusively in **design-tokens.md**.

This document answers one question:

> **"How should TerraPeek feel?"**

Every UI component, page, interaction, animation, and future feature must align with this specification.

---

# 2. Design Vision

TerraPeek is not intended to look like a traditional browser game.

It should feel like a polished, modern web application with game mechanics.

The user should experience:

* Confidence
* Simplicity
* Speed
* Focus
* Exploration
* Discovery

The interface should disappear into the background, allowing the gameplay and map exploration to remain the primary focus.

---

# 3. Design Goals

The frontend must be:

* Consistent
* Minimal
* Responsive
* Accessible
* Predictable
* Fast
* Scalable
* Reusable
* Maintainable
* AI-friendly

Every screen should appear as though it was built by the same engineering team.

---

# 4. Core Design Principles

## 4.1 Simplicity

Prefer fewer UI elements over additional controls.

If a feature can be understood without explanation, it is preferred.

---

## 4.2 Consistency

The same interaction should always produce the same result.

Buttons should always behave identically.

Cards should always follow the same layout.

Animations should never differ without purpose.

Users should never have to relearn an interaction.

---

## 4.3 Hierarchy

Visual hierarchy should be created using:

* spacing
* typography
* alignment
* grouping

Never rely solely on colors.

---

## 4.4 Progressive Disclosure

Only display information when it becomes relevant.

Avoid overwhelming users with options.

Example:

Do not display advanced statistics before a game has ended.

---

## 4.5 Purposeful Motion

Every animation must communicate something.

Allowed purposes include:

* State change
* Navigation
* Loading
* Success
* Error
* Attention

Animations must never exist purely for decoration.

---

# 5. User Experience Philosophy

TerraPeek should always prioritize the following:

Gameplay

↓

Exploration

↓

Feedback

↓

Visual Polish

The player should never struggle to understand:

* where they are
* what to do next
* why something happened

---

# 6. Information Architecture

Every screen should contain:

Primary Action

Secondary Actions

Supporting Information

Navigation

Status

The primary action should always be visually dominant.

---

# 7. Component Philosophy

The application should be built using reusable components.

Each component must have:

One responsibility.

One purpose.

One API.

Avoid creating feature-specific UI when a reusable component can solve the problem.

---

# 8. Component Composition

Components should be built in layers.

Primitive Components

↓

Shared Components

↓

Feature Components

↓

Pages

Primitive Components come from shadcn/ui.

Shared Components belong to TerraPeek.

Feature Components belong to individual modules.

Pages should only compose components.

Pages should never contain reusable UI logic.

---

# 9. shadcn/ui Philosophy

shadcn/ui is the foundation of the design system.

Rules:

Never modify shadcn source directly.

Extend components instead.

Wrap components when custom behavior is required.

Preserve accessibility provided by shadcn.

Custom TerraPeek styling should be applied through wrappers and SCSS modules.

---

# 10. Responsive Design Philosophy

Design mobile-first.

Layouts should adapt instead of simply shrinking.

Components should gracefully reorganize based on available space.

No horizontal scrolling should exist except where explicitly intended.

---

# 11. Accessibility Philosophy

Accessibility is mandatory.

Every interactive element must support:

Keyboard Navigation

Focus Indicators

Screen Readers

Proper Labels

Semantic HTML

Every page should remain usable without a mouse.

---

# 12. Navigation Philosophy

Navigation should always answer:

Where am I?

Where can I go?

How do I return?

Users should never feel lost.

Navigation should remain predictable throughout the application.

---

# 13. Forms Philosophy

Forms should:

Guide users.

Prevent mistakes.

Provide immediate validation.

Explain errors clearly.

Never erase user input unnecessarily.

---

# 14. Feedback Philosophy

Every user action should generate feedback.

Examples:

Button Click

Loading Spinner

Toast

Animation

Progress Indicator

Success Message

Error Message

Users should never wonder whether an action succeeded.

---

# 15. Error Handling Philosophy

Errors should always:

Explain what happened.

Explain why.

Explain what the user can do next.

Never expose technical implementation details.

Never display raw stack traces.

---

# 16. Loading Philosophy

Avoid blank screens.

Every asynchronous operation should display meaningful progress.

Skeletons are preferred over spinners for page loading.

---

# 17. Empty States

Every page must define an empty state.

An empty state should contain:

Context

Explanation

Primary Action

Optional Illustration

Empty pages should never appear broken.

---

# 18. Notification Philosophy

Notifications should be:

Short

Actionable

Informative

Non-intrusive

Avoid excessive notifications.

Use notifications only when users benefit from immediate feedback.

---

# 19. Visual Density

Maintain comfortable spacing.

Avoid crowded interfaces.

Whitespace is a design element.

Do not fill empty space simply because it exists.

---

# 20. Motion Philosophy

Motion should feel:

Natural

Quick

Consistent

Subtle

Animations should never delay interaction.

If an animation slows the workflow, remove it.

---

# 21. Map Experience Philosophy

The map and street imagery are the product.

Everything else is supporting UI.

Never allow overlays, dialogs, menus, or floating panels to permanently obscure gameplay.

The player's focus should remain on exploration.

---

# 22. Performance Philosophy

Performance is a design feature.

Users should perceive the application as responsive.

Guidelines:

Lazy load pages.

Lazy load images.

Avoid unnecessary renders.

Avoid blocking animations.

Minimize layout shifts.

---

# 23. AI Code Generation Philosophy

Documentation exists primarily to guide AI-assisted development.

Claude, Codex, GPT, and other AI coding assistants should generate code that:

Matches existing patterns.

Uses existing components.

Avoids duplication.

Respects folder structure.

Uses design tokens.

Maintains consistency.

Never invent new UI patterns without updating documentation.

---

# 24. Anti-Patterns

The following are prohibited unless explicitly approved.

Hardcoded design values.

Inline styles.

Duplicate components.

Feature-specific buttons.

Multiple design languages.

Random animations.

Inconsistent spacing.

Random border radius values.

Inconsistent icon sizes.

Direct modification of shadcn primitives.

Business logic inside UI components.

Copy-pasted layouts.

Magic numbers in styling.

---

# 25. Future Evolution

The design system must support future expansion without architectural changes.

Examples:

Dark Mode

Theme Switching

Tournament Mode

Replay Mode

Spectator Mode

Achievements

Accessibility Themes

Localization

Offline Support

Progressive Web App

---

# 26. Definition of Done

A new UI feature is considered complete only if it:

Follows this design system.

Uses design tokens.

Uses existing components whenever possible.

Supports accessibility.

Works responsively.

Uses semantic HTML.

Uses consistent interactions.

Passes linting.

Matches project architecture.

Avoids duplicated UI.

Requires no undocumented design decisions.

---

# 27. AI Engineering Rules

Every AI-generated component must follow these rules.

Never invent colors.

Never invent spacing.

Never invent typography.

Never invent shadows.

Never invent animations.

Never invent breakpoints.

Never bypass shadcn primitives.

Always compose existing components before creating new ones.

If a required component does not exist, update component-library.md first.

If a new visual value is required, update design-tokens.md first.

If a new interaction pattern is required, update design-system.md first.

Documentation is the source of truth.

Code must never become the source of truth.

---

# 28. Guiding Principle

The TerraPeek frontend should feel cohesive regardless of which developer—or AI assistant—implemented a feature.

Every screen should appear to have been designed by the same team, built using the same system, and evolved under the same engineering standards.

Consistency is considered more valuable than creativity.

When in doubt, choose the solution that increases consistency.
