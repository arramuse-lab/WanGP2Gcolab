# 12 second vertical ad structure

A reusable scene plan for a 12 second vertical 9:16 skincare commercial. Generate each scene as a separate 2 to 3 second clip, then assemble with ffmpeg and add text overlays last.

## Scene plan

- 0 to 3 seconds, UGC hook. A cheerful presenter in a bright bathroom holds the hero product near her cheek, smiles at the camera, slow push in, natural blink and gentle head tilt. Banner in magenta #D81B60 across the lower third. Text: main hook line in large white, product name in small white.

- 3 to 5 seconds, full set showcase. A neat flatlay or rotating display of the complete product set on a pastel pink studio backdrop, with floating fruit or bubbles and a slow camera arc. Teal pills #1B6B5F below. Text: benefit line, set name, and a pill button with the step count.

- 5 to 7 seconds, first hero product close up. An open jar with whipped cream on a soft blush pink backdrop, floating fruit or leaves and bubble rings in slow motion, gentle zoom in. Teal pill below. Text: product name and benefit in caps, pill button with a benefit that matches the product on screen.

- 7 to 9 seconds, second hero product close up. An open jar on a warm gradient backdrop, floating fruit slices and crystalline rings drifting, bright rim lighting, smooth push in. Teal pill below. Text: product name and benefit in caps, pill button with a benefit that matches the product on screen.

- 9 to 12 seconds, UGC closing hero. The presenter again, gesturing with the product toward the camera with a warm nod, clean lower third space. Banner in dark teal #145A52. Text: call to action in white, price in gold, product name in small white.

## Rules for the text

- Generate the video with no text. Add every banner and pill with ffmpeg drawtext after assembly.

- Keep text plain with no emoji, no decorative symbols and no em dash.

- Fix AI typos from any reference video before rendering. A garbled word becomes the correct word, and a button label that does not match the product on screen is replaced with one that does.

## Prompt pattern per clip

- Write each clip prompt in English, vertical 9:16, 4K, natural or studio light, and describe the motion in one sentence at the end.

- Clip 1, presenter: vertical 9:16 natural daylight 4K UGC beauty video, cheerful young woman, long straight dark hair, wispy bangs, pink sunglasses on her head, pastel pink ribbed short sleeve top, bright beige marble tiled bathroom, soft blurred towels and a small plant behind her, smiling warmly, holding a translucent pink rectangular toner bottle with a pink cap in her right hand, touching her cheek softly with her left hand, gentle slow push in, subtle natural blink and warm nod.

- Clip 2, set showcase: vertical 9:16 luminous pastel pink 4K skincare commercial showcase, neatly arranged 7 piece pink skincare set on a glossy white and pink pedestal, soft studio lighting, subtle floating ruby pomegranate seeds, smooth slow camera arc.

- Clip 3, first product macro: vertical 9:16 4K macro skincare commercial shot on a soft pastel pink backdrop, open light pink jar of brightening moisturizer overflowing with whipped white cream, glossy fresh red pomegranate arils, green leaves, floating translucent glass bubble rings in slow motion, crisp studio lighting, gentle zoom in.

- Clip 4, second product macro: vertical 9:16 4K macro skincare commercial shot on a pastel yellow to pink gradient backdrop, open vibrant magenta pink jar of retinol moisturizer filled with smooth pale yellow cream, fresh floating sliced peach wedges and delicate crystalline rings drifting in slow motion, bright glossy rim lighting, smooth push in.

- Reuse clip 1 for the closing scene when the same presenter shot appears at the start and the end.
