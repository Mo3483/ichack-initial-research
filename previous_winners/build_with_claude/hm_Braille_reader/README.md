# Braille Reader with Teaching Features

**Track:** Anthropic - Build with Claude
**Prize:** Honourable Mention (£30 Amazon Gift Card)
**Devpost:** https://devpost.com/software/braille-reader-with-teaching-features
**GitHub:** https://github.com/kij-exe/ICHack25-braille-reader

## Project Overview

A system leveraging Claude AI to provide accessibility tools for visually impaired individuals. The application reads Braille from images, translates it into natural languages, and includes teaching features to help users learn Braille.

## What It Does

1. **Reads Braille** from printed images using computer vision
2. **Translates Braille** into natural language text
3. **Converts text to audio** output for accessibility
4. **Teaches and tests** users on Braille comprehension

The pipeline: Angelina API (Braille to Roman letters) -> Claude AI (imputation of missing/incorrect characters) -> Frontend + Audio output

## Why It Succeeded

1. **Strong Social Impact**: Accessibility is always compelling to judges
2. **Creative Claude Usage**: Using Claude for character imputation is clever - filling gaps in OCR output
3. **Hardware Integration**: Physical Raspberry Pi setup with webcam showed full-stack capability
4. **Multiple Output Modalities**: Text, audio, teaching interface
5. **Real Problem**: Braille readers cost hundreds of pounds - this democratizes access

## Why It Was HM (Not Winner)

- WebSynth had more sophisticated multi-agent Claude architecture
- Less complex AI orchestration (single Claude call vs multi-agent workflow)
- WebSynth integrated more sponsor technologies

## Team Members

- **Mykyta Osovskyi** - Backend (central server, API development)
- **Jaivir Sohal** - Backend (Claude integration, audio pipeline, camera software)
- **Raphael Sinai** - Hardware implementation (Raspberry Pi setup)
- **Pruthvi Shrikaanth** - Frontend (web UI, accessibility features, speech systems)
- **Richard Baca** - Team contributor

## Challenges Faced

- Faulty first Raspberry Pi
- Network and Bluetooth speaker connectivity issues
- Pipeline integration across different components
- Deciding how to best help visually impaired (reading vs learning Braille)
