Monkatraz's Advanced Exhaust E2 has made it very simple to add great looking exhaust smoke to your Locomotive.

### Required Skill Level: Basic understanding of Expression 2 and Wiremod

# Step 1: Configuring the E2

Spawn in the E2 on your Locomotive, **or download it [Here](https://github.com/MagnumMacKivler/RLCPT2/blob/master/ptgamma/extras/Monk's_Advanced_Exhaust_V1.txt)**

**Right Click** on the E2 to open the Expression 2 Editor, Once the E2 downloads and validates *(Wait for the validation bar on the bottom to turn green)*

Set the engine "cleaniness" value to your liking. Use this guide to set it:
>     # cleaniness ranges from 1 - 7
>     # 7 is a very clean engine, so clean it not visibly exhausting at idle (6 is most engines)
>     # 1 is a 'oh god please fix your engine it is dying' and your engine is basically constantly smoking
>     # you should probably have a minimum of like, 4 - 4.5 in cleanliness because below that your engine is gonna die

# Starfall

This E2 uses Starfall to emit the particles, rather than E2. Starfall in a very, very small nutshell, is the LUA version of E2.

To get the code for the Starfall Chip, use this link: [https://www.titusstudios.net/data/static/starfall/monkatraz/Wireable_Particle_Emitter.txt](https://www.titusstudios.net/data/static/starfall/monkatraz/Wireable_Particle_Emitter.txt)

Create a `txt` File in this directory: `..\steamapps\common\GarrysMod\garrysmod\data\starfall`
(Or whatever your Garry's Mod Data files are), Called "Wireable_Particle_Emitter", and paste the code from my Website in there.

# Wiring

Start by spawning the E2 on the Locomotive somewhere. Then spawn, and place the Starfall Chip at the exhaust of the Locomotive.

1. Wire the `RLCPT[ENTITY]` input from the E2, to the RLC Pt2 (Gamma) Chip.
2. Wire `ParticleOn` input from the Starfall Chip to the Output on the Expression 2.
3. Wire `Particle[STRING]` input from the Starfall Chip to the Output on the Expression 2.

Then Multi-Parent the two chips and you're done!