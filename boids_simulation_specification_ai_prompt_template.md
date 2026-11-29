# AI Specification Prompt Template: Flocking Boids Simulation

> **Instructions for the User:**  
> Copy and paste the prompt template below into your AI coding assistant. Fill in or modify any text inside the `{{ BRACKETED_PLACEHOLDERS }}` to customize the look, behavior, controls, and theme of the simulation.

---

```text
Please build a complete, single-file HTML5 simulation implementing Craig Reynolds' Boids flocking algorithm using the Canvas 2D API, vanilla JavaScript, and {{CSS_FRAMEWORK: Tailwind CSS via CDN}}. The application should run smoothly in modern desktop and mobile browsers.

Ensure the code adheres strictly to the following technical and stylistic specifications:

### 1. Visual Theme & Canvas Setup
- Canvas should dynamically resize to fill 100% of the viewport width and height (`window.innerWidth`, `window.innerHeight`).
- Background color: {{BACKGROUND_COLOR: #0b0f19 (deep navy/slate black)}}.
- Rendering effect: {{TRAIL_EFFECT: Frame clearing using a semi-transparent background fill (alpha 0.25 - 0.3) to produce subtle motion blur/fading trails}}.
- Canvas bounds behavior: {{EDGE_BEHAVIOR: Toroidal screen wrapping with padding so entities loop smoothly across borders}}.

### 2. Entity (Boid) Design & Aesthetics
- Entity shape: {{ENTITY_SHAPE: Sleek directional arrowhead/chevron rotated in the direction of travel}}.
- Entity dimensions: Base size {{ENTITY_SIZE: ~6.5px to 8px}}.
- Entity color palette: {{COLOR_PALETTE: Glowing cyan/blue HSL tones (hue 180–225, 85% saturation, 65% lightness) with subtle matching drop-shadow/glow}}.
- Movement limits:
  - Max Speed: {{MAX_SPEED: 3.8}}
  - Max Steering Force: {{MAX_FORCE: 0.16}}

### 3. Simulation Physics & Core Rules
Implement full vector math (`Vector2D` class with addition, subtraction, scalar multiplication/division, magnitude, normalization, and limiting) running the three classic flocking rules:
1. Separation: Avoid crowding local flockmates within a perception radius of {{SEPARATION_RADIUS: 35px}}, weighted by {{SEPARATION_WEIGHT: 1.5}}.
2. Alignment: Steer towards the average heading of flockmates within {{ALIGNMENT_RADIUS: 60px * tracking multiplier}}, weighted by {{ALIGNMENT_WEIGHT: 1.0 * tracking multiplier}}.
3. Cohesion: Steer toward the center of mass of neighbors within {{COHESION_RADIUS: 75px * tracking multiplier}}, weighted by {{COHESION_WEIGHT: 1.0 * tracking multiplier}}.

### 4. Interactive User Interface
Provide a floating, modern glassmorphism control dock (blurred background, rounded borders, slate styling) positioned at {{PANEL_POSITION: bottom center of the viewport}} with the following controls:

- Slider 1: Population Count
  - Label: "{{POPULATION_LABEL: Number of Boids}}"
  - Range: {{POPULATION_MIN: 20}} to {{POPULATION_MAX: 300}} (Default: {{POPULATION_DEFAULT: 120}})
  - Behavior: Real-time population scaling without resetting the positions of existing entities.

- Slider 2: Neighbor Tracking / Cohesion
  - Label: "{{TRACKING_LABEL: Neighbor Tracking / Cohesion}}"
  - Range: {{TRACKING_MIN: 0.1}} to {{TRACKING_MAX: 3.0}} (Default: {{TRACKING_DEFAULT: 1.0x}})
  - Sub-labels: Left: "{{TRACKING_LEFT_LABEL: Scattered & Loose}}", Right: "{{TRACKING_RIGHT_LABEL: Tightly Clustered}}"
  - Behavior: Dynamically scales the perception radius and steering weight of both Alignment and Cohesion.

- Optional Utility Buttons:
  - "{{BUTTON_1_LABEL: Scatter Pulse}}": Instantly impulse-thrusts all boids radially outward from the canvas center.
  - "{{BUTTON_2_LABEL: Reset Defaults}}": Restores default values to both sliders and population.

### 5. Direct Pointer / Touch Interaction
- {{POINTER_INTERACTION: Mouse drag or touch press acts as an attractor point (with an animated indicator ripple), drawing all boids toward the pointer position with an amplified steering force}}.

### 6. Deliverable Constraints
- Output must be self-contained in a SINGLE `.html` file.
- All styles, HTML layout, and JavaScript must reside within this one file (no external CSS or JS files, other than CDNs).
```

---

## Quick-Reference Placeholder Guide

When sharing this template, here are suggested replacement ideas you can point out to the user:

| Placeholder | Default Value | Example Customization Ideas |
| :--- | :--- | :--- |
| `{{BACKGROUND_COLOR}}` | `#0b0f19` | `#052e16` (Forest night), `#18042b` (Deep violet), `#fafafa` (Minimal light mode) |
| `{{ENTITY_SHAPE}}` | Directional chevron/arrow | Fish sprites, simple circles with trails, paper airplane polygons |
| `{{COLOR_PALETTE}}` | Cyan/blue glow (`hsl(180-225...)`) | Bioluminescent greens, neon hot pink, autumn oranges |
| `{{EDGE_BEHAVIOR}}` | Screen wrapping (toroidal) | Hard bouncing off canvas borders |
| `{{POINTER_INTERACTION}}` | Attractor (pulls boids in) | Repulsor/predator (boids flee in panic from pointer) |
| `{{POPULATION_MAX}}` | `300` | `600` (for high-density swarm simulations) |