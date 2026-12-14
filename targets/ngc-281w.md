---
layout: default
title: "NGC 281W by geeksville"
description: "## Processing summary\n\n- **Sessions:** 3\n- **Total exposure:** 0.25 hours\n- **Filters used:** Ha, OIII, Sii\n- **Observation dates:** 2026-10-29, 2026-11-03, 2026-11-06\n"
image: "/assets/targets/ngc-281w/hero_merged_SHO.jpg"
---

# NGC 281W

## Processing summary

- **Sessions:** 3
- **Total exposure:** 0.25 hours
- **Filters used:** Ha, OIII, Sii
- **Observation dates:** 2026-10-29, 2026-11-03, 2026-11-06




**Coordinates:** RA 0 52 46.753 / Dec +56 35 44.72




![NGC 281W](../../assets/targets/ngc-281w/hero_merged_SHO.jpg)



## Attribution & Export


**Dataset captured by:**

- [TXL99 at https://www.cloudynights.com/profile/306281-txls99/](https://www.cloudynights.com/forums/topic/862495-process-my-data-thread/page/112/#findComment-14915640)

- [https://www.cloudynights.com/profile/306281-txls99/](https://www.cloudynights.com/forums/topic/862495-process-my-data-thread/page/112/#findComment-14915640)




**Processed by:** Kevin Hester · kevinh@geeksville.com · Starbash 0.3.9



[Download Starbash export archive (`export.zip`)](https://github.com/geeksville/starbash-public/releases/download/exports/ngc-281w-export.zip)



Anyone can download and reprocess this target as they wish by running:

```bash
starbash import --url https://geeksville.github.io/starbash-public/targets/ngc-281w/
```



## Workflow



The stages used to process this target, with each stage's parameters:

<div class="sb-stages">
<style>
.sb-stages{margin:1.25em 0;font-size:.92rem;line-height:1.5}
.sb-stages ul{list-style:none;margin:.25rem 0;padding:0}
.sb-stages .sb-stage{margin:.35rem 0;padding-left:1.1rem;border-left:2px solid rgba(128,150,180,.45)}
.sb-stages .sb-stage-name{font-weight:600}
.sb-stages a.sb-stage-name{color:inherit;text-decoration:underline dotted;text-underline-offset:.15em}
.sb-stages .sb-tool,.sb-stages .sb-role,.sb-stages .sb-skip{display:inline-block;margin-left:.45rem;padding:.05rem .45rem;border:1px solid rgba(128,150,180,.55);border-radius:.7rem;font-size:.7rem;letter-spacing:.05em;text-transform:uppercase;opacity:.85;vertical-align:.1em}
.sb-stages .sb-skip{border-style:dashed}
.sb-stages .sb-stage.excluded{opacity:.55}
.sb-stages .sb-stage.excluded .sb-stage-name{text-decoration:line-through}
.sb-stages .sb-recipe{margin-left:.45rem;font-size:.78rem;opacity:.9}
.sb-stages .sb-stage-desc{margin-left:.45rem;opacity:.7;font-size:.85rem}
.sb-stages .sb-params{padding-left:1.35rem;margin:.1rem 0}
.sb-stages .sb-param{margin:.05rem 0}
.sb-stages .sb-pname{opacity:.92}
.sb-stages .sb-default{color:#9fb0c3;font-weight:400}
.sb-stages .sb-override{color:#ffb454;font-weight:700}
.sb-stages .sb-legend{font-size:.8rem;opacity:.85;margin:.2rem 0 .6rem}
</style>
<div class="sb-legend">Parameters: <span class="sb-default">grey = recipe default</span> &middot; <span class="sb-override">amber = this target&rsquo;s override</span></div>
<ul class="sb-stage-list">
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">master_dark</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Generate master dark</span></div>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">master_bias</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Generate master bias</span></div>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">master_flat</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Generate master flat</span></div>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">light_vs_bias</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Extract OSC light calibrated vs bias</span></div>
<ul class="sb-params">
<li class="sb-param" title="Light frame calibration options for OSC cameras"><span class="sb-pname">options</span> <span class="sb-default">= &quot;-cfa -equalize_cfa&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">light_vs_dark</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Extract OSC light calibrated vs dark</span></div>
<ul class="sb-params">
<li class="sb-param" title="Light frame calibration options for OSC cameras"><span class="sb-pname">options</span> <span class="sb-default">= &quot;-cfa -equalize_cfa&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">light_no_darks</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Calibrate OSC lights that have no dark frames available</span></div>
<ul class="sb-params">
<li class="sb-param" title="Light frame calibration options for OSC cameras"><span class="sb-pname">options</span> <span class="sb-default">= &quot;-cfa -equalize_cfa&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">palette_sho</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">SHO Hubble palette: R=Sii (+Ha), G=Ha/OIII/Sii blend (or synthetic), B=OIII</span></div>
<ul class="sb-params">
<li class="sb-param" title="Ha weight in the Ha/OIII green blend (0..1)"><span class="sb-pname">ha_weight</span> <span class="sb-default">= 0.4</span></li>
<li class="sb-param" title="OIII weight in the Ha/OIII green blend (0..1)"><span class="sb-pname">oiii_weight</span> <span class="sb-default">= 0.6</span></li>
<li class="sb-param" title="Fraction of Ha mixed into the Sii red channel when real Sii is present (0 = pure Sii, 0.25 = warm Hubble gold; 0..1)"><span class="sb-pname">ha_in_red</span> <span class="sb-default">= 0.25</span></li>
<li class="sb-param" title="Fraction of real Sii blended into the green channel when real Sii is present (keeps Sii shells warm golden-orange instead of brick red; 0..1)"><span class="sb-pname">sii_green_blend</span> <span class="sb-default">= 0.35</span></li>
<li class="sb-param" title="Boost red (Sii/Ha) signal above its sky floor; 1 = unchanged, try 1.1..1.5 for warmer golden-orange shells (&gt;=1)"><span class="sb-pname">red_strength</span> <span class="sb-default">= 1.15</span></li>
<li class="sb-param" title="Boost green channel signal above its sky floor; 1 = unchanged (&gt;=1)"><span class="sb-pname">green_strength</span> <span class="sb-default">= 1.05</span></li>
<li class="sb-param" title="Boost OIII (blue) signal above its sky floor; 1 = unchanged, try 1.1..1.6 for stronger blue cores (&gt;=1)"><span class="sb-pname">blue_strength</span> <span class="sb-default">= 1.1</span></li>
<li class="sb-param" title="Suppress red where boosted OIII dominates to prevent violet/purple cores; 0 = unchanged, 1 = strongest (0..1)"><span class="sb-pname">red_suppression</span> <span class="sb-default">= 0.5</span></li>
<li class="sb-param" title="Suppress excess green above (R + B) / 2 without altering R or B (SCNR-style green removal); 0 = keep green, 1 = classic golden/blue Hubble palette (0..1)"><span class="sb-pname">green_suppression</span> <span class="sb-default">= 0.95</span></li>
<li class="sb-param" title="Color saturation relative to luminance; 1.0 = full palette chroma, lower = softer, more natural tones (0..1.5)"><span class="sb-pname">saturation</span> <span class="sb-default">= 0.75</span></li>
<li class="sb-param" title="Linear value each channel&#x27;s P99 maps to; lower = gentler (less noise amplification and top-1% blowout), higher = brighter. Leave headroom for the display stretch (0.02..0.5)"><span class="sb-pname">signal_reference</span> <span class="sb-default">= 0.1</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">palette_hoo</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">HOO palette: R=Ha, G=OIII (optionally blended with Ha), B=OIII</span></div>
<ul class="sb-params">
<li class="sb-param" title="Ha contribution mixed into the green (OIII) channel (0..1); 0 = pure OIII green"><span class="sb-pname">green_ha_weight</span> <span class="sb-default">= 0.0</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">palette_broadband</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Broadband palette: load the denoised broadband stack and save it as broadband.fits</span></div>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">seqextract_haoiii</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Extract OSC HaOiii channels</span></div>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">stack_single_duo</span> <span class="sb-tool">python</span> <span class="sb-stage-desc">Stack OSC single duo (HaOiii) filter data: with separate Ha and Oiii channels</span></div>
<ul class="sb-params">
<li class="sb-param" title="Drizzle option for Siril seqapplyreg, set to empty string to disable, or -drizzle to enable"><span class="sb-pname">drizzle</span> <span class="sb-default">= &quot;-drizzle&quot;</span></li>
<li class="sb-param" title="Framing option for Siril seqapplyreg min/max/cog are recommended."><span class="sb-pname">framing</span> <span class="sb-default">= &quot;cog&quot;</span></li>
<li class="sb-param" title="Filtering options for Siril seqapplyreg (controls which frames are accepted for stacking)"><span class="sb-pname">filtering</span> <span class="sb-default">= &quot;-filter-wfwhm=80% -filter-round=80% -filter-bkg=80%&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">stack_osc</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Basic OSC stacking (no fancy narrowband extraction)</span></div>
<ul class="sb-params">
<li class="sb-param" title="Registration options for Siril stacking"><span class="sb-pname">registration</span> <span class="sb-default">= &quot;rej w 3 3&quot;</span></li>
<li class="sb-param" title="Filtering options for Siril (controls which frames are accepted for stacking) add -filter-round=80% -filter-bkg=80% for best results"><span class="sb-pname">filtering</span> <span class="sb-default">= &quot;-filter-wfwhm=80%&quot;</span></li>
<li class="sb-param" title="Drizzle option for Siril stacking, set to empty string to disable, or -drizzle to enable"><span class="sb-pname">drizzle</span> <span class="sb-default">= &quot;&quot;</span></li>
<li class="sb-param" title="Misc options for Siril stacking"><span class="sb-pname">options</span> <span class="sb-default">= &quot;-norm=addscale -output_norm -rgb_equal -32b&quot;</span></li>
<li class="sb-param" title="Framing option for Siril stacking min/max/cog are recommended. cog requires all images to have same dimensions, so min/max is a safer default."><span class="sb-pname">framing</span> <span class="sb-default">= &quot;max&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">report_stack_osc</span> <span class="sb-tool">python</span> <span class="sb-stage-desc">Record per-frame registration metrics for basic OSC stacks</span></div>
<ul class="sb-params">
<li class="sb-param" title="Registered sequence basename in process_dir (without _.seq suffix). stack_osc stacks r_osc, so r_osc_.seq carries the registration rows."><span class="sb-pname">seq_basename</span> <span class="sb-default">= &quot;r_osc&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">starnet</span> <span class="sb-tool">starnet</span> <span class="sb-stage-desc">Star removal with StarNet via Siril</span></div>
<ul class="sb-params">
<li class="sb-param" title="Options passed to the Siril &#x27;starnet&#x27; command (e.g. -stretch, -upscale, -stride=value)"><span class="sb-pname">params</span> <span class="sb-default">= &quot;-stretch&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">stack_dual_duo</span> <span class="sb-tool">python</span> <span class="sb-role">stack</span> <span class="sb-stage-desc">Stack OSC dual duo (HaOiii + SiiOiii) filter data: with separate Ha, Oiii and Sii channels</span></div>
<ul class="sb-params">
<li class="sb-param" title="Drizzle option for Siril seqapplyreg, set to empty string to disable, or -drizzle to enable"><span class="sb-pname">drizzle</span> <span class="sb-default">= &quot;-drizzle&quot;</span></li>
<li class="sb-param" title="Framing option for Siril seqapplyreg min/max/cog are recommended."><span class="sb-pname">framing</span> <span class="sb-default">= &quot;cog&quot;</span></li>
<li class="sb-param" title="Filtering options for Siril seqapplyreg (controls which frames are accepted for stacking). add -filter-round=80% -filter-bkg=80% for better results, but possibly too much rejection."><span class="sb-pname">filtering</span> <span class="sb-default">= &quot;-filter-wfwhm=80% -filter-round=80% -filter-bkg=80%&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">report_duo</span> <span class="sb-tool">python</span> <span class="sb-stage-desc">Record per-frame registration metrics for duo stacks</span></div>
<ul class="sb-params">
<li class="sb-param" title="Registered sequence basename in process_dir (without _.seq suffix)"><span class="sb-pname">seq_basename</span> <span class="sb-default">= &quot;r_all_ha&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><a class="sb-stage-name" href="https://raw.githubusercontent.com/geeksville/siril-scripts/refs/heads/main/processing/VeraLux_HyperMetric_Stretch.toml">veralux</a> <span class="sb-tool">python</span> <span class="sb-stage-desc">Do VeraLux HyperMetric Stretching</span></div>
<ul class="sb-params">
<li class="sb-param" title="What background level should be targeted for VeraLux HyperMetric Stretch"><span class="sb-pname">background</span> <span class="sb-default">= 0.1</span></li>
<li class="sb-param" title="Stretch (Log D): hyperbolic intensity. Higher = brighter midtones."><span class="sb-pname">log_d</span> <span class="sb-default">= 0.0</span></li>
<li class="sb-param" title="Highlight Protection (b): controls the stretch curve &#x27;knee&#x27;. Higher (&gt;6.0) protects stars from bloating; lower (&lt;2.0) gives brighter highlights but risks bloating."><span class="sb-pname">protect_b</span> <span class="sb-default">= 6.0</span></li>
<li class="sb-param" title="Star Recovery (White Point): color convergence. Determines how fast a saturated core fades to pure white; increase to fix &#x27;donut&#x27; artifacts or holes in stars."><span class="sb-pname">star_recovery</span> <span class="sb-default">= 3.5</span></li>
<li class="sb-param" title="Color Grip: vector strictness in highlights. 1.0 = pure vector (vivid); &lt; 1.0 = hybrid (softer stars)."><span class="sb-pname">color_grip</span> <span class="sb-default">= 1.0</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">stack_broadband</span> <span class="sb-tool">python</span> <span class="sb-stage-desc">Register broadband lights to the narrowband Ha plate and stack them as stacked_bb.fits</span></div>
<ul class="sb-params">
<li class="sb-param" title="Drizzle option for registering the broadband sequence to the narrowband plate. Empty is required: the Ha plate has no Bayer pattern and the lights are CFA, and Siril 1.4.4 crashes in seqapplyreg -drizzle on that mismatch. -drizzle is only safe when every member shares a CFA pattern."><span class="sb-pname">drizzle</span> <span class="sb-default">= &quot;&quot;</span></li>
<li class="sb-param" title="Framing for the registration. cog matches the duo stack, which is what makes the plates the same size."><span class="sb-pname">framing</span> <span class="sb-default">= &quot;cog&quot;</span></li>
<li class="sb-param" title="Which broadband frames seqapplyreg accepts before stacking."><span class="sb-pname">filtering</span> <span class="sb-default">= &quot;-filter-wfwhm=80% -filter-round=80% -filter-bkg=80%&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">crop</span> <span class="sb-tool">python</span> <span class="sb-stage-desc">Crop and rotate stacked FITS outputs</span></div>
<ul class="sb-params">
<li class="sb-param" title="Maximum crop width, in pixels or as a percentage of the source width; rounded down to a multiple of 16"><span class="sb-pname">crop_width</span> <span class="sb-override">= &quot;100%&quot;</span> <span class="sb-default">(default &quot;80%&quot;)</span></li>
<li class="sb-param" title="Maximum crop height, in pixels or as a percentage of the source height; rounded down to a multiple of 16"><span class="sb-pname">crop_height</span> <span class="sb-override">= &quot;100%&quot;</span> <span class="sb-default">(default &quot;80%&quot;)</span></li>
<li class="sb-param" title="Rotation angle in degrees after cropping; normalized to 0-360. Exact 90, 180 and 270 rotations keep the whole rotated image, so 90 and 270 also swap the output width and height."><span class="sb-pname">rotate_deg</span> <span class="sb-default">= 0</span></li>
<li class="sb-param" title="Mirror the output image horizontally (left-to-right)"><span class="sb-pname">flip_x</span> <span class="sb-default">= false</span></li>
<li class="sb-param" title="Mirror the output image vertically (top-to-bottom)"><span class="sb-pname">flip_y</span> <span class="sb-override">= true</span> <span class="sb-default">(default false)</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">background</span> <span class="sb-tool">graxpert</span> <span class="sb-role">background</span> <span class="sb-stage-desc">Do background subtraction with graxpert</span></div>
<ul class="sb-params">
<li class="sb-param" title="Smoothing option for graxpert background extraction"><span class="sb-pname">smoothing_option</span> <span class="sb-default">= 0.5</span></li>
<li class="sb-param" title="AI version for graxpert background extraction"><span class="sb-pname">ai_version</span> <span class="sb-default">= &quot;1.0.1&quot;</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">blur_exterminator</span> <span class="sb-tool">rc-astro</span> <span class="sb-role">deblur</span> <span class="sb-stage-desc">Sharpen/deconvolve with BlurXTerminator (rc-astro bxt)</span></div>
<ul class="sb-params">
<li class="sb-param" title="BlurXTerminator stellar sharpening strength (0..1)"><span class="sb-pname">sharpen_stars</span> <span class="sb-default">= 0.5</span></li>
<li class="sb-param" title="BlurXTerminator non-stellar sharpening strength (0..1)"><span class="sb-pname">sharpen_nonstellar</span> <span class="sb-default">= 0.5</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">noise_exterminator</span> <span class="sb-tool">rc-astro</span> <span class="sb-role">denoise</span> <span class="sb-stage-desc">Denoise with NoiseXTerminator (rc-astro nxt)</span></div>
<ul class="sb-params">
<li class="sb-param" title="NoiseXTerminator overall denoise strength (0..1)"><span class="sb-pname">denoise</span> <span class="sb-default">= 0.9</span></li>
<li class="sb-param" title="NoiseXTerminator intensity denoise strength (0..1)"><span class="sb-pname">denoise_intensity</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="NoiseXTerminator chrominance denoise strength (0..1)"><span class="sb-pname">denoise_color</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="NoiseXTerminator high-frequency (small scale) denoise strength (0..1)"><span class="sb-pname">denoise_hf</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="NoiseXTerminator low-frequency (large scale) denoise strength (0..1)"><span class="sb-pname">denoise_lf</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="NoiseXTerminator high-frequency intensity denoise strength (0..1)"><span class="sb-pname">denoise_intensity_hf</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="NoiseXTerminator low-frequency intensity denoise strength (0..1)"><span class="sb-pname">denoise_intensity_lf</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="NoiseXTerminator high-frequency color denoise strength (0..1)"><span class="sb-pname">denoise_color_hf</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="NoiseXTerminator low-frequency color denoise strength (0..1)"><span class="sb-pname">denoise_color_lf</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="Pixel scale of the low/high frequency transition band (1..100)"><span class="sb-pname">frequency_scale</span> <span class="sb-default">(no default)</span></li>
<li class="sb-param" title="Number of denoising iterations (1..5)"><span class="sb-pname">iterations</span> <span class="sb-default">= 2</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">deconv-obj</span> <span class="sb-tool">graxpert</span> <span class="sb-role">deblur</span> <span class="sb-stage-desc">Do object deconvolution with graxpert</span></div>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">grax-denoise</span> <span class="sb-tool">graxpert</span> <span class="sb-role">denoise</span> <span class="sb-stage-desc">Do denoising with graxpert</span></div>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">merge_stars</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Screen-blend the removed stars back into the stretched starless image</span></div>
<ul class="sb-params">
<li class="sb-param" title="asinh stretch factor applied to the normalized starmask before blending (higher = more faint stars visible)"><span class="sb-pname">stretch</span> <span class="sb-override">= 500.0</span> <span class="sb-default">(default 500.0)</span></li>
<li class="sb-param" title="Opacity/brightness multiplier for the stretched star layer before screen-blending (0 = starless, 1 = full brightness; 0..1)"><span class="sb-pname">star_amount</span> <span class="sb-override">= 0.5</span> <span class="sb-default">(default 0.6)</span></li>
<li class="sb-param" title="How much residual star light is knocked out of the starless under the star mask before blending (0 = keep it, 1 = fully remove). The residuals carry the palette&#x27;s narrowband star tint; removing them lets the neutral star layer show"><span class="sb-pname">star_residual_removal</span> <span class="sb-override">= 0.1</span> <span class="sb-default">(default 0.1)</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">thumbnail</span> <span class="sb-tool">siril</span> <span class="sb-stage-desc">Generate a stretched thumbnail image</span></div>
<ul class="sb-params">
<li class="sb-param" title="Maximum dimension for the thumbnail image"><span class="sb-pname">size</span> <span class="sb-default">= 1600</span></li>
<li class="sb-param" title="Quality setting for the thumbnail image (1-100)"><span class="sb-pname">quality</span> <span class="sb-default">= 95</span></li>
</ul>
</li>
<li class="sb-stage">
<div class="sb-stage-head"><span class="sb-stage-name">stack_import</span> <span class="sb-stage-desc">Import pre-stacked channels (this target was imported with &#x27;sb import&#x27;)</span></div>
</li>
</ul>
</div>




[View processing workflow](../../assets/targets/ngc-281w/main.toml)


## Sessions


### 2026-10-29



| Focal length | Focal ratio | Image scale |
| --- | --- | --- |
| 1676.384 mm | — | 0.46 arcsec/pixel |


| Equipment | Model |
| --- | --- |
| camera | ZWO ASI533MM Pro |
| telescope | EQMod Mount |
| filter | Ha |


![Session timeline](../../assets/targets/ngc-281w/session-1.svg)


### 2026-11-03



| Focal length | Focal ratio | Image scale |
| --- | --- | --- |
| 1676.3839 mm | — | 0.46 arcsec/pixel |


| Equipment | Model |
| --- | --- |
| camera | ZWO ASI533MM Pro |
| telescope | EQMod Mount |
| filter | Sii |


![Session timeline](../../assets/targets/ngc-281w/session-2.svg)


### 2026-11-06



| Focal length | Focal ratio | Image scale |
| --- | --- | --- |
| 1676.384 mm | — | 0.46 arcsec/pixel |


| Equipment | Model |
| --- | --- |
| camera | ZWO ASI533MM Pro |
| telescope | EQMod Mount |
| filter | OIII |


![Session timeline](../../assets/targets/ngc-281w/session-3.svg)




## Files

The files in this target's output directory:

<div class="sb-files">
<style>
.sb-files{margin:1.25em 0;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;font-size:.85rem;line-height:1.55}
.sb-files .sb-file-legend{opacity:.8;margin:.2rem 0 .6rem}
.sb-files ul{list-style:none;margin:0;padding:0}
.sb-files ul.sb-file-list{padding-left:1.05rem;border-left:1px solid rgba(128,150,180,.35)}
.sb-files>ul.sb-file-list{padding-left:0;border-left:0}
.sb-files li{margin:.08rem 0;white-space:nowrap}
.sb-files .sb-dir-name{font-weight:600;color:#cfd8e3}
.sb-files .sb-file-name{color:#e6ebf1}
.sb-files .sb-size{color:#8fa0b4;margin-left:.6rem;font-size:.78rem}
</style>
<div class="sb-file-legend">1 folder(s) · 32 file(s)</div>
<ul class="sb-file-list">
<li class="sb-dir"><span class="sb-dir-name">.starbash/</span>
<ul class="sb-file-list">
<li class="sb-file"><span class="sb-file-name">about.toml</span><span class="sb-size">845 B</span></li>
<li class="sb-file"><span class="sb-file-name">main.toml</span><span class="sb-size">9.0 KB</span></li>
<li class="sb-file"><span class="sb-file-name">run-log.toml</span><span class="sb-size">23.4 KB</span></li>
<li class="sb-file"><span class="sb-file-name">sessions.toml</span><span class="sb-size">2.9 KB</span></li>
<li class="sb-file"><span class="sb-file-name">starbash.log</span><span class="sb-size">1.6 KB</span></li>
</ul>
</li>
<li class="sb-file"><span class="sb-file-name">bk_crop_stacked_Ha.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">bk_crop_stacked_OIII.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">bk_crop_stacked_Sii.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">bx_bk_crop_stacked_Ha.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">bx_bk_crop_stacked_OIII.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">bx_bk_crop_stacked_Sii.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">crop_stacked_Ha.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">crop_stacked_OIII.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">crop_stacked_Sii.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">hero_merged_SHO.jpg</span><span class="sb-size">346.4 KB</span></li>
<li class="sb-file"><span class="sb-file-name">hms_starless_HOO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">hms_starless_SHO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">HOO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">merged_HOO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">merged_HOO.jpg</span><span class="sb-size">247.1 KB</span></li>
<li class="sb-file"><span class="sb-file-name">merged_SHO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">nx_bx_bk_crop_stacked_Ha.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">nx_bx_bk_crop_stacked_OIII.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">nx_bx_bk_crop_stacked_Sii.fits</span><span class="sb-size">30.1 MB</span></li>
<li class="sb-file"><span class="sb-file-name">SHO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">stacked_Ha.fits</span><span class="sb-size">30.3 MB</span></li>
<li class="sb-file"><span class="sb-file-name">stacked_OIII.fits</span><span class="sb-size">30.3 MB</span></li>
<li class="sb-file"><span class="sb-file-name">stacked_Sii.fits</span><span class="sb-size">30.3 MB</span></li>
<li class="sb-file"><span class="sb-file-name">starless_HOO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">starless_SHO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">starmask_HOO.fits</span><span class="sb-size">90.2 MB</span></li>
<li class="sb-file"><span class="sb-file-name">starmask_SHO.fits</span><span class="sb-size">90.2 MB</span></li>
</ul>
</div>

