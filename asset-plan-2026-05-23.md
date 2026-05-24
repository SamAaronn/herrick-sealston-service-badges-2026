# Sealston Service Badge Asset Plan — 2026-05-23

## Purpose

Plan the generated service-badge image set before producing more assets. These images are symbolic showmanship/support visuals for Sealston Automotive's `/services` page. They must not pretend to be real photos of Sealston, staff, customer cars, or actual shop work.

## Site palette from live CSS

- Denim deep: `#0f1f3a`
- Denim: `#1a2d4e`
- Red deep: `#8e1721`
- Red: `#b91d2c`
- Cream: `#f4ecdc`
- Cream soft: `#ede2c8`
- Cream deep: `#ddcfb0`
- Tan: `#c4a574`
- Tan deep: `#a98a55`
- Ink: `#1f1a14`
- Warm gray: `#6a5e4c`

## Total image count

Generate **7 square service badges** total — one for each service category currently on `/services`.

Do not generate a badge for the quick-link pills. Tiny SVG icons remain better for pill/nav wayfinding.

Do not generate a separate CTA/hero/background image in this pass.

## Placements

### Primary placement: `/services` service blocks

Each service block should show one large badge near the category heading.

Recommended layout:

- Desktop/tablet: badge sits in the service block header area, either left of heading content or top-right as a visual anchor, depending on what fits the current component best.
- Mobile: badge appears near the top of each block before or beside the category title; avoid making each block so tall that the user must scroll through image-only space.

Recommended display size:

- Desktop: 128–168px wide.
- Mobile: 96–128px wide.
- Source asset: square PNG/WebP/JPG, ideally 1024×1024 or higher before optimization.

### Secondary placement: optional homepage service cards

Do not integrate into homepage automatically in the first code pass.

After `/services` proves cohesive, Claude Code can optionally test the same badges in the homepage service grid at smaller size. This should be a separate decision because homepage card density may suffer.

### Not used

- Not used in top quick-link pills.
- Not used as official trust/certification badges.
- Not used as real-photo proof.
- Not used in Google Business Profile or ads without a separate review.

## Asset list

1. `state-inspection-badge`
   - Placement: State Inspection service block.
   - Customer-facing concept: inspection checklist/sticker + check mark.
   - Avoid: fake official Virginia seal/sticker, government-looking counterfeit marks.

2. `maintenance-oil-changes-badge`
   - Placement: Maintenance & Oil Changes service block.
   - Customer-facing concept: oil drop/oil change + maintenance/check cue.
   - Avoid: messy spills, complex engine parts.

3. `brakes-tires-alignment-badge`
   - Placement: Brakes, Tires & Alignment service block.
   - Customer-facing concept: tire/wheel with alignment arrows and/or braking/stopping cue.
   - Avoid: detailed caliper/rotor if it becomes abstract or mechanic-only.

4. `steering-suspension-badge`
   - Placement: Steering & Suspension service block.
   - Customer-facing concept: car bouncing over bumps or simplified shock/spring if readable.
   - Avoid: tangled suspension assemblies.

5. `ac-heat-cooling-badge`
   - Placement: A/C, Heat & Cooling service block.
   - Customer-facing concept: snowflake + airflow + temperature/cooling cue.
   - Avoid: weather-app cloud/rain/sun face, complex radiator details.

6. `engine-diagnostics-badge`
   - Placement: Engine Diagnostics & Repair service block.
   - Customer-facing concept: dashboard check-engine warning light + alert triangle.
   - Accepted candidate: `engine-diagnostics-badge-v1.jpg` currently saved locally; needs final approval against full set and palette.
   - Avoid: OBD plug, scanner cable, heartbeat/EKG line, generic wrench.

7. `electrical-batteries-badge`
   - Placement: Electrical & Batteries service block.
   - Customer-facing concept: car battery + lightning/charge cue.
   - Avoid: household battery, complex wiring mess.

## Generation sequence

1. Engine Diagnostics — already has a viable candidate. Hold as style anchor.
2. Brakes, Tires & Alignment — next hard test because current icon is unclear and mechanical imagery often fails.
3. A/C, Heat & Cooling — next weak/uncertain category.
4. Steering & Suspension — use customer-facing bouncing car or clear shock/spring.
5. Electrical & Batteries — should be easier; battery + lightning.
6. Maintenance & Oil Changes — oil drop/simple maintenance.
7. State Inspection — checklist/sticker/check, avoid official-state look.

Stop and reassess after Brakes. If Brakes cannot be generated cleanly in this style, do not batch the rest; switch to SVG/icon-library approach.

## Integration instructions for future Claude Code pass

- Add generated assets to the website repo under a stable path such as `public/images/service-badges/`.
- Convert/optimize to WebP if appropriate; keep original source copies in a handoff asset repo or zip.
- Wire asset URLs from `app/_data.ts` or a service data structure, not hardcoded repeatedly in JSX.
- Keep existing tiny SVG icons for top quick-link pills unless a later design decision changes that.
- Add `alt` text that describes the service category, e.g. `Engine diagnostics and check-engine warning service badge`.
- Use CSS to keep badges consistent: fixed visual box, border/radius/shadow, no layout shift, responsive sizes.
- Do not remove text headings; images are support visuals, not replacements for semantic HTML.
- Keep phone-first CTA and service copy intact except for the already-requested CTA rhythm reduction.

## Acceptance criteria for each generated badge

- Reads as the intended service to an ordinary driver.
- Uses the live Sealston palette or very close variants.
- Contains no text, letters, numbers, logos, watermarks, or fake official marks.
- Does not show people, realistic cars, or fake shop scenes.
- Geometry is not warped or nonsensical.
- Looks like part of the same badge family as the accepted engine-diagnostics candidate.
- Works at 120–180px and remains understandable at roughly 140px.

## Repo/handoff timing

Do not create/upload a GitHub asset repo until the full accepted set is ready or Samuel explicitly asks for an intermediate handoff. For now, save accepted local images under:

`C:/Users/samue/Documents/Herrick-Automations/02-working/sealston-service-badges/`
