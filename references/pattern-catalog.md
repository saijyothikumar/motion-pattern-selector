# Motion Pattern Catalog

Self-contained snapshot of §6 from the UIUX design-engineering specification (v2.0). This bundled catalog is the working source of truth for this skill.

## §6. Layer 5 — Motion pattern catalog

Apply the baseline motion defaults in [selection-constraints.md](selection-constraints.md) before choosing a pattern. Tier-3 patterns are niche and require explicit request, approval, performance budget, and a reduced-motion fallback.
Fallback code is mandatory. Target runtime: Baseline CSS/View Transitions for `CSS`/`API`, `motion/react` for `JS`/`GES`/`PHY`.

### 6.1 Page and theme transitions (PT)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| PT-01 | Dark mode circular reveal | CSS·2 | `clip-path: circle()` from click coords (`startViewTransition`) | F2 |
| PT-02 | Theme wipe | CSS·2 | `clip-path` linear sweep | F2 |
| PT-03 | Curtain reveal | CSS·2 | Two panels translate apart | F2 |
| PT-04 | Iris opening | CSS·2 | Circle/ellipse expand (canonical radial variant of PT-01) | F2 |
| PT-05 | Diagonal mask wipe | CSS·2 | Polygon sweep | F2 |
| PT-06 | Split screen reveal | CSS·2 | Two halves apart (canonical split variant of PT-03) | F2 |
| PT-07 | Blinds transition | CSS·2 | Repeating-gradient mask or strips | F2 |
| PT-08 | Zoom through | CSS·2 | Scale + fade old/new | F2 |
| PT-09 | Shared element / container transform | API·2 | `view-transition-name` + `motion/react` `layoutId` | F2 |
| PT-10 | Crossfade blur | CSS·2 | Opacity + blur | F2 |
| PT-11 | Stack push | CSS·2 | Stacked `translateX` | F2 |
| PT-12 | Liquid page transition | GL·3 | Shader displacement / `feTurbulence` | F2 |
| PT-13 | Pixelated reveal | GL·3 | Canvas mosaic dissolve | F2 |
| PT-14 | Ripple page reveal | CSS·2 | Radial `clip-path` (variant of PT-01) | F2 |
| PT-15 | Color field transition | CSS·2 | Full-bleed color layer | F2 |
| PT-16 | Sliding panel reveal | CSS·2 | `translateX` panel + scrim | F1 |
| PT-17 | Perspective door | CSS·2 | `rotateY` + perspective | F2 |
| PT-18 | Fold and unfold | CSS·3 | `rotateX/Y` + shading | F2 |
| PT-19 | Shared axis | API·1 | View Transitions preset | F2 |
| PT-20 | Fade through | API·1 | Out-fade -> in-fade | F2 |
| PT-21 | View Transitions API | API·1 | `document.startViewTransition()` | F1 |
| PT-22 | Perspective flip | CSS·2 | `rotateY` 90 deg swap | F2 |

### 6.2 Text and typography (TY)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| TY-01 | Text decode | JS·2 | Chars resolve from random glyphs (canonical) | F1 |
| TY-02 | Text scramble | JS·2 | Scramble -> resolve (alias of TY-01) | F1 |
| TY-03 | Text disassemble | JS·3 | Per-char explode | F4 |
| TY-04 | Text assemble | JS·3 | Inverse of TY-03 | F2 |
| TY-05 | Word-by-word reveal | JS·1 | Split words, stagger opacity+Y | F2 |
| TY-06 | Staggered letter rise | JS·1 | Split chars, `translateY` + opacity | F2 |
| TY-07 | Split text reveal | JS·1 | Line `clip-path` mask + stagger (canonical) | F2 |
| TY-08 | Kinetic typography | JS·2 | Timeline-driven per-char transforms | F2 |
| TY-09 | Rolling text swap | JS·2 | Per-char `translateY` roll | F1 |
| TY-10 | Text blur-to-sharp | CSS·1 | Blur -> 0 + opacity | F1 |
| TY-11 | Text mask reveal | CSS·1 | `background-clip: text` sweep | F1 |
| TY-12 | Text flip counter | JS·2 | Per-digit `rotateX` | F1 |
| TY-13 | Variable font morph | CSS·1 | `L4-M12` note: opt-in hero display only (triggers layout); animate `font-variation-settings` | F1 |
| TY-14 | Text gradient sweep | CSS·1 | Animated `background-position` | F1 |
| TY-15 | Text liquid distortion | GL·3 | `feTurbulence` / displacement | F4 |
| TY-16 | Typewriter | JS·1 | Char reveal / `steps()` | F1 |
| TY-17 | Character cascade | JS·2 | Stagger with delay curve | F2 |
| TY-18 | Text slide replace | CSS·1 | `translateY` out/in (CSS variant of TY-09) | F1 |
| TY-19 | Number odometer | JS·2 | Digit column translate (`tabular-nums`) | F1 |
| TY-20 | Number count-up | JS·1 | Numeric interpolation (`tabular-nums`) | F0 |
| TY-21 | Split-flap counter | CSS·3 | `rotateX` halves + shading | F1 |
| TY-22 | Digit morph | JS·2 | Per-digit path/weight interpolation | F1 |
| TY-23 | Scrambled number resolve | JS·2 | Digit scramble -> settle | F1 |
| TY-24 | Animated percentage fill | JS·1 | Count-up + `scaleX`/ring fill | F0 |
| TY-25 | Animated underline tracking | CSS·1 | `L4-M12` safe: use `scaleX` pseudo-element; avoid animating `letter-spacing` | F1 |
| TY-26 | Text mask stagger | JS·2 | Per-line `clip-path` (JS variant of TY-07) | F2 |
| TY-27 | Text fragmentation | GL·3 | Per-char shatter | F4 |
| TY-28 | Text perspective reveal | CSS·2 | `rotateX` + perspective per char | F2 |

### 6.3 Buttons and magnetic interactions (BT)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| BT-01 | Magnetic button | GES·2 | Pointer proximity falloff + spring | F3 |
| BT-02 | Button squish | CSS·1 | `scale(0.96)` press, spring release (canonical) | F1 |
| BT-03 | Button press and release | CSS·1 | `:active` + release spring (alias of BT-02) | F1 |
| BT-04 | Button shine sweep | CSS·1 | Skewed gradient pseudo-element on hover | F4 |
| BT-05 | Button liquid fill | CSS·2 | `clip-path` circle fill from cursor | F2 |
| BT-06 | Button border orbit | CSS·2 | Conic-gradient mask rotation (pause off-screen) | F4 |
| BT-07 | Button arrow escape | CSS·1 | Arrow translate out, second in | F1 |
| BT-08 | Button text roll | CSS·1 | Dual label `translateY` | F1 |
| BT-09 | Button icon morph | JS·2 | SVG path interpolation | F1 |
| BT-10 | Button expand-to-circle | JS·2 | `L4-M12` safe: `motion/react` `layout` / FLIP (do not tween raw `width`) | F1 |
| BT-11 | Button capsule morph | JS·2 | `L4-M12` safe: `motion/react` `layout` / `scale` (do not tween raw `padding`) | F1 |
| BT-12 | Button jelly bounce | JS·2 | `[S: expressive only]` Spring overshoot scale | F1 |
| BT-13 | Button elastic stretch | JS·2 | `[S: expressive only]` Counter-phase `scaleX/Y` | F1 |
| BT-14 | Button 3D press | CSS·2 | `translateZ` + shadow | F1 |
| BT-15 | Button spotlight follow | CSS·1 | Radial gradient at pointer | F4 |
| BT-16 | Button glow follow | CSS·1 | Blurred shadow at pointer | F4 |
| BT-17 | Button velocity skew | JS·2 | `skewX` from pointer velocity | F4 |
| BT-18 | Button hover lift | CSS·1 | `translateY` + shadow | F2 |
| BT-19 | Button tactile snap | JS·2 | Fast critically-damped spring | F1 |
| BT-20 | Button morph-to-loader | JS·2 | Button -> spinner `layoutId` | F1 |
| BT-21 | Button morph-to-success | JS·2 | Button -> checkmark `layoutId` | F1 |
| BT-22 | Button ripple press | CSS·1 | Expanding radial pseudo-element | F2 |
| BT-23 | Button spring release | JS·1 | `motion/react` release spring | F1 |

### 6.4 Cards and drag (CD)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| CD-01 | Drag lift | GES·1 | `scale` + shadow (`motion/react` `whileDrag`) | F2 |
| CD-02 | Drag tilt | GES·2 | `rotateX/Y` from pointer offset | F4 |
| CD-03 | Drag elasticity | GES·2 | Resistance beyond bounds (`dragElastic`) | F1 |
| CD-04 | Drag shadow depth | GES·1 | Opacity-layered shadow scales with elevation | F0 |
| CD-05 | Drag velocity release | GES·2 | Inertia throw + decay (canonical) | F1 |
| CD-06 | Magnetic card stack | GES·3 | Proximity attraction | F4 |
| CD-07 | Card depth carousel | JS·3 | Z-translate + scale per index | F2 |
| CD-08 | 3D coverflow | JS·3 | `rotateY` per index | F2 |
| CD-09 | Card flip reveal | CSS·2 | `rotateY(180deg)` + backface | F2 |
| CD-10 | Card expand morph | API·2 | `motion/react` `layoutId` / View Transitions (canonical) | F2 |
| CD-11 | Card stack shuffle | JS·3 | Reorder with spring stagger | F1 |
| CD-12 | Card swipe dismiss | GES·1 | `translateX` + threshold | F1 |
| CD-13 | Card peel reveal | CSS·3 | Corner `clip-path` peel | F1 |
| CD-14 | Card hover spotlight | CSS·1 | Radial gradient at pointer | F4 |
| CD-15 | Card parallax tilt | GES·2 | Pointer -> `rotateX/Y` | F4 |
| CD-16 | Card spring snap | JS·1 | Spring snap to grid | F1 |
| CD-17 | Card follow cursor | GES·2 | Lerp position toward pointer | F4 |
| CD-18 | Card layer separation | JS·2 | Child `translateZ` on hover | F4 |
| CD-19 | Card fan out | JS·2 | Rotate/translate per index | F1 |
| CD-20 | Card gravity drop | JS·3 | Physics fall + bounce | F2 |
| CD-21 | Velocity-based elevation | JS·2 | Opacity shadow/Z from velocity | F2 |
| CD-22 | Sticky card stack | CSS·1 | `position: sticky` + depth scale | F1 |
| CD-23 | Swipe deck transition | GES·2 | Deck throw + next in | F1 |
| CD-24 | Floating card dock | JS·2 | Proximity scale curve (see NV-01) | F3 |
| CD-25 | FLIP layout animation | API·1 | `motion/react` `layout` / First-Last-Invert-Play | F2 |
| CD-26 | Drag-to-reorder animation | GES·2 | `Reorder.Group` + FLIP reflow | F1 |
| CD-27 | 3D card perspective | CSS·2 | Perspective + `rotateY` | F2 |
| CD-28 | Card stack compression | JS·2 | Scale/translate by depth | F1 |

### 6.5 Notifications and feedback (NT)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| NT-01 | Toast stack | JS·1 | Y-offset + scale per index | F2 |
| NT-02 | Toast swipe dismiss | GES·1 | `translateX` + threshold | F1 |
| NT-03 | Toast spring entrance | JS·1 | Spring `translateY` | F2 |
| NT-04 | Notification badge pop | JS·1 | `[S: expressive only]` Scale overshoot | F1 |
| NT-05 | Notification counter roll | JS·2 | Odometer digits | F1 |
| NT-06 | Activity feed cascade | JS·1 | Stagger in | F2 |
| NT-07 | Success state morph | JS·2 | Shared-element state swap | F1 |
| NT-08 | Checkmark draw | JS·1 | `stroke-dashoffset` | F1 |
| NT-09 | Checkmark stamp | JS·2 | Scale + rotate settle | F1 |
| NT-10 | Error shake | CSS·1 | `translateX` keyframes (<=3 cycles, <=250 ms) | F1 |
| NT-11 | Warning pulse | CSS·1 | Opacity pulse | F0 |
| NT-12 | Progress ring draw | CSS·1 | SVG `stroke-dashoffset` | F0 |
| NT-13 | Progress bar liquid fill | CSS·2 | `scaleX` + gooey edge | F0 |
| NT-14 | Loading-to-success morph | JS·2 | Loader -> check shared element | F1 |
| NT-15 | Skeleton-to-content morph | JS·2 | Crossfade + FLIP | F2 |
| NT-16 | Confetti burst | JS·3 | Particle burst | F4 |
| NT-17 | Undo snackbar slide | JS·1 | `translateY` + timer | F2 |
| NT-18 | Notification stack compression | JS·2 | Collapse oldest with spring | F1 |
| NT-19 | Status pill morph | JS·2 | `L4-M12` safe: `motion/react` `layout` + color/icon morph | F1 |
| NT-20 | Live indicator pulse | CSS·1 | Scale/opacity loop (pause off-screen) | F2 |
| NT-21 | Animated border trace | CSS·2 | Conic rotation or dashoffset | F4 |
| NT-22 | Animated status transition | JS·1 | Color/icon crossfade | F0 |

### 6.6 Toggles, pills, controls (TC)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| TC-01 | Toggle squash | CSS·1 | Thumb counter-phase scale | F1 |
| TC-02 | Toggle elastic slide | JS·1 | Spring thumb translate | F1 |
| TC-03 | Toggle icon morph | JS·2 | SVG path interpolation | F1 |
| TC-04 | Toggle spring bounce | JS·1 | `[S: expressive only]` Overshoot spring | F1 |
| TC-05 | Hold to confirm | GES·1 | Progress ring while pressed (canonical) | F0 |
| TC-06 | Hold-to-unlock | GES·1 | Progress + slider track | F0 |
| TC-07 | Tap pill glide | JS·1 | `motion/react` `layoutId` indicator (canonical) | F1 |
| TC-08 | Sliding segmented control | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| TC-09 | Liquid tab indicator | JS·2 | Spring + radius morph | F1 |
| TC-10 | Active tab bubble | JS·1 | Scale + shadow indicator | F1 |
| TC-11 | Radio button ripple | CSS·1 | Radial expand | F0 |
| TC-12 | Checkbox draw | JS·1 | `stroke-dashoffset` | F1 |
| TC-13 | Checkbox pop | JS·1 | `[S: expressive only]` Scale overshoot | F1 |
| TC-14 | Switch track fill | CSS·1 | Background transition | F0 |
| TC-15 | Slider magnetic snap | GES·2 | Proximity pull to ticks | F1 |
| TC-16 | Slider velocity release | GES·2 | Inertia + snap | F1 |
| TC-17 | Pill-to-panel morph | API·2 | Shared-element expand | F2 |
| TC-18 | Pill-to-card expansion | API·2 | Shared-element expand | F2 |
| TC-19 | FAB morph | API·2 | FAB -> sheet/dialog | F2 |
| TC-20 | Hamburger->X morph | CSS·1 | 3 bars rotate/translate | F1 |
| TC-21 | Expandable search morph | JS·2 | `L4-M12` safe: `motion/react` `layout` / `clip-path` (avoid raw `width` tween) | F1 |
| TC-22 | Drag-to-confirm | GES·1 | Slider threshold | F0 |
| TC-23 | Swipe-to-action | GES·1 | Reveal actions on swipe | F1 |
| TC-24 | Long-press confirmation | GES·1 | Timer + progress ring (variant of TC-05) | F0 |
| TC-25 | Spring-loaded bottom sheet | GES·2 | Drag + spring snap points (canonical) | F2 |
| TC-26 | Animated selection indicator | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| TC-27 | Pull-to-refresh elasticity | GES·2 | Rubber band + spinner | F5 |

### 6.7 Liquid and organic (LQ)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| LQ-01 | Liquid heart | GL·3 | Metaball / heart blob | F4 |
| LQ-02 | Heart pop and burst | JS·3 | Scale overshoot + particles | F4 |
| LQ-03 | Jelly button | JS·2 | `[S: expressive only]` Spring scale | F1 |
| LQ-04 | Liquid blob morph | GL·3 | SVG path morph / metaball | F4 |
| LQ-05 | Gooey menu transition | GL·3 | Blur + contrast filter | F1 |
| LQ-06 | Fluid navigation | GL·3 | Gooey indicator | F1 |
| LQ-07 | Liquid toggle | GL·3 | Gooey thumb | F1 |
| LQ-08 | Elastic border | CSS·2 | Radius/scale spring | F1 |
| LQ-09 | Rubber band pull | GES·1 | Resistance curve | F5 |
| LQ-10 | Liquid progress fill | GL·3 | Wave displacement | F0 |
| LQ-11 | Blob cursor follow | GL·3 | Lerp blob + metaball | F4 |
| LQ-12 | Gooey notification | GL·3 | Gooey merge | F1 |
| LQ-13 | Fluid shape transformation | GL·3 | Path morph | F4 |
| LQ-14 | Morphing gradient | CSS·2 | Animate gradient stops | F4 |
| LQ-15 | Liquid swipe reveal | GL·3 | Displacement wipe | F2 |
| LQ-16 | Organic spring motion | PHY·2 | Damped-spring parameter set | F2 |
| LQ-17 | Morphing SVG path | JS·2 | Path interpolation | F1 |
| LQ-18 | Liquid glass refraction | GL·3 | `backdrop-filter` + displacement | F2 |
| LQ-19 | Gooey shape merge | GL·3 | Metaball merge | F4 |
| LQ-20 | Elastic surface distortion | GL·3 | Vertex displacement shader | F4 |

### 6.8 Navigation and menus (NV)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| NV-01 | Floating dock magnification | JS·2 | Proximity scale curve (canonical) | F3 |
| NV-02 | Dynamic Island expansion | API·2 | Shared-element shell resize | F1 |
| NV-03 | Menu radial reveal | JS·2 | Polar stagger | F2 |
| NV-04 | Menu stagger cascade | JS·1 | Stagger translate/opacity | F2 |
| NV-05 | Navigation pill follow | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| NV-06 | Underline draw | CSS·1 | `scaleX` origin-aware | F1 |
| NV-07 | Cursor-aware navigation | GES·2 | Directional hover translate | F2 |
| NV-08 | Floating tab bar | CSS·1 | Translate + backdrop filter | F1 |
| NV-09 | Dock icon bounce | JS·1 | `[S: expressive only]` Spring bounce | F1 |
| NV-10 | Context menu expansion | API·2 | Scale from 0.95 at trigger origin | F2 |
| NV-11 | Bottom sheet spring | GES·2 | Drag + spring snap (variant of TC-25) | F2 |
| NV-12 | Drawer perspective reveal | CSS·2 | `rotateY` + `translateX` | F2 |
| NV-13 | Command palette morph | API·2 | Shared-element palette | F2 |
| NV-14 | Breadcrumb collapse | JS·2 | FLIP collapse to ellipsis | F1 |
| NV-15 | Navigation indicator glide | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| NV-16 | Expandable navigation | CSS·2 | `L4-M12` note: `grid-template-rows` is isolated accordion exception; prefer `clip-path` + `opacity` | F1 |
| NV-17 | Radial menu rotation | JS·2 | Rotate + stagger | F2 |
| NV-18 | Navigation shared element | API·2 | `view-transition-name` | F2 |

### 6.9 Scroll and velocity (SC)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| SC-01 | Scroll parallax depth | JS·1 | Per-layer `translateY` from progress | F4 |
| SC-02 | Velocity skew | JS·2 | Clamped `skewX` from scroll velocity | F4 |
| SC-03 | Scroll-triggered text reveal | JS·1 | `IntersectionObserver` + stagger (canonical) | F2 |
| SC-04 | Scroll blur transition | CSS·2 | Blur driven by scroll timeline | F2 |
| SC-05 | Scroll zoom | JS·2 | Scale from progress | F4 |
| SC-06 | Sticky section morph | CSS·2 | Sticky + FLIP | F2 |
| SC-07 | Horizontal scroll snap | CSS·1 | `scroll-snap-type` | F0 |
| SC-08 | Image mask reveal | CSS·1 | `clip-path` from progress | F2 |
| SC-09 | Scroll progress draw | JS·1 | `dashoffset` / `scaleX` | F0 |
| SC-10 | Scroll-driven color shift | CSS·2 | `@property` + scroll timeline | F1 |
| SC-11 | Momentum scroll | PHY·1 | Native scroll + inertia | F0 |
| SC-12 | Scroll-based perspective | CSS·2 | `rotateX` from progress | F4 |
| SC-13 | Staggered scroll entrance | JS·1 | IO + stagger (variant of SC-03) | F2 |
| SC-14 | Velocity-based fade | JS·2 | Opacity from velocity | F2 |
| SC-15 | Scroll-synchronized typography | JS·2 | Progress-driven type | F2 |
| SC-16 | Scroll-scrubbed animation | JS·1 | `ScrollTimeline` / `useScroll` | F2 |
| SC-17 | Scroll-driven layout morph | API·2 | FLIP driven by progress | F2 |
| SC-18 | Pinned section transition | JS·2 | Pin + scrub | F2 |
| SC-19 | Scroll-triggered grid reveal | JS·1 | IO + stagger grid | F2 |

### 6.10 Icons and illustrative motion (IC)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| IC-01 | Icon morph | JS·2 | SVG path interpolation | F1 |
| IC-02 | Icon draw | JS·1 | `stroke-dashoffset` | F1 |
| IC-03 | Icon elastic bounce | JS·1 | `[S: expressive only]` Spring scale | F1 |
| IC-04 | Icon spin and settle | JS·1 | Rotate + spring settle | F1 |
| IC-05 | Icon liquid transform | GL·3 | Gooey path morph | F1 |
| IC-06 | Bell shake | CSS·1 | Rotate keyframes | F4 |
| IC-07 | Heartbeat | CSS·1 | Scale pulse (pause off-screen) | F4 |
| IC-08 | Star burst | JS·2 | Scale + particle rays | F4 |
| IC-09 | Bookmark fold | CSS·2 | `rotateX` + `clip-path` | F1 |
| IC-10 | Copy-to-check morph | JS·2 | Path morph / crossfade | F1 |
| IC-11 | Download-to-success | JS·2 | Path morph | F1 |
| IC-12 | Play-to-pause | JS·2 | Path morph | F1 |
| IC-13 | Lock-to-unlock | JS·2 | Path morph | F1 |
| IC-14 | Eye-to-eye-slash | JS·2 | Path morph | F1 |
| IC-15 | Animated logo draw | JS·2 | `dashoffset` sequence | F2 |
| IC-16 | Animated icon grid | JS·2 | Stagger cascade | F2 |
| IC-17 | Icon bounce cascade | JS·2 | `[S: expressive only]` Stagger bounce | F2 |
| IC-18 | Icon fill transition | CSS·1 | Fill/stroke transition | F0 |

### 6.11 Cursor and experimental (CU)

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| CU-01 | Cursor spotlight | CSS·1 | Radial gradient at pointer | F4 |
| CU-02 | Cursor magnetic field | GES·2 | Repulsion/attraction field | F4 |
| CU-03 | Cursor trail | JS·2 | Lerp trail dots (canonical) | F4 |
| CU-04 | Cursor particle repel | GL·3 | Particle field | F4 |
| CU-05 | Image distortion hover | GL·3 | Shader displacement | F4 |
| CU-06 | Lens magnification | GL·3 | Zoomed background in a lens | F1 |
| CU-07 | Holographic tilt | CSS·2 | `rotateX/Y` + rainbow gradient | F4 |
| CU-08 | Perspective warp | GL·3 | Shader warp | F4 |
| CU-09 | Chromatic aberration reveal | GL·3 | RGB channel offset | F4 |
| CU-10 | Pixel dissolve | GL·3 | Mosaic dissolve | F2 |
| CU-11 | Particle disintegration | GL·3 | Point-cloud explode | F4 |
| CU-12 | Particle assembly | GL·3 | Point-cloud converge | F2 |
| CU-13 | Image-to-text morph | GL·3 | Dual-scene blend | F2 |
| CU-14 | Object-to-card morph | API·2 | FLIP shared element (variant of CD-10) | F2 |
| CU-15 | 3D flip stack | CSS·2 | `rotateY` stack | F2 |
| CU-16 | Gravity-based UI | PHY·3 | Physics simulation | F1 |
| CU-17 | Spring physics interface | PHY·2 | Global spring params | F2 |
| CU-18 | Velocity-based transition | PHY·2 | Direction from gesture velocity (canonical) | F2 |
| CU-19 | Inertia-based drag | PHY·1 | Velocity + decay (see CD-05) | F1 |
| CU-20 | Image displacement transition | GL·3 | Displacement wipe | F2 |
| CU-21 | Cursor-tracked parallax | GES·1 | Pointer -> layer translate | F4 |
| CU-22 | Staggered grid reveal | JS·1 | Stagger (variant of SC-19) | F2 |
| CU-23 | Conic gradient rotation | CSS·1 | Animated conic angle (pause off-screen) | F4 |
| CU-24 | Image refraction hover | GL·3 | Refraction shader | F4 |
| CU-25 | Interactive spotlight reveal | CSS·2 | Mask at pointer | F4 |
| CU-26 | Particle trail interaction | GL·3 | Canvas trail | F4 |
| CU-27 | Depth-based hover | CSS·2 | `translateZ` layers | F3 |
| CU-28 | Magnetic cursor repulsion | GES·2 | Repel near elements | F4 |
| CU-29 | Mesh gradient morph | GL·3 | Shader gradient morph | F4 |

### 6.12 Advanced physics and motion techniques (PH)

| ID | Name | T·Tier | P | Implementation | F |
|---|---|---|---|---|---|
| PH-01 | Spring-based interruptible animation | PHY·2 | A | Retarget mid-flight; no fixed duration | F2 |
| PH-02 | Inertial motion | PHY·1 | A | Velocity + decay (see CD-05 / CU-19) | F1 |
| PH-03 | Rubber-band scrolling | PHY·1 | A | Resistance past bounds | F5 |
| PH-04 | Overshoot and settle | PHY·2 | S | Spring curve; expressive briefs only | F2 |
| PH-05 | Anticipation and follow-through | PHY·2 | S | Offset secondary elements in time | F2 |
| PH-06 | Squash and stretch | PHY·2 | A | Volume-preserving scale | F1 |
| PH-07 | Staggered motion cascade | PHY·1 | S | Delay curve across siblings (30–80 ms) | F2 |
| PH-08 | Damped oscillation | PHY·2 | A | Damping ratio tuned per mass | F1 |
| PH-09 | Gesture-driven animation | GES·2 | A | Pointer/touch velocity -> state | F2 |
| PH-10 | Velocity-direction physics | PHY·2 | A | Direction from sign/magnitude (physics backing CU-18) | F2 |
| PH-11 | Physics-based snap | PHY·2 | A | Spring snap points | F1 |
| PH-12 | Interruptible shared layout transition | API·2 | A | `motion/react` `layoutId` + spring retarget | F2 |
