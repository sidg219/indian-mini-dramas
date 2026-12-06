# VideoExpress Workflow Defaults

Use this repository’s purpose and the user’s requested inputs to create a complete Markdown production packet.

## Universal production rules

1. Provide a production card, runtime, format, character/narrator locks and voice choice.
2. Divide the runtime into exact 10-second scenes unless the user explicitly requests another duration.
3. For every scene, place the Text-to-Image prompt first.
4. Immediately follow it with a true 10-second Image-to-Video multishot prompt containing two or three shots joined by hard cuts.
5. Describe actual visible animation: character steps, hand gestures, facial reactions, cloth, hair, props, animals, water, weather and motivated camera movement.
6. Do not use a static pose, slideshow effect, zoom-only motion, particle-only motion or rain-only motion as the main animation.
7. Keep narration separate from all visual prompts. Compile one scene-aligned narration track in VoiSpark, using one paragraph per scene and the locked voice.
8. Verify scene count × scene duration equals the final runtime. Check the rendered narration duration against the edit.
9. Include continuity, sound, caption, cultural/safety notes and a manual VideoExpress checklist.

## Manual sequence

1. Open this repository workflow and supply the requested inputs.
2. Check the production card, runtime, format, locks and voice.
3. Generate starting images in scene order.
4. Use each image as the starting frame in VideoExpress.
5. Paste the paired Image-to-Video multishot prompt for that same scene.
6. Check visible motion, continuity, timing, voice, captions, transitions and audio alignment.
7. Assemble scenes in order and export the requested format.

## Repository-specific use

Use the repository’s original purpose and prompt files as the source of truth. Preserve the project’s specialist requirements—research, dialogue, character continuity, music timing, teaching objectives, cultural framing or source-clip transformation—while applying the universal production rules above.
