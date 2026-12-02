# AutoCAD MCP Pro : configuration comme serveur MCP

Le serveur s'installe depuis PyPI (`autocad-mcp-pro`) ou depuis un clone de ce dépôt.
Choisissez l'une des deux sources ci-dessous.

## 0. Prérequis

- Python 3.11 ou plus récent
- [uv](https://docs.astral.sh/uv/) :
  - Windows : `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`
  - macOS / Linux : `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Pour piloter AutoCAD en direct : Windows, AutoCAD installé, et l'extra `[com]`.
- Sans AutoCAD, le moteur `ezdxf` fonctionne partout, mais il ne travaille que sur des fichiers DXF.

## 1. Choisir la source

**A. Depuis PyPI (le plus simple, dernière version publiée).**
Rien à installer : `uvx` télécharge et lance le paquet à la demande.

**B. Depuis un clone du dépôt (le code exact de la branche clonée).**

```bash
git clone https://github.com/AGSweeney/Autocad-MCP2.git
cd Autocad-MCP2
uv sync --locked --extra full      # Windows + AutoCAD (COM, PDF, Excel)
# ou : uv sync --locked --extra pdf --extra office   (macOS / Linux, sans AutoCAD)
```

## 2. Claude Desktop

Ouvrez *Réglages → Développeur → Modifier la configuration*. Le fichier s'appelle `claude_desktop_config.json` :

- Windows : `%APPDATA%\Claude\claude_desktop_config.json`
- macOS : `~/Library/Application Support/Claude/claude_desktop_config.json`

**Option A (PyPI), Windows avec AutoCAD :**

```json
{
  "mcpServers": {
    "autocad": {
      "command": "uvx",
      "args": ["--from", "autocad-mcp-pro[com,pdf,office]", "autocad-mcp"],
      "env": {
        "AUTOCAD_MCP_BACKEND": "auto",
        "ALLOWED_PATHS": "C:\\Users\\VOUS\\Documents\\AutoCAD",
        "TOOL_PACKS": "core,mech",
        "LOG_LEVEL": "WARNING"
      }
    }
  }
}
```

Pour figer une version, ajoutez-la au paquet, par exemple `autocad-mcp-pro[com,pdf,office]==1.8.0`.

**Option B (clone local) :**

```json
{
  "mcpServers": {
    "autocad": {
      "command": "uv",
      "args": ["run", "--no-sync", "--directory", "C:\\chemin\\vers\\Autocad-MCP2", "autocad-mcp"],
      "env": {
        "AUTOCAD_MCP_BACKEND": "auto",
        "ALLOWED_PATHS": "C:\\Users\\VOUS\\Documents\\AutoCAD"
      }
    }
  }
}
```

Redémarrez complètement Claude Desktop (quittez-le aussi depuis la barre des tâches). Les outils « autocad » apparaissent alors dans le menu des outils.

## 3. Claude Code

```bash
# Option A (PyPI) — Windows avec AutoCAD ; sans AutoCAD, retirez « com, »
claude mcp add autocad -e AUTOCAD_MCP_BACKEND=auto -e ALLOWED_PATHS=/chemin/dessins \
  -- uvx --from "autocad-mcp-pro[com,pdf,office]" autocad-mcp

# Option B (clone local)
claude mcp add autocad -e AUTOCAD_MCP_BACKEND=auto -e ALLOWED_PATHS=/chemin/dessins \
  -- uv run --no-sync --directory /chemin/vers/Autocad-MCP2 autocad-mcp
```

Vérifiez ensuite avec `claude mcp list`.

## 4. Cursor

Créez `~/.cursor/mcp.json` (ou `.cursor/mcp.json` dans un projet) avec le même bloc `mcpServers` que pour Claude Desktop.

## 4 bis. iPad (Claude Code dans le cloud)

L'iPad ne peut pas lancer de serveur MCP local, et AutoCAD n'y existe pas. On passe donc par Claude Code dans l'app Claude : la session tourne dans un conteneur cloud, où le serveur fonctionne avec le moteur DXF.

1. Dans votre copie du dépôt (un fork), ajoutez à la racine un fichier `.mcp.json` qui déclare le serveur `autocad` et limite les dessins au dossier `dessins/` :

   ```json
   {
     "mcpServers": {
       "autocad": {
         "command": "uv",
         "args": ["run", "--no-sync", "--directory", "${CLAUDE_PROJECT_DIR:-.}", "autocad-mcp"],
         "env": {
           "AUTOCAD_MCP_BACKEND": "ezdxf",
           "ALLOWED_PATHS": "${CLAUDE_PROJECT_DIR:-.}/dessins",
           "LOG_LEVEL": "WARNING"
         }
       }
     }
   }
   ```

   Créez aussi le dossier `dessins/` (avec un fichier vide `.gitkeep` pour que Git le garde).
2. Dans l'environnement cloud, il faut un script d'installation qui lance `uv sync --locked --extra pdf --extra office` dans le dossier du dépôt.
3. Ouvrez une session Claude Code sur votre dépôt depuis l'app, puis demandez par exemple : *« Dessine une bride Ø120 avec 4 trous M10 sur un cartouche A3 et envoie-moi le PDF. »* Claude renvoie le DXF, le PDF ou le PNG dans la conversation, et vous l'ouvrez sur l'iPad (AutoCAD Web, visionneuse DXF, Fichiers).

## 5. Variables utiles

| Variable | Valeurs | Conseil |
|---|---|---|
| `AUTOCAD_MCP_BACKEND` | `auto`, `com`, `ezdxf` | `auto` utilise AutoCAD s'il est ouvert, sinon ezdxf. |
| `ALLOWED_PATHS` | dossiers séparés par des virgules | **À renseigner.** Vide = tous les chemins autorisés. |
| `TOOL_PACKS` | `all` ou `core,mech,arch,pid,plant,settings` | Ne chargez que ce qui vous sert. Les 242 outils coûtent ~84 000 tokens. |
| `TOOL_PROFILE` | `full`, `lean` | `lean` : environ 65 outils (~23 000 tokens). |
| `DISCOVERY_MODE` | `off`, `search` | `search` : 2 outils seulement (~356 tokens). L'agent cherche l'outil voulu à la demande. |
| `DANGEROUS_COMMANDS_ENABLED` | `false`, `true` | Laissez `false`. |
| `ENABLE_3D` | `false`, `true` | Active les 5 outils 3D (AutoCAD / COM uniquement). |
| `LOG_LEVEL` | `INFO`, `WARNING`, `DEBUG`… | `WARNING` pour des journaux discrets (défaut : `INFO`). |

Pour un usage courant, `TOOL_PACKS` limité au métier (par exemple `core,mech` en mécanique ou `core,arch` en architecture) est un bon compromis.

## 6. Premier test

Demandez à Claude : *« Appelle system_about, puis crée un nouveau dessin avec un rectangle de 100 × 50 sur le calque GEOMETRY et enregistre-le dans mon dossier AutoCAD. »*

`system_about` indique le moteur actif (`com` ou `ezdxf`) et le nombre d'outils exposés.
