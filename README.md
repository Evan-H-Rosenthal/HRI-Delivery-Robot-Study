# Human-Robot Interaction Delivery Robot Study

![Preview of the delivery robot excuse-me lights scenario](assets/preview/ScuseMeLights.gif)

This repository contains the resources, stimuli, survey, data, and final writeups for a Fall 2025 Human-Robot Interaction study at Georgia Tech: **"Excuse Me!": A Survey of Human Responses to Communications from Sidewalk Delivery Robots**.

The study asked a practical HRI question: when a sidewalk delivery robot shares space with pedestrians, what kind of communication best helps people understand what the robot is doing? I built sixteen short 3D-animated stimulus videos and surveyed participants on how likable, clear, and predictable each robot behavior felt.

## Study Overview

Autonomous sidewalk delivery robots increasingly operate in pedestrian spaces where intent is often ambiguous. A robot may need to pass a pedestrian, turn around a corner, request help at a crosswalk, or wait while idle. In those moments, the robot's communication strategy can affect whether nearby people feel comfortable, understand the intended action, and can predict what happens next.

This study compared four communication modalities across four common sidewalk scenarios:

| Communication modality | Description |
| --- | --- |
| Verbal speech | The robot speaks its intent or request aloud. |
| Visual cues | The robot uses lights or screen-based messages. |
| Body-language cues | The robot communicates through wheel wiggles or motion-like gestures. |
| No communication | The robot performs the behavior without an explicit cue. |

The four scenarios were:

| Scenario | Interaction being tested |
| --- | --- |
| Approaching pedestrian | A robot comes toward a pedestrian and needs to negotiate space. |
| Turning | A robot prepares to turn near a pedestrian or blind corner. |
| Crosswalk assistance | A robot needs help at a push-to-cross interaction. |
| Idle state | A robot waits in place while not actively navigating. |

## Method

The survey was administered through Qualtrics. Participants first answered background questions about robot familiarity and attitudes toward robots, including abbreviated NARS and Godspeed-style measures. They then watched 16 short simulated delivery-robot videos: four scenarios, each shown with four communication styles.

After each video set, participants rated the robot on:

| Metric | Meaning |
| --- | --- |
| Clarity | How easy it was to understand what the robot intended to do. |
| Predictability | How foreseeable the robot's movements and actions felt. |
| Likability | The participant's affective response toward the robot behavior. |

Ratings used 1-7 slider scales. Participants also gave open-ended feedback and ranked the four communication methods from most to least preferred.

## Key Results

The final analyzed sample included **66 participants**.

| Metric | Verbal | Visual | Body language | No communication | Main finding |
| --- | ---: | ---: | ---: | ---: | --- |
| Likability mean | 3.92 | 4.39 | 4.17 | 4.19 | No statistically significant modality effect. |
| Clarity mean | 5.90 | 4.95 | 3.61 | 3.80 | Strong significant effect; verbal highest, visual second. |
| Predictability mean | 5.27 | 4.52 | 4.00 | 4.04 | Significant effect; verbal highest. |

Statistical analysis used Friedman tests with post-hoc comparisons:

| Outcome | Result |
| --- | --- |
| Likability | No significant effect of communication method, Q(3) = 3.47, p = .325. |
| Clarity | Significant effect, Q(3) = 109.55, p < 10^-23. Verbal cues significantly outperformed visual, body-language, and no-communication conditions; visual cues significantly outperformed body-language and no-communication conditions. |
| Predictability | Significant effect, Q(3) = 34.24, p < 10^-7. Verbal cues significantly outperformed the other modalities. |
| Overall preference ranking | Visual was ranked best on average, followed by verbal, body language, and no communication. |
| Scale reliability | Abbreviated NARS alpha = 0.736; Godspeed alpha = 0.776. |

The most interesting design tension was that **verbal communication performed best quantitatively for clarity and predictability, but visual communication was preferred overall**. Open-ended feedback suggested why: speech was often clear, but it could also feel intrusive, repetitive, unsettling, or noisy in public space. Visual screen/light cues were described as intuitive and less disruptive, while body-language cues were frequently ambiguous without prior explanation.

The practical design implication is that delivery robots should communicate intent explicitly, but public-space communication needs to balance clarity with social acceptability. Visual cues appear especially promising as a low-disruption baseline, while verbal cues may be best reserved for high-ambiguity or accessibility-critical situations.

## Repository Map

| Folder | Contents |
| --- | --- |
| [`assets/preview`](assets/preview) | README preview GIF from one of the final scenario videos. |
| [`data/raw`](data/raw) | Anonymized raw-response export suitable for public review. |
| [`data/processed`](data/processed) | Processed analysis workbook with metric sheets and statistics. |
| [`docs/report`](docs/report) | Final PDF report. |
| [`docs/survey`](docs/survey) | PDF export of the Qualtrics survey instrument. |
| [`media/audio`](media/audio) | Sound effects and voice/audio assets used in the videos. |
| [`media/graphics`](media/graphics) | Robot screen graphics. |
| [`presentations`](presentations) | Midpoint and final class presentation decks. |
| [`videos/final-with-sound`](videos/final-with-sound) | The 16 compressed final stimulus videos shown in the study. |

## Source Assets

The large editable and intermediate assets are published separately in the [Research Source Assets v1 release](https://github.com/Evan-H-Rosenthal/HRI-Delivery-Robot-Study/releases/tag/research-assets-v1). Keeping these files in a release makes the repository quick to clone and avoids requiring Git LFS.

The release contains:

- The 18 Blender scene files used to build and render the scenarios
- The 16 raw, no-sound stimulus renders
- Two early robot-motion test renders

Blender `.blend1` recovery backups and duplicate uncompressed copies of the final videos are intentionally omitted.

## Attribution

The robot model and city street environment are third-party Blender assets credited in [ATTRIBUTION.md](ATTRIBUTION.md).

## Notes for Reviewers

This repository does not require Git LFS. A standard clone includes the complete research report, survey instrument, public data, presentations, supporting media, and compressed final stimulus videos. Download the editable Blender scenes and intermediate renders from the [source-assets release](https://github.com/Evan-H-Rosenthal/HRI-Delivery-Robot-Study/releases/tag/research-assets-v1) only if you need them.

For a fast overview, start with the final report in [docs/report](docs/report), the processed workbook in [data/processed](data/processed), and the final stimulus videos in [`videos/final-with-sound`](videos/final-with-sound).

The original Qualtrics export is intentionally not included in the public repository because it contains survey metadata, timestamps, free-response fields, and possible contact information. The workbook in `data/raw` removes those fields while preserving the core response data used for analysis.
