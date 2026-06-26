# TerraPeek Frontend Engineering Specification (FES)

Version: 1.0

Status: Active

Project: TerraPeek

Last Updated: YYYY-MM-DD

---

# Document Purpose

This document is the complete engineering specification for the TerraPeek frontend.

It serves as the single source of truth for:

* Frontend Architecture
* Technology Stack
* Dependencies
* Folder Structure
* Design System
* Design Tokens
* Component Library
* Feature Architecture
* State Management
* Routing
* Styling
* Performance
* Accessibility
* AI Code Generation Rules

Every frontend implementation must follow this specification.

If implementation and documentation disagree, this document is considered correct.

---

# Project Overview

TerraPeek is a modern web application inspired by GeoGuessr.

Players are placed into a random real-world location and must determine where they are using available visual clues.

The frontend is responsible for:

* Rendering the user interface.
* Displaying maps and street imagery.
* Managing local UI state.
* Collecting user interactions.
* Rendering server responses.
* Providing a responsive and accessible experience.

The frontend must never contain business logic.

Business logic belongs exclusively to the backend.

---

# Frontend Goals

The frontend must be:

* Production Ready
* Scalable
* Modular
* Type Safe
* Responsive
* Accessible
* Performant
* Maintainable
* Reusable
* AI Friendly

The codebase should resemble software maintained by a professional engineering team.

---

# Engineering Principles

Every implementation must follow these principles.

## Single Responsibility

Every file should have one responsibility.

Avoid files that perform multiple unrelated tasks.

---

## Separation of Concerns

Business Logic

↓

Services

UI Logic

↓

Components

Application State

↓

Store

Remote State

↓

TanStack Query

Styling

↓

SCSS Modules

Configuration

↓

Constants

---

## Reusability

Build reusable components before feature-specific components.

Never duplicate existing UI.

---

## Predictability

The same interaction should always produce the same behavior.

---

## Consistency

Consistency is preferred over cleverness.

When multiple solutions exist, choose the one that aligns with existing project patterns.

---

# Frontend Technology Stack

## Core

Framework

React

Language

TypeScript

Build Tool

Vite

Package Manager

npm

Styling

SCSS

CSS Modules

---

## Routing

React Router

---

## State Management

Zustand

Local UI State

TanStack Query

Remote Server State

---

## HTTP Client

Axios

---

## Validation

React Hook Form

Zod

---

## Animation

Framer Motion

---

## Maps

Leaflet

React Leaflet

---

## UI Components

shadcn/ui

Lucide React

---

## Notifications

React Toastify

---

## Utility Libraries

clsx

date-fns

uuid

---

# Dependency Rules

Every dependency added to the project must satisfy at least one of the following.

* Improves maintainability.
* Improves accessibility.
* Reduces duplicated code.
* Solves a production problem.
* Is actively maintained.
* Has strong community support.

Avoid unnecessary dependencies.

Never install a library to solve a problem that can reasonably be solved using existing project tools.

---

# Development Dependencies

Required development tools include:

TypeScript

ESLint

Prettier

Sass

TypeScript ESLint

eslint-config-prettier

eslint-plugin-react-hooks

eslint-plugin-react-refresh

Husky

lint-staged

Commitlint

---

# Project Folder Structure

frontend/

```
public/

src/

    api/

    assets/

    components/

    constants/

    features/

    hooks/

    layouts/

    pages/

    router/

    services/

    store/

    styles/

    types/

    utils/

    App.tsx

    main.tsx
```

---

# Folder Responsibilities

Every folder must have a clearly defined responsibility.

No folder should become a dumping ground for unrelated code.

Detailed folder specifications are defined later in this document.

---

# Architectural Layers

The frontend follows a layered architecture.

Presentation Layer

↓

Feature Layer

↓

Service Layer

↓

API Layer

↓

Backend

Components must never bypass architectural layers.

---

# Design Philosophy

TerraPeek should feel like a modern web application rather than a traditional browser game.

Characteristics

Minimal

Clean

Responsive

Professional

Fast

Accessible

The interface should support gameplay instead of competing with it.

The map and street imagery remain the visual focus.

---

# Styling Philosophy

The project uses:

SCSS

*

CSS Modules

*

Design Tokens

*

shadcn/ui

Global CSS should be minimized.

Every component owns its styles.

Hardcoded visual values are prohibited.

All styling decisions must originate from design tokens.

---

# Design Token Philosophy

Every visual value used throughout the application must be defined as a design token.

Examples include:

Colors

Typography

Spacing

Shadows

Border Radius

Animation

Breakpoints

Opacity

Z-Index

Components must never contain raw visual values.

The complete design token specification is defined later in this document.

---

# Component Philosophy

All reusable UI is built on top of shadcn/ui primitives.

Component hierarchy

shadcn Primitive

↓

TerraPeek UI Component

↓

Feature Component

↓

Page

Primitive components should never be modified directly.

Extend through composition instead.

---

# AI Engineering Rules

This project is optimized for AI-assisted development.

Claude, GPT, Codex, Cursor, and similar tools must follow these rules:

* Respect the documented architecture.
* Never invent folder structures.
* Never invent design values.
* Never duplicate components.
* Prefer composition over inheritance.
* Use existing abstractions before creating new ones.
* Follow naming conventions exactly.
* Never bypass project architecture for convenience.
* Update documentation before introducing new architectural patterns.

---

# Document Structure

The remainder of this specification is organized into the following chapters:

1. Frontend Folder Structure
2. Technology Stack
3. Dependency Specification
4. SCSS Architecture
5. Design System
6. Design Tokens
7. Component Library
8. Feature Architecture
9. State Management
10. Routing
11. API Layer
12. Forms & Validation
13. Performance
14. Accessibility
15. Testing Strategy
16. AI Coding Standards
17. Code Review Checklist
18. Frontend Roadmap

Each chapter should be treated as an extension of this engineering specification.

No implementation may contradict the rules defined within this document.
  

  # Chapter 3 — Dependency Specification

Version: 1.0

Status: Active

---

# Purpose

This chapter defines every frontend dependency that is officially approved for TerraPeek.

The objectives are to:

* Standardize the frontend technology stack.
* Prevent dependency duplication.
* Ensure long-term maintainability.
* Improve AI-generated code consistency.
* Avoid unnecessary package installations.
* Keep bundle size optimized.

No frontend dependency should be introduced without updating this document.

---

# Dependency Philosophy

Every dependency must satisfy at least one of the following:

* Solves a production problem.
* Improves developer productivity.
* Improves accessibility.
* Improves maintainability.
* Is actively maintained.
* Has strong community support.
* Is tree-shakable where applicable.

Avoid dependencies that duplicate existing functionality.

Prefer native browser APIs whenever practical.

---

# Dependency Approval Process

Before installing a new package, verify:

* Is this problem already solved by an existing dependency?
* Is the package actively maintained?
* Is it compatible with the current React version?
* Does it increase bundle size significantly?
* Does it improve the project architecture?

If any answer is uncertain, the dependency should not be added until reviewed.

---

# Core Dependencies

These dependencies are mandatory.

| Package    | Purpose         | Required |
| ---------- | --------------- | -------- |
| react      | UI Framework    | Yes      |
| react-dom  | React Rendering | Yes      |
| typescript | Type Safety     | Yes      |
| vite       | Build Tool      | Yes      |

These packages form the foundation of the frontend.

Replacing them requires an architectural decision.

---

# Routing

Approved Package

React Router

Responsibilities

* Route Definitions
* Protected Routes
* Lazy Loading
* Nested Layouts
* Dynamic Routing
* Navigation

Rules

Never implement custom routing.

Always use React Router.

All pages must be registered through the central routing configuration.

---

# Styling

Approved Packages

Sass

CSS Modules

Responsibilities

* Global Styling
* Design Tokens
* Component Styling
* Responsive Utilities
* Mixins
* Themes

Rules

Never use inline styles unless dynamic calculations require them.

Every component owns its own SCSS module.

Global styles are reserved only for:

* Reset
* Typography
* Theme Variables
* Utility Classes

---

# UI Components

Approved Library

shadcn/ui

Responsibilities

* Accessible Components
* Dialogs
* Buttons
* Inputs
* Selects
* Tables
* Dropdowns
* Popovers
* Tooltips

Rules

Never edit shadcn source files directly.

Wrap or compose components when customization is required.

Always preserve accessibility.

---

# Icons

Approved Library

Lucide React

Responsibilities

* Navigation Icons
* Action Icons
* Status Icons
* Game Icons

Rules

Only one icon library is allowed.

Icons should inherit text color.

Do not mix icon libraries.

---

# HTTP Client

Approved Package

Axios

Responsibilities

* API Requests
* Authentication Headers
* Interceptors
* Request Cancellation
* Timeout Handling

Rules

Never call fetch() directly.

Every API request must go through the shared Axios instance.

---

# Remote Server State

Approved Package

TanStack Query

Responsibilities

* Data Fetching
* Server State
* Mutations
* Cache Management
* Background Refetching
* Optimistic Updates

Rules

Never store API responses inside Zustand.

Server state belongs exclusively to TanStack Query.

---

# Client State

Approved Package

Zustand

Responsibilities

* Authentication State
* Theme
* Current Game
* Settings
* Temporary UI State

Rules

Zustand must never store server state.

Only store information that belongs entirely to the client.

---

# Form Management

Approved Packages

React Hook Form

Zod

Responsibilities

* Form State
* Validation
* Error Messages
* Type Safety

Rules

Never manually validate forms.

Never duplicate validation logic.

Always use Zod schemas.

---

# Animation

Approved Package

Framer Motion

Responsibilities

* Page Transitions
* Modals
* Score Animation
* Loading States
* Reveal Animations
* List Animations

Rules

Animations should enhance usability.

Avoid decorative animations.

Animation duration should reference design tokens.

---

# Maps

Approved Packages

Leaflet

React Leaflet

Responsibilities

* Guess Map
* Markers
* Zoom
* Bounds
* Distance Visualization

Rules

No Google Maps dependency.

Map interactions must remain smooth.

Markers should be configurable.

---

# Notifications

Approved Package

React Toastify

Responsibilities

* Success Messages
* Error Messages
* Information
* Warnings

Rules

Do not use browser alerts.

Notifications should be concise.

---

# Date Utilities

Approved Package

date-fns

Responsibilities

* Date Formatting
* Relative Time
* Countdown Calculations

Rules

Avoid manual date calculations.

Avoid Moment.js.

---

# Utility Libraries

Approved Packages

clsx

uuid

Responsibilities

clsx

* Conditional Class Names

uuid

* Temporary Client IDs

Rules

Use only when necessary.

---

# Future Dependencies

The following packages are approved if future features require them.

Socket.IO Client

Purpose

Multiplayer

---

React Virtual

Purpose

Large Lists

---

Fuse.js

Purpose

Client-side Search

---

Recharts

Purpose

Statistics Dashboard

---

React Joyride

Purpose

Application Tour

---

Workbox

Purpose

Progressive Web App

---

# Development Dependencies

Approved Development Packages

TypeScript

ESLint

Prettier

Sass

eslint-config-prettier

eslint-plugin-react-hooks

eslint-plugin-react-refresh

TypeScript ESLint

Husky

lint-staged

Commitlint

Responsibilities

* Code Quality
* Formatting
* Git Hooks
* Commit Validation

---

# Dependency Installation Rules

Dependencies should be grouped logically.

Core

Routing

Styling

Forms

State

Utilities

Maps

Development

Avoid installing unrelated packages together.

Each installation should correspond to a milestone.

---

# Dependency Update Policy

Packages should remain reasonably up to date.

Avoid unnecessary upgrades during active feature development.

Major version upgrades require:

* Compatibility Review
* Migration Review
* Regression Testing

---

# Bundle Optimization Rules

Avoid duplicate libraries.

Use tree-shakable imports.

Prefer lightweight alternatives.

Remove unused dependencies immediately.

Analyze bundle size before introducing heavy packages.

---

# Deprecated Libraries

The following libraries are not approved.

Redux

Reason

Project complexity does not justify it.

---

Moment.js

Reason

Large bundle size.

---

Bootstrap

Reason

Conflicts with custom design system.

---

Material UI

Reason

Conflicts with shadcn design philosophy.

---

jQuery

Reason

Not compatible with modern React architecture.

---

styled-components

Reason

Project standardizes on SCSS Modules.

---

Tailwind CSS

Reason

TerraPeek uses SCSS as its styling system.

---

# AI Engineering Rules

AI coding assistants must follow these rules.

Never install a package without checking this specification.

Never introduce duplicate functionality.

Never replace approved libraries.

Always use existing dependencies before suggesting new ones.

If a dependency is missing, update this document first.

Never generate code that relies on an unapproved package.

Never bypass shared utilities.

Always use the centralized architecture.

---

# Acceptance Criteria

This chapter is complete when:

* Every approved dependency is documented.
* Every dependency has a defined responsibility.
* Every dependency includes usage rules.
* Future dependencies are documented.
* Deprecated libraries are listed.
* AI coding rules are established.
* No package in package.json lacks documentation in this specification.
# Chapter 4 — SCSS Architecture

Version: 1.0

Status: Active

---

# Purpose

This chapter defines the complete SCSS architecture for TerraPeek.

The objectives are:

* Maintain consistency across the application.
* Eliminate duplicated styles.
* Create a scalable styling architecture.
* Support future themes.
* Support AI-assisted development.
* Keep component styles isolated.

SCSS is the only styling solution used by TerraPeek.

No alternative styling approach may be introduced without updating this specification.

---

# Styling Philosophy

TerraPeek uses the following styling architecture.

React

↓

CSS Modules

↓

SCSS

↓

Design Tokens

↓

CSS Variables (Generated)

↓

Browser

Every styling decision originates from the design token system.

Components consume semantic design tokens instead of hardcoded values.

---

# Styling Stack

The frontend styling stack consists of:

SCSS

*

CSS Modules

*

Design Tokens

*

CSS Variables

*

shadcn/ui

These technologies work together.

No additional styling library should be introduced.

---

# SCSS Directory Structure

src/

styles/

```
abstracts/

    _variables.scss

    _colors.scss

    _spacing.scss

    _typography.scss

    _radius.scss

    _shadow.scss

    _breakpoints.scss

    _layout.scss

    _animation.scss

    _opacity.scss

    _z-index.scss

    _mixins.scss

    _functions.scss

    _theme.scss

base/

    _reset.scss

    _globals.scss

    _typography.scss

    _utilities.scss

vendors/

themes/

    light.scss

    dark.scss

index.scss
```

---

# Abstracts

The abstracts folder contains reusable styling logic.

Abstracts never generate CSS.

They only define:

Variables

Functions

Mixins

Maps

Design Tokens

---

# Base

The base folder generates global CSS.

Allowed files

Reset

Typography

Globals

Utilities

Nothing feature-specific belongs here.

---

# Vendors

Reserved for third-party style overrides.

Examples

Leaflet

Toastify

Future Packages

Avoid modifying vendor styles unless absolutely necessary.

---

# Themes

Each theme contains only token mappings.

Themes never define component styling.

Example

Primary Color

↓

Blue

or

Purple

or

Green

The Button component never changes.

Only the theme values change.

---

# index.scss

This is the only global stylesheet imported by React.

Responsibilities

Import abstracts

Import base styles

Import themes

Export CSS variables

Components must never import individual SCSS files.

---

# CSS Module Architecture

Every React component owns its styles.

Example

Button/

Button.tsx

Button.module.scss

index.ts

The SCSS module exists only for that component.

No component may modify another component's styles.

---

# Global Styling Rules

Global CSS is restricted.

Allowed

Reset

Typography

CSS Variables

Utility Classes

Scrollbar

Body

HTML

Theme

Selection

Not Allowed

Cards

Buttons

Forms

Inputs

Tables

Navigation

Dialogs

Feature Layouts

Every reusable UI component owns its own styles.

---

# Component Styling Rules

Every component must:

Own one SCSS module.

Reference design tokens.

Avoid global selectors.

Avoid nested styling beyond three levels.

Avoid excessive selector specificity.

Avoid !important.

---

# Naming Convention

CSS Classes

Use kebab-case.

Correct

button

button-primary

score-card

game-header

Incorrect

ButtonPrimary

Button_Primary

ButtonPrimaryActive

---

# Module Naming

Every SCSS module follows this format.

ComponentName.module.scss

Examples

Button.module.scss

Navbar.module.scss

ScoreCard.module.scss

GuessMap.module.scss

Leaderboard.module.scss

---

# SCSS Variable Rules

Never define variables inside components.

Variables belong exclusively inside

styles/abstracts

Components consume variables.

They never create them.

---

# CSS Variable Strategy

SCSS variables generate CSS variables.

Example Architecture

SCSS Token

↓

CSS Variable

↓

Component

This allows future runtime theme switching.

---

# Mixins

Mixins are used only for reusable styling patterns.

Allowed

Responsive Breakpoints

Flex Helpers

Grid Helpers

Accessibility

Text Truncation

Hover Helpers

Focus Ring

Transitions

Animation Helpers

Not Allowed

Button Styling

Card Styling

Feature Styling

Business Logic

---

# Functions

Functions should only perform calculations.

Examples

Spacing Conversion

Opacity

Color Manipulation

Responsive Helpers

Never create functions that generate complete UI.

---

# Responsive Design

All media queries must use centralized mixins.

Incorrect

@media (...)

Correct

@include tablet

@include desktop

@include mobile

Breakpoint values belong to design tokens.

---

# Layout Rules

Pages define layout.

Components define appearance.

A Card component should never decide page spacing.

A Page should never style Card internals.

---

# Z-Index Rules

Never write numeric z-index values.

Incorrect

z-index: 999;

Correct

z-index: $z-modal;

Every layer must originate from design tokens.

---

# Color Rules

Never use raw colors.

Incorrect

color: #2563EB;

Correct

color: $color-primary;

---

# Typography Rules

Never use raw font sizes.

Incorrect

font-size: 18px;

Correct

font-size: $font-body-lg;

---

# Spacing Rules

Never use arbitrary spacing.

Incorrect

padding: 19px;

Correct

padding: $space-lg;

Spacing must always come from the spacing scale.

---

# Border Radius Rules

Incorrect

border-radius: 13px;

Correct

border-radius: $radius-lg;

---

# Shadow Rules

Incorrect

box-shadow: 0 5px 14px rgba(...);

Correct

box-shadow: $shadow-card;

---

# Animation Rules

Animation durations must use tokens.

Incorrect

transition: 247ms;

Correct

transition: $transition-normal;

---

# Nesting Rules

Maximum nesting depth

Three Levels

Deep nesting is prohibited.

Use additional classes instead.

---

# Selector Rules

Prefer classes.

Avoid element selectors.

Avoid ID selectors.

Avoid universal selectors except reset.

---

# Specificity Rules

Keep selector specificity low.

Do not chain unnecessary selectors.

Avoid overriding styles with stronger selectors.

Prefer component composition.

---

# Utility Classes

Utility classes should remain minimal.

Allowed

Screen Reader Only

Hidden

Visually Hidden

Text Truncate

Container

Flex Helpers

Spacing utilities are prohibited.

They encourage inconsistent layouts.

---

# Animation Architecture

Animations should be reusable.

Examples

Fade

Slide

Scale

Collapse

Reveal

Success

Error

Loading

Animations belong inside abstracts.

---

# Theme Switching

Theme switching must occur by changing CSS variables.

Components should not detect themes.

Components consume semantic values only.

---

# shadcn Integration

shadcn components remain unmodified.

Customization occurs through:

Composition

Variants

Wrapper Components

SCSS Modules

Never edit generated shadcn files directly.

---

# Performance Guidelines

Avoid expensive selectors.

Avoid repaint-heavy animations.

Prefer transform over position changes.

Prefer opacity over display toggling when animating.

Avoid unnecessary CSS recalculations.

---

# AI Engineering Rules

AI-generated code must follow these rules.

Never create inline styles unless runtime calculations require them.

Never introduce new global CSS.

Never hardcode colors.

Never hardcode spacing.

Never hardcode typography.

Never hardcode border radius.

Never hardcode shadows.

Never hardcode transitions.

Always create a SCSS module for every reusable component.

Always consume design tokens.

Always keep styles encapsulated.

Never duplicate styling logic.

Never modify another component's SCSS module.

Never edit shadcn source files.

Always extend through wrappers.

---

# Acceptance Criteria

A styling implementation is considered complete only if:

Every component owns its styles.

No hardcoded visual values exist.

All visual values originate from design tokens.

No inline styles exist without justification.

No duplicated styling exists.

No excessive selector specificity exists.

No styling leaks between components.

Theme switching requires no component changes.

SCSS modules remain isolated.

The architecture supports future expansion without restructuring.

# Chapter 5 — Design Tokens

Version: 1.0

---

# 5.1 Color System

## Purpose

The TerraPeek color system establishes a unified visual language across the application.

Colors communicate meaning.

They must never be used arbitrarily.

Every color belongs to one of three layers.

Primitive Colors

↓

Semantic Colors

↓

Component Colors

React components always consume semantic colors.

---

# Primitive Color Palette

Primitive colors are the raw color values.

Components must never reference these directly.

---

## Blue

```scss
$blue-50:  #EFF6FF;
$blue-100: #DBEAFE;
$blue-200: #BFDBFE;
$blue-300: #93C5FD;
$blue-400: #60A5FA;
$blue-500: #3B82F6;
$blue-600: #2563EB;
$blue-700: #1D4ED8;
$blue-800: #1E40AF;
$blue-900: #1E3A8A;
$blue-950: #172554;
```

---

## Slate

```scss
$slate-50:  #F8FAFC;
$slate-100: #F1F5F9;
$slate-200: #E2E8F0;
$slate-300: #CBD5E1;
$slate-400: #94A3B8;
$slate-500: #64748B;
$slate-600: #475569;
$slate-700: #334155;
$slate-800: #1E293B;
$slate-900: #0F172A;
$slate-950: #020617;
```

---

## Green

```scss
$green-50:  #F0FDF4;
$green-100: #DCFCE7;
$green-200: #BBF7D0;
$green-300: #86EFAC;
$green-400: #4ADE80;
$green-500: #22C55E;
$green-600: #16A34A;
$green-700: #15803D;
$green-800: #166534;
$green-900: #14532D;
```

---

## Amber

```scss
$amber-50: #FFFBEB;
$amber-100:#FEF3C7;
$amber-200:#FDE68A;
$amber-300:#FCD34D;
$amber-400:#FBBF24;
$amber-500:#F59E0B;
$amber-600:#D97706;
$amber-700:#B45309;
$amber-800:#92400E;
```

---

## Red

```scss
$red-50: #FEF2F2;
$red-100:#FEE2E2;
$red-200:#FECACA;
$red-300:#FCA5A5;
$red-400:#F87171;
$red-500:#EF4444;
$red-600:#DC2626;
$red-700:#B91C1C;
$red-800:#991B1B;
$red-900:#7F1D1D;
```

---

## White

```scss
$white: #FFFFFF;
```

---

## Black

```scss
$black: #000000;
```

---

# Semantic Colors

Semantic colors are the only colors that components may use.

---

## Primary

```scss
$color-primary: $blue-600;
$color-primary-hover: $blue-700;
$color-primary-active: $blue-800;
```

---

## Background

```scss
$background-primary: $white;
$background-secondary: $slate-50;
$background-tertiary: $slate-100;
```

---

## Surface

```scss
$surface-primary: $white;
$surface-secondary: $slate-50;
$surface-elevated: $white;
```

---

## Text

```scss
$text-primary: $slate-900;
$text-secondary: $slate-600;
$text-muted: $slate-500;
$text-inverse: $white;
```

---

## Borders

```scss
$border-primary: $slate-200;
$border-secondary: $slate-300;
$border-focus: $blue-600;
```

---

## Success

```scss
$success: $green-600;
$success-background: $green-50;
```

---

## Warning

```scss
$warning: $amber-500;
$warning-background: $amber-50;
```

---

## Error

```scss
$error: $red-600;
$error-background: $red-50;
```

---

## Disabled

```scss
$disabled-bg: $slate-100;
$disabled-text: $slate-400;
$disabled-border: $slate-200;
```

---

## Overlay

```scss
$overlay: rgba(2,6,23,0.55);
```

---

# Game-Specific Colors

Correct Guess

```scss
$guess-correct: $green-600;
```

Incorrect Guess

```scss
$guess-incorrect: $red-600;
```

Player Guess Marker

```scss
$guess-marker: $blue-600;
```

Actual Location Marker

```scss
$actual-marker: $green-600;
```

Distance Line

```scss
$distance-line: $red-500;
```

Leaderboard Gold

```scss
$leaderboard-gold: #FBBF24;
```

Leaderboard Silver

```scss
$leaderboard-silver: #94A3B8;
```

Leaderboard Bronze

```scss
$leaderboard-bronze: #B45309;
```

---

# Light Theme

```scss
$theme-background: $background-primary;

$theme-surface: $surface-primary;

$theme-text: $text-primary;

$theme-border: $border-primary;

$theme-primary: $color-primary;
```

---

# Dark Theme

```scss
$theme-background: $slate-950;

$theme-surface: $slate-900;

$text-primary: $slate-50;

$text-secondary: $slate-300;

$border-primary: $slate-700;

$color-primary: $blue-500;
```

---

# Color Rules

Components never use primitive colors.

Components always use semantic colors.

Hardcoded HEX values are prohibited outside design token files.

New semantic colors require updating this specification.

---

# 5.2 Typography

## Font Family

Primary

```scss
$font-primary:
"Inter",
system-ui,
-apple-system,
BlinkMacSystemFont,
"Segoe UI",
sans-serif;
```

Monospace

```scss
$font-mono:
"JetBrains Mono",
"Fira Code",
monospace;
```

---

# Font Weights

```scss
$font-thin:100;
$font-extra-light:200;
$font-light:300;
$font-regular:400;
$font-medium:500;
$font-semibold:600;
$font-bold:700;
$font-extra-bold:800;
```

Only these weights are allowed.

---

# Font Sizes

```scss
$font-xs:12px;
$font-sm:14px;
$font-md:16px;
$font-lg:18px;
$font-xl:20px;
$font-2xl:24px;
$font-3xl:30px;
$font-4xl:36px;
$font-5xl:48px;
$font-6xl:60px;
```

---

# Heading Tokens

```scss
$heading-display:$font-6xl;

$heading-h1:$font-5xl;

$heading-h2:$font-4xl;

$heading-h3:$font-3xl;

$heading-h4:$font-2xl;

$heading-h5:$font-xl;

$heading-h6:$font-lg;
```

---

# Body Tokens

```scss
$body-lg:$font-lg;

$body-md:$font-md;

$body-sm:$font-sm;

$caption:$font-xs;
```

---

# Button Typography

```scss
$button-font-size:$font-md;

$button-font-weight:$font-semibold;
```

---

# Input Typography

```scss
$input-font-size:$font-md;

$input-font-weight:$font-regular;
```

---

# Leaderboard Typography

```scss
$leaderboard-rank:$font-3xl;

$leaderboard-score:$font-lg;
```

---

# Timer Typography

```scss
$timer-font-size:$font-2xl;

$timer-font-weight:$font-bold;

$timer-font-family:$font-mono;
```

---

# Score Typography

```scss
$score-font-size:$font-4xl;

$score-font-weight:$font-bold;
```

---

# Line Heights

```scss
$line-tight:1.2;

$line-normal:1.5;

$line-relaxed:1.7;
```

---

# Letter Spacing

```scss
$tracking-tight:-0.03em;

$tracking-normal:0;

$tracking-wide:0.03em;
```

---

# Typography Rules

* Maximum two font families.
* Use Inter everywhere except timers and numeric counters.
* Use JetBrains Mono only for countdowns, scores where alignment matters, coordinates, and developer-facing information.
* Never use more than three font weights on a single page.
* Avoid all-uppercase text except badges or very short labels.
* Body text should default to 16px with a 1.5 line height.
* Headings should scale consistently using the heading tokens.
* Typography values must never be hardcoded in components.

---

# AI Engineering Rules

Claude, Codex, GPT, Cursor, and all AI coding assistants must:

* Never introduce new HEX colors.
* Never invent font sizes.
* Never invent font weights.
* Never invent semantic colors.
* Always reference semantic color tokens.
* Always reference typography tokens.
* Never bypass the design token system.
* Update this specification before adding any new token.

# 5.3 Spacing & Layout

Version: 1.0

---

# Purpose

Spacing establishes visual hierarchy.

Layouts establish structure.

Every page, component and feature must use the same spacing scale.

No arbitrary spacing values are permitted.

---

# Spacing Philosophy

TerraPeek follows an **8-point design system**.

Small adjustments use 4px increments.

Major layouts use 8px increments.

Never invent spacing values.

---

# Base Spacing Scale

```scss
$space-0: 0;
$space-1: 4px;
$space-2: 8px;
$space-3: 12px;
$space-4: 16px;
$space-5: 20px;
$space-6: 24px;
$space-8: 32px;
$space-10: 40px;
$space-12: 48px;
$space-16: 64px;
$space-20: 80px;
$space-24: 96px;
$space-32: 128px;
```

---

# Semantic Spacing Tokens

```scss
$page-padding: $space-8;

$section-gap: $space-16;

$card-padding: $space-6;

$card-gap: $space-4;

$form-gap: $space-5;

$button-gap: $space-2;

$input-padding-x: $space-4;

$input-padding-y: $space-3;

$modal-padding: $space-8;

$navbar-padding: $space-4;

$sidebar-padding: $space-5;

$list-gap: $space-3;

$grid-gap: $space-6;

$table-cell-padding: $space-4;

$toast-padding: $space-4;
```

---

# Container Widths

```scss
$container-xs: 480px;

$container-sm: 640px;

$container-md: 768px;

$container-lg: 1024px;

$container-xl: 1280px;

$container-2xl: 1440px;

$container-full: 100%;
```

---

# Maximum Content Width

```scss
$content-max-width: 1440px;
```

Every page should center its content.

---

# Navigation Dimensions

```scss
$navbar-height: 72px;

$sidebar-width: 280px;

$sidebar-collapsed-width: 80px;

$footer-height: 64px;
```

---

# Game Layout Tokens

```scss
$hud-height: 88px;

$guess-map-width: 360px;

$guess-map-height: 260px;

$street-view-min-height: 600px;

$leaderboard-width: 380px;
```

---

# Responsive Breakpoints

```scss
$mobile: 480px;

$tablet: 768px;

$laptop: 1024px;

$desktop: 1280px;

$wide: 1440px;

$ultrawide: 1920px;
```

---

# Responsive Mixins

```scss
@mixin mobile

@mixin tablet

@mixin laptop

@mixin desktop

@mixin wide
```

Never write media queries manually.

---

# Grid System

```scss
$grid-columns: 12;

$grid-gap: $space-6;
```

Large layouts should use CSS Grid.

Small layouts should use Flexbox.

---

# Layout Rules

Pages control layout.

Components control appearance.

Feature folders control composition.

---

# AI Rules

Never use raw spacing values.

Never use hardcoded widths.

Never create custom breakpoints.

Always use semantic spacing tokens.

---

# 5.4 Borders, Radius & Shadows

---

# Border Width

```scss
$border-none: 0;

$border-thin: 1px;

$border-medium: 2px;

$border-thick: 3px;
```

---

# Border Radius

```scss
$radius-none: 0;

$radius-xs: 4px;

$radius-sm: 6px;

$radius-md: 10px;

$radius-lg: 14px;

$radius-xl: 20px;

$radius-2xl: 28px;

$radius-full: 9999px;
```

---

# Semantic Radius

```scss
$button-radius: $radius-md;

$card-radius: $radius-lg;

$modal-radius: $radius-xl;

$input-radius: $radius-md;

$badge-radius: $radius-full;

$avatar-radius: $radius-full;
```

---

# Border Tokens

```scss
$border-default: 1px solid $border-primary;

$border-focus: 2px solid $color-primary;

$border-error: 1px solid $error;

$border-success: 1px solid $success;

$border-disabled: 1px solid $disabled-border;
```

---

# Shadow System

```scss
$shadow-none: none;

$shadow-xs:
0 1px 2px rgba(15,23,42,.04);

$shadow-sm:
0 2px 4px rgba(15,23,42,.06);

$shadow-md:
0 6px 12px rgba(15,23,42,.08);

$shadow-lg:
0 12px 24px rgba(15,23,42,.12);

$shadow-xl:
0 20px 40px rgba(15,23,42,.15);

$shadow-modal:
0 32px 64px rgba(15,23,42,.24);

$shadow-focus:
0 0 0 4px rgba(37,99,235,.20);
```

---

# Semantic Shadows

```scss
$card-shadow: $shadow-sm;

$dropdown-shadow: $shadow-lg;

$modal-shadow: $shadow-modal;

$button-shadow: $shadow-none;

$tooltip-shadow: $shadow-md;
```

---

# Rules

Never hardcode shadows.

Never invent border radius.

Never create inconsistent border widths.

---

# 5.5 Motion & Interaction

---

# Motion Philosophy

Animations communicate state.

Animations never exist for decoration.

Every animation should improve usability.

---

# Duration Tokens

```scss
$duration-instant: 75ms;

$duration-fast: 150ms;

$duration-normal: 250ms;

$duration-slow: 350ms;

$duration-extra-slow: 500ms;
```

---

# Easing Tokens

```scss
$ease-linear: linear;

$ease-standard:
cubic-bezier(.2,.8,.2,1);

$ease-in:
cubic-bezier(.4,0,1,1);

$ease-out:
cubic-bezier(0,0,.2,1);

$ease-in-out:
cubic-bezier(.4,0,.2,1);

$ease-bounce:
cubic-bezier(.34,1.56,.64,1);
```

---

# Transition Tokens

```scss
$transition-fast:
all $duration-fast $ease-standard;

$transition-normal:
all $duration-normal $ease-standard;

$transition-slow:
all $duration-slow $ease-standard;
```

---

# Opacity Tokens

```scss
$opacity-hidden: 0;

$opacity-disabled: .45;

$opacity-hover: .85;

$opacity-overlay: .55;

$opacity-loading: .65;

$opacity-visible: 1;
```

---

# Z-Index Layers

```scss
$z-base: 0;

$z-content: 10;

$z-header: 100;

$z-sidebar: 200;

$z-dropdown: 300;

$z-popover: 400;

$z-sticky: 500;

$z-overlay: 900;

$z-modal: 1000;

$z-toast: 1100;

$z-tooltip: 1200;

$z-loading: 1300;
```

---

# Motion Presets

Hover

```scss
$hover-transition:
transform $duration-fast $ease-standard;
```

Modal

```scss
$modal-transition:
all $duration-normal $ease-out;
```

Toast

```scss
$toast-transition:
all $duration-fast $ease-standard;
```

Page

```scss
$page-transition:
opacity $duration-normal $ease-standard;
```

---

# Interactive States

Every interactive component must support

Default

Hover

Active

Focused

Disabled

Loading

Error (if applicable)

Success (if applicable)

---

# Hover Rules

Hover should never move components more than

```scss
2px
```

Scaling should never exceed

```scss
1.02
```

---

# Focus Rules

Every interactive element must have

Visible focus ring

Keyboard support

Focus shadow

No outline removal without replacement

---

# AI Engineering Rules

Never hardcode animation durations.

Never invent easing curves.

Never hardcode z-index.

Never use arbitrary opacity values.

Always use transition tokens.

Always use semantic shadows.

Always use semantic borders.

Always use semantic radius values.

Never bypass the interaction system.

# 5.6 Component Tokens

Version: 1.0

---

# Purpose

Component Tokens define the visual characteristics shared by reusable UI components.

Unlike semantic design tokens, these values are component-specific.

Every reusable component must derive its dimensions, spacing, typography, shadows, borders and animations from this specification.

Components must never invent their own dimensions.

---

# Component Philosophy

Design Tokens

↓

Semantic Tokens

↓

Component Tokens

↓

Reusable Components

↓

Feature Components

↓

Pages

Every reusable component references Component Tokens.

---

# Button Tokens

## Heights

```scss
$button-height-sm: 36px;

$button-height-md: 44px;

$button-height-lg: 52px;
```

---

## Horizontal Padding

```scss
$button-padding-x-sm: $space-3;

$button-padding-x-md: $space-5;

$button-padding-x-lg: $space-6;
```

---

## Vertical Padding

```scss
$button-padding-y-sm: $space-2;

$button-padding-y-md: $space-3;

$button-padding-y-lg: $space-4;
```

---

## Typography

```scss
$button-font-size-sm: $font-sm;

$button-font-size-md: $font-md;

$button-font-size-lg: $font-lg;

$button-font-weight: $font-semibold;
```

---

## Border Radius

```scss
$button-radius: $radius-md;
```

---

## Gap

```scss
$button-icon-gap: $space-2;
```

---

## Transition

```scss
$button-transition: $transition-fast;
```

---

## Shadow

```scss
$button-shadow: $shadow-none;
```

---

# Card Tokens

## Padding

```scss
$card-padding-sm: $space-4;

$card-padding-md: $space-6;

$card-padding-lg: $space-8;
```

---

## Border Radius

```scss
$card-radius: $radius-lg;
```

---

## Border

```scss
$card-border: $border-default;
```

---

## Shadow

```scss
$card-shadow: $shadow-sm;
```

---

## Gap

```scss
$card-gap: $space-4;
```

---

# Input Tokens

## Height

```scss
$input-height: 48px;
```

---

## Padding

```scss
$input-padding-x: $space-4;

$input-padding-y: $space-3;
```

---

## Border

```scss
$input-border: $border-default;
```

---

## Radius

```scss
$input-radius: $radius-md;
```

---

## Font

```scss
$input-font-size: $font-md;
```

---

## Placeholder

```scss
$input-placeholder-color: $text-muted;
```

---

## Focus

```scss
$input-focus-shadow: $shadow-focus;
```

---

# Textarea Tokens

```scss
$textarea-min-height: 140px;

$textarea-padding: $space-4;

$textarea-radius: $radius-md;
```

---

# Select Tokens

```scss
$select-height: 48px;

$select-radius: $radius-md;

$select-padding: $space-4;
```

---

# Checkbox Tokens

```scss
$checkbox-size: 20px;

$checkbox-radius: $radius-xs;
```

---

# Dialog / Modal Tokens

## Width

```scss
$modal-sm: 420px;

$modal-md: 640px;

$modal-lg: 900px;

$modal-xl: 1200px;
```

---

## Padding

```scss
$modal-padding: $space-8;
```

---

## Radius

```scss
$modal-radius: $radius-xl;
```

---

## Overlay

```scss
$modal-overlay: $overlay;
```

---

## Shadow

```scss
$modal-shadow: $shadow-modal;
```

---

# Dropdown Tokens

```scss
$dropdown-width: 240px;

$dropdown-radius: $radius-lg;

$dropdown-shadow: $shadow-lg;

$dropdown-padding: $space-3;
```

---

# Tooltip Tokens

```scss
$tooltip-radius: $radius-sm;

$tooltip-padding: $space-2;

$tooltip-shadow: $shadow-md;
```

---

# Avatar Tokens

```scss
$avatar-sm: 32px;

$avatar-md: 40px;

$avatar-lg: 56px;

$avatar-xl: 72px;
```

---

# Badge Tokens

```scss
$badge-height: 28px;

$badge-radius: $radius-full;

$badge-padding: $space-3;
```

---

# Table Tokens

```scss
$row-height: 56px;

$table-cell-padding: $space-4;

$table-header-height: 64px;
```

---

# Toast Tokens

```scss
$toast-width: 360px;

$toast-radius: $radius-lg;

$toast-padding: $space-4;
```

---

# Guess Map Tokens

```scss
$guess-map-width: 360px;

$guess-map-height: 260px;

$guess-map-radius: $radius-lg;

$guess-map-shadow: $shadow-lg;
```

---

# Street View Tokens

```scss
$street-view-radius: $radius-xl;

$street-view-min-height: 600px;
```

---

# Game HUD Tokens

```scss
$hud-height: 88px;

$hud-padding: $space-5;

$hud-gap: $space-6;

$hud-radius: $radius-lg;
```

---

# Leaderboard Tokens

```scss
$leaderboard-width: 380px;

$leaderboard-radius: $radius-lg;

$leaderboard-padding: $space-5;

$leaderboard-gap: $space-4;
```

---

# Skeleton Tokens

```scss
$skeleton-radius: $radius-md;

$skeleton-animation: $transition-normal;
```

---

# Component Rules

Every reusable component must consume Component Tokens.

No reusable component may define its own:

Height

Padding

Radius

Shadow

Typography

Transition

---

# 5.7 SCSS Implementation Rules

---

# Directory Rules

Every reusable component must follow:

```text
Component/

Component.tsx

Component.module.scss

index.ts
```

---

# Styling Rules

Each SCSS module should contain only styles for its own component.

Cross-component styling is prohibited.

---

# Import Rules

Components must never import individual abstract files.

Always import

```scss
@use "@/styles/index.scss" as *;
```

---

# Selector Rules

Allowed

Class Selectors

Pseudo Classes

Pseudo Elements

Nested Selectors (Maximum 3 Levels)

Forbidden

ID Selectors

Element Selectors (except reset)

!important

Global Overrides

---

# Nesting

Maximum depth

```text
3
```

Beyond this, create additional classes.

---

# Variable Rules

Never write:

```scss
padding:16px;
```

Always write:

```scss
padding:$card-padding-md;
```

---

# Responsive Rules

Media queries are forbidden.

Always use project mixins.

Example

```scss
@include tablet {

}
```

---

# Animation Rules

Only predefined transition tokens may be used.

Never invent animation timings.

---

# Theme Rules

Never hardcode colors.

Always consume semantic tokens.

---

# Global Rules

Global CSS is restricted to:

Reset

Typography

Theme Variables

Utilities

Everything else belongs inside CSS Modules.

---

# Performance Rules

Prefer

transform

opacity

Avoid

top

left

width

height

for animations.

---

# 5.8 AI Engineering Rules

---

# General Rules

AI-generated code must strictly follow this engineering specification.

Documentation is considered the source of truth.

---

# Component Rules

Before creating a new component:

1. Check if a similar component already exists.

2. Reuse existing components whenever possible.

3. Only create new components when composition is insufficient.

---

# Styling Rules

AI must never

Invent colors

Invent spacing

Invent typography

Invent shadows

Invent border radius

Invent transitions

Invent breakpoints

Invent z-index values

Invent component dimensions

---

# Token Rules

Every visual value must originate from

Design Tokens

↓

Component Tokens

↓

Component

No exceptions.

---

# Architecture Rules

AI must never

Bypass folder structure

Move business logic into UI

Duplicate reusable components

Modify shadcn primitives

Break CSS Module isolation

---

# Naming Rules

Files

PascalCase

Hooks

camelCase

Variables

Semantic Names

SCSS Classes

kebab-case

---

# Dependency Rules

Only approved packages listed in Chapter 3 may be used.

Never install additional dependencies without updating the specification.

---

# Code Quality Rules

Generated code must satisfy:

Strict TypeScript

No any

No duplicated logic

Small reusable functions

Meaningful variable names

Consistent formatting

Accessibility compliance

Responsive behavior

---

# Definition of Done

A generated feature is considered complete only if:

✓ Uses approved dependencies

✓ Uses design tokens

✓ Uses component tokens

✓ Uses CSS Modules

✓ Uses shadcn/ui correctly

✓ Uses semantic HTML

✓ Supports accessibility

✓ Supports responsive layouts

✓ Passes linting

✓ Introduces no undocumented architectural decisions

---

# Final Engineering Principle

The goal of TerraPeek is not simply to generate working code.

The goal is to generate **consistent, maintainable, production-grade code** regardless of whether it is written by a human developer or an AI coding assistant.

Whenever there is uncertainty, the AI should prioritize:

1. Consistency
2. Reusability
3. Simplicity
4. Accessibility
5. Maintainability
6. Performance

Correct architecture is always preferred over the shortest implementation.
# 5.9 Component State System

Version: 1.0

Status: Active

---

# Purpose

This chapter defines the universal interaction states shared by all interactive components within TerraPeek.

A component's appearance is defined by Design Tokens and Component Tokens.

A component's behavior is defined by the Component State System.

Every interactive component must implement these states consistently.

This ensures users experience predictable interactions across the application.

---

# State Philosophy

Every interactive component communicates its current status through visual feedback.

A component should never leave the user wondering:

* Is this clickable?
* Is this loading?
* Is this disabled?
* Did my action succeed?
* Is this focused?

Every interaction should produce immediate and meaningful feedback.

---

# Universal Component States

Every interactive component must support the following states whenever applicable.

Default

↓

Hover

↓

Focused

↓

Active

↓

Loading

↓

Disabled

↓

Success

↓

Error

Not every component requires Success or Error states, but every component must support Default, Hover, Focus, Active and Disabled.

---

# 1. Default State

Purpose

Represents the normal appearance of the component.

Requirements

* Fully interactive.
* Accessible.
* Uses default semantic tokens.
* No emphasis beyond its intended hierarchy.

---

# 2. Hover State

Purpose

Indicates that the component is interactive.

Hover should feel responsive but subtle.

Requirements

* Cursor changes to pointer where appropriate.
* Transition uses project motion tokens.
* Background, border or elevation may change.
* Component movement must remain minimal.

Rules

Maximum translate distance

```scss id="h83r8u"
2px
```

Maximum scale

```scss id="lv6m8v"
1.02
```

Hover must never:

* Shift surrounding layouts.
* Change component dimensions.
* Trigger unrelated animations.

---

# 3. Focus State

Purpose

Supports keyboard navigation and accessibility.

Requirements

* Clearly visible focus indicator.
* Uses focus design tokens.
* Must be visible in both light and dark themes.
* Must not rely solely on color.

Rules

Never remove the browser outline without replacing it with an accessible alternative.

Focus must remain visible until focus is lost.

---

# 4. Active State

Purpose

Represents an active press or selection.

Requirements

* Immediate visual feedback.
* Short duration.
* Distinct from hover.

Examples

Buttons

↓

Pressed

Tabs

↓

Selected

Navigation

↓

Current Page

Map Marker

↓

Selected Marker

---

# 5. Disabled State

Purpose

Indicates the component cannot currently be interacted with.

Requirements

* Visually distinct.
* Cursor indicates non-interactive state.
* No hover animation.
* No click interaction.
* Reduced emphasis.

Disabled components must still remain readable.

---

# 6. Loading State

Purpose

Indicates work is currently being performed.

Requirements

* Prevent duplicate interactions.
* Preserve layout dimensions.
* Display loading indicator.

Loading should never cause buttons or inputs to resize.

Examples

Button

↓

Spinner replaces icon

Table

↓

Skeleton Rows

Page

↓

Skeleton Layout

Image

↓

Placeholder

Map

↓

Loading Overlay

---

# 7. Success State

Purpose

Communicates successful completion.

Examples

Form Submitted

Guess Correct

Profile Updated

Friend Request Sent

Requirements

* Brief confirmation.
* Accessible color usage.
* Optional success animation.
* Never require manual dismissal unless necessary.

---

# 8. Error State

Purpose

Communicates unsuccessful operations.

Requirements

* Explain the problem.
* Explain how to recover.
* Highlight affected component.
* Preserve user input whenever possible.

Never display technical error messages directly to users.

---

# State Priority

When multiple states exist simultaneously, use the following priority.

Loading

↓

Disabled

↓

Error

↓

Success

↓

Active

↓

Focused

↓

Hover

↓

Default

Example

A loading button ignores hover.

A disabled input ignores focus styling.

An error input still displays focus when selected.

---

# Transition Rules

State transitions must use project transition tokens.

Allowed transitions

Fade

Scale

Elevation

Border Color

Background Color

Opacity

Forbidden transitions

Width

Height

Margin

Padding

Layout Position

Animations should never cause layout shifts.

---

# Cursor Rules

Default

```scss id="cxgqsz"
cursor: default;
```

Interactive

```scss id="1psrtt"
cursor: pointer;
```

Disabled

```scss id="waz5es"
cursor: not-allowed;
```

Text Input

```scss id="e1c8kh"
cursor: text;
```

Loading

Cursor should remain appropriate to the context and avoid implying additional interaction.

---

# Interactive Feedback Rules

Every user action must produce feedback within approximately 100 milliseconds.

Examples

Button

↓

Hover

↓

Immediate Response

Input

↓

Focus

↓

Visible Ring

Guess Submission

↓

Loading

↓

Result Animation

Settings Saved

↓

Success Toast

Users should never question whether their interaction was registered.

---

# Accessibility Requirements

Every state must remain distinguishable without relying exclusively on color.

Support

Keyboard Navigation

Screen Readers

Focus Visibility

Reduced Motion

High Contrast Themes

Interactive elements must remain usable with keyboard-only navigation.

---

# Motion Rules

Animations should support state changes rather than decorate them.

State transitions should feel:

* Fast
* Natural
* Consistent
* Predictable

Avoid:

* Flashing
* Bouncing
* Excessive Rotation
* Long Delays
* Infinite Animations (unless intentionally indicating progress)

---

# Component State Matrix

| Component        | Default |      Hover     |    Focus   | Active | Disabled |  Loading |  Success |   Error  |
| ---------------- | :-----: | :------------: | :--------: | :----: | :------: | :------: | :------: | :------: |
| Button           |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    |     ✓    |     ✓    | Optional |
| Input            |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    | Optional | Optional |     ✓    |
| Textarea         |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    | Optional | Optional |     ✓    |
| Select           |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    | Optional | Optional |     ✓    |
| Checkbox         |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    |    No    |    No    |     ✓    |
| Radio            |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    |    No    |    No    |     ✓    |
| Card (Clickable) |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    |    No    |    No    |    No    |
| Dialog           |    ✓    |       No       | Focus Trap |   No   |    No    | Optional |    No    |    No    |
| Dropdown         |    ✓    |        ✓       |      ✓     |    ✓   |    No    |    No    |    No    |    No    |
| Tooltip          | Visible |       No       |     No     |   No   |    No    |    No    |    No    |    No    |
| Toast            |    ✓    | Pause on Hover |     No     |  Close |    No    | Optional |     ✓    |     ✓    |
| Guess Marker     |    ✓    |        ✓       |      ✓     |    ✓   |    No    |    No    |    No    |    No    |
| Map Controls     |    ✓    |        ✓       |      ✓     |    ✓   |     ✓    |    No    |    No    |    No    |

---

# AI Engineering Rules

AI-generated components must implement every required state defined in this specification.

AI must never:

* Omit focus states.
* Omit disabled behavior.
* Invent custom interaction states.
* Use inconsistent transition timings.
* Change component size between states.
* Remove accessibility features.

When uncertain, AI should prefer consistency with the existing Component State System over introducing new interaction patterns.

---

# Acceptance Criteria

A component is considered production-ready only if:

* Every required state is implemented.
* State transitions use approved motion tokens.
* Accessibility requirements are satisfied.
* Focus remains visible.
* Loading preserves layout.
* Disabled prevents interaction.
* Error and success states communicate meaningful feedback.
* No state introduces unexpected layout shifts.

---

# Final Principle

The Component State System ensures that every interaction in TerraPeek feels predictable, responsive, and accessible.

Users should never need to learn how a new component behaves.

If they understand one interactive component, they should intuitively understand them all.
