# Autistik & Hyper Racing

A standalone web-based 3D racing game prototype with:

- Terms & Privacy agreement on first open (you can read them)
- Own game menu with Settings, Garage (car list), Parks/Tracks to choose
- Multiplayer invites (room code + link), join notifications
- Start race with selected car and track
- High-level graphics: dynamic lighting, car headlights (spot lights), shadows, better road markings
- Keyboard controls (WASD / Arrows) for racing

## Play Locally
Open `index.html` in a modern browser. No install needed.

## Deploy to Vercel
1. Go to [vercel.com](https://vercel.com) and import this GitHub repo (`Michaelosafo/autistik-hyper-racing`).
2. It deploys as a static site instantly. Share the URL.

## Higher Graphics Cars
Current cars are procedural high-detail with metalness, headlights, and wheels for performance and "high level".

To upgrade further:
- Download free CC0 models from:
  - Kenney Car Kit (CC0): https://kenney.nl/assets/car-kit
  - Grab3D Racing Pack (CC0): https://grab3d.com/packs/racing-pack/
  - Vinish.dev free race cars (CC BY): https://vinish.dev/free-3d-models/
- Place .glb files in an `/assets` folder, commit, then update the game code to use `GLTFLoader` from Three.js addons to load them into the garage.
- Add more parks by expanding the scene (terrain, trees, buildings).

## Fitbit Integration (for Autistic & Hyper Racing)
Fitbit/Google Health API is not a direct connector here. To add:
1. Create an app on the Fitbit/Google Health developer portal.
2. Implement OAuth 2.0 flow in the game (button in settings).
3. Fetch heart rate or activity data to influence gameplay (e.g., "hyper mode" boost when HR is elevated, or calmer visual modes for focus).
This can enhance the experience for hyperfocus or sensory needs.

## Next Steps
- Real multiplayer backend (e.g., Supabase Realtime or Socket.io on a server).
- More tracks and AI opponents.
- Sound effects and music.
- Car upgrades in garage.

Enjoy the high-level racing! Fork and improve.
