# 🏆 BLMP UNIVERSE Ranking

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-brightgreen?style=for-the-badge)
![API](https://img.shields.io/badge/Paper-1.20%2B-blue?style=for-the-badge&logo=minecraft)
![Java](https://img.shields.io/badge/Java-17%2B-orange?style=for-the-badge&logo=openjdk)
![License](https://img.shields.io/badge/license-MIT-yellow?style=for-the-badge)

**Plugin profissional de ranking para servidores Minecraft Paper 1.20+**

*Professional ranking plugin for Minecraft Paper 1.20+ servers*

[Português](#-português) • [English](#-english)

</div>

---

## 🇧🇷 Português

### 📋 Sobre

**BLMP UNIVERSE Ranking** é um plugin completo de ranking que rastreia e exibe estatísticas dos jogadores em tempo real. Utiliza **SQLite** como banco de dados local — sem necessidade de MySQL ou configuração externa.

### ✨ Funcionalidades

| Recurso | Descrição |
|---------|-----------|
| ⚔️ **Kills de Players** | Contabiliza abates PvP automaticamente |
| 🧟 **Mob Kills** | Contabiliza mobs eliminados |
| ⏱️ **Tempo Jogado** | Tracking preciso com sessão em tempo real |
| 📊 **GUI Interativa** | Menu com TOP 10 por categoria usando player heads |
| 💾 **SQLite Local** | Banco de dados automático, zero configuração |
| ⚡ **Cache Otimizado** | Atualização automática a cada 60 segundos |
| 🏷️ **PlaceholderAPI** | Placeholders prontos para uso em scoreboards e chat |
| 📡 **DecentHolograms** | Hologramas TOP 10 no mundo |
| 🔄 **Temporadas** | Sistema de reset para novas temporadas |
| 📝 **Tab Complete** | Autocompletar para todos os subcomandos |

### 📥 Instalação

1. Baixe o arquivo `BLMP-Ranking-1.0.0.jar` da [página de releases](../../releases)
2. Coloque na pasta `plugins/` do seu servidor Paper 1.20+
3. Reinicie o servidor
4. Pronto! O plugin funciona automaticamente

### 💻 Comandos

| Comando | Permissão | Descrição |
|---------|-----------|-----------|
| `/rank` | `blmp.rank.use` | Abre o menu GUI de ranking |
| `/rank top [categoria]` | `blmp.rank.use` | Mostra TOP 10 no chat |
| `/rank reset confirm` | `blmp.rank.admin` | Reseta a temporada atual |
| `/rank reload` | `blmp.rank.admin` | Recarrega a configuração |

**Categorias disponíveis:** `kills`, `mobkills`, `playtime`

### 🔑 Permissões

| Permissão | Padrão | Descrição |
|-----------|--------|-----------|
| `blmp.rank.use` | ✅ Todos | Usar `/rank` e ver o ranking |
| `blmp.rank.admin` | ⛔ OP | Reset de temporada e reload |

### 🏷️ Placeholders (PlaceholderAPI)

**Estatísticas do jogador:**
| Placeholder | Retorno |
|-------------|---------|
| `%blmp_kills%` | Kills PvP do jogador |
| `%blmp_mobkills%` | Mob kills do jogador |
| `%blmp_playtime%` | Tempo jogado formatado (ex: `2d 5h 30m`) |
| `%blmp_playtime_raw%` | Tempo jogado em segundos |

**Ranking TOP (para scoreboards/hologramas):**
| Placeholder | Retorno |
|-------------|---------|
| `%blmp_top_kills_1_name%` | Nome do #1 em kills |
| `%blmp_top_kills_1_value%` | Valor do #1 em kills |
| `%blmp_top_mobkills_1_name%` | Nome do #1 em mob kills |
| `%blmp_top_playtime_1_name%` | Nome do #1 em tempo jogado |

> Substitua `1` por qualquer posição de 1 a 10.

### ⚙️ Configuração

O arquivo `config.yml` é gerado automaticamente em `plugins/BLMP-Ranking/`:

```yaml
# Intervalo de atualização do cache (segundos)
cache:
  update-interval: 60

# Hologramas (requer DecentHolograms)
hologram:
  enabled: false
  world: "world"
  x: 0.0
  y: 70.0
  z: 0.0

# Mensagens customizáveis
messages:
  prefix: "&a&lBLMP &8» &7"
  no-permission: "&cVoce nao tem permissao para isso!"
  season-reset: "&aNova temporada iniciada!"
  config-reloaded: "&aConfiguracao recarregada!"
  confirm-reset: "&c&lATENCAO! &7Use &e/rank reset confirm"
```

### 📦 Dependências

| Plugin | Obrigatório | Descrição |
|--------|:-----------:|-----------|
| Paper 1.20+ | ✅ | Servidor compatível |
| PlaceholderAPI | ❌ | Para usar placeholders |
| DecentHolograms | ❌ | Para hologramas no mundo |

### 🔧 Compilação

```bash
# Requisitos: JDK 17+, Maven 3.9+
git clone https://github.com/SEU_USUARIO/BLMP-Ranking.git
cd BLMP-Ranking
mvn clean package
# JAR gerado em: target/BLMP-Ranking-1.0.0.jar
```

---

## 🇺🇸 English

### 📋 About

**BLMP UNIVERSE Ranking** is a complete ranking plugin that tracks and displays player statistics in real time. It uses **SQLite** as a local database — no MySQL or external configuration needed.

### ✨ Features

| Feature | Description |
|---------|-------------|
| ⚔️ **Player Kills** | Automatically tracks PvP kills |
| 🧟 **Mob Kills** | Tracks mob eliminations |
| ⏱️ **Playtime** | Precise tracking with live session time |
| 📊 **Interactive GUI** | Menu with TOP 10 per category using player heads |
| 💾 **Local SQLite** | Automatic database, zero configuration |
| ⚡ **Optimized Cache** | Auto-refresh every 60 seconds |
| 🏷️ **PlaceholderAPI** | Ready-to-use placeholders for scoreboards and chat |
| 📡 **DecentHolograms** | In-world TOP 10 holograms |
| 🔄 **Seasons** | Reset system for new seasons |
| 📝 **Tab Complete** | Autocomplete for all subcommands |

### 📥 Installation

1. Download `BLMP-Ranking-1.0.0.jar` from the [releases page](../../releases)
2. Place it in your Paper 1.20+ server's `plugins/` folder
3. Restart the server
4. Done! The plugin works automatically

### 💻 Commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/rank` | `blmp.rank.use` | Opens the ranking GUI menu |
| `/rank top [category]` | `blmp.rank.use` | Shows TOP 10 in chat |
| `/rank reset confirm` | `blmp.rank.admin` | Resets the current season |
| `/rank reload` | `blmp.rank.admin` | Reloads the configuration |

**Available categories:** `kills`, `mobkills`, `playtime`

### 🔑 Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `blmp.rank.use` | ✅ Everyone | Use `/rank` and view rankings |
| `blmp.rank.admin` | ⛔ OP only | Season reset and reload |

### 🏷️ Placeholders (PlaceholderAPI)

**Player statistics:**
| Placeholder | Returns |
|-------------|---------|
| `%blmp_kills%` | Player's PvP kills |
| `%blmp_mobkills%` | Player's mob kills |
| `%blmp_playtime%` | Formatted playtime (e.g., `2d 5h 30m`) |
| `%blmp_playtime_raw%` | Playtime in seconds |

**TOP ranking (for scoreboards/holograms):**
| Placeholder | Returns |
|-------------|---------|
| `%blmp_top_kills_1_name%` | Name of #1 in kills |
| `%blmp_top_kills_1_value%` | Value of #1 in kills |
| `%blmp_top_mobkills_1_name%` | Name of #1 in mob kills |
| `%blmp_top_playtime_1_name%` | Name of #1 in playtime |

> Replace `1` with any position from 1 to 10.

### ⚙️ Configuration

The `config.yml` file is auto-generated at `plugins/BLMP-Ranking/`:

```yaml
# Cache refresh interval (seconds)
cache:
  update-interval: 60

# Holograms (requires DecentHolograms)
hologram:
  enabled: false
  world: "world"
  x: 0.0
  y: 70.0
  z: 0.0

# Customizable messages
messages:
  prefix: "&a&lBLMP &8» &7"
  no-permission: "&cYou don't have permission!"
  season-reset: "&aNew season started!"
  config-reloaded: "&aConfig reloaded successfully!"
  confirm-reset: "&c&lWARNING! &7Use &e/rank reset confirm"
```

### 📦 Dependencies

| Plugin | Required | Description |
|--------|:--------:|-------------|
| Paper 1.20+ | ✅ | Compatible server |
| PlaceholderAPI | ❌ | For placeholder support |
| DecentHolograms | ❌ | For in-world holograms |

### 🔧 Building

```bash
# Requirements: JDK 17+, Maven 3.9+
git clone https://github.com/YOUR_USER/BLMP-Ranking.git
cd BLMP-Ranking
mvn clean package
# JAR output: target/BLMP-Ranking-1.0.0.jar
```

---

<div align="center">

### 📁 Project Structure / Estrutura do Projeto

</div>

```
BLMP-Ranking/
├── pom.xml
└── src/main/
    ├── java/com/blmpuniverse/ranking/
    │   ├── BLMPRanking.java            # Main plugin class
    │   ├── cache/
    │   │   └── CacheManager.java       # Async cache with 60s refresh
    │   ├── commands/
    │   │   └── RankCommand.java        # Commands + tab complete
    │   ├── config/
    │   │   └── ConfigManager.java      # Configuration handler
    │   ├── database/
    │   │   └── DatabaseManager.java    # SQLite database
    │   ├── gui/
    │   │   └── RankingGUI.java         # Interactive GUI menus
    │   ├── holograms/
    │   │   └── HologramManager.java    # DecentHolograms integration
    │   ├── listeners/
    │   │   ├── PlayerListener.java     # Kill/playtime tracking
    │   │   └── GUIListener.java        # GUI click handling
    │   ├── models/
    │   │   └── PlayerData.java         # Data model
    │   ├── placeholders/
    │   │   └── BLMPPlaceholders.java   # PlaceholderAPI expansion
    │   └── utils/
    │       └── TimeUtils.java          # Time formatting
    └── resources/
        ├── plugin.yml
        └── config.yml
```

---

<div align="center">

Made with ❤️ by **BLMP Universe**

</div>
