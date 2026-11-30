# BonkCoop

Online co-op for Megabonk (1-4 players, over Steam). Written from scratch with stability as the first goal.

**Beta.** Tested with two game instances on one machine (lobby, stages, bosses, revive, game over, final
boss) and in short sessions between two Steam accounts. 3-4 players are untested.

**Found a bug or have a suggestion?** Open an issue at <https://github.com/lanterndevv/BonkCoop/issues> and attach your
`BepInEx/LogOutput.log` (and your teammate's, if you can).

Planned features are listed in the [roadmap](https://github.com/lanterndevv/BonkCoop/blob/main/ROADMAP.md).

## Install

Install with a mod manager, or manually: BepInExPack IL2CPP 6.0.755, then put `BonkCoop.dll` in `BepInEx/plugins/BonkCoop/`.

Every player needs the same version of the mod and of the game (built for Megabonk 1.0.69).
Do not run it together with other multiplayer mods.

## How to play

1. Main menu → **Multiplayer** → **Create lobby** → **Invite** (Steam overlay). Friends can also join from
   their Steam friends list or from the Multiplayer window.
2. The host picks the map and the co-op difficulty. Everyone picks a character and presses **Ready**.
3. The host presses **Start**.

The lobby is built from the game's own windows and buttons, so it follows the game's keyboard and gamepad
navigation.

## Options

The **Options** button on the Multiplayer screen has:

- **Your own settings** (only change what you see): teammate attacks, markers pointing to teammates
  that are off screen or down, and the names above teammates.
- **Lobby rules** (chosen by the host, the same for everyone): the upgrade timer and how long a revive takes.

They are saved in `BepInEx/config/void.bonkcoop.cfg`, so you can also change them from your mod manager.

### Several players on one PC

You can run two to four copies of the game on one PC (for example one per monitor, or split screen with
[Nucleus Co-op](https://github.com/SplitScreen-Me/splitscreenme-nucleus)). Each copy can join a Steam lobby
with its own Steam account, or, without Steam, use **Create local lobby** in one window and **Join local
lobby** in the others: they connect through this PC only. Normally only the window with focus responds to
input. In **Options → Controls**, give each window its own controls: for example *keyboard & mouse* in one
and *controller 1* in another, or *controller 1* and *controller 2*. A window with its own controls reads
them even without focus. The Options screen tells you which window (1 to 4) you are in.

## Rules

- **Same map for everyone**: every player sees the same chests, shrines and boss gate, and can use all of them.
- **Enemies for everyone**: each wave spawns once per player, around each of them. Enemies chase the
  nearest standing player.
- **No pause**: the game keeps running while someone picks an upgrade or opens a menu. While you pick an
  upgrade or open a chest you cannot be hurt and are not chased; after 30 seconds (a lobby rule) the
  first option is picked automatically. The pause menu does not protect you.
- **Down and revive**: at 0 HP you go down instead of dying. A teammate revives you by touching the
  circle around you: instantly, or by staying there a few seconds if the host chose so. Everyone who is down comes back when the team moves to the next stage.
  If the whole team is down, the run ends.
- **Shared**: XP, the magnet, power-ups (haste, rage, shield...), charge shrines (one player charges it,
  everyone picks a stat), map events, the boss, the portals and the crypt (the team crosses together
  after a short countdown).
- **Individual**: gold (you earn it from your own kills) and chests (each player opens their own copy).
- Enemy health grows slightly with the number of players (Easy / Normal / Hard in the lobby).
- Co-op runs count for silver, unlocks and achievements. They are **never** uploaded to the leaderboards.

## Known limitations

- Teammates' attacks are a visual copy (the damage comes from their game): every weapon is drawn,
  including auras, but unusual trajectories and the SpaceNoodle whip are approximate.
- The game's enemy cap is shared by all players, so very late waves are smaller per player than in solo.
- Chests opened by another player stay closed on your screen (each player opens their own copy).
- No joining mid-run and no host migration: if the host leaves, everyone continues solo.

## Español

Cooperativo online para 1-4 jugadores por Steam. Menú principal → **Multijugador** → **Crear sala** →
**Invitar**. El juego y el mod muestran los textos en español si el juego está en español.
