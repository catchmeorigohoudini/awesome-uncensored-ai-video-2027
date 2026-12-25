# Image-to-Video (I2V) Motion Prompts

Ten copy-paste prompts designed to reduce face drift, limb warping, and mid-clip morphing when animating an original fictional adult starting frame.

## Rules That Keep Clips Clean

1. **One body action + one camera move** per clip. Stacking three actions in 5–10 seconds causes anatomy breaks.
2. **Start from a clean still:** visible eyes, clear hands, consistent lighting, and no tiny text or watermarks.
3. **Anchor what stays fixed:** explicitly state that the face, outfit, room, and light direction remain unchanged.

---

## 1. Subtle Hair Tuck & Eye Contact (Fixed Camera)

```text
Starting from the image, the fictional adult woman keeps her eyes on the camera, slowly raises one hand to tuck loose hair behind her ear, and offers a soft natural smile. The camera stays completely still on a tripod. Preserve her face, expression proportions, outfit, room background, and warm window light.
```

## 2. Gentle Head Turn & Breathing (Slow Push-In)

```text
Starting from the image, she takes a calm deep breath, gently turns her head slightly toward the window light, then looks back toward the lens. Very slow, smooth camera push-in. Keep her facial identity, hair texture, clothing folds, and shallow depth of field consistent throughout.
```

## 3. Shoulder Drop & Silk Movement (Static Medium Shot)

```text
Starting from the image, the adult character shifts her weight subtly from one side to the other, relaxing her shoulders so the silk fabric glides naturally over her collarbone. Static medium shot with soft ambient lamp light. Preserve original skin texture, lighting contrast, and bedroom details.
```

## 4. Leaning Forward in Soft Light (Subtle Handheld)

```text
Starting from the image, she slowly leans forward a few inches toward the camera with a quiet, confident gaze while resting both hands clearly on the edge of the table. Minimal organic handheld micro-movement, no zoom. Maintain exact facial features, hand anatomy, and warm evening background glow.
```

## 5. Window Curtain Breeze (Parallax Pan)

```text
Starting from the image, a light breeze moves the sheer curtain behind her and gently lifts a few strands of hair near her cheek. She blinks naturally and keeps a relaxed posture. Slow, steady horizontal camera drift to the right. Preserve her face, outfit color, and sunlit room geometry.
```

## 6. Walking Two Steps Into Frame (Smooth Tracking)

```text
Starting from the image, the fictional adult character takes two slow, relaxed steps toward the foreground in a sunlit hallway, keeping a natural gait and calm expression. Smooth backward tracking camera matching her pace. Lock facial identity, hair length, wardrobe details, and crisp floor reflections.
```

## 7. Mirror Glance & Turn (Locked Reflection)

```text
Starting from the image, she stands in front of the mirror, shifts her gaze from her reflection to look over her shoulder toward the camera, and gives a brief warm smile. Fixed camera angle with steady room lighting. Keep the reflection synchronized, preserving accurate hands, hair, and background objects.
```

## 8. Seated Sip & Pause (Close Portrait)

```text
Starting from the image, sitting in a quiet lounge chair, she lifts her glass slightly toward her lips, pauses briefly while glancing sideways, then lowers it gently. Static close-medium framing with soft tungsten bokeh. Preserve finger positioning, glassware transparency, skin micro-texture, and ambient light.
```

## 9. Adjusting Collar / Strap (Controlled Hand Motion)

```text
Starting from the image, she slowly brings one hand up to lightly adjust the collar of her unbuttoned linen shirt, then relaxes her hand back down to her lap. Locked camera, calm natural pacing. Preserve clear hand geometry, crisp fabric seams, facial likeness, and even side lighting.
```

## 10. Quiet Laugh & Look Away (Editorial Film Look)

```text
Starting from the image, the adult character laughs softly, tilts her head down for a moment, and raises her eyes back toward the camera with a lingering smile. Very slight slow-motion feel with a locked 50mm lens look. Keep natural film grain, warm skin tones, stable teeth/eyes, and unchanged background.
```

---

## Quick Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Face drifts mid-clip | Fast head turn or shadowed starting face | Use a sharper front/3/4 still and ask for a slower head turn with a fixed camera |
| Fingers merge | Occluded or crossed hands in the starting image | Start with hands resting clearly apart and simplify to one gesture |
| Background warps | Conflicting camera cues (pan + zoom + orbit) | Pick exactly one camera move or lock the camera completely |
| Plastic skin | Over-sharpened prompt or too many stacked LoRAs | Keep lighting natural (`warm window light`, `natural skin texture`) and reduce step aggression |

*Usage note: All prompts are intended strictly for original, fictional adult characters (18+) with no real-person impersonation.*
