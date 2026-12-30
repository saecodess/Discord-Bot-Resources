<div align="center">

<img src="assets/banner.svg" alt="Discord Bot Resources" width="100%">

[![Resources](https://img.shields.io/badge/Resources-179-5865F2?style=for-the-badge&logo=discord&logoColor=white)](#libraries)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-57F287?style=for-the-badge&logo=github&logoColor=white)](CONTRIBUTING.md)
[![License](https://img.shields.io/badge/License-MIT-FEE75C?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/saecodess/Discord-Bot-Resources?style=for-the-badge)](https://github.com/saecodess/Discord-Bot-Resources/stargazers)

A curated list of resources for building production-grade Discord bots.

</div>

## Legend

| Badge | Meaning |
|-------|---------|
| ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) | 100% Free |
| ![Paid](https://img.shields.io/badge/PAID-ED4245?style=flat-square) | Requires payment |
| ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) | Limited free tier |
| ![OSS](https://img.shields.io/badge/OPEN--SOURCE-5865F2?style=flat-square) | Open Source |

> Always check a library's license before using it in production.

---

## Contents

- <img src="assets/package.svg" width="16" alt=""> [Libraries & Wrappers](#libraries)
- <img src="assets/cloud.svg" width="16" alt=""> [Hosting & Infrastructure](#hosting)
- <img src="assets/database.svg" width="16" alt=""> [Databases](#databases)
- <img src="assets/plug.svg" width="16" alt=""> [APIs & Integrations](#apis)
- <img src="assets/wrench.svg" width="16" alt=""> [Tools & Utilities](#tools)
- <img src="assets/palette.svg" width="16" alt=""> [Assets & Design](#assets)
- <img src="assets/layout-template.svg" width="16" alt=""> [Templates & Boilerplates](#templates)
- <img src="assets/shield.svg" width="16" alt=""> [Security & Anti-Abuse](#security)
- <img src="assets/book-open.svg" width="16" alt=""> [Learning Resources](#learning)
- <img src="assets/users.svg" width="16" alt=""> [Communities](#communities)
- <img src="assets/chart-column.svg" width="16" alt=""> [Bot Listing Platforms](#listings)

---

<a name="libraries"></a>

## <img src="assets/package.svg" width="24" alt=""> Libraries & Wrappers

### <img src="https://skillicons.dev/icons?i=js,ts" height="20"/> JavaScript & TypeScript

<details open>
<summary><b>Show libraries</b></summary>

| Library | Description | Badge |
|---------|-------------|-------|
| [discord.js](https://discord.js.org/) | The most popular Node.js library. Full v10 support, slash commands, components, voice. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Sapphire Framework](https://www.sapphirejs.dev/) | Next-gen discord.js framework — plugin system, piece-based architecture, excellent TypeScript DX. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Oceanic.js](https://oceanic.ws/) | Modern, performance-focused Node.js library with clean TypeScript typings. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Eris](https://abal.moe/Eris/) | Lightweight and fast. Great for high-throughput bots that need low memory footprint. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Discordeno](https://discordeno.js.org/) | Built for scale — first-class sharding, Deno and Node.js support. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [slash-create](https://slash-create.js.org/) | Standalone library purely for slash commands and interactions. Framework-agnostic. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [commandkit](https://commandkit.js.org/) | Next.js-style file routing for commands and events in discord.js v14. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [discord-akairo](https://github.com/discord-akairo/discord-akairo) | Highly customizable command handler for discord.js with advanced argument parsing. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

### <img src="https://skillicons.dev/icons?i=python" height="20"/> Python

<details open>
<summary><b>Show libraries</b></summary>

| Library | Description | Badge |
|---------|-------------|-------|
| [discord.py](https://discordpy.readthedocs.io/) | The de-facto async Python Discord library. Mature, cog-based, widely documented. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Pycord](https://docs.pycord.dev/) | discord.py fork with modern slash commands, bridge commands, and active development. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [nextcord](https://docs.nextcord.dev/) | Clean discord.py fork with full slash command and interaction support. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [disnake](https://docs.disnake.dev/) | Feature-complete fork known for excellent slash command ergonomics. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [hikari](https://www.hikari-py.dev/) | Strictly-typed async library built for massive scale and correctness. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [lightbulb](https://hikari-lightbulb.readthedocs.io/) | Clean command handler and framework built on top of hikari. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [interactions.py](https://interactions-py.github.io/interactions.py/) | Python library built entirely around Discord's interactions model. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

### <img src="https://skillicons.dev/icons?i=java,kotlin" height="20"/> Java & Kotlin

<details>
<summary><b>Show libraries</b></summary>

| Library | Description | Badge |
|---------|-------------|-------|
| [JDA](https://github.com/discord-jda/JDA) | Comprehensive Java library wrapping the full Discord REST and WebSocket API. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Javacord](https://javacord.org/) | Easy-to-use Java library with a clean, modern async API. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Discord4J](https://discord4j.com/) | Reactive Java library built on Project Reactor — ideal for Spring Boot bots. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Kord](https://kord.dev/) | Idiomatic Kotlin coroutine-based library for the Discord API. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [KordEx](https://kordex.dev/) | Batteries-included extension framework built on Kord. Slash commands, pagination, more. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

### <img src="https://skillicons.dev/icons?i=go,rust,cs" height="20"/> Go, Rust & C#

<details>
<summary><b>Show libraries</b></summary>

**Go**

| Library | Description | Badge |
|---------|-------------|-------|
| [discordgo](https://github.com/bwmarrin/discordgo) | The most-used Go bindings for Discord. Stable, fast, and well-maintained. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [arikawa](https://github.com/diamondburned/arikawa) | Idiomatic Go library built for correctness and modularity. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [DisGo](https://github.com/disgoorg/disgo) | Modern, fully modular Go library with full gateway and REST support. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

**Rust**

| Library | Description | Badge |
|---------|-------------|-------|
| [Serenity](https://github.com/serenity-rs/serenity) | Feature-rich async Rust library. Most mature in the Rust ecosystem. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Twilight](https://twilight.rs/) | Modular, low-level Rust library focused on flexibility and composability. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Poise](https://github.com/serenity-rs/poise) | Command framework on Serenity with slash + prefix hybrid support. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

**C# / .NET**

| Library | Description | Badge |
|---------|-------------|-------|
| [Discord.Net](https://discordnet.dev/) | Async multi-purpose .NET library supporting the full Discord API. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [DSharpPlus](https://dsharpplus.github.io/) | .NET library with full slash command, component, and voice support. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [NetCord](https://netcord.dev/) | Modern C# library built with latest .NET features and performance in mind. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

<a name="hosting"></a>

## <img src="assets/cloud.svg" width="24" alt=""> Hosting & Infrastructure

### Cloud Platforms

<details open>
<summary><b>Show platforms</b></summary>

| Platform | Notes | Pricing |
|----------|-------|---------|
| [Railway](https://railway.app/) | Best UX for bot hosting. Docker/Nixpacks, GitHub deploy, env management. **Recommended.** | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Render](https://render.com/) | Easy GitHub auto-deploy. Persistent disk. Background workers. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Fly.io](https://fly.io/) | Docker-based edge hosting. Fast deploys, usage-based pricing. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Koyeb](https://www.koyeb.com/) | Serverless-friendly, solid free tier. Great for Lavalink. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Heroku](https://www.heroku.com/) | Classic PaaS, reliable, Procfile-based. No free tier anymore. | ![Paid](https://img.shields.io/badge/PAID-ED4245?style=flat-square) |
| [DigitalOcean App Platform](https://www.digitalocean.com/products/app-platform) | Simple container deployment with auto-scaling. | ![Paid](https://img.shields.io/badge/PAID-ED4245?style=flat-square) |
| [ACLClouds](https://aclclouds.com/en/bots) | Bot host with live console and Git import. Free plan: 1 Node.js or Python bot, 315 MB RAM, renewed by hand every 4 days. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |

</details>

### VPS Providers

<details>
<summary><b>Show VPS options</b></summary>

| Provider | Starting Price | Best For |
|----------|---------------|----------|
| [Hetzner Cloud](https://www.hetzner.com/cloud) | ~$4/mo | Best value — fast European VPS at rock-bottom prices |
| [DigitalOcean](https://www.digitalocean.com/products/droplets) | $4/mo | Developer-friendly, clean dashboard, global DCs |
| [Vultr](https://www.vultr.com/) | $2.50/mo | Affordable, many locations worldwide |
| [Linode (Akamai)](https://www.linode.com/) | $5/mo | Reliable with excellent docs and support |
| [AWS EC2](https://aws.amazon.com/ec2/) | Variable | Enterprise scale, infinitely configurable |
| [OVHcloud](https://www.ovhcloud.com/) | €3/mo | Budget EU option, good for latency-sensitive bots |

</details>

### Containerization

<details>
<summary><b>Show tools</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Docker](https://www.docker.com/) | Container platform. Essential for consistent bot deployment everywhere. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Docker Compose](https://docs.docker.com/compose/) | Define multi-container setups: bot + db + Redis in one file. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Portainer](https://www.portainer.io/) | Beautiful web UI for managing Docker containers. Free Community Edition. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Coolify](https://coolify.io/) | Self-hosted Heroku alternative. Deploy bots from Git with a slick UI. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Kubernetes](https://kubernetes.io/) | Industry-standard container orchestration. For large multi-shard clusters. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

<a name="databases"></a>

## <img src="assets/database.svg" width="24" alt=""> Databases

### Relational (SQL)

<details open>
<summary><b>Show databases</b></summary>

| Database | Description | Badge |
|----------|-------------|-------|
| [PostgreSQL](https://www.postgresql.org/) | Best open-source relational DB. Preferred for complex production bot data. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [SQLite](https://www.sqlite.org/) | Zero-config file-based DB. Perfect for single-instance or small bots. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [MySQL / MariaDB](https://mariadb.org/) | Popular relational DB. MariaDB is the actively maintained community fork. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Supabase](https://supabase.com/) | Open-source Firebase alternative on Postgres. Great dashboard + free tier. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Neon](https://neon.tech/) | Serverless Postgres with branching. Great for dev/staging workflows. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |

</details>

### NoSQL

<details>
<summary><b>Show databases</b></summary>

| Database | Description | Badge |
|----------|-------------|-------|
| [MongoDB](https://www.mongodb.com/) | Document-based NoSQL. Very popular in the Discord bot community. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [MongoDB Atlas](https://www.mongodb.com/atlas) | Cloud MongoDB. Free M0 tier is great for small/medium bots. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Firebase Firestore](https://firebase.google.com/products/firestore) | Google's scalable NoSQL with real-time listeners. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |

</details>

### In-Memory / Cache

<details>
<summary><b>Show options</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Redis](https://redis.io/) | In-memory key-value store. Essential for caching, rate limits, cross-shard state, pub/sub. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Upstash](https://upstash.com/) | Serverless Redis with a generous free tier. Zero infra to manage. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [KeyDB](https://docs.keydb.dev/) | Multithreaded Redis-compatible alternative — faster for high concurrency. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [DragonflyDB](https://www.dragonflydb.io/) | High-performance Redis/Memcached compatible in-memory store. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

### ORMs & ODMs

<details>
<summary><b>Show ORMs</b></summary>

| ORM | Language | Description | Badge |
|-----|----------|-------------|-------|
| [Prisma](https://www.prisma.io/) | TypeScript | Auto-generated types, migrations, clean schema DSL. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Drizzle ORM](https://orm.drizzle.team/) | TypeScript | Lightweight, fully typed, zero overhead. Excellent DX. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [TypeORM](https://typeorm.io/) | TypeScript | Full-featured with decorator support and many DB drivers. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Mongoose](https://mongoosejs.com/) | Node.js | Standard MongoDB ODM for Node.js. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [SQLAlchemy](https://www.sqlalchemy.org/) | Python | Gold standard SQL toolkit and ORM in the Python ecosystem. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Tortoise ORM](https://tortoise.github.io/) | Python | Async Python ORM inspired by Django ORM. Works great with discord.py. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Beanie](https://beanie-odm.dev/) | Python | Async Python MongoDB ODM using Motor + Pydantic models. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

<a name="apis"></a>

## <img src="assets/plug.svg" width="24" alt=""> APIs & Integrations

### Music & Audio

<details open>
<summary><b>Show music tools</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Lavalink](https://github.com/lavalink-devs/Lavalink) | Java-based audio sending node using Lavaplayer. Backbone of most music bots. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Lavaplayer](https://github.com/lavalink-devs/lavaplayer) | Java audio player — handles YouTube, Spotify, SoundCloud, HTTP streams. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Kazagumo](https://github.com/Takiyo0/Kazagumo) | Node.js Lavalink wrapper with playlist/filter management. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Shoukaku](https://github.com/Deivu/Shoukaku) | Stable Lavalink wrapper for discord.js with multi-node support. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Wavelink](https://github.com/PythonistaGuild/Wavelink) | Async Python Lavalink v4 wrapper for discord.py / Pycord. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Pomice](https://github.com/cloudwithax/pomice) | Lightweight async Python Lavalink client. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Mafic](https://github.com/ooliver1/mafic) | Python Lavalink v4 client supporting hikari and discord.py. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Spotify Web API](https://developer.spotify.com/documentation/web-api) | Track/album/playlist metadata. Free for development use. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Last.fm API](https://www.last.fm/api) | Scrobbling, track info, listening history. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Genius API](https://docs.genius.com/) | Song lyrics and annotations. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

### Image Generation

<details>
<summary><b>Show image tools</b></summary>

| Tool | Language | Description | Badge |
|------|----------|-------------|-------|
| [@napi-rs/canvas](https://github.com/Brooooooklyn/canvas) | Node.js | Fastest canvas using Skia bindings. Best for high-throughput card rendering. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [node-canvas](https://github.com/Automattic/node-canvas) | Node.js | Stable, well-documented Cairo-based canvas. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [sharp](https://sharp.pixelplumbing.com/) | Node.js | High-performance image processing — resize, convert, composite. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Jimp](https://github.com/jimp-dev/jimp) | Node.js | Pure JS image processing with zero native deps. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Pillow](https://pillow.readthedocs.io/) | Python | Standard Python imaging library. Great for rank cards and welcome images. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [canvacord](https://github.com/neplextech/canvacord) | Node.js | Pre-built Discord image tools — rank cards, welcome banners, etc. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Bannerbear](https://www.bannerbear.com/) | API | Auto-generate images from templates via API. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |

</details>

### AI & Language Models

<details>
<summary><b>Show AI APIs</b></summary>

| API | Description | Badge |
|-----|-------------|-------|
| [OpenAI API](https://platform.openai.com/) | GPT-4o, DALL·E. Most popular AI API in Discord bots. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Anthropic API](https://www.anthropic.com/api) | Claude models — strong reasoning, 200k context, tool use. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Google Gemini API](https://ai.google.dev/) | Google's multimodal AI. Generous free tier via Google AI Studio. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Groq](https://groq.com/) | Ultra-fast inference for open models (Llama, Mixtral). Very generous free tier. **Recommended.** | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Ollama](https://ollama.com/) | Run open-source LLMs locally. Zero API cost for self-hosted bots. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Hugging Face Inference API](https://huggingface.co/inference-api) | Access thousands of open-source models via one API. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Replicate](https://replicate.com/) | Run ML models via API — no GPU setup needed. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |

</details>

### Games & Entertainment

<details>
<summary><b>Show game APIs</b></summary>

| API | Description | Badge |
|-----|-------------|-------|
| [Riot Games API](https://developer.riotgames.com/) | LoL, Valorant, TFT stats and match data. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Steam Web API](https://steamcommunity.com/dev) | User profiles, game library, recent activity. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [RAWG API](https://rawg.io/apidocs) | Video game database with 500,000+ titles. Game lookup commands. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [PokéAPI](https://pokeapi.co/) | Complete Pokémon data — moves, species, evolutions, items. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Open Trivia DB](https://opentdb.com/api_config.php) | Free trivia questions. No auth needed. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Minecraft Server Status](https://api.mcsrvstat.us/) | Query MC server status, player count, MOTD. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Clash of Clans API](https://developer.clashofclans.com/) | Official CoC API for player stats and clan data. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [CheapShark API](https://www.cheapshark.com/api) | PC game deal aggregator. No auth required. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

### Utility APIs

<details>
<summary><b>Show utility APIs</b></summary>

| API | Description | Badge |
|-----|-------------|-------|
| [OpenWeatherMap](https://openweathermap.org/api) | Weather data with solid free tier (1,000 calls/day). | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [JikanAPI](https://jikan.moe/) | Unofficial MyAnimeList API. Anime/manga search and stats. Free. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [TMDB API](https://www.themoviedb.org/documentation/api) | Movie/TV show metadata, posters, ratings. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [GitHub REST API](https://docs.github.com/en/rest) | Repo stats, issues, user info. Great for developer-focused bots. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Reddit API](https://www.reddit.com/dev/api/) | Fetch posts, memes, subreddit feeds. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [NASA APOD](https://api.nasa.gov/) | Astronomy picture of the day + other space datasets. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [DictionaryAPI.dev](https://dictionaryapi.dev/) | Free English dictionary. No auth required. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [ExchangeRate-API](https://www.exchangerate-api.com/) | Currency exchange rates. 1,500 req/month free. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |

</details>

---

<a name="tools"></a>

## <img src="assets/wrench.svg" width="24" alt=""> Tools & Utilities

### Dev Tools

<details open>
<summary><b>Show dev tools</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Discord Developer Portal](https://discord.com/developers/applications) | Manage apps, tokens, OAuth2, webhooks, and test commands. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Discord API Docs](https://discord.com/developers/docs/) | The definitive reference for every endpoint, event, and gateway opcode. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Discord Status](https://discordstatus.com/) | Check Discord's API uptime and incident history. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Insomnia](https://insomnia.rest/) | REST/GraphQL client for manually testing Discord API calls. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [dotenv](https://github.com/motdotla/dotenv) | Load env vars from `.env` files. Essential for secure token management. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [nodemon](https://nodemon.io/) | Auto-restart Node.js bot on file changes during development. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [tsx](https://github.com/privatenumber/tsx) | Execute TypeScript directly with ESM support. Faster than ts-node. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [pm2](https://pm2.keymetrics.io/) | Node.js process manager — auto-restart, cluster mode, log management. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [zod](https://zod.dev/) | TypeScript-first schema validation for config files, env vars, and user input. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

### Embed & UI Builders

<details>
<summary><b>Show builders</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Discohook](https://discohook.org/) | Most popular visual embed builder. Preview and export webhook payloads. **Recommended.** | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Message.style](https://message.style/) | Full embed + component builder with built-in webhook sender. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Embed Visualizer](https://leovoel.github.io/embed-visualizer/) | Simple live embed preview tool. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Webhook.site](https://webhook.site/) | Inspect and debug incoming webhook payloads in real time. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Discord Permissions Calculator](https://discordapi.com/permissions.html) | Visual tool for computing Discord permission integers. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

### Monitoring & Logging

<details>
<summary><b>Show monitoring tools</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Sentry](https://sentry.io/) | Error tracking + performance monitoring. Free tier for small projects. **Recommended.** | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [BetterStack (Logtail)](https://betterstack.com/logtail) | Modern structured logging platform. Great free tier. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Grafana Cloud](https://grafana.com/products/cloud/) | Dashboards, alerting, and Prometheus support. Free tier available. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Pino](https://getpino.io/) | Extremely fast Node.js JSON logger. Best performance vs Winston. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Winston](https://github.com/winstonjs/winston) | Node.js logging library with multiple transport targets. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Loguru](https://github.com/Delgan/loguru) | Dead-simple, beautiful Python logging library. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Prometheus](https://prometheus.io/) | Open-source monitoring and alerting toolkit. Self-hosted metrics. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

<a name="assets"></a>

## <img src="assets/palette.svg" width="24" alt=""> Assets & Design

### Canvas & Image Libraries

<details open>
<summary><b>Show libraries</b></summary>

| Library | Description | Badge |
|---------|-------------|-------|
| [@napi-rs/canvas](https://github.com/Brooooooklyn/canvas) | Fastest Node.js canvas via Skia. **Recommended** for high-throughput rendering. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [sharp](https://sharp.pixelplumbing.com/) | High-performance image transformations — resize, convert, watermark. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Pillow](https://pillow.readthedocs.io/) | Standard Python imaging library for rank cards and composite images. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [canvacord](https://github.com/neplextech/canvacord) | Pre-built Discord card generators — rank, welcome, and profile cards. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

### Color & Design Tools

<details>
<summary><b>Show design tools</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Discord Branding](https://discord.com/branding) | Official Discord color palette, typography, and asset guidelines. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Coolors](https://coolors.co/) | Fast color palette generator. Great for designing bot themes. | ![Freemium](https://img.shields.io/badge/FREEMIUM-FEE75C?style=flat-square&labelColor=333) |
| [Gradient Hunt](https://gradienthunt.com/) | Beautiful curated gradients. Perfect for rank card backgrounds. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [uiGradients](https://uigradients.com/) | Handpicked CSS gradients with copy-ready code. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Huemint](https://huemint.com/) | AI-powered color palette generation for UIs. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

### Icon & Font Resources

<details>
<summary><b>Show icons & fonts</b></summary>

| Resource | Description | Badge |
|----------|-------------|-------|
| [Twemoji](https://twemoji.twitter.com/) | Twitter's open-source emoji set. Use graphics in canvas rendering. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Noto Emoji](https://fonts.google.com/noto/specimen/Noto+Emoji) | Google's cross-platform emoji font. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Simple Icons](https://simpleicons.org/) | SVG icons for 3,000+ popular brands. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Phosphor Icons](https://phosphoricons.com/) | Flexible, consistent icon family with 6 weights. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Google Fonts](https://fonts.google.com/) | 1,000+ free typefaces — download TTF/OTF for canvas use. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Nerd Fonts](https://www.nerdfonts.com/) | Dev fonts patched with icons. Terminal-style bot embeds. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Skillicons](https://skillicons.dev/) | Beautiful tech stack icons. Used in GitHub READMEs. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

### README Enhancement Tools

> These are the exact tools used to style **this very README**.

<details>
<summary><b>Show README tools</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [Capsule Render](https://github.com/kyechan99/capsule-render) | Generate animated wave/rect/cylinder headers for GitHub READMEs. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Shields.io](https://shields.io/) | Custom SVG badges for any text, color, and icon. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Skillicons.dev](https://skillicons.dev/) | Render beautiful tech stack icons in READMEs. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [readme.so](https://readme.so/) | Visual README editor with pre-built sections. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [GitHub Profile README Generator](https://rahuldkjain.github.io/gh-profile-readme-generator/) | Build GitHub profile READMEs visually. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

---

<a name="templates"></a>

## <img src="assets/layout-template.svg" width="24" alt=""> Templates & Boilerplates

<details open>
<summary><b>Show templates</b></summary>

| Template | Description | Badge |
|----------|-------------|-------|
| [RoboDanny (discord.py)](https://github.com/Rapptz/RoboDanny) | Rapptz's own production bot — legendary reference codebase. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Sapphire Examples](https://github.com/sapphiredev/examples) | Official Sapphire Framework boilerplate and full examples. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [TJ-Bot (Java)](https://github.com/Together-Java/TJ-Bot) | Open-source production JDA bot — great reference for Java. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Pterodactyl Panel](https://pterodactyl.io/) | Self-hostable server management panel — deploy and manage bots visually. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [Coolify](https://coolify.io/) | Self-hosted Heroku/Netlify alternative. Deploy bots from GitHub in one click. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

<a name="security"></a>

## <img src="assets/shield.svg" width="24" alt=""> Security & Anti-Abuse

<details open>
<summary><b>Show security tools</b></summary>

| Tool | Description | Badge |
|------|-------------|-------|
| [rate-limiter-flexible](https://github.com/animir/node-rate-limiter-flexible) | Node.js rate limiting with Redis backend. Per-user command throttling. **Recommended.** | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [bottleneck](https://github.com/SGrondin/bottleneck) | JS job scheduler and rate limiter. Queue and throttle API calls. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) | JWT implementation for secure dashboard authentication. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [bcrypt](https://github.com/kelektiv/node.bcrypt.js) | Password hashing for any user-facing auth system. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [discord-anti-spam](https://github.com/Michael-J-Scofield/discord-anti-spam) | Ready-to-use anti-spam module for discord.js bots. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |
| [helmet](https://helmetjs.github.io/) | Secure Express.js headers for bot dashboards. | ![OSS](https://img.shields.io/badge/OSS-5865F2?style=flat-square) |

</details>

---

<a name="learning"></a>

## <img src="assets/book-open.svg" width="24" alt=""> Learning Resources

### Official Documentation

<details open>
<summary><b>Show docs</b></summary>

| Resource | Description |
|----------|-------------|
| [Discord Developer Docs](https://discord.com/developers/docs/intro) | The official, authoritative reference for the entire Discord platform. **Recommended.** |
| [discord.js Guide](https://discordjs.guide/) | Comprehensive official guide — slash commands, sharding, components, and more. |
| [discord.py Docs](https://discordpy.readthedocs.io/) | Full discord.py API reference with examples. |
| [Pycord Docs](https://docs.pycord.dev/) | Official Pycord docs with slash command and UI component examples. |
| [Lavalink Docs](https://lavalink.dev/) | REST API, WebSocket reference, and plugin system docs. |
| [Discord API Types](https://discord-api-types.dev/) | Full TypeScript typings for raw Discord API work. |

</details>

### Video Tutorials

<details>
<summary><b>Show channels</b></summary>

| Channel | Focus | Badge |
|---------|-------|-------|
| [Under Ctrl](https://www.youtube.com/@UnderCtrl) | discord.js v14 — slash commands, buttons, modals, autocomplete. **Recommended.** | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Worn Off Keys](https://www.youtube.com/@WornOffKeys) | discord.js tutorials with real-world examples. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Tech With Tim](https://www.youtube.com/@TechWithTim) | Python-focused, includes a discord.py bot series. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Bro Code](https://www.youtube.com/@BroCodez) | Quick and clear Python Discord bot tutorials. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Codelyon](https://www.youtube.com/@codelyon) | Beginner-friendly Node.js Discord bot content. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

### Written Guides & Blogs

<details>
<summary><b>Show guides</b></summary>

| Resource | Description |
|----------|-------------|
| [An Idiot's Guide](https://anidiots.guide/) | Community-driven discord.js learning resource for beginners. |
| [Real Python — asyncio](https://realpython.com/async-io-python/) | Deep dive into asyncio — the backbone of discord.py bots. |
| [JavaScript.info](https://javascript.info/) | Best modern JS reference. Async/await, Promises, modules — all essential. |
| [dev.to #discordjs](https://dev.to/t/discordjs) | Community blog posts tagged discordjs. |
| [Discord Townhall Blog](https://discord.com/blog) | Platform announcements, API changes, and new feature updates. |

</details>

---

<a name="communities"></a>

## <img src="assets/users.svg" width="24" alt=""> Communities

<details open>
<summary><b>Show communities</b></summary>

| Community | Description |
|-----------|-------------|
| [Discord API Server](https://discord.gg/discord-api) | Official Discord server for developers building on the platform. **Recommended.** |
| [discord.js Official](https://discord.gg/djs) | Official discord.js community — get help from maintainers. **Recommended.** |
| [discord.py Server](https://discord.gg/dpy) | Official discord.py community with active support channels. |
| [Pycord Community](https://discord.gg/pycord) | Active community for the Pycord fork. |
| [Sapphire Community](https://discord.gg/sapphiredev) | Sapphire Framework support and discussion. |
| [The Coding Den](https://discord.gg/code) | General programming community with dedicated bot dev channels. |
| [r/Discord_Bots](https://www.reddit.com/r/Discord_Bots/) | Reddit community for sharing and discussing Discord bots. |
| [Discord API Docs Discussions](https://github.com/discord/discord-api-docs/discussions) | Official GitHub discussions — track API changes and vote on features. |

</details>

---

<a name="listings"></a>

## <img src="assets/chart-column.svg" width="24" alt=""> Bot Listing Platforms

<details open>
<summary><b>Show platforms</b></summary>

| Platform | Description | Badge |
|----------|-------------|-------|
| [top.gg](https://top.gg/) | Largest Discord bot listing site. Vote webhooks + full API. **Recommended.** | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [Discord Bot List (DBL)](https://discordbotlist.com/) | Popular listing with API, analytics, and vote tracking. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [discords.com](https://discords.com/) | Bot and server discovery with analytics dashboard. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [infinitybots.gg](https://infinitybots.gg/) | Bot listing with reviews and vote tracking. | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |
| [BotBlock API](https://botblock.org/) | Post bot stats to **all** major listing sites with one API call. **Recommended.** | ![Free](https://img.shields.io/badge/FREE-57F287?style=flat-square) |

</details>

---


## Contributing

Suggestions and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Released under the [MIT License](LICENSE).
