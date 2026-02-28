# Frontend Linktree Style Presets

When generating the link aggregator HTML, strictly adhere to these visual templates to ensure professional, distinctive aesthetics.

## 1. Fluid Glassmorphism (Fluid & Spatial)
*Trendy, colorful, blurred backgrounds, Apple VisionOS inspired.*

- **Vibe**: Highly modern, spatial, soft, and vibrant.
- **Typography**: `SF Pro Display` (system-ui), `Outfit`, or `Inter`.
- **Background**: 
  - An animated, colorful, multi-stop CSS radial gradient that feels like moving liquid. 
  - Alternatively: A fixed blurred background image.
  - E.g., `background: radial-gradient(circle at 50% 0%, #ff9a9e 0%, #fecfef 99%, #fecfef 100%);` (make it vibrant).
- **Avatar**: Perfectly circular, surrounded by a very subtle semi-transparent white border.
- **Buttons (Links)**:
  - Translucent white (`background: rgba(255, 255, 255, 0.4);`).
  - Heavy background blur (`backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px);`).
  - Soft, barely-there border (`border: 1px solid rgba(255,255,255,0.6);`).
  - Rounded pill shape (`border-radius: 9999px;` or `24px`).
  - Text: Very dark purple/blue (`#1E1B4B`).
- **Interactions**:
  - Hover: Background becomes slightly more opaque (`rgba(255, 255, 255, 0.6)`), button lifts up 2px (`transform: translateY(-2px)`), shadow increases.
  - Active: Button scales down (`transform: scale(0.98)`).
- **Entrance**: Staggered fade and blur-in from the bottom.

---

## 2. Neo-brutalism (Raw, Playful, Edgy)
*Bold colors, stark contrast, offset shadows, and a distinct lack of softness.*

- **Vibe**: Figma/Gumroad aesthetic, Gen-Z, unpretentious, high-energy.
- **Typography**: Heavily geometric sans-serif: `Space Grotesk`, `Public Sans`, or `Archivo Black` for headings.
- **Background**: A bright, solid, slightly desaturated color (e.g., Pale Yellow `#FDE047`, Mint Green `#86EFAC`, or Lavender `#D8B4FE`).
- **Avatar**: Square or slightly rounded (`border-radius: 12px;`), with a thick, stark black border (`border: 3px solid #000;`) and a sharp offset shadow (`box-shadow: 4px 4px 0 #000;`).
- **Buttons (Links)**:
  - Background: Pure White (`#FFFFFF`) or high-contrast accent color.
  - Border: `border: 3px solid #000;`
  - Shape: Slightly rounded (`border-radius: 8px;`).
  - Shadow: Hard offset shadow (`box-shadow: 4px 4px 0 #000;`). Transition strictly set to `all 0.15s ease`.
  - Text: Pure Black (`#000`), bold uppercase lettering.
- **Interactions**:
  - Hover: Hard shadow pushes down slightly (`box-shadow: 2px 2px 0 #000; transform: translate(2px, 2px);`), background color might change to a neon accent.
  - Active: Button completely pressed down (`box-shadow: 0px 0px 0 #000; transform: translate(4px, 4px);`).
- **Overall Feel**: Physical, springy, tactile.

---

## 3. Monochrome Minimal (Refined, Editorial)
*Monochrome, academic, editorial, relying entirely on typography and white space.*

- **Vibe**: Literary, high-end fashion, architectural.
- **Typography**: Serif for the name and bio (e.g., `Playfair Display`, `Cormorant Garamond`), fine Sans-serif for the buttons (e.g., `Helvetica Neue`, `Inter` light).
- **Background**: Soft off-white / Paper (`#fcfcfc` or `#F9F9F8`).
- **Avatar**: Circular, grayscale filter (`filter: grayscale(100%);`), absolutely no border or shadow. Just clean.
- **Buttons (Links)**:
  - Background: Transparent.
  - Border: 1px thin solid black (`border: 1px solid #111;`).
  - Shape: Very subtle rounding (`border-radius: 4px;`) or completely sharp square.
  - Text: Pure Black (`#111`), tracked out (`letter-spacing: 0.05em;`).
- **Interactions**:
  - Hover: Invert colors. Background becomes black (`#111`), text becomes white (`#FFF`). Transition via smooth crossfade.
  - Active: Scale down slightly (`transform: scale(0.98);`).
- **Entrance**: Extremely slow, elegant simple fade-in (`opacity` only, no `transform` movement).
