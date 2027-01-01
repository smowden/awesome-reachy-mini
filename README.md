# Awesome Reachy Mini [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, code-first list of SDKs, voice and LLM stacks, MCP servers, Hugging Face Spaces, 3D-printable mods, build logs, and simulation helpers for [Pollen Robotics Reachy Mini](https://www.pollen-robotics.com/reachy-mini/).

Unlike broad robotics paper lists, this repository focuses on runnable code, deployable Hugging Face Spaces, reproducible hardware builds, and practical engineering writeups.

## Contents

- [Official SDKs & Core Stack](#official-sdks--core-stack)
- [Voice, Local LLM & Embodied AI Apps](#voice-local-llm--embodied-ai-apps)
- [MCP Servers & AI Coding Tools](#mcp-servers--ai-coding-tools)
- [Privacy-First & Utility Apps](#privacy-first--utility-apps)
- [Hugging Face Spaces (Official)](#hugging-face-spaces-official)
- [Hugging Face Spaces (Community)](#hugging-face-spaces-community)
- [Hardware Mods, 3D Prints, DIY & AR](#hardware-mods-3d-prints-diy--ar)
- [Build Logs & Technical Guides](#build-logs--technical-guides)
- [Packaging & Ecosystem](#packaging--ecosystem)
- [Official Links & Community](#official-links--community)

## Official SDKs & Core Stack

- [pollen-robotics/reachy_mini](https://github.com/pollen-robotics/reachy_mini) - Official Reachy Mini Python SDK, daemon, MuJoCo simulation support, and developer examples.
- [pollen-robotics/reachy_mini_conversation_app](https://github.com/pollen-robotics/reachy_mini_conversation_app) - Official real-time voice conversation app for Reachy Mini.
- [pollen-robotics/reachy-mini-desktop-app](https://github.com/pollen-robotics/reachy-mini-desktop-app) - Official desktop control app for managing Reachy Mini and launching apps.
- [pollen-robotics/reachy-mini-motor-controller](https://github.com/pollen-robotics/reachy-mini-motor-controller) - Low-level motor communication library for Reachy Mini actuators.
- [pollen-robotics/reachy-mini-os](https://github.com/pollen-robotics/reachy-mini-os) - Official Raspberry Pi OS image builder for Reachy Mini (based on `pi-gen`).
- [pollen-robotics/reachy_mini_homeassistant](https://github.com/pollen-robotics/reachy_mini_homeassistant) - Official Home Assistant integration for Reachy Mini.
- [pollen-robotics/reachy_mini_dances_library](https://github.com/pollen-robotics/reachy_mini_dances_library) - Official dance and expressive motion library.
- [pollen-robotics/reachy_mini_toolbox](https://github.com/pollen-robotics/reachy_mini_toolbox) - Utility functions and helpers for building Reachy Mini behaviors.
- [pollen-robotics/reachy_mini_stl_convexify](https://github.com/pollen-robotics/reachy_mini_stl_convexify) - Mesh convexification utility for STL assets used in simulation.

## Voice, Local LLM & Embodied AI Apps

- [Sparky (algal/sparky)](https://github.com/algal/sparky) - Expressive Reachy Mini Lite companion orchestrated by OpenClaw with persistent personality, face/voice perception, and multi-host skills ([Project writeup](https://alexisgallagher.com/posts/2026/hello-sparky/)).
- [OriNachum/reachy-nova](https://github.com/OriNachum/reachy-nova) - Voice, vision, and browser AI brain for Reachy Mini built on Amazon Nova Sonic with head-patting interaction.
- [NVIDIA-AI-IOT/reachy-mini-jetson-assistant](https://github.com/NVIDIA-AI-IOT/reachy-mini-jetson-assistant) - Fully local voice-and-vision assistant for Reachy Mini Lite running on NVIDIA Jetson Orin Nano.
- [suharvest/reachy-claw](https://github.com/suharvest/reachy-claw) - Sub-200ms voice assistant powered by `sherpa-onnx` and OpenClaw.
- [tomrikert/clawbody](https://github.com/tomrikert/clawbody) - Gives an OpenClaw AI agent a physical Reachy Mini body.
- [ArturSkowronski/clawd-reachy-mini](https://github.com/ArturSkowronski/clawd-reachy-mini) - Voice interface connecting Reachy Mini to OpenClaw over WebSocket.
- [alexhegit/ReachyMiniChat](https://github.com/alexhegit/ReachyMiniChat) - Private conversational robot stack built on Reachy Mini.
- [gamepop/reachy-mini-gemini](https://github.com/gamepop/reachy-mini-gemini) - Real-time voice and video conversation app using the Google Gemini Live API with physical movement control.
- [gaoyang07/mossy](https://github.com/gaoyang07/mossy) - MOSS application for Reachy Mini.
- [yaseminozkut/judgy_reachy_no_phone](https://github.com/yaseminozkut/judgy_reachy_no_phone) - Phone-addiction deterrent app using YOLO phone detection, nine LLM personalities, and ElevenLabs voice output.
- [dennys246/Maxim](https://github.com/dennys246/Maxim) - Bio-inspired cognitive architecture with persistent cross-session memory for Reachy Mini and headless LLM agents.
- [biozal/reachy-mini-max](https://github.com/biozal/reachy-mini-max) - Private, local voice assistant combining Whisper, LM Studio, Kokoro TTS, and local face and voice recognition.

## MCP Servers & AI Coding Tools

- [agentculture/reachy-mini-mcp](https://github.com/agentculture/reachy-mini-mcp) - Model Context Protocol (MCP) server for controlling a physical Reachy Mini or simulator.
- [jackccrawford/reachy-mini-mcp](https://github.com/jackccrawford/reachy-mini-mcp) - MCP server for Claude, Cursor, and Windsurf enabling speech, vision, listening, and expressive movement.
- [PixelML/reachy-mini-mcp](https://github.com/PixelML/reachy-mini-mcp) - MCP server tailored for on-device Reachy Mini workflows.
- [jjmartres/reachy-mini-sdk-skill](https://github.com/jjmartres/reachy-mini-sdk-skill) - Claude skill for programming Reachy Mini via the Python SDK and REST API.

## Privacy-First & Utility Apps

- [luchtan-GIT/m4r-data](https://github.com/luchtan-GIT/m4r-data/tree/main/robot-listener) - Python utility that compares Reachy Mini microphone levels with a reference performance locally without saving raw audio.
- [Geri2306/doorbell_watch](https://github.com/Geri2306/doorbell_watch) - Local doorbell sound-pattern detector that stores only a sound fingerprint, never raw audio.
- [Geri2306/consent_face_id](https://github.com/Geri2306/consent_face_id) - Local consent-only face recognition that stores numeric embeddings, never images.

## Hugging Face Spaces (Official)

Reachy Mini uses Hugging Face Spaces as its native one-click app ecosystem.

- [pollen-robotics on Hugging Face](https://huggingface.co/pollen-robotics) - Official Pollen Robotics organization with Spaces, datasets, and demos.
- [Reachy Mini Hub Space](https://huggingface.co/spaces/pollen-robotics/Reachy_Mini) - Official all-in-one Reachy Mini portal from assembly to getting started.
- [Reachy Mini Website Space](https://huggingface.co/spaces/pollen-robotics/reachy-mini-website) - Official interactive Reachy Mini portal and app directory.
- [Reachy Mini Assembly Guide](https://huggingface.co/spaces/pollen-robotics/Reachy_Mini_Assembly_Guide) - Step-by-step interactive assembly guide for Reachy Mini Wireless.
- [Reachy Mini Skins](https://huggingface.co/spaces/pollen-robotics/reachy-mini-skins) - Official gallery of printable skins and visual customizations.
- [Reachy Mini Debug & CI Testbench](https://huggingface.co/spaces/pollen-robotics/reachy_mini_testbench) - Hardware diagnostics and CI validation testbench.
- [Reachy Mini Remote Control App](https://huggingface.co/spaces/pollen-robotics/reachy_mini_remote_control_app) - Official browser-based remote control Space.
- [Reachy Mini Radio](https://huggingface.co/spaces/pollen-robotics/reachy_mini_radio) - Official radio player app for Reachy Mini.
- [Reachy Mini Clock](https://huggingface.co/spaces/pollen-robotics/reachy_mini_clock) - Displays the current time using Reachy Mini's antennas.

## Hugging Face Spaces (Community)

- [Reachy Phone Home](https://huggingface.co/spaces/itsMarco-G/reachy_phone_home) - Phone-focus companion that watches via camera and reacts when you pick up your phone.
- [Baby Reachy-Mini Companion](https://huggingface.co/spaces/ravediamond/baby-reachy-mini-companion) - Fully local AI companion for babies and kids.
- [Hello World (146 APIs & 81 Emotions)](https://huggingface.co/spaces/panny247/hello_world) - Multi-purpose Reachy Mini app bundling 146 API integrations and 81 expressive emotions.
- [cookAIware](https://huggingface.co/spaces/jimenezcarrero/cookAIware) - Family kitchen companion for tracking food inventory, meal plans, and shopping lists.
- [Megan - Reachy Mini Robot Brain](https://huggingface.co/spaces/Halfzipp/reachy_mini_megan) - Conversational robot brain Space for Reachy Mini.
- [Chord Guessing Game](https://huggingface.co/spaces/brucechou1983/chord_guessing_game) - Interactive musical chord guessing game on Reachy Mini.
- [Reachy Dance Duo](https://huggingface.co/spaces/TwinPeaksTownie/reachy-dance-duo) - Turn any song into a live Reachy dance party (JS app).
- [3D Web Visualizer](https://huggingface.co/spaces/8bitkick/reachy_mini_3d_web_viz) - Real-time 3D visualization of Reachy Mini in the browser.
- [Reachy Mini for Home Assistant](https://huggingface.co/spaces/djhui5710/reachy_mini_home_assistant) - Deep Home Assistant smart-home integration Space.
- [Reachy Language Partner](https://huggingface.co/spaces/mattdotvaughn/reachy_mini_language_tutor) - Conversational language practice tutor running on Reachy Mini.
- [Reachy Alive](https://huggingface.co/spaces/HTurlet15/reachy_alive) - Vision-driven idle life and presence behaviors so Reachy feels alive between tasks.
- [Fast On-Device AI Reactions](https://huggingface.co/spaces/8bitkick/reachy_mini_reactions) - Low-latency local voice reactions running on Raspberry Pi or Mac.
- [Dance Dance Reachy](https://huggingface.co/spaces/gsalmon/dance_dance_reachy) - Interactive dance-off game with Reachy Mini.
- [Reachy Stories](https://huggingface.co/spaces/Anne-Charlotte/reachy-stories) - Interactive story creation app (JS app).
- [Reachy Arcade](https://huggingface.co/spaces/cdeplanne/reachy-arcade) - Six retro arcade games played with Reachy Mini (JS app).
- [Reachy Mini Minder](https://huggingface.co/spaces/Boopster/reachy_mini_minder) - Voice-first care and reminder companion.
- [Reachy Mini Metronome](https://huggingface.co/spaces/Boopster/reachy_mini_metronome) - Physical motion metronome app.
- [Reachy's Brain](https://huggingface.co/spaces/robertkeus/reachys-brain) - iOS voice assistant with TTS, animations, and vision.
- [Reachy Mirror](https://huggingface.co/spaces/Domotick/reachy_mirror) - Mirrors your physical movements and expressions in real time.

## Hardware Mods, 3D Prints, DIY & AR

- [algoryn-nl/reachy-mini-esp32-eyes](https://github.com/algoryn-nl/reachy-mini-esp32-eyes) - Controllable ESP32 eyes hardware mod and reference base for custom add-ons.
- [vjg28/diy-reachy-mini](https://github.com/vjg28/diy-reachy-mini) - DIY Reachy Mini built from off-the-shelf generic parts (~$93 BOM) with no custom PCB.
- [V4C38/spectacles-reachy-mini](https://github.com/V4C38/spectacles-reachy-mini) - Snap Spectacles AR controller for Reachy Mini.
- [brainwavecollective/reachy-eyes](https://github.com/brainwavecollective/reachy-eyes) - Controllable LED eyes modification for Reachy Mini.
- [Reachy Mini Lite Base (Printables)](https://www.printables.com/model/1871263-reachy-mini-lite-base) - 3D-printable base enclosure for mounting a Raspberry Pi and hiding wiring beneath Reachy Mini Lite.

## Build Logs & Technical Guides

- [Hello Sparky (Alexis Gallagher)](https://alexisgallagher.com/posts/2026/hello-sparky/) - Architecture and build log for turning Reachy Mini Lite into an always-on OpenClaw companion agent.
- [Sparky at NVIDIA GTC](https://alexisgallagher.com/posts/2026/sparky-gtc/) - Field notes on running a local Reachy Mini voice agent on a live exhibition floor (noise, enrollment, offline inference).
- [Local Reachy Mini Conversation (Hugging Face Blog)](https://huggingface.co/blog/local-reachy-mini-conversation) - Step-by-step guide to running a 100% local speech-to-speech pipeline on Reachy Mini.
- [Teaching Reachy Mini Empathy (Hugging Face Blog)](https://huggingface.co/blog/andito/reachy-mini-comes-alive-teaching-reachy-empathy) - Using lightweight local classifiers to trigger nonverbal head and antenna expressions in sync with speech.
- [Reachy Mini App Store (Hugging Face Blog)](https://huggingface.co/blog/clem/reachymini-appstore) - How to build, package, and distribute Reachy Mini apps via Hugging Face Spaces.
- [Make and Publish Your Reachy Mini Apps (Pollen Robotics)](https://huggingface.co/blog/pollen-robotics/make-and-publish-your-reachy-mini-apps) - Official developer walkthrough for creating and shipping Reachy Mini apps.
- [Reachy Mini Tutorials](https://www.reachyminitutorials.com/) - Community hub with assembly tips, post-setup walkthroughs, and curated monthly app highlights.
- [Reachy Mini Local Voice & MCP Guides (HumanoidHacker)](https://humanoidhacker.dev/reachy-mini/local-voice-stacks/) - Comparison of offline Ollama/edge voice stacks plus step-by-step [MCP setup](https://humanoidhacker.dev/use-cases/reachy-mini-mcp/).

## Packaging & Ecosystem

- [rbright/nix-reachy-mini-desktop-app](https://github.com/rbright/nix-reachy-mini-desktop-app) - Nix package for the Reachy Mini Desktop App.
- [huggingface/lerobot](https://github.com/huggingface/lerobot) - Hugging Face end-to-end robotics framework powering datasets, training, and community hardware tooling.
- [Tavish9/any4lerobot](https://github.com/Tavish9/any4lerobot) - Collection of utilities and converters for the LeRobot ecosystem.

## Official Links & Community

- [Pollen Robotics Reachy Mini](https://www.pollen-robotics.com/reachy-mini/) - Official product page and specifications.
- [Official Reachy Mini Docs](https://huggingface.co/docs/reachy_mini/index) - Official SDK, setup, and developer documentation on Hugging Face ([Troubleshooting](https://huggingface.co/docs/reachy_mini/troubleshooting)).
- [Pollen Robotics GitHub](https://github.com/pollen-robotics) - Official open-source repositories.
- [Pollen Robotics Discord](https://discord.gg/pollen-robotics) - Official developer and builder community.
- [r/ReachyMiniDev](https://www.reddit.com/r/ReachyMiniDev/) - Community subreddit for Reachy Mini builders and app developers.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc0.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
