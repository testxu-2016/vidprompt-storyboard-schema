# VidPrompt Storyboard JSON Schema (`vidprompt.storyboard.v1`)

> Open-source JSON specification and multi-model prompt syntax reference for turning reference video clips into structured, timecoded AI video prompts.
>
> **Live Free Workbench:** [https://vidprompt.app/](https://vidprompt.app/) · **JSON Prompt Generator:** [https://vidprompt.app/json-prompt-generator](https://vidprompt.app/json-prompt-generator)

## Supported AI Video Target Formats (9 Models)

| Target AI Video Model | Core Syntax Focus | Reference Workbench |
|---|---|---|
| **Seedance 2.0 / 2.5** | Multi-shot timecodes, `@Asset` continuity, physical motion verbs | [Seedance Prompt Generator](https://vidprompt.app/seedance-prompt-generator) |
| **Google Veo 3 / 3.1** | Optical lens framing, spoken dialogue quotes, diegetic audio cues | [Veo 3 Prompt Generator](https://vidprompt.app/veo-3-prompt-generator) |
| **Kling 2.6 / 3.0** | Physics-aware subject motion, camera dolly/orbit choreography | [Kling Prompt Generator](https://vidprompt.app/kling-prompt-generator) |
| **Runway Gen-3 / Gen-4** | Camera motion descriptors, lighting contrast, motion intensity | [Runway Prompt Generator](https://vidprompt.app/runway-prompt-generator) |
| **Wan 2.2 / 3.0** | Bilingual motion clarity, start/end keyframe anchors | [Wan Prompt Generator](https://vidprompt.app/wan-prompt-generator) |
| **LTX-2.3 / 2.5** | Real-time shot rhythm, concise optical & color grading tokens | [LTX Prompt Generator](https://vidprompt.app/ltx-prompt-generator) |

## Schema Example (`vidprompt.storyboard.v1`)

```json
{
  "schema": "vidprompt.storyboard.v1",
  "target_model": "seedance",
  "aspect_ratio": "16:9",
  "duration": "00:08",
  "detail_level": "cinematic",
  "native_audio_enabled": true,
  "shots": [
    {
      "shot_id": 1,
      "timecode": "00:00-00:04",
      "framing": "Medium close-up at eye level",
      "camera_motion": "Slow dolly-in",
      "subject_action": "A courier in a dark trench coat pauses under a glowing awning and looks toward the camera.",
      "audio_cues": "Steady rainfall on asphalt, distant muffled city traffic."
    }
  ],
  "negative_prompt": "warped faces, flickering textures, sudden jump cuts, watermark, text overlay"
}
```

## License

MIT — Companion specification for [VidPrompt](https://vidprompt.app/).
