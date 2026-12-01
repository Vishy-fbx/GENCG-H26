
## Literal perspective AI

**1. Turning user input into a strong prompt — this is almost everything.** When an AI generates the image, the quality lives in how you translate the user's raw input into a prompt the model understands. Raw input like "sad ocean" produces generic results; a constructed prompt like "a melancholic seascape, muted blue-grey palette, soft diffused light, oil painting texture, loose brushwork" produces a painting. So most of your care (and a good chunk of your lines) should go into a function that enriches the user's input with style, medium, lighting, mood, and composition cues. This is the real "where should the 75 lines go" answer.

**2. Specifying the medium and style explicitly.** Since you want a _painting_, you have to tell the model that — oil, watercolour, acrylic, impasto, canvas texture, brushstroke style. Models default to photographic or flat digital looks otherwise. Anchoring the style is a few words that completely change the output.

**3. Model choice and generation parameters.** Pick the right image model and set the parameters that control the result — guidance/CFG scale (how closely it follows the prompt), steps, aspect ratio, and a seed. A few well-chosen parameters matter more than many options you never touch.

**4. Reproducibility via a seed.** Pass a seed derived from or alongside the input so the same input gives the same painting, with the option to vary it. Important for anything described as "generated from user input."

**5. Clean input handling and output.** Validate/sanitise the user input, then save or display the returned image properly. Keep this minimal — it shouldn't eat your line budget.

## Minimalist perspective AI

1. **Input → prompt translation.** The irreducible core — this is what makes the painting reflect the user at all. Most of your care goes here.
2. **Style anchoring.** Add just enough to read as a painting — medium and mood (e.g. "loose oil on canvas, melancholic"). The minimum viable enrichment.
3. **Model call with a seed.** Sensible defaults, reproducible output, no parameters you won't actually tune.
4. **Output handling.** Save or display the image. Nothing more.
5. **Everything else — cut it.** No config, no UI, no edge cases the task doesn't demand.


## Storytelling perspective AI


1. **Extract the narrative from the user's input.** Before anything visual, find the story in what they gave you — who or what is the subject, what moment is this, what just happened or is about to. Even a single word like "goodbye" implies a scene. This replaces plain prompt translation as your core step; you're not mapping input to style, you're mapping it to a _moment_.
2. **Establish a focal subject.** Stories need a protagonist. The painting should have a clear point of focus the eye lands on — a figure, an object, a gesture. Scattered elements read as decoration; one subject reads as narrative.
3. **Set mood and atmosphere to carry emotion.** Lighting, color temperature, and weather do the emotional storytelling — golden warmth, cold blue solitude, stormy tension. This is how the painting makes the viewer _feel_ the story rather than just see it.
4. **Imply context, don't state everything.** The strongest visual stories leave room — an empty chair, a distant figure, a path leading off-frame. Prioritise one or two suggestive details over a fully explained scene. Negative space and what's left out is part of the narrative.