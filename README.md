# Autistik & Hyper Racing

High-energy 3D racing game with garage, parks, multiplayer invites, music, and high-level graphics.

## Features
- Terms & Privacy agreement on first launch
- Full game menu: Garage (car selection), Parks/Tracks, Multiplayer, Settings, Start Race
- **Supabase Realtime backend** for multiplayer rooms (create room, join by code/link, live player list & join notifications)
- Web Audio high-energy racing music (toggle + volume)
- AI opponents on the track
- High graphics: dynamic lighting, car headlights, soft shadows, improved road markings
- Keyboard controls (WASD / Arrows)
- Standalone web app

## Play
Open `index.html` in a browser or deploy to Vercel.

## Multiplayer
Uses the connected Supabase project `Autistik-hub` (https://ehgkvthcwfullihgfxym.supabase.co). Rooms table is already set up with open RLS for demo. Create a room, share the code or invite link (`?room=CODE`), others join and get notifications.

## Music
Built-in Web Audio synth loop for racing (high-energy sawtooth pattern). Toggle in Settings or it starts on race. Volume slider present. For better tracks, download CC0 music from OpenGameArt (e.g. Pure Raceway) and replace the audio code.

## Higher Graphics Cars
Current cars are high-detail procedural with metalness, headlights, and wheels. To upgrade:
- Load free CC0 GLB models (Kenney Car Kit / Racing Kit from Hugging Face or kenney.nl).
- Example: Use GLTFLoader with public URLs from https://huggingface.co/datasets/codepawl/kenney-glb
- Add the models to garage selection.

## Deploy to Vercel
Import this repo on vercel.com. It works as a static site.

## Fitbit
Not a direct connector. To integrate heart rate or activity for hyper/autistic modes, set up a Google Health / Fitbit app with OAuth and add a settings button that fetches data to influence speed or visuals.

## Next
- Load real GLB cars
- Better track meshes / parks
- Position sync for multiplayer
- Sound effects
- More AI behaviors

Enjoy the hyper racing!
