# Thoughts — Hugo Blog

Static Site Generator: **Hugo**. Deploy: **GitHub Actions → SCP → netcup Webhosting**.
Ziel: schreiben → committen → in unter einer Minute live.

## Projektstruktur

```
.
├── .github/workflows/deploy.yml   # Build + SCP-Deploy
├── archetypes/default.md          # Vorlage für neue Posts
├── content/posts/                 # Blog-Beiträge (Markdown)
├── static/                        # statische Dateien (Bilder, favicon ...)
├── themes/PaperMod/               # Theme (git submodule)
├── hugo.toml                      # Hugo-Konfiguration
└── .gitignore
```

## Einmalige Einrichtung

### 1. Git-Repo + Theme

```bash
cd F:\git\thoughts
git init
git submodule add --depth=1 https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
git add .
git commit -m "init blog"
```

> Hinweis: Das Theme MUSS als Submodule eingebunden sein, damit die Pipeline
> es per `submodules: recursive` mitcheckout. Ein einfaches `git clone` ins
> `themes/`-Verzeichnis reicht nicht.

### 2. GitHub Repo anlegen und pushen

```bash
git branch -M main
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```

### 3. Secrets & Variables in GitHub setzen

`Settings → Secrets and variables → Actions`

**Secrets:**

| Name              | Wert (Beispiel)                                   |
|-------------------|---------------------------------------------------|
| `NETCUP_HOST`     | `wpXXXXXXX.server-he.de` oder deine Domain        |
| `NETCUP_USER`     | SSH-Benutzer aus dem netcup CCP                    |
| `NETCUP_PASSWORD` | SSH-Passwort (oder SSH-Key, siehe unten)          |
| `NETCUP_PORT`     | `22`                                              |
| `NETCUP_TARGET`   | `/httpdocs` (Zielverzeichnis auf dem Webhosting)  |

**Variables:**

| Name       | Wert                          |
|------------|-------------------------------|
| `BASE_URL` | `https://thoughts.digitalfactory.at/` |

> **SSH-Key statt Passwort (empfohlen):** Statt `password:` im Workflow
> `key: ${{ secrets.NETCUP_SSH_KEY }}` verwenden und den privaten Key als
> Secret hinterlegen; den öffentlichen Key im netcup CCP unter SSH hinterlegen.

> **Zielverzeichnis:** Bei netcup Webhosting liegt das Web-Root je nach Paket
> unter `/httpdocs`. Prüfe es per SSH (`ls`) und passe `NETCUP_TARGET` an.

## Täglicher Workflow

```bash
hugo new posts/mein-neuer-post.md   # neuen Post anlegen
# ... schreiben ...
git add .
git commit -m "neuer post"
git push                            # → Pipeline baut + deployed automatisch
```

## Lokal testen

```bash
hugo server -D     # http://localhost:1313 , -D zeigt auch Drafts
```
