# YouTube AI Tools

Curated GitHub tools I am evaluating for building AI YouTube videos, with notes on what each is best for.

## Tools

| Tool | Best for | Notes |
| --- | --- | --- |
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Faceless videos from a topic | Topic/keyword in, finished video out: script, stock footage, voiceover, subtitles, music. Fastest way to start. Stock footage can look generic. |
| [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) | AI-generated story videos | LLM script + ComfyUI image/video generation + voice + assembly. Better for kids/story videos where visuals must match the story. |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | AI image/video generation | Node-based engine running open video models such as Wan and LTX. Needs a decent GPU or a cloud ComfyUI service. |
| [youtube-automation-agent](https://github.com/darkzOGx/youtube-automation-agent) | Full channel automation | Research, script, voice, video, SEO and scheduled uploads with human approval. Use only the original repo; many copy repos exist. Never share API keys with untrusted copies. |
| [Remotion](https://github.com/remotion-dev/remotion) | Code-based video templates | Make videos with React code. Good for captions, intros, charts and repeatable templates. Check its licence for your use case. |
| [OpenShorts](https://github.com/mutonby/openshorts) | Long video to Shorts | Finds good moments, face tracking, subtitles and dubbing to turn long videos into vertical Shorts. |

## Which stack for which goal

- **Faceless education/facts (best RPM):** MoneyPrinterTurbo first; youtube-automation-agent later once the format works.
- **Kids/story videos (best visuals, low RPM):** Pixelle-Video + ComfyUI, generating scenes that match the story.
- **Repeatable templates/captions:** Remotion.
- **Clips channel:** OpenShorts.

## Notes

- Starred on GitHub for tracking; fork only the tool I decide to run and modify.
- YouTube can refuse monetisation for mass-produced, repetitive AI content, so original scripts, voice and style matter.
- Shorts pay far less per view than long-form; use Shorts for discovery, long-form for revenue.
