> [!NOTE]
> **Nota de autoría y cambio temporal de cuenta de GitHub**
> 
> Debido a un problema técnico con la re-verificación de GitHub Education en mi cuenta principal ([@Flackiusv2](https://github.com/Flackiusv2)) —actualmente en revisión por el soporte técnico de GitHub—, las ediciones, documentación en wiki y contribuciones al proyecto a partir de la fecha se realizarán de manera temporal desde esta cuenta ([@Flackius](https://github.com/Flackius)).
> 
> Esta medida de contingencia fue coordinada y autorizada con el profesor del curso para no interrumpir el flujo de trabajo del proyecto.
> 
> * **Estudiante:**  Felipe Gaitan
> * **Correo institucional:** y.gaitan@uniandes.edu.co
> * **Cuenta principal (bloqueada):** @Flackiusv2
> * **Cuenta temporal:** @Flackius




# MS6

## 1. Value Proposition

### 1.1 Key Benefits


## 2. Colour Palette

### 2.1 Overview
<img width="1351" height="139" alt="image" src="https://github.com/user-attachments/assets/00184aa5-52c6-4094-82cb-0d9162e7bdf7" />

### 2.2 Colour Rationale

Explain the reasoning behind the selected colour palette and how the colours relate to the product's identity, purpose, and users.

### 2.3 Colour Palette

| Colour | Preview | HEX | RGB | Usage |
|---|---|---|---|---|
| Primary |  |  |  |  |
| Secondary |  |  |  |  |
| Accent |  |  |  |  |
| Background |  |  |  |  |
| Surface |  |  |  |  |
| Text |  |  |  |  |
| Success |  |  |  |  |
| Warning |  |  |  |  |
| Error |  |  |  |  |
|  |  |  |  |  |

### 2.4 Colour Usage Guidelines

Describe how each colour should and should not be used throughout the interface.

### 2.5 Accessibility

Document accessibility considerations, including contrast and readability. Temas de daltonismo

### 2.6 Semantic Colours

### 2.7 Colour Usage Guidelines


## 3. Fonts

> **Proposal Author:** Laura Martínez Galindo ([@Laura-Martinez-Galindo](https://github.com/Laura-Martinez-Galindo))  
> **Related Issues:** Sub-issue #131 (*Look for two fonts in alignment with the application's objectives*), Parent Issue #126 (*Define the fonts*).  
> **Framework & References:** Chapter 5 of the course guidebook (*se4ma.gitbook.io/book/chapter5* - SeneCare benchmark), course slides on Visual Design Elements & UI/UX rules (*Slides_7* & *Lab UI/UX*), and the `web-typography` & `typography-selector` design skills.

---

### 3.1 Overview
In accordance with Chapter 5 of the course guidebook and mobile design standards, our application adopts **strictly two typefaces**:
1. **Primary Font (Headings / Brand):** Aligns with the app's emotional identity, conveying safety, warmth, and modern empathy while commanding visual hierarchy in screen titles, navigation headers, and tool names.
2. **Secondary Font (Body / Functional UI):** Highly legible, neutral sans-serif workhorse optimized for small-screen reading, dialogues, form inputs, tooltips, and mood logs without inducing cognitive fatigue.

Below are the two evaluated proposals. Both are open-source and freely available on [Google Fonts](https://fonts.google.com/).

---

### Proposal A (Recommended): Modern Empathetic Pair (`Plus Jakarta Sans` + `Inter`)

* **Primary Font:** **Plus Jakarta Sans** (Geometric/Humanist Sans-Serif)
  * **Role:** Screen titles (H1, H2), category banners, Tool titles (*Scream Tank*, *Tear Collection*, *Achievement Jar*), and Primary Action Buttons.
  * **Selected Weights:** `SemiBold (600)` and `Bold (700)`.
  * **Rationale:** Designed with clean geometric foundations softened by humanist terminals. It projects an approachable, soothing, and supportive feel without appearing childish or overly clinical.
* **Secondary Font:** **Inter** (Neo-Grotesque Sans-Serif)
  * **Role:** Body copy, guided reflective questions (*Emotional Detective*), user-written journal entries, subtitles, settings labels, and metadata.
  * **Selected Weights:** `Regular (400)` and `Medium (500)`.
  * **Rationale:** Specifically crafted for computer and mobile screens. Features tall x-height, wide interior counters, and unambiguous glyph distinctions (`Il1`, `O0`), allowing young adults experiencing emotional distress to read effortlessly.

---

### Proposal B (Alternative): Warm Journal / Reflective Pair (`DM Serif Display` + `DM Sans`)

* **Primary Font:** **DM Serif Display** (Transitional Display Serif)
  * **Role:** Main splash headings, milestone celebration cards (*Achievement Jar*), and emotional check-in greetings.
  * **Selected Weights:** `Regular (400)`.
  * **Rationale:** Imparts a personal, literary journal atmosphere, framing emotional tracking as a dignified, private practice.
* **Secondary Font:** **DM Sans** (Geometric Sans-Serif)
  * **Role:** Body text, tool instructions, metrics, and navigation.
  * **Selected Weights:** `Regular (400)` and `Medium (500)`.
  * **Rationale:** Co-developed by Colophon Foundry as the functional companion to DM Serif, ensuring seamless structural harmony and consistent proportions across viewport sizes.

---

### 3.2 Typography Hierarchy & Android Scale

Following Material Design typography guidelines and the course's 8dp/sp spatial grid:

| Level | Role / Element | Typeface (Proposal A) | Weight | Size (sp) | Line Height (sp) | Tracking |
|---|---|---|---|---|---|---|
| **H1 - Headline Large** | Primary screen titles | Plus Jakarta Sans | Bold (700) | 28sp | 34sp | 0 |
| **H2 - Headline Medium** | Tool & card titles | Plus Jakarta Sans | SemiBold (600) | 22sp | 28sp | +0.15 |
| **H3 - Headline Small** | Section subheaders | Plus Jakarta Sans | SemiBold (600) | 18sp | 24sp | +0.15 |
| **Body Large** | Reflective questions, prompt intros | Inter | Regular (400) | 16sp | 24sp | +0.5 |
| **Body Medium** | Journal logs, descriptions | Inter | Regular (400) | 14sp | 20sp | +0.25 |
| **Label / Button** | CTA buttons, active chips | Plus Jakarta Sans | SemiBold (600) | 14sp | 20sp | +0.1 |
| **Caption / Helper** | Timestamps, micro-copy | Inter | Medium (500) | 12sp | 16sp | +0.4 |

---

### 3.3 Typography Guidelines & Accessibility
- **Measure (Line Length):** Paragraph text must not exceed 45–65 characters per line on mobile screens to respect saccadic eye jumps and prevent reading disorientation.
- **Line Height:** Body text maintains a ratio between $1.4\times$ and $1.6\times$ (e.g., 16sp text / 24sp line height) so that users do not skip lines during anxious or distracted reading sessions.
- **No Text Justification:** Text is strictly left-aligned (`text-align: left;`) to prevent irregular spacing ("rivers of white") as warned in course slides.
- **Contrast Ratios (WCAG AA):** All regular text achieves at least a 4.5:1 contrast ratio against light/dark background surfaces.


## 3. Fonts

### 3.1 Overview

### 3.2 Primary Font

### 3.3 Secondary Font

### 3.4 Typography Hierarchy

### 3.5 Font Sizes

### 3.6 Font Weights

### 3.7 Typography Guidelines


## 4. Icons

### 4.1 Overview

### 4.2 Icon Style

### 4.3 Icon Library

### 4.4 Icon Sizes

### 4.5 Main Icons

### 4.6 Icon Usage Guidelines


## 5. Mascot

### 5.1 Overview

### 5.2 Concept

### 5.3 Personality

### 5.4 Visual Characteristics

### 5.5 Expressions and Poses

### 5.6 Mascot Usage Guidelines


## 6. UI Prototype

### 6.0 First models with different design forms
Neumorphism prototype for C1:
[Interactive Prototype](https://claude.ai/code/artifact/f6162efb-9ad1-486d-8d1f-7bb16e9c7758) - Intended for mobile devices <br>
Liquid Glass prototype for C1: 
[Prototype](https://stitch.withgoogle.com/projects/7763484360592542112)

#### Validations of the first prototype

### 6.1 Overview

### 6.2 Design Principles

### 6.3 Main Screens

### 6.4 Components

### 6.5 User Interactions

### 6.6 Responsive Design

### 6.7 Prototype Link


## 7. Navigational Patterns

### 7.1 Overview

### 7.2 Navigation Structure

### 7.3 Main Navigation

### 7.4 Secondary Navigation

### 7.5 Navigation Hierarchy

### 7.6 User Flows

### 7.7 Navigation Patterns

### 7.8 Navigation Guidelines
