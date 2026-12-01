# ◈ VOID VIBE — Discord Music Bot

<p align="center">
  <img src="assets/banner.png" alt="DISCORD-MUSIC-BOT Banner" width="100%">
</p>

<p align="center">
  A multi-server Discord music bot powered by Python, Wavelink, and Lavalink for seamless voice-channel audio playback.
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/DISCORD-MUSIC-BOT/actions">
    <img src="https://github.com/ISBANDURAHUMAN-R/DISCORD-MUSIC-BOT/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/discord.py-2.x-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="discord.py">
  <img src="https://img.shields.io/badge/Wavelink-3.5-333333?style=for-the-badge" alt="Wavelink">
  <img src="https://img.shields.io/badge/Lavalink-v4-00A86B?style=for-the-badge" alt="Lavalink">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
</p>

---


## ✴︎ About

Void Vibe is an audio streaming Discord bot built with Python, discord.py, and Lavalink v4. It provides independent per-server audio playback queues, interactive Discord button controls, and multi-source audio resolution across Discord voice channels.

The architecture uses Wavelink to communicate with Lavalink, while automated voice-state cleanup, disconnect timers, and credential masking help manage bot operation.

## ❖ Key Features

- **Lavalink Audio Engine:** Uses Lavalink v4 with Wavelink 3.5 for audio playback.
- **Slash Commands:** 14 native Discord application commands with parameter autocomplete and validation.
- **Interactive Controls:** Discord UI buttons attached to player embeds.
- **Multi-Guild Playback:** Independent music queues for each Discord server.
- **Loop Modes:** Supports single-track and entire-queue looping.
- **Automatic Voice Cleanup:** Leaves voice channels during inactivity or when listeners abandon the channel.
- **Automated Testing:** Unit tests covering queue pagination, loop calculations, and provider fallback logic.
- **Credential Masking:** Protects sensitive configuration values in application output.

## ➴ System Architecture

```mermaid
flowchart TD
    A["Discord Guild Members"] --> B["Discord Slash Commands"]
    B --> C["Discord Gateway"]
    C --> D["discord.py Bot"]
    D --> E["Music Cogs & State Validators"]
    E --> F["Wavelink 3.5 Client"]
    F <-->|"WebSocket Communication"| G["Lavalink v4 Node"]
    G --> H["Audio Source Resolution"]
    H --> I["Audio Processing"]
    I --> J["Discord Voice Channel"]
    E --> K["Guild Queue Manager"]
    K --> L["Track & Queue Loop Controller"]
    E --> M["Interactive Player Controls"]
    M --> N["Discord UI Buttons"]
```

## ⬢ Technologies Used

- **Python 3.12+** — Bot application and command logic
- **discord.py 2.x** — Discord API integration
- **Wavelink 3.5** — Lavalink client integration
- **Lavalink v4** — Audio playback and processing node
- **Java 21 LTS** — Lavalink runtime
- **pytest** — Automated testing

## ⟡ Requirements

- Python 3.12 or higher
- Java Runtime Environment 17 or 21
- Lavalink v4 binary (`Lavalink.jar`)
- Discord Bot Token
- Required bot permissions for application commands and voice channels

## ▲ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ISBANDURAHUMAN-R/DISCORD-MUSIC-BOT.git
cd DISCORD-MUSIC-BOT
```

**2. Install Python dependencies**

```bash
python -m pip install -r requirements.txt
```

**3. Configure credentials**

Copy the example environment file:

```bash
cp .env.example .env
```

On Windows Command Prompt:

```cmd
copy .env.example .env
```

Edit `.env` and provide your `DISCORD_TOKEN` and `LAVALINK_PASSWORD`.

**4. Start the Lavalink server**

```bash
java -jar Lavalink.jar
```

**5. Start the Discord bot**

Open another terminal in the project directory:

```bash
python bot.py
```

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

Void Vibe is an independently developed Discord music bot designed for multi-server audio playback and interactive music management.
