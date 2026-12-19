# Awesome Reachy Mini [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, code-first list of SDKs, voice and LLM stacks, MCP servers, Hugging Face Spaces, simulation helpers, and hardware mods for [Pollen Robotics Reachy Mini](https://www.pollen-robotics.com/reachy-mini/).

Unlike broad robotics paper lists, this repository focuses on runnable code, deployable apps, tooling, and reproducible hardware builds.

## Contents

- [Official SDKs & Core Stack](#official-sdks--core-stack)
- [Voice, Local LLM & Embodied AI Apps](#voice-local-llm--embodied-ai-apps)
- [MCP Servers & AI Coding Tools](#mcp-servers--ai-coding-tools)
- [Privacy-First & Utility Apps](#privacy-first--utility-apps)
- [Hardware Mods, DIY & AR Controllers](#hardware-mods-diy--ar-controllers)
- [Hugging Face Spaces](#hugging-face-spaces)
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

- [Geri2306/doorbell_watch](https://github.com/Geri2306/doorbell_watch) - Local doorbell sound-pattern detector that stores only a sound fingerprint, never raw audio.
- [Geri2306/consent_face_id](https://github.com/Geri2306/consent_face_id) - Local consent-only face recognition that stores numeric embeddings, never images.

## Hardware Mods, DIY & AR Controllers

- [algoryn-nl/reachy-mini-esp32-eyes](https://github.com/algoryn-nl/reachy-mini-esp32-eyes) - Controllable ESP32 eyes hardware mod and reference base for custom add-ons.
- [vjg28/diy-reachy-mini](https://github.com/vjg28/diy-reachy-mini) - DIY Reachy Mini built from off-the-shelf generic parts (~$93 BOM) with no custom PCB.
- [V4C38/spectacles-reachy-mini](https://github.com/V4C38/spectacles-reachy-mini) - Snap Spectacles AR controller for Reachy Mini.
- [brainwavecollective/reachy-eyes](https://github.com/brainwavecollective/reachy-eyes) - Controllable LED eyes modification for Reachy Mini.

## Hugging Face Spaces

- [pollen-robotics on Hugging Face](https://huggingface.co/pollen-robotics) - Official Pollen Robotics organization with official Spaces, datasets, and demos.
- [baby-reachy-mini-companion](https://huggingface.co/spaces/ravediamond/baby-reachy-mini-companion) - Community companion app Space for Reachy Mini.
- [reachy_phone_home](https://huggingface.co/spaces/itsMarco-G/reachy_phone_home) - Community remote communication Space for Reachy Mini.
- [reachy_mini_reactions](https://huggingface.co/spaces/8bitkick/reachy_mini_reactions) - Community expressive reaction triggers Space for Reachy Mini.

## Packaging & Ecosystem

- [rbright/nix-reachy-mini-desktop-app](https://github.com/rbright/nix-reachy-mini-desktop-app) - Nix package for the Reachy Mini Desktop App.
- [huggingface/lerobot](https://github.com/huggingface/lerobot) - Hugging Face end-to-end robotics framework powering datasets, training, and community hardware tooling.
- [Tavish9/any4lerobot](https://github.com/Tavish9/any4lerobot) - Collection of utilities and converters for the LeRobot ecosystem.

## Official Links & Community

- [Pollen Robotics Reachy Mini](https://www.pollen-robotics.com/reachy-mini/) - Official product page and specifications.
- [Pollen Robotics GitHub](https://github.com/pollen-robotics) - Official open-source repositories.
- [Pollen Robotics Discord](https://discord.gg/pollen-robotics) - Official developer and builder community.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc0.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
