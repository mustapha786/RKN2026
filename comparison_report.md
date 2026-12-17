# Root-Knot Nematode Perineal Pattern — Synthetic Comparison Report

## 1. Preserved Diagnostic Features (Invariant Across All 5 Synthetic Images)

Every synthetic image was conditioned on the reference micrograph to preserve the unique species-diagnostic cuticular line signature of this nematode class:

| Feature Category | Preserved Diagnostic Specification | Taxonomic Significance |
|---|---|---|
| **Dorsal Arch** | Low-to-moderate, rounded to slightly flattened arch curving above the anal region. | Primary species-level discriminator in root-knot nematode (*Meloidogyne*) perineal patterns. |
| **Inner Dorsal Ridge** | Prominent, slightly wavy/scalloped cuticular ridge arching immediately over the anal zone. | Distinctive local ridge contour consistently anchored across all 5 synthetic specimens. |
| **Cuticular Striae** | Fine, closely spaced, predominantly continuous, smooth-to-gently-wavy concentric lines encircling the perineal region. | Spacing, continuity, and wave smoothness separate this class from coarsely zigzagged or broken/punctated species. |
| **Vulva & Anus Morphology** | Central transverse vulval slit framed by smooth pale raised oval vulval lips; small subtle anus positioned closely dorsal to upper vulval lip inside an unstriated inner zone. | Relative vulva-to-anus spacing and smooth perivulval zone shape remain invariant. |
| **Ventral & Lateral Fields** | Smooth semicircular concentric ventral arcs curving seamlessly into dorsal striae along both sides; **no prominent incised lateral lines**. | Absence of deep incised lateral lines is a key diagnostic class constraint. |
| **Microscopy Framing & Optics** | 4:3 circular transmitted brightfield/phase-contrast eyepiece field on solid black background, shallow central depth of field, subtle pink/green chromatic aberration, zero labels/text. | Maintains realistic optical domain distribution for visual QA and downstream ML training. |

---

## 2. Visual Side-by-Side Comparison

| Reference (Original) | Synthetic 1 | Synthetic 2 |
|---|---|---|
| ![Reference](images/original/00_reference_nematode_perineal_pattern.jpg) | ![Synthetic 1](images/synthetic/01_synthetic_nematode_clockwise_crisp_focus.jpg) | ![Synthetic 2](images/synthetic/02_synthetic_nematode_ccw_warm_brightfield.jpg) |
| **Baseline specimen** (1024×768, 4:3) | ~7–8° CW rotation, sharper ventral/central focus | ~7° CCW rotation, warmer brightfield, clean mount |

| Synthetic 3 | Synthetic 4 | Synthetic 5 |
|---|---|---|
| ![Synthetic 3](images/synthetic/03_synthetic_nematode_upper_left_shallow_dof.jpg) | ![Synthetic 4](images/synthetic/04_synthetic_nematode_zoom_cool_phase.jpg) | ![Synthetic 5](images/synthetic/05_synthetic_nematode_lower_right_clean_mount.jpg) |
| ~4–5% upper-left shift, shallower peripheral DoF | ~1.05× zoom, cool bluish-lavender phase-contrast | ~8–10% lower-right shift, ~7–9° CCW tilt, clean mount |

---

## 3. Summary of Applied Variation Axes

| Image | File | Rotation | Center Shift | Zoom | Lighting / Optics | Reference Slide Artifacts | Striae Micro-Variation | Diagnostic Pattern Preserved |
|---|---|---|---|---|---|---|---|---|
| **Reference** | [`00_reference_nematode_perineal_pattern.jpg`](images/original/00_reference_nematode_perineal_pattern.jpg) | Baseline (0°) | Centered | 1.0× | Cool lavender-grey brightfield/phase-contrast | Baseline (dust halos & upper-right rim fold) | Baseline | Baseline Reference |
| **Synthetic 1** | [`01_synthetic_nematode_clockwise_crisp_focus.jpg`](images/synthetic/01_synthetic_nematode_clockwise_crisp_focus.jpg) | ~7–8° CW | Centered | 1.0× | Reference tone, crisper ventral/central focus | Rim fold removed; new faint right speck | Subtle outer ripples | Yes |
| **Synthetic 2** | [`02_synthetic_nematode_ccw_warm_brightfield.jpg`](images/synthetic/02_synthetic_nematode_ccw_warm_brightfield.jpg) | ~7° CCW | Centered | 1.0× | Warmer ivory-grey, higher ridge contrast | Fully cleaned (fresh slide mount) | Moderate lateral wave variation | Yes |
| **Synthetic 3** | [`03_synthetic_nematode_upper_left_shallow_dof.jpg`](images/synthetic/03_synthetic_nematode_upper_left_shallow_dof.jpg) | ~0° | ~4–5% upper-left | 1.0× | Shallower peripheral depth of field | Rim fold & upper-left spot removed | Subtle dorsal scalloping & outer rings | Yes |
| **Synthetic 4** | [`04_synthetic_nematode_zoom_cool_phase.jpg`](images/synthetic/04_synthetic_nematode_zoom_cool_phase.jpg) | ~0° | Centered | ~1.05× | Cooler bluish-lavender phase-contrast | Rim fold removed (faint dust kept) | Minimal (closest geometric match) | Yes |
| **Synthetic 5** | [`05_synthetic_nematode_lower_right_clean_mount.jpg`](images/synthetic/05_synthetic_nematode_lower_right_clean_mount.jpg) | ~7–9° CCW | ~8–10% lower-right | 1.0× | Brighter pale grey-white, soft upper-left roll-off | Fully cleaned (all spots & fold removed) | Re-synthesized organic ridge waves | Yes |

---

## 4. Detailed Image-by-Image Feature Breakdown

### Reference (Original) — `images/original/00_reference_nematode_perineal_pattern.jpg`
- **Features:** Low-to-moderate rounded/slightly-flattened dorsal arch; prominent slightly wavy inner dorsal ridge above small anus; central transverse vulval slit with smooth pale oval lips; fine closely spaced continuous smooth-to-gently-wavy concentric striae; smooth ventral arcs; no incised lateral lines.
- **Slide context:** Faint upper-left circular dust halo, lower-left 3-dot cluster, tiny dark dot left of vulva, and subtle tissue fold at the upper-right rim.

### Synthetic 1 — `images/synthetic/01_synthetic_nematode_clockwise_crisp_focus.jpg`
- **Variations applied:** ~7–8° clockwise rotation; focal plane shifted slightly to sharpen the central vulval slit and lower ventral concentric striae; upper-right rim tissue fold softened/removed; subtle new out-of-focus dust halo near the right edge; minor outer striae ripple variations.
- **Observed features:** Vulval slit slopes gently downward-right with crisp pink-white linear highlight; sharper inner ventral ridges; rounded dorsal arch, wavy inner dorsal ridge over anus, smooth oval lips, and absence of incised lateral lines faithfully preserved.

### Synthetic 2 — `images/synthetic/02_synthetic_nematode_ccw_warm_brightfield.jpg`
- **Variations applied:** ~7° counter-clockwise rotation; warmer neutral ivory-grey brightfield illumination with slightly higher micro-contrast along cuticular ridges; complete cleanup of reference slide artifacts (upper-left dust circle, lower-left 3-dot cluster, upper-right rim fold); subtle biological micro-variations in lateral striae undulations where dorsal and ventral lines meet.
- **Observed features:** Vulval slit tilts gently upward-right on a clean translucent mount; sharply defined wavy inner dorsal ridge and fine continuous concentric striae with delicate pink/green optical fringes; reads as a distinct individual slide preparation of the same class.

### Synthetic 3 — `images/synthetic/03_synthetic_nematode_upper_left_shallow_dof.jpg`
- **Variations applied:** Perineal center translated ~4–5% toward the upper-left inside the circular eyepiece; shallower peripheral depth of field; upper-right rim fold and upper-left dust halo removed; subtle organic differences in inner dorsal ridge scalloping and minor micro-branching in outer peripheral rings.
- **Observed features:** Noticeably off-center upper-left framing with wider soft-focus ventral/right periphery; central horizontal vulval slit, smooth oval lips, small dorsal anus, and fine concentric line spacing remain tightly aligned with the reference.

### Synthetic 4 — `images/synthetic/04_synthetic_nematode_zoom_cool_phase.jpg`
- **Variations applied:** ~5% closer magnification (~1.05× zoom) inside the circular eyepiece; cooler pale bluish-lavender phase-contrast tint with delicate cyan/magenta interference fringes and crisper ridge definition; upper-right rim tissue fold removed; minimal micro-adjustments to smooth perivulval contour and outer lateral striae.
- **Observed features:** Geometrically closest of the five to the original (retaining orientation and faint background bokeh spots), acting as a tight magnification and white-balance/phase-contrast augmentation.

### Synthetic 5 — `images/synthetic/05_synthetic_nematode_lower_right_clean_mount.jpg`
- **Variations applied:** Perineal center shifted ~8–10% toward the lower-right combined with ~7–9° counter-clockwise tilt; complete removal of all reference slide artifacts (upper-left dust circle, lower-left 3-dot cluster, tiny dark dot left of vulva, upper-right rim fold) onto a clean pale translucent grey-white mount; softer upper-left peripheral roll-off; freshly re-synthesized organic micro-undulations across individual concentric striae and inner dorsal ridge scalloping.
- **Observed features:** Most spatially distinct framing and cleanest background of the set — shows a broader sweep of fine continuous dorsal striae toward the upper-left while strictly preserving the rounded dorsal arch, smooth ventral arcs, vulva-anus proportions, and absence of incised lateral lines.

---

## 5. Generation Metadata Note
- Generated via Nano Banana image-to-image synthesis conditioned on the reference micrograph (`images/original/00_reference_nematode_perineal_pattern.jpg`) at 4:3 aspect ratio.
