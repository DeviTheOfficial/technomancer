<p align="center">
  <img src="assets/banner.png" alt="Technomancer - a suit that runs the programs you write" width="100%">
</p>

<p align="center">
  <img alt="Minecraft" src="https://img.shields.io/badge/minecraft-26.2-00d6ff?style=for-the-badge&labelColor=0a0e14">
  <img alt="Loader" src="https://img.shields.io/badge/loader-Fabric-ff7a18?style=for-the-badge&labelColor=0a0e14">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.1-96e6a0?style=for-the-badge&labelColor=0a0e14">
  <img alt="Java" src="https://img.shields.io/badge/java-25-e0c060?style=for-the-badge&labelColor=0a0e14">
  <img alt="Licence" src="https://img.shields.io/badge/licence-CC0-c8a0ff?style=for-the-badge&labelColor=0a0e14">
</p>

<h3 align="center">The army left its machines running.</h3>

<p align="center">
  Somewhere in the grey Proving Grounds a pre-war garrison still holds its walls.<br>
  Its soldiers still run their firmware, and its archive still keeps the Glyph Cores.<br>
  Take them, feed them to a Fabricator, and build a suit that runs the programs you write.
</p>

<p align="center">
  <a href="../../raw/main/downloads/technomancer-1.0.1.jar"><img alt="Download Technomancer 1.0.1" src="https://img.shields.io/badge/%E2%AC%87%20%20Download%20Technomancer%201.0.1-00a8cc?style=for-the-badge&logoColor=white"></a>
</p>

---

## 🦾 The suit

<table>
  <tr>
    <td width="34%"><img src="assets/suit-front.jpg" alt="The Technomancer suit"></td>
    <td>
      <h3><img src="assets/icon.png" alt="" width="34" align="top"> A field computer you wear</h3>
      <p>Four pieces, printed at a Fabricator: the <b>Visor</b>, the <b>Core Plate</b>, the <b>Greaves</b> and the <b>Thrusters</b>. The Core Plate binds to its first wearer and runs <b>Glyph</b>, a small scripting language.</p>
      <p>Your programs decide what the suit does: light the lanterns when you walk in, raise a shield when you are hurt, fire an ability on a key, give your turrets their standing orders.</p>
      <p>Every suit piece, and the <b>Plasma Blade</b>, costs one Glyph Core. Nobody sells them. The garrison has them.</p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshots/suit-ingame.png" width="49%" alt="The suit in game">
  <img src="assets/screenshots/arc-caster.png" width="49%" alt="The Arc Caster and a Glyph Node">
</p>

---

## ⌨️ Glyph

```
# lanterns greet me, and only me
on near("techno_lantern", 6) {
  light(it)
  sparkle(it, "cyan")
}

on leave("techno_lantern", 6) {
  unlight(it)
}
```

<table>
  <tr>
    <td width="55%"><img src="assets/screenshots/glyph-terminal.png" alt="The Glyph Terminal"></td>
    <td>
      <h3>The Glyph Terminal</h3>
      <p>An in-game code editor (default key <b>Y</b>) with a reference panel, errors at line and column, and working examples to start from.</p>
      <p><b>Triggers:</b> <code>on near</code>, <code>on key</code>, <code>on hurt</code>, <code>on every</code>.</p>
      <p><b>What they can do:</b> private effects only the wearer sees, movement powers, combat, and orders for your defences.</p>
      <p>Hold <b>Z</b> and press hotbar 1-4 to fire your ability triggers.</p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshots/private-stars.png" width="60%" alt="A private night sky, drawn by a program"><br>
  <sub>A private sky. Only the wearer sees it.</sub>
</p>

---

## 🏰 The garrison

A walled base in the Proving Grounds with sixteen soldiers who run the same language as your suit, an alarm, a jammer, a minefield, a generator bank and an archive.

<p align="center">
  <img src="assets/screenshots/garrison-aerial.png" width="49%" alt="The garrison from above">
  <img src="assets/screenshots/garrison-gate.png" width="49%" alt="The gate">
</p>
<p align="center">
  <img src="assets/screenshots/garrison-soldier.png" width="49%" alt="A garrison soldier">
  <img src="assets/screenshots/garrison-spotted.png" width="49%" alt="Contact! Intruder">
</p>
<p align="center">
  <img src="assets/screenshots/garrison-factory.png" width="49%" alt="The factory floor">
  <img src="assets/screenshots/garrison-archive.png" width="49%" alt="The archive">
</p>
<p align="center">
  <img src="assets/screenshots/garrison-lockdown.png" width="49%" alt="Lockdown">
  <img src="assets/screenshots/garrison-yard.png" width="49%" alt="The yard">
</p>

---

## 🛡️ A base that defends itself

<table>
  <tr>
    <td width="46%"><img src="assets/items.png" alt="Technomancer's items and blocks"></td>
    <td>
      <p>Everything here obeys its owner's programs, and never fires at players, traders or pets.</p>
      <table>
        <tr><td><b>Sentry Turret</b></td><td>Fires at hostile mobs in range.</td></tr>
        <tr><td><b>Arc Pylon</b></td><td>Arcs into several hostile mobs around it.</td></tr>
        <tr><td><b>Laser Tripwire</b></td><td>A burning tripwire beam.</td></tr>
        <tr><td><b>Proximity Mine</b></td><td>Explodes under a hostile once armed. Spares blocks and its owner.</td></tr>
        <tr><td><b>Steam Vent</b></td><td>Scalds hostile mobs standing over it.</td></tr>
        <tr><td><b>Blast Door</b></td><td>Seals and opens on orders from its owner's programs.</td></tr>
        <tr><td><b>Floodlight</b></td><td>Lights a cone and marks the hostile mobs in it.</td></tr>
        <tr><td><b>Light Panel</b></td><td>A ceiling light.</td></tr>
        <tr><td><b>Fabricator</b></td><td>Prints the suit, the Arc Caster, the Plasma Blade and the Glyph Node.</td></tr>
      </table>
    </td>
  </tr>
</table>

---

## 📖 The guide is in the game

Press **R** or **U** on any Technomancer item in JEI, or the Field Manual key (default **F7**) in the Glyph Terminal for the Glyph Reference. The advancement tab "The Grid Went Dark" shows the path: twelve steps from the Proving Grounds to clearing a garrison.

<p align="center">
  <img src="assets/guide/getting-started.png" width="24%" alt="Getting started">
  <img src="assets/guide/language.png" width="24%" alt="The Glyph language">
  <img src="assets/guide/examples.png" width="24%" alt="Example programs">
  <img src="assets/guide/base-map.png" width="24%" alt="The base map">
</p>

---

## 📦 Install it

| You need | |
|---|---|
| Minecraft | 26.2 |
| Fabric Loader | 0.19.3 or newer |
| [Fabric API](https://modrinth.com/mod/fabric-api) | yes |
| Java | 25 |
| [JEI](https://modrinth.com/mod/jei) | recommended: it carries the guide |

1. **[Download technomancer-1.0.1.jar](../../raw/main/downloads/technomancer-1.0.1.jar)**.
2. Put it in your `mods` folder with Fabric API.
3. Start a **new world**. The garrison only generates in chunks created after the mod is installed.

Wasteland Core is included in the jar.

> **Removing Technomancer from a world is unsupported.** Its blocks, items, soldiers and the Proving Grounds biome disappear from a save that loads without it, and suits and their programs are lost. Keep a backup before trying.

---

## 🖥️ Server owners

Configuration lives in `config/wasteland/technomancer.json`.

| | |
|---|---|
| **Glyph** | Can be switched off entirely. |
| **World edits and PvP natives** | Can be disabled. |
| **CPU budget** | Can be lowered. |
| **`/glyph run`** | Can be turned off, and checks the permission node `technomancer:glyph.run`. |
| **Backups** | Operators can restore suit data from its numbered backups with `/glyph repair restore`. |

---

## ☢️ The Wasteland suite

Technomancer runs on its own: devices are always powered and recipes use vanilla materials. With the other Wasteland mods it does more.

| With | |
|---|---|
| **Scrapworks** | Devices draw real power from its grids, the garrison's Fabricators run on a breakable generator bank, and several recipes use salvaged electronics. |
| **Dead Grid** | The infected and the garrison fight each other, and Drifters sell a map to the nearest garrison. |

---

## 📜 Small print

- Technomancer is **CC0-1.0**: see [LICENSE](LICENSE). Third-party notices are in [THIRD_PARTY.md](THIRD_PARTY.md).
- Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
- Found a bug or have an idea? [Open an issue](../../issues).

<p align="center"><img src="assets/icon.png" alt="Technomancer" width="56"><br><sub>Made by D3VI</sub></p>
