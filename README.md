# AudioMatrix for macOS (Working Title)

## Overview

AudioMatrix is a professional audio utility currently in development for macOS. It is designed to provide users with per-application volume control and the ability to route audio from individual apps to different output devices.

## The Problem
Modern macOS mixes all audio into a single stream, making it impossible to, for example, listen to music on speakers while taking a video call on headphones. AudioMatrix solves this problem by giving users direct control over their audio environment.

## Core Features
*   **Per-App Volume Control:** Adjust the volume of every application independently.
*   **Per-App Output Routing:** Send audio from any app to any connected audio device.
*   **Audio Scenes:** Create and save presets for different workflows (e.g., "Work," "Gaming," "Streaming").
*   **Modern UI:** A beautiful, native "Liquid Glass" interface that feels at home on macOS.

## Technology
This application requires a custom virtual audio device built with DriverKit to intercept and manage individual audio streams before they are mixed by the system. This is why the `com.apple.developer.driverkit.transport.audio` entitlement is necessary for development.
