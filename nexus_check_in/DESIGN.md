# Design System Strategy: The Precision Architect

## 1. Overview & Creative North Star
This design system is built on the philosophy of **"The Precision Architect."** In an attendance context, time and presence are absolute. Our goal is to transform the mundane act of "checking in" into a premium ceremony of clarity and professional authority.

We move beyond the "generic app" aesthetic by embracing **High-End Editorial** principles: intentional asymmetry, dramatic typographic scales, and a rejection of traditional containment. Instead of boxing users into rigid grids, we use breathing room and tonal depth to guide the eye. This system feels less like a utility and more like a high-end tool for a modern workforce.

---

## 2. Colors: The Tonal Foundation
The palette uses a deep, authoritative blue anchored by a sophisticated hierarchy of grays. We define space through light and tone, not through lines.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning. Boundaries must be defined solely through background color shifts. For example, a `surface-container-low` section sitting on a `surface` background creates a natural edge that feels integrated rather than forced.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine paper. 
- **Base Layer:** `surface` (#f8f9fb).
- **Secondary Content:** `surface-container-low` (#f3f4f6).
- **Interactive Cards:** `surface-container-lowest` (#ffffff).
- **Active/Highlighted Elements:** `surface-container-high` (#e7e8ea).

### The "Glass & Gradient" Rule
To elevate the experience, the QR scanner and floating action buttons should utilize **Glassmorphism**. Use semi-transparent `surface-container-lowest` with a `backdrop-filter: blur(20px)`. 

For main CTAs, use a subtle "Soul Gradient":
- **Linear Gradient:** `primary` (#00236f) to `primary_container` (#1e3a8a). This adds a three-dimensional depth that flat colors cannot replicate.

---

## 3. Typography: The Editorial Voice
We use a dual-font strategy to balance character with technical precision.

*   **Display & Headlines (Manrope):** Geometric, modern, and authoritative. Use `display-lg` and `headline-md` for high-impact screens (e.g., the current time or "Welcome back" messages).
*   **Body & Labels (Inter):** Highly legible and neutral. Used for data-heavy sections like logs, lists, and settings.

**Typographic Intent:** 
- Use `display-sm` for the QR clock-in timer to emphasize the passage of time.
- Use `label-sm` with 0.05em letter-spacing for metadata to give it a "technical report" aesthetic.

---

## 4. Elevation & Depth: Tonal Layering
In this design system, shadows are an exception, not the rule. We prioritize **Tonal Layering** to convey hierarchy.

*   **The Layering Principle:** Depth is achieved by "stacking." Place a `surface-container-lowest` card on a `surface-container-low` background. The shift from #f3f4f6 to #ffffff creates a soft, natural lift.
*   **Ambient Shadows:** For floating elements (like the floating QR trigger), use an extra-diffused shadow:
    - `box-shadow: 0 12px 32px rgba(25, 28, 30, 0.06);` 
    - The shadow color must be a tinted version of `on-surface`, never a pure black.
*   **The "Ghost Border":** If a border is required for accessibility on extremely light backgrounds, use `outline-variant` at **15% opacity**. 100% opaque borders are strictly forbidden.

---

## 5. Components

### The Sculpted Button
- **Primary:** `primary` background with `on_primary` text. Use `xl` (1.5rem) roundedness for a pill-shaped, premium feel.
- **Secondary:** No background. Use a `surface-container-high` background only on hover. This keeps the layout airy.

### The Signature Card
- **Structure:** Use `surface-container-lowest` with `lg` (1rem) corner radius.
- **Separation:** Forbid the use of divider lines. Separate content using vertical white space (8px or 16px) or by nesting a `surface-container-low` block inside the card for metadata.

### QR Scanner Viewport
- **Style:** Instead of a simple square, use a glassmorphic overlay. The area outside the scan zone should be `surface-dim` at 60% opacity with a heavy blur.
- **Corners:** Use the `primary` color only for the corner brackets of the scanner, using `md` roundedness.

### Attendance Chips
- **Success (Checked-in):** Use `secondary_container` with `on_secondary_container` text. 
- **Late/Warning:** Use `tertiary_fixed` with `on_tertiary_fixed_variant` for a sophisticated "alert" that isn't jarring.

### Input Fields
- **Style:** Use "Soft Fill" instead of "Outlined." Use `surface-container-high` as the background with a `none` border. 
- **Focus:** Transition the background to `primary_fixed` and add a 2px "Ghost Border" of `primary` at 20% opacity.

---

## 6. Do's and Don'ts

### Do
*   **Do** use asymmetrical layouts for headers. Place the user's avatar slightly offset from the headline to create an editorial feel.
*   **Do** use `manrope` for all numerical data. It reads as more modern and precise.
*   **Do** leverage "Negative Space as a Feature." If a screen feels crowded, increase the padding to the `xl` scale.

### Don't
*   **Don't** use standard 1px dividers. If you need to separate list items, use a 4px gap and a subtle background shift.
*   **Don't** use pure black (#000000) for text. Always use `on_surface` or `on_surface_variant` to maintain the high-end tonal balance.
*   **Don't** use sharp corners. Every interactive element must have at least a `sm` (0.25rem) radius to feel approachable and modern.