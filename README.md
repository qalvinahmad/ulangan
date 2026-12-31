<p align="center"><img src="assets/icon.png" width="128" alt="Ulangan icon"></p>

# Ulangan

A locked-down school exam app: students sign in, take the exam, and a proctor watches over it. The interface is in Indonesian.

**Web app:** https://ulangan-nine.vercel.app

![Ulangan demo](promo.gif)

[Watch the video](assets/promo.mp4)

## Features

- Multiple choice, short answer and audio questions, graded on the server
- Google Form or other CBT link as an alternative exam source
- Face scan that fills in the student's details (web)
- Start button locked outside the scheduled exam time
- Camera preview, identity watermark and violation counter during the exam
- Call-the-operator button, read on the proctor dashboard
- Sign-in cards can be arranged in two rows or two columns; adjustable background

## Screens

| Sign in | Multiple choice |
| --- | --- |
| ![Sign in](assets/previews/preview-1.png) | ![Multiple choice](assets/previews/preview-2.png) |
| **Short answer** | **Audio question** |
| ![Short answer](assets/previews/preview-3.png) | ![Audio question](assets/previews/preview-4.png) |
| **Pre-exam check** | **Proctor dashboard** |
| ![Pre-exam check](assets/previews/preview-5.png) | ![Proctor dashboard](assets/previews/preview-6.png) |

Screens show sample data against a test backend, with a blank camera feed.

## Limits

- The face scan has no liveness check; a proctor still has to confirm identity.
- The proctor dashboard's student list is sample data.
- Device checks and kiosk lock need the Android app; a browser cannot enforce them.

## Stack

Flutter, Supabase, face-api.js. Web build deployed on Vercel.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source

The source code is private.

![Private repository](assets/source/private-repo.png)
