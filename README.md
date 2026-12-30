## Dinika Assistant — first usable version

Local-first Nepali voice assistant PWA for Windows browsers and Android home-screen installation.

## Run

Requires Node.js 18+:

    npm start

Open http://127.0.0.1:4173 in Chrome or Edge.

## Included

- Nepali browser speech input (ne-NP).
- Local microphone enrollment recording with re-enroll/remove controls.
- Male/female output preference; optional Kaanchi ElevenLabs TTS through server-only environment variables.
- Review-before-send UI with mailto and WhatsApp draft handoff; the user performs final Send.
- Text/photo attachment affordance and offline PWA shell.
- Sensitive handoff fails closed when secure context/platform authentication is unavailable.

Set ELEVENLABS_API_KEY and ELEVENLABS_KAANCHI_VOICE_ID only in the server environment. The app never invents a voice ID or commits credentials.

## Limitations

This build does not claim true speaker-embedding verification, server-validated WebAuthn, OCR/PDF/DOC extraction, contact search, or automatic WhatsApp/email sending. Voice recordings can be spoofed. Production work should add an established speaker-verification model, encrypted enrollment storage, real WebAuthn challenge verification, and explicit recipient confirmation.
