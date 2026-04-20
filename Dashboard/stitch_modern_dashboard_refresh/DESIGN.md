# Design System Document

## 1. Overview & Creative North Star: "Clinical Serenity"
This design system moves away from the cluttered, high-anxiety aesthetic of traditional medical software. Our Creative North Star is **Clinical Serenity**. We treat data as a high-end editorial piece—prioritizing legibility, breathing room, and a sense of architectural calm. 

The system breaks the "standard dashboard" mold by replacing rigid grid lines with **Tonal Layering**. By using subtle shifts in background values and intentional asymmetry, we create a workspace that feels less like a database and more like a curated sanctuary for healthcare professionals.

## 2. Colors & Surface Philosophy
The palette is rooted in deep, authoritative teals and calming, atmospheric blues. 

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to section off content. Boundaries must be defined solely through background color shifts. For example, a card should not have a border; it should be a `surface-container-lowest` element sitting on a `surface-container-low` background.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. We use the Material tiers to define depth:
*   **Base Layer:** `surface` (#f8f9ff) – The primary canvas.
*   **Sectioning:** `surface-container-low` (#eff4ff) – Use for large background areas or grouping related modules.
*   **Interactive/Elevated:** `surface-container-lowest` (#ffffff) – Reserved for the most important cards or data entry points to make them "pop" against the tinted background.

### The "Glass & Gradient" Rule
To elevate the dashboard beyond a flat utility, incorporate Glassmorphism for floating overlays (e.g., patient quick-view modals) using `surface_variant` with a 60% opacity and a 20px backdrop-blur. 
*   **Signature Textures:** For primary actions or hero stats, use a subtle linear gradient from `primary` (#003633) to `primary_container` (#134e4a) at a 135-degree angle. This adds a "jewel-toned" depth that flat teal cannot achieve.

## 3. Typography: The Editorial Scale
We utilize **Inter** to maintain a modern, clinical precision. The hierarchy is designed to feel like a high-end medical journal.

*   **Display & Headlines:** Use `display-md` for primary metrics (e.g., Patient Heart Rate). Reduce letter-spacing by -0.02em to create a sophisticated, "tight" editorial look.
*   **Titles:** Use `title-lg` in `on_surface` for section headers. Ensure there is significant whitespace (at least 32px) above every title to allow the eye to rest.
*   **Body & Labels:** Use `body-md` for general information. For auxiliary data or metadata, use `label-md` in `on_surface_variant` (#404847) to create a clear visual hierarchy without needing different font weights.

## 4. Elevation & Depth
Depth in this design system is achieved through **Tonal Layering** rather than structural lines.

*   **The Layering Principle:** Stacking is the primary tool for organization. A `surface-container-highest` navigation element should sit atop a `surface-container` dashboard. This creates a natural "lift."
*   **Ambient Shadows:** When an element must "float" (like a dropdown or modal), use an extra-diffused shadow: `box-shadow: 0 12px 40px rgba(11, 28, 48, 0.06);`. The shadow is tinted with `on_surface` to look like natural ambient light, never pure black.
*   **The "Ghost Border" Fallback:** If a container requires a boundary for accessibility, use a "Ghost Border": `outline_variant` (#bfc8c6) at **15% opacity**.
*   **Glassmorphism:** Use semi-transparent layers for the dark sidebar. A sidebar in `primary` with a slight transparency allowing the background teal to bleed through creates a premium, integrated feel.

## 5. Components

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary_container`), `DEFAULT` (8px) rounded corners. Use `on_primary` white text. 
*   **Secondary:** `secondary_container` fill with `on_secondary_container` text. No border.
*   **Tertiary:** Ghost style. Text only in `primary`.

### Cards & Modules
*   **Execution:** Forbid the use of divider lines. Separate content using the Spacing Scale (e.g., 24px vertical padding).
*   **Style:** Use `surface-container-lowest` with a `DEFAULT` (8px) or `md` (12px) corner radius.

### Input Fields
*   **Style:** Use `surface_container_high` for the input fill. Do not use an outline in the default state. 
*   **Focus State:** Transition the background to `surface` and add a 2px "Ghost Border" in `secondary`.

### Medical-Specific Components
*   **Vitals Strips:** Use `secondary_fixed_dim` for light blue accent backgrounds behind vital charts to signify "active monitoring."
*   **Status Chips:** Use high-contrast pairings like `error_container` with `on_error_container` for critical alerts. The chips should be `full` rounded (pills).

## 6. Do's and Don'ts

### Do:
*   **Embrace Asymmetry:** Align key patient data to a generous left margin while allowing secondary charts to float with more breathing room on the right.
*   **Use High-Quality Iconography:** Use light-weight (2px stroke) icons. Ensure they are consistently colored in `primary` or `secondary` to maintain the brand's professional tone.
*   **Prioritize Whitespace:** If a screen feels "busy," increase the padding between containers rather than adding borders or lines.

### Don't:
*   **No High-Contrast Borders:** Never use a 100% opaque border. It breaks the "Clinical Serenity" and creates visual "noise."
*   **No Pure Greys:** All neutrals should be slightly tinted with blue or teal (using our Surface tokens) to keep the dashboard feeling "expensive" and custom.
*   **No Default Shadows:** Avoid the standard "drop shadow" look. If it doesn't look like a soft, ambient glow, it's too heavy.