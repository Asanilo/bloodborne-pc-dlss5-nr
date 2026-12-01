# DLSS Frame Generation and NVIDIA Reflex on Linux (2026-10-18)

## Play the native Ada candidate

On branch `native/mfg`, the Linux RTX 4060 Laptop candidate defaults to NVIDIA 310.9.16 Lite and also supports the full 310.9.1 model. At 3x–6x it
computes each intermediate directly from the same two game frames. The
2x setting uses stock NGX. The earliest 4x cascade remains an optional comparison.

Select an output resolution and a DLSS preset in the graphics settings. To start at fixed 3x:

```sh
BB_DLSSG_DIRECT=1 BB_FRAME_GEN=dlss BB_FRAME_GEN_MULTIPLIER=3 ./run.sh
```

Use Insert or L3+R3 to change the multiplier between 2x and 6x. The direct
path runs on the draw queue, uses the game's camera and motion vectors, and
restores HUD pixels from the rendered frame when the HUD-less scene is
available. Changing output or internal render resolution rebuilds the generation context.
The first real frame after the change seeds history. The log prints the actual output and
render resolution and the selected multiplier. Outputs without a measured execution
profile use the stock multiplier available for the GPU. The full-model FG
library is the Linux x86-64 release `libnvidia-ngx-dlssg.so.310.9.1` (SHA-256
`aef4c911831b0381a6afa0164b743138e8571822646b6a4226e810a035ad678e`).

### Default DLSS-G performance mode on Linux

Linux defaults to Lite with the official FG library
`libnvidia-ngx-dlssg.so.310.9.16`. Keep the Super Resolution preset and the
frame-generation multiplier at the settings you want. With stock 2x the bridge
asks NGX for Lite candidate blending when it creates the feature. With
`BB_DLSSG_DIRECT=1`, 3x–6x run the same Lite model at the selected fractions.
For a Lite session, keep only the target FG library across NGX's search
directories (the player's DLSS folder and the folder beside bb-probe). This
avoids an older stock FG library at 2x while direct uses the pinned Lite
library. Stock 2x needs the updated `libbbport_dlss.so` from this candidate.
The original full 3x–6x path still requires the 310.9.1 FG library. The local launcher defaults to Lite on the draw queue:
`./out/native-mfg/play-mfg 1920x1080 quality 6`.
Set `BB_DLSSG_LITE=0` on that command to select the separate full runtime.
`play-mfg-lite` remains an explicit Lite entry. Set `BB_DLSSG_ASYNC=1` to
opt into dedicated compute independently of the model. The Lite geometry table covers the same 36 output
sizes as the full model. The creation parameter is documented in the
[NVIDIA 310.9.16 SDK](https://github.com/NVIDIA/DLSS/blob/v310.9.16/include/nvsdk_ngx_defs_dlssg.h).

At 1080p Quality on the RTX 4060 Laptop, the stock command stream confirmed
`Kernel_BlendCandidatesFGLite`. The original and Lite schedules each prepare
the pair once with 42 launches. Each subsequent output takes 35 launches in
the original schedule and three in Lite. In the moving stripe fixture the direct
midpoint matched the stock Lite RGBA readback including a camera change.
Across all five multipliers the eleven distinct times yielded eleven distinct
images in order, with a maximum measured centroid error of one output pixel.

With the same 310.9.16 stock library at 2x, the clinic camera held still
at 1080p Quality. Recreating the feature selected default, Lite, Lite and
default in that order in a single process. Each window contained four
full five-second intervals. Default produced 2,667 real frames in 40.032 s
(66.62/s), and Lite produced 2,900 in 40.027 s (72.45/s, +8.75%).
The time spent on GPU commands inside NGX Evaluate averaged about 2.77 ms
for default and 1.74 ms for Lite. This run used four GPU timestamps and
shared the GPU with the desktop compositor. Earlier clean launches in
separate processes yielded conflicting FPS with changing desktop and GPU
compute activity; those runs could not isolate the effect of the model.

In separate clinic camera-turn captures, a fixed scene grid tracked 83
patches for default and 73 for Lite across five consecutive real pairs each.
Both sets had a median generated position of 50% of the endpoint motion.
The two turns used different endpoints, so the comparison establishes
motion phase, not a pixel-matched quality ranking.

On the final player (`9f241b3`), 1080p Quality Lite 3x produced 73.61
real frames/s (220.77 presenter images/s). Changing the multiplier to 6x
in the same session produced 69.88 / 419.27. Full 6x using the same
renderer, present queue, scene and 310.9.1 full model in a separate
session measured 46.02 / 276.08; desktop compositor load differed.
The 6x session switched live to 1440p Performance, reinitialized at
2560×1440 from 1280×720 with five phases, switched back to 3x and exited.
These camera-turn sequences were sampled after the 1920×1080 presentation
resize. At 1440p, 29 accepted tracks across two complete 6x groups had
median positions of 17.2%, 33.5%, 50.0%, 66.0% and 83.3%. In five complete
3x groups, 56 accepted tracks gave 33.45% and 66.2%. Four offscreen layout
representatives also passed the phase-position check and stock Lite RGBA
midpoint check on the final core. At 1440p with 720p guides the synthetic
stripe moved 24 output pixels and its matching guide velocity was −12
render pixels. Giving it −24 render pixels instead preserved stock midpoint
identity but failed the ideal fractional-position check.

### Optional dedicated compute queue

Set `BB_DLSSG_ASYNC=1` before launch to request a dedicated Vulkan compute
queue for Linux DLSS frame generation. The game snapshots colour and motion
and alternates its depth and HUD-less inputs. Stock NGX runs at 2x; the direct
executor runs at fixed 3x–6x. The complete group becomes ready on one timeline
signal. The presenter encodes its phases into its own images in the first
presentation submission, then retires the generation outputs at that reader
tick so they can be reused while the encoded images are paced. It captures the
game's brightness LUT on the draw queue before the game can recycle its view.
The 6x early-first-phase experiment applies to the draw-queue route only.

The queue requires additional VRAM. At 6x the three producer slots can use
ten more RGBA8 output textures than the original route (about 79 MiB at 1080p
or 316 MiB at 4K, before alignment and input snapshots). Unavailable queue
capacity or an output allocation exceeding the available budget keeps or
returns generation to the draw queue. The existing FSR async queue takes
priority when explicitly requested. Omit `BB_DLSSG_ASYNC` to use the
original draw-queue route.

For the stock 2x queue comparison, one process held the clinic camera fixed
and reserved both queue families throughout. Six 20-second windows tested
the original handoff, the snapshot handoff on the graphics queue, and the
same handoff on the dedicated compute queue, then reversed the order.
Real frames/s were 65.55, 67.96, 73.16, 78.03, 69.13 and 59.46. Both
compute windows exceeded the matching serial windows; compositor activity
varied. The alternative second queue *in the graphics family* had no
repeatable in-game advantage in separate reverse-order tests.

A high-multiplier prototype held generated images until their individual
presents. In one 6x trace that produced 554 complete groups and 78 real-only
groups: 39 exhausted producer slots, each followed by a history seed. With
the whole-group encoding and early retirement described above, the same clinic
test produced 895 consecutive groups of five generated images and one real
image, zero real-only groups, and 5,377 successful present returns including
the partial boundaries. These are Vulkan presentation calls, not physical
scanout. At 1440p Quality, a live 3x run tracked 142 patches across seven
complete groups; median motion positions were 33.3% and 66.7%.

The production Lite 6x launch also produced complete groups in the measured
steady windows. Across separate launches the draw-queue results were 58.97
and 67.62 real frames/s. Compute gave 64.39 and 65.85. To remove the launch
difference, a diagnostic based on the same renderer changed the route only
when recreating the feature at the same clinic camera angle. The order was
draw, compute, compute, draw: 68.13, 67.53, 68.02 and 67.68 real frames/s.
That gives 67.90 vs 67.78 real frames/s at fixed Lite 6x, within run variation.
The dedicated queue helped stock 2x here, but Lite 6x showed no repeatable
throughput gain from changing queue alone. In a separate synthetic workload
with about 11 ms of rendering, the dedicated queue improved drained batch
throughput by 2.6%; with about 2.5 ms of rendering it improved it by 17.3%.
Queue overlap by itself cannot predict the net gain.

For full-model 6x, two clean production runs gave 47.77 real frames/s
(286.62 presenter images/s) on the original route and 56.57 (339.43) on
dedicated compute. Both ran 2,000 consecutive steady source pairs without
a new missed batch. This is a one-pass comparison from separate processes;
there was no reverse-order full-model repeat. Switching FG off released the
surplus encoded images (44,236,800 bytes per presenter slot in this session).
FSR 3.1 then generated frames and switching back to DLSS-G rebuilt the five
phases and ran through normal exit.

One launch of the production build at 1080p Lite 6x (dedicated FG queue off,
separate presentation queue on) lost the device shortly after the first
generated present on driver 620.70.06. The driver logged Xid 31. The same
binary and configuration subsequently entered the clinic, produced complete
6x groups and exited normally without resetting the GPU. The cause of this
first-run failure is unresolved.

### Resolution and preset changes

The output table covers the 35 menu sizes up to 3840×2160 in pixel count, including
1280×800, 2560×1600, 3440×1440 and 5120×1440, plus the common 1366×768 monitor size.
The three larger menu entries (3840×2400, 5120×2160, 7680×2160) and unlisted custom
outputs use stock NGX. The multiplier stays at the player's selection across supported outputs. The model
uses the real depth/motion extent for Native AA, Quality, Balanced, Performance
and Ultra Performance, including different alignments at launch and on a live change.
For example, 1080p Balanced can supply 1128×632 at launch and 1130×636 after a
preset switch. The game uses 1912×1072 for its hybrid 1080p Native AA launch so
that the scene can be distinguished from the UI.

In the clinic on the RTX 4060 Laptop, 720p Balanced 3x (752×424) switched to
Performance 6x (640×360) and back in the same session. The final compositor ran
at 1920×1080. A camera turn in Performance tracked five different intermediate
positions at 16%, 33%, 50%, 66% and 83% of the distance between the real frames.
After returning to Balanced the two positions were 33% and 67%. These are
medians from 8 and 14 accepted scene patches, respectively, on a fixed 24-patch
grid. Each 48×48 patch had to move at least 10 pixels between endpoints and score
at least 0.80 normalized correlation, with a 0.03 margin over the next match
outside a six-pixel radius, in every image. Positions are projected onto each
patch's endpoint displacement.

The synthetic high-resolution comparison moved a textured stripe by 24 output
pixels per source frame, with a matching velocity in render pixels. At 2560×1440
and 3840×2160 with 1280×720 guides, the required horizontal velocities were
−12 and −8, respectively. For both outputs, all corresponding stock 2x and
direct midpoint readbacks matched across the full RGBA image. Across 2x–6x
the eleven distinct fractions stayed ordered and the largest steady-state
centroid error was 0.20 output pixels. A fixture that supplied −24 *render*
pixels at both resolutions produced up to 6.92 pixels of error at 4K. On the final
`be123c6` build, offscreen 4x comparisons covered all four execution layouts at
640×360 (424×240 guides), 1920×1080 (1280×720), 2560×1440 (1280×720)
and 5120×1440 (3416×960). All three generated phases in each case
were distinct and ordered, with centroid error below 0.001 pixels in this fixture.

At 2560×1440 Performance with fixed direct 3x on candidate `be123c6`, the
uncapped clinic scene produced 392 real frames in 10.016 seconds (39.14/s).
The Render overlay averaged 117.5/s during the same windows. The Linux desktop
compositor was active. This sample measures prepared real frames and the
presenter's render counter. With the multiplier kept at 3x, the same session
switched live to 1080p (952×532 guides) and back to 1440p (1280×720), then
exited normally. After the return, tracking all five consecutive endpoint pairs
yielded 28 qualifying patch tracks and median phase positions of 33.5% and
66.5%. The window used for those presenter readbacks was 1920×1080.

### RTX 4060 Laptop gameplay comparison

A private Iosefka's Clinic save, driver 620.70.06, Reflex On and Immediate
presentation were used on a 165 Hz display. At 3x, a shelf detail crossed
the screen from x=500 to x=397 pixels in one camera turn. In between, it was
at x=466 and x=431, or 33.0% and 67.0% of the displacement. Positions come
from normalized cross-correlation of the same 74×78 patch in four consecutive
presenter input images. On three consecutive source pairs, a larger patch of
the shelves gave phase fractions of 0.336–0.343 and 0.665–0.671. The hood and
face edges looked slightly softer on the generated frames in this sample.
A static capture kept the health-bar detail in place.

![Shelf and hunter detail at the two endpoints and both direct 3x phases](figures/dlssg-direct-clinic.png)

The benchmark and crops used commit `3b49926`. The final player build
(`f74ac57`) also ran a continuous camera turn after the display-buffer
retirement fix. Three consecutive real-frame pairs were checked with a
fixed grid of fifteen 64×64 patches. For each pair, 9, 10 and 11 tracks
respectively met the correlation and displacement criteria. Their median
phase positions were 33.04% / 66.67%, 33.16% / 67.02% and 33.32% / 66.67%.
Each accepted patch moved at least 12 pixels between real frames, scored
at least 0.80 normalized correlation at all three matches and beat the
next distinct position outside the five-pixel exclusion box by at least 0.035.

| Multiplier | Uncapped source frames/s | Uncapped presenter images/s | FG GPU ms per source pair at 35 FPS | Within-group present interval at 35 FPS |
| --- | ---: | ---: | ---: | ---: |
| Stock 2x | 63.20 | 126.4 | 4.040 | 14.291 ms |
| Direct 3x | 54.77 | 164.27 | 5.943 | 9.535 ms |
| Direct 6x | 40.4 | 241.6 | — | — |

The uncapped comparison counts prepared real frames per elapsed second with
the clinic camera stationary at 1920×1080 DLSS Quality. Presentation rates come from the overlay; the
6x result is a single stable sampling window. The separate 35 FPS run used
Vulkan timestamps around FG and CPU timestamps at `vkQueuePresentKHR` return.
All 602 complete 2x groups contained two returns and all 190 complete 3x
groups contained three. The 3x within-group 95th percentile was 9.734 ms,
and the median from a real frame to the next generated one was 9.541 ms.
Median real-frame flip spacing was 28.625 ms for both settings. Physical
scanout and input-to-photon latency were not measured.

The in-game checks covered all five multipliers, a transition through FG Off,
a Hunter’s Mark reload in the clinic, and normal exit. The same-pair core
tests below also cover camera history. The model, GPU programs and numerical ABI are pinned
to this SDK release. The output resolution selects buffer sizes, image extents, workgroup
counts and kernel parameters. Output geometry also selects the levels of the motion
pyramid. On the nine smallest profiled outputs the original model combines two
motion-processing steps into its push kernel. The motion and depth calculations use the actual guide
texture dimensions, including the game's rounding at startup and during live preset
changes. [CPU-only profile generators](../tools/dlssg_stage_probe/profile/README.md).

### Stock DLSS-G and FSR 3.1 at 2x on RTX 4060 Laptop

On player build `be123c6`, both FG backends used DLSS Quality (1280×720
to 1920×1080), Reflex On, Immediate presentation and the same graphics
queue. FSR asynchronous compute was off. The camera stayed in the clinic.
The uncapped run used no GPU profiler. After warm-up, four consecutive
five-second reporting intervals were counted per visit, in FSR–DLSS–DLSS–FSR
order. The overlay's Render rate counts presenter images. Each pooled
source rate below divides the sum of the real frame counts by elapsed time.

| Setting | Real FPS, first / second visit | Pooled real FPS | Overlay Render/s | Mean time per real frame |
| --- | ---: | ---: | ---: | ---: |
| FSR 3.1 FG 2x | 67.88 / 68.04 | 67.96 | 135.94 | 14.71 ms |
| Stock DLSS-G 2x | 58.93 / 60.03 | 59.48 | 118.95 | 16.81 ms |

With FG off, the first 20-second window was still warming up (67.57 FPS).
The last, warm 20.020 seconds yielded 1,652 real frames (82.52 FPS).
The two 2x backends differed by 2.10 ms per real frame under these conditions.

A separate diagnostic build placed four Vulkan all-commands timestamps on the
same draw command buffer around FG input barriers, backend evaluation, and
output barriers. Per-dispatch timestamps were disabled. Values below are
means from the last two consecutive 300-frame blocks, shown separately.

| 2x backend | Input barriers (ms) | Backend call (ms) | Output barriers (ms) | Source flip interval median / p95 (ms) |
| --- | ---: | ---: | ---: | ---: |
| FSR 3.1 | 0.000 / 0.000 | 1.609 / 1.600 | 0.007 / 0.010 | 13.67 / 18.86 |
| Stock DLSS-G | 0.033 / 0.034 | 3.194 / 3.578 | 0.010 / 0.010 | 16.57 / 25.39 |

The timed backend calls were FSR Prepare + RecordDispatch and one NGX
FrameGenEvaluate. Earlier shared scene capture and subsequent encoding and
presentation are outside this interval. The 1.78 ms difference between mean
backend times is the largest measured contributor to the 2.10 ms difference
in the clean runs. GPU timings and clean throughput come from separate
sessions, with the desktop compositor active. The measured DLSS colour-view
cache miss occurred once at initialization. The presenter trace contained
446 consecutive complete FSR groups and 383 DLSS groups, each with one
generated and one real image. All 893 FSR and 768 DLSS vkQueuePresentKHR
calls in their captured traces returned success. These are application
presentation counts. The FG-off control trace had 472 consecutive real
presents, no generated images, and a source flip interval of 13.18 ms
median / 20.55 ms p95. Neither physical scanout nor image quality was measured.

### Backend changes and intermediate-frame lifetime

Asynchronous FSR 3.1 (opt-in with `BB_FG_ASYNC=1`) lends images to the
present thread from three dedicated slots. A loan lasts until the presenter
returns its slot. The next computation waits for the previous GPU reader's
timeline value. A resize waits for both writer and reader before replacing
the image. If all slots are lent out, the game presents its real frame and
restarts interpolation history on the next available slot.

Direct DLSS-G seeds a new real frame whenever its color input switches between
HUD-less scene color and the finished frame. The affected pair yields just
the real frame. On a multiplier reduction, each present slot frees surplus
encoded images after its previous submission completes.

On player build `e9da4ae`, async FSR used compute queue family 2. A switch
to direct DLSS-G resumed 3x in the same session. Disabling and restoring
the HUD-less input each produced a single real-frame group and then normal
3x groups. In a 6x→2x transition, the three present slots freed 35,389,440
bytes each (101.25 MiB total). Turning FG off then freed another 25.3125 MiB.
These are the actual VMA allocation sizes of the encoded present images.

With the source capped at 35 FPS, two stock 2x→direct 3x transitions took
33.303 and 33.561 ms of CPU time to initialize the executor. The longest
intervals between successive real-frame present returns were 47.598 and
47.782 ms, against a 28.628 ms median in the first pre-switch window.
Both intervals included two successful generated presents. The corresponding
longest source flip intervals were 29.172 and 29.084 ms. Present timestamps
carry the image kind, draw tick, reuse flag and Vulkan result.

In an offscreen breakdown of that version, buffer creation accounted for
15.318 ms and image creation 5.491 ms, compared with 2.469 ms to import
the programs (medians of three runs). Player build `07a4c01` uses the
game's existing Vulkan Memory Allocator for those resources. It still
destroys them on leaving direct mode. The first direct initialization
in two game sessions took 18.892 and 19.259 ms. One of those sessions
ended with supervisor status 143 before it produced a full timing trace.
In the completed session, two subsequent 2x→3x transitions took 13.678
and 14.010 ms to initialize. The longest real-present return intervals
remained 47.743 and 47.454 ms, both with two generated presents in between.
Across all successful presents, the longest gaps were 30.339 and 28.669 ms.
The new allocator reproduced the old full-image hashes for all seven phases
tested across 3x and 6x, including the following camera change.

The 1080p Quality executor records 119 full memory barriers per steady 3x
pair and 230 per 6x pair (core only). A fixed-profile experiment grouped
adjacent work with disjoint buffer and image accesses, reducing those counts
to 112 and 217. The RTX 4060 Laptop reproduced the reference RGBA digests
for all tested phases and the following camera change. In two 6x runs per
variant, each taking 32 warmed GPU timestamp samples, the mean of the run
medians was 8.704 ms with the existing schedule and 8.672 ms with the grouped
barriers. This difference was smaller than the spread between baseline runs.
A second, warmed 3x test in A/B/B/A order averaged 4.187 ms for the original
schedule and 4.717 ms for the grouped one. GPU clocks varied. The player
keeps the original barriers.

### Community leads for uncapped 2x–6x

The full-model comparison uses stock NGX at 2x and the original 310.9.1 Ada model at
3x–6x. The ideas below are research candidates. Fixed multiplier and source
frame cap should remain independent controls.

On the RTX 4060 Laptop, player `07a4c01` ran every setting in one clinic
session at a fixed camera angle, with 1080p DLSS Quality, Reflex On,
Immediate presentation and no source cap. Each row covers three complete
five-second windows with the menu closed. Source FPS is the number of real
frame preparations divided by elapsed time. Output is the overlay Render
call rate. The 3x repeat at the end checks drift.

| Setting | Source FPS | Application outputs/s |
| --- | ---: | ---: |
| Off | 86.20 | 86.23 |
| Stock 2x | 61.20 | 122.40 |
| Direct 3x | 54.20 | 162.70 |
| Direct 4x | 50.25 | 201.27 |
| Direct 5x | 47.54 | 237.57 |
| Direct 6x | 42.45 | 255.00 |
| Direct 3x, repeat | 54.50 | 163.57 |

For this scene, 2x approaches a 120 Hz target; 3x approaches the panel's
165 Hz refresh rate. Going from 3x to 6x lengthens the mean source-frame
interval from 18.45 to 23.56 ms. These application counters do not measure
scanout or input-to-photon latency. The fixed view also leaves combat and
particle-heavy scenes to be measured.

**A lighter model per generated frame.** The sdli1995 project reports that
its Windows RTX 3070 tests at 4x spent about 45% less GPU time per generated
image with FG Lite, with visible trade-offs around HUD and occlusion edges.
NVIDIA describes its FG Preset C as replacing the second model with a
lighter algorithm. Both findings target the work repeated for each requested
time. Our full path dispatches 42 kernels once per real pair and 35 more per
generated image. [Community measurements](https://github.com/sdli1995/dlssg_for_sm86/blob/main/README.md)
· [NVIDIA model description](https://www.nvidia.com/en-eu/geforce/news/dlss-4-5-crossout-remastered-modern-warfare-4-frame-gen-beta/)

The official Linux 310.9.16 release (SHA-256
`574839cae01c835de4d5845c36ca9cf75361f8160bd52397142c36a24e29e6f7`)
contains a linked Ada `Kernel_BlendCandidatesFGLite` program. Scanning both
releases with the profile rebuilder's ELF reader found one in 310.9.16 and
zero in 310.9.1. A byte search also located 55 of our 57 pinned program
blobs and all 67 initialized buffer payloads unchanged in the newer file.
The two unmatched blobs were `Kernel_BlendCandidatesFused` and
`Kernel_DownsampleRGBAndEstimateUIFused`. The old dispatch table cannot be
assumed to describe the new path. The implementation above uses an independent Lite profile derived from stock 2x output and validated against the same input pairs across 2x–6x. [Linux SDK release](https://github.com/NVIDIA/DLSS/releases/tag/v310.9.16)

**Manual player controls.** The player chooses a fixed 2x–6x multiplier
and a separate quality preset. Keep automatic multiplier selection out of
the player roadmap. The lsfg-vk fork's measurements of real-frame cadence
are useful for development. MFG Unlocker provides a precedent for assignable
fixed-mode shortcuts and a status page.
[Community scheduler validation](https://github.com/eugeniosegala/lsfg-vk-experimental/blob/7c2e1436ce99b5fde9eb1890e8a8b23cab892907/docs/Adaptive-Validation.md)
· [MFG Unlocker controls](https://github.com/dashdogy/MFG-Unlocker/blob/main/docs/menu.md)

**Reduce the work after interpolation.** Put GPU timestamps around the model,
HUD restore, display LUT, encode and final blit, and time view creation on
the CPU separately. At 6x the HUD pass compares finished and HUD-less color
twice, first for three outputs and then for two. A single five-output pass
could remove one dispatch and 15.8 MiB of logical full-screen reads per
1080p pair with HUD restore active. At 3x the current pass already handles
both outputs together. Another candidate is reusing the encode source view
with its owning image until the format or image changes. The more invasive
LUT/encode fusion needs matching color, gamma, channel order and alpha on
the final output. Keep each change only if an isolated A/B shows a gain
with the same image. [HUD shader](../gpu/upscale/shaders/fg_cascade_hud.comp)
· [Present and encode](../gpu/render/presenter.cpp)

**Player-facing tools.** When the FPS counter is enabled, its default view
should show output FPS alone. A separate, opt-in detailed view can show
real FPS, effective multiplier, backend and reset or fallback reasons.
An assignable A/B key and a short, on-demand motion
capture could mark each real and generated frame for comparing weapons, thin
geometry and translucent HUD against the same input. To improve translucent
UI, investigate capturing alpha or a premultiplied UI layer alongside the
HUD-less scene. OptiScaler already distinguishes these inputs in its
integration options. Query presentation feedback for
the active surface before making display-rate or VRR claims; retain the
application counters when feedback is unavailable.
[OptiScaler FG inputs and HUD](https://github.com/optiscaler/OptiScaler/wiki/Frame-Generation-Options)
· [Khronos presentation timing](https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_present_timing.html)

Use the pad recorder/replay to compare a reproducible turn, a dodge and a
lock-on target change. Capture source-frame p95/p99 intervals and successful
presents by image kind, alongside identical motion crops. Inputs replay at
the same times, but the simulation may vary, so use the *same* recorded
source pair for pixel-level A/B. A cadence experiment must also report how
long a newly rendered real frame waits before presentation. Interpolating
between two known endpoints cannot deliver newer game input. A 1440p or
16:10 option needs its own verified model profile for output and guide
sizes; exposing a resolution selector alone will not add support.

### Optional first-phase presentation at fixed 6x

On the RTX 4060 Laptop, build `c596b47` can submit the first generated
image and its encode before finishing the remaining four. All five images
still use times 1/6 through 5/6 from one prepared real pair. The game
keeps its normal flip order, HUD restore, color mapping and display encode.
The experiment uses a second graphics queue in the same family for all
presentation work. The real frame always waits for the whole batch.

At 1920×1080 DLSS Quality the local comparison entry is
`./out/native-mfg/play-first-6x` from the main repository. Both it and
`./out/native-mfg/play-direct-6x` use uncapped source frames by default.
For a source build, additionally set `BB_DLSSG_DIRECT=1 BB_FRAME_GEN=dlss
BB_FRAME_GEN_MULTIPLIER=6 BB_DLSSG_PRESENT_QUEUE=1 BB_DLSSG_FIRST_PHASE=1`.
Setting only the queue option along with direct 6x gives a whole-batch
control on the same queue configuration. Devices without a second queue
in that graphics family continue to submit the full batch.

In the clinic, a measurement build alternated whole-batch and 1+4 in
32-source-pair blocks within one fixed 6x session. Of 656 matched
groups, 320 used whole-batch and 336 used 1+4. GPU timestamps after the
swapchain blits were calibrated to the host monotonic clock. Times below
are medians measured from the start of recording that pair on the CPU.

| Swapchain image ready on GPU | Whole batch, separate present queue | 1+4, same queue configuration |
| --- | ---: | ---: |
| First generated | 29.745 ms | 22.346 ms |
| Fifth generated | 32.859 ms | 31.826 ms |
| Real | 33.508 ms | 33.049 ms |

The first image was ready earlier in all four comparisons with whole-batch
blocks on both sides. Its lead increases the GPU-ready gap to the second
image: 0.058 → 7.601 ms median and 0.079 → 12.035 ms at p95. In-game
motion tracking on one real pair placed the five intermediate images
at 16.7%, 33.6%, 50.8%, 67.2% and 83.6% of the observed displacement.
A second pair had insufficient high-confidence matches. The independent
single-queue WSI fixture also matched the whole-batch RGBA hashes for all
five phases and the real image. Physical scanout and end-to-end input
latency remain unmeasured.

Separate launches gave 27.31 and 41.44 source FPS for the same whole-batch
control, so those samples cannot establish a throughput gain. One
launch straight into the diagnostic build's whole-batch 6x encountered
device loss (Xid 31). Original and candidate builds subsequently loaded
with 2x and switched to 6x successfully, including the split mode. The
final experimental launcher also started directly at 6x, ran in the clinic
and exited normally. The cause of the initial failure was not established. First-phase presentation
is a manual experiment; the normal launcher keeps whole-batch submission.

### Further camera experiment

* **Update free-look closer to display time.** Test a small late camera
  rotation using mouse motion, composed before the HUD. Use deltas that the
  normal input path has sampled but the last camera update has not yet
  incorporated, so a movement is applied exactly once. Measure
  input-to-visible-camera-motion and inspect exposed pixels at the screen
  edge. Lock-on, camera collision and animation-driven camera motion need
  authoritative game state. Simulation, hit detection and dodge timing
  remain tied to the real game update.
  [Post-render warp research](https://research.nvidia.com/publication/2020-07_post-render-warp-late-input-sampling-improves-aiming-under-high-latency)

## Upstream NGX frame generation (2026-10-18)

NVIDIA's DLSS Frame Generation runs natively on Linux through the DLSS bridge, on a GeForce RTX 40
or newer with NVIDIA's `libnvidia-ngx-dlssg.so.<version>` from the DLSS SDK (310.7 or newer).
Between each two of the game's frames one generated frame is shown (RTX 40), or up to three
(RTX 50, *Multiplier* 3x/4x). Works with every upscaler (DLSS or FSR) and every preset except Off.

- **Where:** the overlay menu (Insert or L3+R3) → *Frame generation → DLSS (NVIDIA RTX 40/50)*;
  the launcher → *Upscaler → Frame generation*; `BB_FRAME_GEN=dlss`, `BB_FRAME_GEN_MULTIPLIER=2..4`.
  `bbport.ini`: `frame_generation=off|fsr3|dlss`, `frame_generation_multiplier=2..4`.
- **The library:** `DLSS_SDK_ROOT=... bash build.sh` copies it next to `bb-probe` with the Super
  Resolution one (the AppImage carries both); the launcher's *DLSS: NVIDIA's library → Choose a
  file…* takes it too, into `<user>/dlss/`. The game searches both folders.
- **Inputs:** the finished frame (UI included), the frame before its UI, a copy of the scene
  depth, the motion vectors bbport computes (camera and object motion), the jitter and the game's
  cameras as D3D clip-space matrices (`gpu/upscale/camera_matrices.h`, tested without a GPU by
  `camera-matrices-test`). A camera that stood still smeared the generated frames on every turn;
  the matrices let DLSS separate the camera's motion from the objects'.
- **Without it:** on other GPUs, without the library or the bridge, or with `BB_DLSS=0`, the menu
  entry says why, and a saved DLSS choice is kept but does nothing. If a generation fails, the
  real frame is shown twice instead of garbage, and DLSS Frame Generation switches itself off
  with the reason in the menu.
- **Bridge ABI 2** (`gpu/dlss_bridge`, MIT): `FrameGenMaxCount`, `FrameGenCreate`,
  `FrameGenEvaluate`, `FrameGenRelease`, and `ConfigureDirectories` (several folders for NGX to
  search). An ABI 1 bridge still gives DLSS Super Resolution.
- FSR 3.1 frame generation stays hidden until its artifacts are fixed (`BB_FRAME_GEN=1` shows it);
  the presenter now paces up to three generated frames evenly before the real one.

The original implementation follows the Windows port (Supermedo/bloodborne_pc)
and NVIDIA's Linux SDK. The Ada results above include the stock NGX 2x control.

### Experimental 4x cascade on Linux

Set `BB_DLSSG_CASCADE=1 BB_FRAME_GEN=dlss BB_FRAME_GEN_MULTIPLIER=4` with the ABI 4
bridge. In the graphics overlay, choose DLSS and **4x (experimental cascade)**.
The standard 2x option uses the original single feature. Each rendered pair A/B
costs three ordinary NGX evaluations in 4x mode. The first feature makes the
midpoint M. A second feature processes A→M and M→B in sequence. The presenter
receives the quarter frame, M, the three-quarter frame and B in that order.

The half-step motion, depth and camera transforms are estimates from the real
frames. With a HUD-less capture, both features operate on scene color. The
renderer then copies pixels changed by the game's UI from the current finished
frame to each output. Translucent HUD pixels keep some current background.
Both histories restart on reset. The presenter checks the SDK's skip flags
after the source frame's render submission completes and drops a declined group.

#### RTX 4060 Laptop validation

Linux driver 620.70.06 and NVIDIA DLSS SDK 310.9.1. NGX reported
`MultiFrameCountMax=1`. Requesting native multi-output 3x directly through
the public API returned `0xbad00005` (invalid parameter) at the first of the
two requested output indices. The reference Vulkan 2x path placed a textured
object moving 24 pixels per source frame at the 12-pixel midpoint.
[Public capability and index definitions](https://github.com/NVIDIA/DLSS/blob/v310.9.1/include/nvsdk_ngx_defs_dlssg.h#L348-L359)
and [NVIDIA programming guide](https://github.com/NVIDIA/DLSS/blob/v310.9.1/doc/DLSS-FG%20Programming%20Guide.pdf).

Two independent 2x handles on the same Vulkan device produced positions 6, 12
and 18 pixels into that motion in all 17 synthetic pairs at 1080p. This
fixture supplied analytic intermediate depth and motion. The game uses its
own estimated guides. During a fast turn in Iosefka's Clinic, a bright window
moved from x=417.2 to 244.3 pixels across one real pair. Its three generated
positions were 374.8, 332.0 and 287.9, covering 24.5%, 49.3% and 74.8% of
the displacement. Positions are the mean x of pixels with mean RGB above
80/255 in x=[100,550), y=[285,430) of the 1920×1080 presenter input.
The health bar and item icons stayed in place. The generated frames showed
blocky edges where the moving collar met the face in this close-up.

The 1080p diagnostic comparison used the same clinic save, DLSS Quality
(1280×720 source), Reflex On, Immediate presentation and a 35 FPS source cap.
The 2x executable and bridge used upstream 0.7 at `0fc2921`. Both builds
used the same FSR dependency link fix. The cascade measurement used `f4f9090`.

| Static clinic window | Upstream 2x | Cascade 4x |
|---|---:|---:|
| Source flips/s | 34.94 | 34.94 |
| Present returns/s | 69.87 | 139.74 |
| Return interval, median / p95 | 14.31 / 14.64 ms | 7.15 / 7.39 ms |
| FG GPU label, median across full five-second windows | 4.03 ms/source | 9.73 ms/source |

Rates use the first and last timestamps of each event type in the static window.
The built-in timeline records a source flip at `Display::Flip` and a return on
the CPU immediately after `vkQueuePresentKHR`. GPU label times use the renderer's
Vulkan timestamps. The experiment measured application pacing. Panel scanout and
input-to-photon latency were outside the capture.

With the 35 FPS cap removed, the final ABI 4 build (`0fa5f6a`) ran both modes
in the same process at the same stationary clinic view. With the menu closed
and the heavyweight profilers disabled, six complete five-second windows per
mode yielded **60.05 source frames/s at 2x** (1,803 prepared in 30.025 s) and
**47.09 at 4x** (1,414 in 30.030 s). The existing overlay render counter
averaged 120.07 and 188.35 calls/s respectively. The display ran at 165 Hz.
For a 35 FPS target the 4x mode kept the same source speed in this scene.
The first unrestricted 4x window had 22% fewer source frames/s than 2x.
After switching back to 4x, a further nine complete windows (45.029 s) gave
39.57 source frames/s and 158.21 overlay calls/s at the same view. The cause
of the lower second 4x rate is unresolved. Fixed-view compositor screenshots
showed stable shelf and HUD detail; their frame type was unspecified.

The in-game 4x→2x→Off→4x sequence resumed generation at each selected rate.
Using the Hunter's Mark reloaded the clinic in the same process. The new
camera view and HUD appeared and 4x generation resumed. The tests used a
private save and exited normally.

#### Direct multi-output on the RTX 4060 Laptop

The `nrbridge` reference binds the current real frame, its depth and motion
once per pair. Its Windows helper uses the same feature for each output index.
It applies a version-specific adaptation to the loaded Windows feature
module. The Linux experiment below used the original NVIDIA Linux modules.

| Linux DLSS-G module | Single-feature test on driver 620.70.06 | Result |
|---|---|---|
| 310.9.1 development | 2x control, then a separate 3x run | Correct moving midpoint at 2x. NGX rejected the first 3x index. |
| 310.9.1 release | Requested two generated frames at create, supplied a consecutive real backbuffer ID, primed the feature with three 2x evaluations, then requested 3x | Warm 2x succeeded. NGX rejected count 2, index 1 on source frame 4. |
| 310.9.16 release | Same warm test using the matching headers, Linux NGX stub and feature libraries | Warm 2x succeeded. Same rejection on source frame 4. |

Each 3x request returned `0xbad00005` with the runtime reporting a supported
count of one. No direct 3x image was produced. The 4x–6x direct cases were
left unmeasured. [NVIDIA 310.9.16 release](https://github.com/NVIDIA/DLSS/releases/tag/v310.9.16)

The Windows and Linux release modules at 310.9.1 share 31 byte-identical
embedded Blackwell PTX payloads in containers that also have Ada members.
A separate compile-only test extracted these from the Linux file, targeted
Ada in memory, and compiled all 31 into CUDA objects on the RTX 4060 Laptop.
This compile-only test launched zero kernels. The stage experiments below
also execute selected GPU programs. The independent full-model result is recorded below.

A separate 2x test traced Vulkan calls through the two procedure resolvers
passed to NGX at initialization. It used the upstream bridge at `0fc2921`,
the stock Linux 310.9.1 release and the same 24-pixel motion fixture. The
centroid moved from 335.5 to 359.5 pixels and the generated image measured
347.5. Feature creation made 64 NVX CUDA functions. Eight ordinary evaluations
recorded 616 `vkCmdCuLaunchKernelNVX` calls, with another 10 on reset.
Creation exposed names for intermediate motion estimation, network input and
blending. The trace counted launches without identifying the function at each
launch. The 31 PTX entry points checked above each accept a single packed
argument block. The public NGX interface selects a time using the frame count
and index. The resolver trace revealed no separate way for the application to
select a fractional time. The CUDA NGX evaluate export in the 310.9.1 Linux
release simply returns `NVSDK_NGX_Result_FAIL_FeatureNotSupported`.

#### Which calculations run on Ada?

NVIDIA describes a network that caches work for the rendered pair and then
evaluates a smaller network for each requested time. The public NGX Vulkan
interface takes the current rendered input, retains history in the feature,
and selects an output by count and index. Its outputs are images and the skip flag. The
public interface does not expose the pair cache or a standalone evaluator for
the second network. [DLSS 4 research report, §2.2.1](https://research.nvidia.com/labs/adlr/DLSS4/#221-architectural-changes)
· [Vulkan FG interface](https://github.com/NVIDIA/DLSS/blob/v310.9.1/include/nvsdk_ngx_helpers_dlssg_vk.h)

The Linux and Windows 310.9.1 release modules also share 39 byte-identical
Ada PTX programs in containers with no other architecture. These include
convolutions, pooling and upsampling. The comparison hashes decompressed PTX
including duplicate entry names. It compares GPU programs only. The weights
and tensor layouts used by the complete models have yet to be matched.

At 1280×720 the stock Linux 2x feature recorded 77 named Vulkan NVX CUDA
launches per steady evaluation. Six instrumented frames followed the same
order. The timing column is the median sum of the observed GPU timestamp
intervals in each group. The intervals include intervening GPU work.

| Zero-based launches | Work observed at 2x | GPU time |
|---|---|---:|
| 0–41 | Input color, endpoint motion, first convolution and its outputs | 0.706 ms |
| 42–44 | Intermediate motion, confidence warp and color candidates | 0.140 ms |
| 45–72 | Initial merge, convolution blocks and upsampling | 1.129 ms |
| 73–76 | Output reconstruction | 0.155 ms |

Alternate steady frames had either two outer timestamps or an additional
timestamp after each launch. The median total was 2.011 ms with outer
timestamps and 2.188 ms with the detail enabled (six samples each). Two
detailed samples exceeded 8 ms. Reuse and timings at 3x require a full 3x run.

In isolation, the **original Ada motion kernel** from the Linux release
projected a 32×32 input correctly at three times. The two source positions
were (10, 20) and (22, 14) pixels. The motion and depth inputs were held
fixed. Only the requested fractional time changed. Each entry below is the
displacement from the intermediate location back to the named source.

| Time | To previous, px | To current, px |
|---|---:|---:|
| 1/3 | (−4, 2) | (8, −4) |
| 1/2 | (−6, 3) | (6, −3) |
| 2/3 | (−8, 4) | (4, −2) |

Both sources covered all 64 samples of the central region with zero vector
error. A separately tracked depth marker reached the expected grid cell at
each time. The Blackwell PTX compiled for Ada gave the same measured values.

Three **unmodified Ada kernels** from launches 42–44 were then run together
on a 64×32 stripe moving 24 pixels horizontally. Two CUDA motion fields from
the first kernel supplied the Vulkan stages unchanged through private fixture
files. The second kernel projected synthetic endpoint confidence values. The
third consumed its weight image and the real input colors to produce two
candidate images. At 1/3, 1/2 and 2/3, the bright pixels in **both** candidates
were centered at 23.5, 27.5 and 31.5 pixels. The source centers were 15.5 and
39.5. All 2048 pixels in both weight channels, both color candidates, the mask
and their packed outputs matched the fixture reference at each time. One row
intentionally used a blending weight of 0.5. The figure shows the first color
candidate at each third using nearest-neighbor enlargement.

![GPU readback of the endpoints and color candidates](figures/dlssg-ada-thirds.png)

Run `tools/dlssg_stage_probe/run.sh` in a full clone of this fork on the
4060 to reproduce the offscreen geometry test. It uses the Linux x86-64
310.9.1 release in `$DLSS_SDK_ROOT` (defaults to `out/deps/dlss-sdk`),
a C++20 compiler, Vulkan, liblz4 and Python 3.10+. The script builds under
the main checkout's `out/native-mfg`, takes the project GPU lock, then cleans
up. Set `BB_MFG_FIXTURE_RGB` to an existing private directory to save four
small PPM readbacks. No game or save data is required.

The test supplies its own endpoint confidence instead of the first network's
learned output and stops before the final convolution and reconstruction.
The 310.9.1 development SDK also named 175 buffers, 30 images and 30 image
views during feature creation using one generic resource name. Its evaluation
label covered the entire feature. Neither gave a layout or lifetime for the
cached pair tensors. The independent executor below reconstructs that connection on its own device resources.

#### Independent execution of the original neural networks

Two offscreen executors used the original Ada programs and parameters from
the 310.9.1 Linux release. Neither called NGX. A stock 1280×720 evaluation
provided the program identities, launch sizes and tensor shapes for comparison.
All weights were read from the local SDK. No model payload is distributed here.

* The pair network ran 32 operations using 17 packed coefficient buffers.
  With a zero input and a periodic input it produced distinct, finite tensors
  of 983,040 FP16 values. Repeating the zero input reproduced the entire first
  output bit for bit.
* The phase network ran the merge and 27 subsequent operations using 25 sets
  of weights and biases. Its 640×368 input had ten FP16 channels. The original
  merge consumed the two packed candidates and their mask. The 2x reference
  supplied 0.5 as its final scalar. The network produced a 640×368 eight-channel
  tensor shared with the first output reconstruction stage through the same
  Vulkan buffer.
* In the isolated phase-network test, three synthetic candidate displacements
  produced three different tensors, with all 1,884,160 output values finite.
  Repeating the first displacement reproduced its tensor bit for bit. This
  test kept the merge scalar at 0.5. In a smaller independent check, all
  16,384 features from the first learned convolution agreed with a CPU
  calculation using the same weights to a maximum absolute error of 0.000733.

#### Whole-frame result on Ada

On the RTX 4060 Laptop the independent executor reproduced all four stock NGX
1280×720 images exactly, including reset and successive history frames. Both
the SHA-256 and FNV-1a digests of every RGBA image matched. For a red object
moving from 359.5 to 383.5 pixels, the independent program placed its 1/3 and
2/3 images at 368.0 and 376.0 pixels (expected 367.5 and 375.5). The measured
center is the mean x of the pixels passing the original red threshold.

The player core prepares each source pair once. For each output it reruns
the phase-dependent part with the corresponding time and a separate image.
The stock 2x workload reuses a motion texture as scratch for confidence
weights once it has consumed motion. A second phase needs the original motion
again. The core keeps the weights in one separate texture for the whole group.
At both 720p and 1080p Quality, all fifteen phases across 2x–6x appeared in
order; the next real-frame pair also reproduced its stock 2x reference after
every multiplier. On the 1080p test the maximum centroid deviation was 0.94
pixels. The 1080p camera-change frame, with translation, jitter and inverted
depth, also matched the original RGBA digest.

## Low latency: NVIDIA Reflex through VK_NV_low_latency2 (2026-10-18)

On NVIDIA's driver (550 and newer) the game's thread sleeps at the start of each of its frames
until the driver wants the frame started (`vkLatencySleepNV`, at the frame-rate hooks' pacer
step; without the hooks right after the flip), and the frame's simulation, render submissions and
present carry one ID through the driver's markers, `VkLatencySubmissionPresentIdNV` and
`VK_KHR_present_id`. Generated frames are presented out of band. `gpu/render/vk_low_latency`.

- *Overlay menu → Output → Low latency (NVIDIA Reflex)* and the launcher: Off, On (default where
  available), On + Boost. `bbport.ini`: `low_latency=off|on|boost`; `BB_LOW_LATENCY`. With DLSS
  frame generation it is always at least On (the overlay shows that and greys Off out; the
  launcher's row follows). Nothing changes on GPUs and drivers without the extension; the entry
  says so on an NVIDIA GPU with an old driver.
- Not yet measured on hardware by the author; what to compare on an RTX card: input lag with the
  setting Off and On at the same frame rate, with and without frame generation.

## Русский

Генерация кадров DLSS (DLSS Frame Generation) работает нативно на Linux через мост DLSS, на
GeForce RTX 40 и новее с библиотекой NVIDIA `libnvidia-ngx-dlssg.so.<версия>` из DLSS SDK (310.7
или новее). Между каждыми двумя кадрами игры показывается один сгенерированный (RTX 40) или до
трёх (RTX 50, *Множитель* 3x/4x). Работает с любым апскейлером (DLSS или FSR) и любым пресетом,
кроме «Выкл».

- **Где:** меню-оверлей (Insert или L3+R3) → *Генерация кадров → DLSS (NVIDIA RTX 40/50)*;
  лаунчер → *Апскейлер → Генерация кадров*; `BB_FRAME_GEN=dlss`, `BB_FRAME_GEN_MULTIPLIER=2..4`.
  `bbport.ini`: `frame_generation=off|fsr3|dlss`, `frame_generation_multiplier=2..4`.
- **Библиотека:** `DLSS_SDK_ROOT=... bash build.sh` копирует её рядом с `bb-probe` вместе с
  библиотекой Super Resolution (AppImage несёт обе); в лаунчере её можно выбрать так же, *DLSS:
  библиотека NVIDIA → Выбрать файл…*, в `<user>/dlss/`. Игра ищет в обеих папках.
- **Входы:** готовый кадр (с интерфейсом), кадр до интерфейса, копия глубины сцены, векторы
  движения bbport (камера и объекты), jitter и камеры игры в виде матриц clip-пространства D3D
  (`gpu/upscale/camera_matrices.h`, тест `camera-matrices-test` без GPU).
- **Без неё:** на других видеокартах, без библиотеки или моста, с `BB_DLSS=0` пункт меню говорит,
  почему недоступен; сохранённый выбор DLSS остаётся, но ничего не делает. Если генерация не
  удалась, вместо мусора дважды показывается настоящий кадр, и генерация DLSS выключается с
  причиной в меню.
- **ABI 2 моста** (`gpu/dlss_bridge`, MIT): `FrameGenMaxCount`, `FrameGenCreate`,
  `FrameGenEvaluate`, `FrameGenRelease` и `ConfigureDirectories`. Мост ABI 1 по-прежнему даёт
  DLSS Super Resolution.
- Генерация кадров FSR 3.1 остаётся скрытой, пока не исправлены её артефакты (`BB_FRAME_GEN=1`);
  презентер теперь показывает до трёх сгенерированных кадров равномерно перед настоящим.

На железе автором не проверено (нет видеокарты NVIDIA под рукой): путь Vulkan повторяет рабочую
реализацию порта для Windows (Supermedo/bloodborne_pc) и SDK NVIDIA для Linux; нужны отчёты
владельцев RTX 40/50.
