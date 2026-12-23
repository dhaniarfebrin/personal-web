---
title: "Roblox UGC · AI-assisted clothing pipeline"
description: "I built an open-source toolkit that turns a reference photo and plain-language instructions into 3D clothing for Roblox avatars. Creators can direct the design without modeling by hand. An AI assistant runs my Blender tools, compares variations, and reports what still needs testing in Roblox Studio."
featured: false
technologies: ["Python", "Blender", "Roblox Studio", "Luau", "Codex", "Claude Code"]
githubUrl: "https://github.com/dhaniarfebrin/roblox-layered-clothing-kit"
image: "/images/roblox-ugc/showcase.jpg"
---

These four shirts came from the same set of tools. Each pair shows one design on two different Roblox bodies. To change the cut, add a pocket, or try a stripe pattern, I can describe the change to an AI assistant and have it rebuild the shirt.

The question behind this project was simple. **How much of the work of a 3D artist can I put into software so someone who has never used Blender can make something wearable in Roblox?**

## Researching what a creator needs

I started by looking at user-generated content (UGC) in the Roblox catalog. I was looking for loose, Korean-style casual clothes for male avatars. Even a search for “korean men” brought up skirts and crop tops. That was a useful lead for choosing a first design, though it told me little about demand.

I chose an oversized T-shirt because it gave me three things to test. Could I reproduce the dropped shoulders in a photo, keep the loose fit on different bodies, and still let a player wear a vest over it?

Reading through [Roblox's layered clothing system](https://create.roblox.com/docs/avatar/layered-accessories) helped me break down the work. A shirt needs a visible shape, a connection to the moving skeleton, and invisible surfaces that tell other clothes how to fit around it. A convincing preview could still hide a problem in any of those parts.

## Before and after adding AI

In my first preview, the chest pocket was too small and sat too high. Here’s how the same edit works by hand and with my toolkit. How do you make it bigger without changing the sleeves?

<figure class="not-prose my-8 text-sm leading-relaxed">
<figcaption class="mb-3 text-ink font-semibold">Same task, two ways to work</figcaption>
<div class="grid grid-cols-2 border border-hairline divide-x divide-hairline">
<div class="p-3 sm:p-5">
<b class="text-ink">Before · manual</b>
<svg aria-hidden="true" class="my-3 w-full max-w-[200px] mx-auto" viewBox="0 0 156 100" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round">
<rect x="2" y="2" width="152" height="96" rx="4"/><path d="M2 16H154M12 9h4m4 0h4m4 0h4"/>
<path d="M66 26Q78 38 90 26L112 34L131 56L114 68L106 59V89H50V59L42 68L25 56L44 34Z" fill="#8c716a" stroke="#513e39"/>
<path stroke="#dccac4" stroke-width="1" d="M44 34L50 59H106L112 34M50 74H106M66 26L64 89M90 26L92 89M78 32V89M47 47H109"/>
<rect x="82" y="44" width="19" height="23" stroke="white" stroke-dasharray="3 2"/>
<path d="M96 60L103 81L107 74L115 82L119 78L111 70L118 67Z" fill="white" stroke="#252120"/>
</svg>
<div class="mt-4">Measure the pocket and shirt in the photo.</div>
<div aria-hidden="true" class="my-2 text-mute">↓</div>
<div>Resize and move the pocket artwork.</div>
<div aria-hidden="true" class="my-2 text-mute">↓</div>
<div>Render the shirt in Blender and compare.</div>
<div aria-hidden="true" class="my-2 text-mute">↺</div>
<div>Repeat the edits until the fit looks right.</div>
</div>
<div class="p-3 sm:p-5 bg-surface-soft">
<b class="text-ink">After · with AI</b>
<svg aria-hidden="true" class="my-3 w-full max-w-[200px] mx-auto" viewBox="0 0 156 100" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round">
<rect x="2" y="2" width="152" height="96" rx="4"/><path d="M2 16H154M12 9h4m4 0h4m4 0h4"/>
<path d="M15 26H106V49H46L34 58V49H15Z"/><path d="M23 34H95M23 41H70"/>
<path d="M44 65V75H72M66 69L72 75L66 81"/>
<path d="M103 54Q110 61 117 54L130 59L141 71L131 78L126 73V90H94V73L89 78L79 71L90 59Z" fill="#8c716a" stroke="#513e39"/>
<rect x="113" y="65" width="10" height="12" fill="#dbc6bf" stroke="#513e39"/>
</svg>
<div class="mt-4">Attach the photo. Ask for a bigger pocket and the same sleeves.</div>
<div aria-hidden="true" class="my-2 text-mute">↓</div>
<div class="border-l-2 border-ink pl-3"><b class="text-ink">AI + toolkit</b><br>Measure, edit, render, compare. Try another version if needed.</div>
<div aria-hidden="true" class="my-2 text-mute">↓</div>
<div>Review the options and pick the look you prefer.</div>
</div>
</div>
<div class="border border-t-0 border-hairline px-4 py-3 text-center"><b class="text-ink">Both paths</b> · Try the shirt on a moving avatar.</div>
</figure>

I made the assistant responsible for interpreting the request and choosing what to try next. I wrote Python tools for the measurements, 3D modeling, and checks. A small design file connects them. It keeps the cut, colors, and artwork separate so the assistant can change one thing at a time.

## How the toolkit works

<figure class="not-prose my-8 text-sm leading-relaxed">
<div class="border border-hairline p-4"><b class="text-ink">01 / Creator</b><div class="mt-2">“Keep the loose sleeves. Make the pocket bigger and move it down a little.”</div></div>
<div class="py-2 text-center text-mute">↓ Photo + instructions</div>
<div class="border border-hairline p-4 bg-surface-soft"><b class="text-ink">02 / Codex or Claude Code</b><div class="mt-2">Choose a pattern, mark the collar and hem, and record what must stay the same.</div></div>
<div class="py-2 text-center text-mute">↓ Design file</div>
<div class="border border-hairline p-4 bg-surface-soft"><b class="text-ink">03 / Python + Blender</b><div class="mt-2">Build the shirt and prepare it to move and fit over other clothes.</div>
<div class="mt-4 grid grid-cols-3 text-center gap-1 text-xs text-ink"><span class="bg-canvas p-2">3D model</span><span class="bg-canvas p-2">Textures</span><span class="bg-canvas p-2">Previews</span></div></div>
<div class="py-2 text-center text-mute">↓ Images + measurements</div>
<div class="border border-hairline p-4"><b class="text-ink">04 / AI review</b><div class="mt-2">Compare the versions with the photo and the fit you asked for.</div>
<div class="mt-3 border-t border-hairline pt-3">↺ Needs work? Revise the design in step 2.</div>
<div class="mt-2">↓ Ready to try? Package the model and textures.</div></div>
<div class="py-2 text-center text-mute">↓ Import into Roblox Studio</div>
<div class="border border-hairline p-4"><b class="text-ink">05 / Creator + Studio checks</b><div class="mt-2">Check the fit on different bodies. Walk, jump, and add another layer.</div></div>
</figure>

### A closer look at the design file

I used proportions so that the size of the photo wouldn't matter. The first pocket measured 21% of the shirt's length. In the reference, it was about 32%. I adjusted the size and position, then refined them after seeing the shirt on an avatar.

<figure class="not-prose my-8 text-sm">
<fieldset class="group border border-hairline p-4">
<legend class="px-2 font-semibold text-ink">Compare the pocket revisions</legend>
<div class="flex justify-center flex-wrap gap-4">
<label class="cursor-pointer py-2"><input type="radio" name="pocket" value="first" checked> First try</label>
<label class="cursor-pointer py-2"><input type="radio" name="pocket" value="final"> Saved design</label>
</div>
<svg viewBox="0 0 340 232" class="w-full max-w-sm mx-auto" role="img" aria-label="Illustration of the same oversized shirt with a small high pocket or a larger lower pocket">
<path fill="#8c716a" stroke="#6f5852" stroke-width="2" d="M137 18Q170 46 203 18L271 40L321 100L272 132L250 105L254 218Q170 225 86 218L90 105L68 132L19 100L69 40Z"/>
<path fill="none" stroke="#614943" stroke-width="2" d="M131 20Q170 61 209 20M90 105L69 40M250 105L271 40M27 94L73 125M313 94L267 125M86 211Q170 218 254 211"/>
<g class="group-has-[[value=final]:checked]:hidden" transform="translate(191 55) scale(.74)">
<rect width="49" height="57" rx="5" fill="#c6aaa5" stroke="#604944" stroke-dasharray="3 2"/>
<path stroke="#493736" stroke-width="3" d="M8 7V50"/>
</g>
<g class="hidden group-has-[[value=final]:checked]:block" transform="translate(185 71)">
<rect width="49" height="57" rx="5" fill="#c6aaa5" stroke="#604944" stroke-dasharray="3 2"/>
<path stroke="#493736" stroke-width="3" d="M8 7V50"/>
</g>
</svg>
<div class="text-center group-has-[[value=final]:checked]:hidden">Pocket height · 21% of shirt length</div>
<div class="text-center hidden group-has-[[value=final]:checked]:block">Pocket height · 28.6% of shirt length</div>
</fieldset>
<figcaption class="mt-2 text-mute">Illustration based on the recorded measurements. The pattern stays fixed as the pocket changes.</figcaption>
</figure>

I built a check that compares the shape of each rebuild with a saved version. That helps catch an accidental change to the sleeves while I'm working on the pocket. I still need to look at the images to judge the color and placement.

<figure class="not-prose my-8">
<div class="grid grid-cols-2 gap-3 items-end text-sm">
<div><img src="https://raw.githubusercontent.com/dhaniarfebrin/roblox-layered-clothing-kit/7ff1c48f08c956d37fab1f20e0a26c30ce9b356a/docs/img/pocket-oversized-tee-blender.png" loading="lazy" alt="Blender preview of the mauve shirt with a zip pocket"><div class="mt-2">Blender preview</div></div>
<div><img src="https://raw.githubusercontent.com/dhaniarfebrin/roblox-layered-clothing-kit/7ff1c48f08c956d37fab1f20e0a26c30ce9b356a/docs/img/pocket-oversized-tee.jpg" loading="lazy" alt="The same pocket shirt worn by It-Boy and Classic in Roblox Studio"><div class="mt-2">Roblox Studio</div></div>
</div>
<figcaption class="mt-3 text-sm text-mute">The same design on two bodies. Look at how much space is left between the pocket and the sleeve.</figcaption>
</figure>

## How I tested the pipeline

**Could the tools recognize a poor match?** I ran [four versions of a striped shirt](https://github.com/dhaniarfebrin/roblox-layered-clothing-kit/tree/main/docs/garment/pilot) through the same fit checks. One version came closer to the requested proportions but failed a check on the invisible surface used for layering. I rejected it. The most useful preview had a straighter waist, yet still missed three fit targets. The report kept those misses visible so the next attempt could pick up there.

<figure class="not-prose my-8">
<div class="grid grid-cols-2 gap-3 text-sm">
<div><img src="https://raw.githubusercontent.com/dhaniarfebrin/roblox-layered-clothing-kit/7ff1c48f08c956d37fab1f20e0a26c30ce9b356a/docs/garment/pilot/control.png" loading="lazy" alt="Original striped shirt narrowing at the waist"><div class="mt-2">Original cut</div></div>
<div><img src="https://raw.githubusercontent.com/dhaniarfebrin/roblox-layered-clothing-kit/7ff1c48f08c956d37fab1f20e0a26c30ce9b356a/docs/garment/pilot/shorter.png" loading="lazy" alt="Revised striped shirt with straighter sides"><div class="mt-2">Revised cut</div></div>
</div>
<figcaption class="mt-3 text-sm text-mute">Blender previews from the experiment. I kept the stripe pattern fixed so I could compare the waistlines.</figcaption>
</figure>

**Could a shirt pass validation and still look wrong?** The pocket tee passed Roblox Studio's accessory check with zero errors. It looked fine walking on both bodies, and I could layer it between a tank top and a vest. When the avatar jumped, the sleeves went stiff and formed rings near the hands. I saw the same problem on the plain oversized pattern.

Those two results shaped how I report progress. I keep the model checks, the comparison with the reference, and the in-game tests separate. When I open the project in a new AI session, the saved brief tells the assistant which version to continue from and which checks are still open.

## What the toolkit can do today

The toolkit currently supports short-sleeved T-shirts. Reusing a pattern makes it easy to explore colors, prints, and fit, but it also carries over flaws like the stiff sleeves. Supporting a jacket would take a new pattern and another round of movement and layering tests.

There's still a setup cost for beginners. The kit runs locally and needs Blender, Python, Roblox's templates, Roblox Studio, and an AI coding assistant. Importing a model into Studio can still require a manual step.

I published the [source code and example designs](https://github.com/dhaniarfebrin/roblox-layered-clothing-kit) along with an [illustrated walkthrough in Indonesian](https://github.com/dhaniarfebrin/roblox-layered-clothing-kit/blob/main/docs/garment/CARA-KERJA.md). The walkthrough follows one request from a reference photo to a wearable shirt and shows where the assistant can make another attempt on its own.
