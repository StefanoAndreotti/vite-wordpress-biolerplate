# WordPress ACF Boilerplate

Boilerplate per lo sviluppo di temi WordPress custom con ACF PRO, Vite e Bootstrap 5.

**Requisiti:** PHP 8.2+, Node 18+, [Bun](https://bun.sh), Composer

---

## Installazione

### 1. Clona la repository

```bash
git clone <url-repository>
cd <nome-progetto>
```

### 2. Configura le variabili d'ambiente

```bash
cp .env.example .env
```

Modifica `.env` con i tuoi valori:

| Variabile | Descrizione |
|---|---|
| `LOCAL_DOMAIN` | Dominio locale WordPress (es. `miosito.test`): abilita l'HTTPS del dev server se esiste un certificato Valet |
| `THEME_NAME` | Nome della cartella del tema (default: `default-theme`) |
| `VITE_PORT` | Porta del dev server Vite (default `5173`). Usane una diversa per ogni progetto se ne tieni più di uno acceso: il server **non** cambia porta da solo (`strictPort`) |
| `ACF_PRO_KEY` | Licenza ACF PRO |
| `GRAVITYFORMS_KEY` | Licenza Gravity Forms |

### 3. Configura ACF PRO e Gravity Forms

Copia `auth.json.example` in `auth.json` nella root (è escluso dal repository) e compila le licenze:

```json
{
  "http-basic": {
    "connect.advancedcustomfields.com": {
      "username": "LA_TUA_LICENZA_ACF_PRO",
      "password": "https://tuosito.com"
    },
    "composer.gravity.io": {
      "username": "LA_TUA_LICENZA_GRAVITY_FORMS",
      "password": "https://tuosito.com"
    }
  }
}
```

> La `username` è la chiave di licenza (ACF PRO o Gravity Forms), la `password` è l'URL del sito registrato.

### 4. Installa le dipendenze PHP

```bash
composer install
```

### 5. Installa le dipendenze Node

```bash
bun install
```

### 6. Configura WordPress per lo sviluppo locale

Aggiungi queste righe in `wp-config.php` per attivare il dev server di Vite:

```php
define( 'VITE_DEV', true );
define( 'VITE_PORT', 5173 );              // la stessa di VITE_PORT in .env
define( 'LOCAL_DOMAIN', 'miosito.test' ); // solo se usi l'HTTPS locale (vedi sotto)
```

> Ricordati di rimuoverla (o impostarla a `false`) prima del deploy in produzione.

---

## Sviluppo

Avvia il dev server di Vite con HMR (Hot Module Replacement):

```bash
bun run dev
```

Vite serve solo gli asset (JS/SCSS con HMR) su `http://localhost:<VITE_PORT>`: WordPress li carica da lì quando `VITE_DEV` è attivo, quindi **il dev server deve essere acceso** per vedere il sito. Apri il sito tramite il dominio locale (Valet/Local), non direttamente dalla porta di Vite.

> **HTTPS automatico (Laravel Valet):** se in `~/.config/valet/Certificates/` esiste un certificato per il tuo `LOCAL_DOMAIN` (es. `miosito.local.crt`/`.key`), il dev server si avvia in HTTPS su quel dominio invece che su `localhost`. Utile per testare cookie cross-site, consent mode GTM, form ecc. in un contesto realistico. Senza certificato, fa fallback su `http://localhost` come prima. Se usi HTTPS locale, definisci anche `LOCAL_DOMAIN` in `wp-config.php` (es. `define('LOCAL_DOMAIN', 'miosito.local');`) così PHP carica gli script Vite dallo stesso host/protocollo della pagina.

---

## Build per produzione

```bash
bun run build
```

Genera i file compilati e hashati in `wp-content/themes/<THEME_NAME>/assets/dist/`. Prima del deploy, assicurati che `VITE_DEV` non sia definito (o sia `false`) in `wp-config.php`.

---

## Linting

```bash
# JavaScript
bun run lint:js

# CSS / SCSS
bun run lint:css

# PHP (WordPress Coding Standards, regole in phpcs.xml)
phpcs
```

> `composer install` cancella `vendor/` (vedi `post-update-cmd`), quindi PHPCS non resta nel progetto. Installalo una volta in globale (stessa procedura della CI):
>
> ```bash
> composer global config allow-plugins.dealerdirect/phpcodesniffer-composer-installer true
> composer global require squizlabs/php_codesniffer:^3 wp-coding-standards/wpcs:^3.0 dealerdirect/phpcodesniffer-composer-installer:^1.0
> ```
>
> I lint JS/CSS cercano in `wp-content/themes/*`, quindi non vanno modificati se rinomini il tema. `phpcs.xml` scansiona `wp-content/themes` (escludendo i temi core) e ha già il text domain `default-theme`: cambialo insieme al nome del tema.

---

## Struttura del tema

```
wp-content/themes/default-theme/
├── assets/
│   ├── src/
│   │   ├── js/          # JavaScript (entry: main.js; ogni file in lib/ è auto-importato)
│   │   └── sass/        # SCSS (entry: style.scss)
│   └── dist/            # File compilati (generati, non versionati)
├── config/
│   ├── theme-config.php      # Menu, ACF options, CSP, hooks
│   ├── postType-config.php   # Custom post types
│   ├── taxonomy-config.php   # Custom taxonomies
│   ├── thumbnail-config.php  # Dimensioni immagini
│   └── disableComment.php    # Disabilita i commenti
├── template/
│   ├── tmpl-functions.php    # Helper Vite, render, SVG, Maps, breadcrumb, ACF link
│   ├── blocks/               # Blocchi ACF
│   └── components/           # Componenti riutilizzabili
├── pages/                    # Template di pagina WordPress
├── acf-json/                 # Configurazioni ACF (versionati)
├── functions.php
├── header.php / footer.php   # aprono/chiudono <main id="main">
├── index.php, page.php, single.php, archive.php, search.php, 404.php
└── style.css
```

---

## JavaScript: auto-import, GSAP e Lenis

`main.js` importa gli stili, Bootstrap e **tutti i file di `assets/src/js/lib/*.js`** (`import.meta.glob`): per aggiungere un modulo basta creare il file in `lib/`, che si auto-inizializza (se serve il DOM, attendi `DOMContentLoaded` come fa `lib/smooth-scroll.js`). Non serve più toccare `main.js`.

GSAP e Lenis sono inclusi di default: `lib/smooth-scroll.js` pilota Lenis dal ticker di GSAP (sincronizzato con ScrollTrigger), abilita gli anchor link e si disattiva con `prefers-reduced-motion`. Da altri moduli: `import { getLenis } from './smooth-scroll';` (es. `getLenis()?.stop()` all'apertura di un modal).

Il plugin `@vitejs/plugin-legacy` è stato rimosso: WordPress carica solo il bundle moderno, quindi i chunk `-legacy` non venivano mai serviti.

---

## Sistema "Block Options" (page builder)

Ogni blocco del builder (`acf-json/group_652fdc070896c.json`, campo `blocks`) può includere il campo clone **"options"**, che clona il field group `Block - Options` (`acf-json/group_68a5e9a2bd6b3.json`): padding/margin top-bottom (range, in px) e classi/ID CSS custom. Per aggiungerlo a un nuovo blocco, nel field group del blocco aggiungi un campo `clone` → `group_68a5e9a2bd6b3`, `display: seamless`, nome `options` (vedi `group_652fdc4ad8efa.json` come esempio).

Nei template di pagina basta chiamare `render_builder()` (vedi `pages/page-template-block.php`): cicla il flexible content `blocks` e per ogni layout `block-<nome>` include `template/blocks/<nome>.php` con `$fields` e `$options` (a partire da `block-options`); se il campo è vuoto non fa nulla. Helper disponibili in `config/theme-config.php`:

```php
<section class="my-block<?= render_options( $options ) ?>"<?= render_bg_color( $options ) ?>>
```

- `render_options($options)` — classi custom + `padd-top/bott-N` + `marg-top/bott-N`
- `render_container($options)` — `container`/`container-fluid` (richiede il campo booleano `container_type`, non presente nel field group base: aggiungilo se serve)
- `render_bg_color($options)` — attributo `style="background-color:...` (richiede il campo `container_color`, stesso discorso)

Le classi `.padd-*`/`.marg-*` sono generate in `assets/src/sass/_spacing.scss` (step 5px, 0–300, più le negative `.marg-top--N` ecc. per i margini) via `fluid-space()` (clamp responsive, in `_functions.scss`).

`fluid-space()` calcola `clamp(min, vw, max)` dove `min` è una quota (default 50%) del valore desktop e `max` è il valore stesso, raggiunto a una larghezza di riferimento (default 1440px). Questi due parametri sono sovrascrivibili per progetto senza toccare `_functions.scss`, tramite la configurazione del modulo Sass in `style.scss`:

```scss
@use "variables" with (
  $fluid-space-min-ratio: 0.35, // mobile più compresso rispetto al desktop
  $fluid-space-viewport: 1600   // il valore "desktop" si raggiunge solo da 1600px in su
);
```

Per un override puntuale (una singola chiamata, non tutto il sistema di spacing), `fluid-space()` accetta gli stessi due parametri: `fluid-space(40px, 0.25, 1920)`.

---

## Content Security Policy

Il boilerplate include un CSP configurabile via filtro WordPress. Di default consente solo risorse `self` (font self-hosted in `assets/src/fonts`, niente Google Fonts), GTM/Analytics, Google Maps, reCAPTCHA e gli iframe YouTube/Vimeo; è disattivato quando `VITE_DEV` è attivo. Per personalizzarlo, aggiungi in `functions.php` o in un plugin:

```php
add_filter( 'theme_csp_directives', function( array $directives ): array {
    $directives['script-src'] .= ' https://mio-dominio-esterno.com';
    return $directives;
} );
```

---

## Claude Code

Il repository include la skill `.claude/skills/wp-vite-boilerplate/SKILL.md` con le convenzioni del boilerplate
(struttura del tema, blocchi del page builder, ACF, SCSS/JS, verifiche). In Claude Code si richiama con
`/wp-vite-boilerplate <richiesta>`, ad esempio `/wp-vite-boilerplate crea il blocco "testo-immagine"`.

La skill si appoggia a tre skill di design esterne, da installare una volta per computer in `~/.claude/skills/`
(non sono incluse nel repository):

| Skill | Repository | Cartella da copiare in `~/.claude/skills/` |
|---|---|---|
| Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0) | `.claude/skills/impeccable` → `impeccable` |
| Taste Skill | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT) | `skills/taste-skill` → `design-taste-frontend` |
| Hallmark | [nutlope/hallmark](https://github.com/nutlope/hallmark) (MIT) | `skills/hallmark` → `hallmark` |
| Jury | [juliobsz/skills](https://github.com/juliobsz/skills) (MIT) | `jury` → `jury` |

```bash
cd "$(mktemp -d)"
git clone --depth 1 https://github.com/pbakaus/impeccable.git
git clone --depth 1 https://github.com/Leonxlnx/taste-skill.git
git clone --depth 1 https://github.com/nutlope/hallmark.git
cp -R impeccable/.claude/skills/impeccable ~/.claude/skills/impeccable
cp -R taste-skill/skills/taste-skill ~/.claude/skills/design-taste-frontend
cp -R hallmark/skills/hallmark ~/.claude/skills/hallmark
git clone --depth 1 https://github.com/juliobsz/skills.git juliobsz-skills
cp -R juliobsz-skills/jury ~/.claude/skills/jury
```

Le cartelle di lavoro che creano nei progetti sono già escluse in `.gitignore`.

---

## CI/CD

La repository include una pipeline GitHub Actions (`.github/workflows/ci.yml`) che esegue automaticamente:

- **PHP lint** — PHPCS con WordPress Coding Standards (installato in globale: non servono le licenze ACF/Gravity)
- **JS/CSS lint** — ESLint + Stylelint (`bun install --frozen-lockfile`: committa `bun.lockb` aggiornato)
- **Build** — `vite build` con verifica del manifest

Si attiva su push e pull request verso `main` e `develop`.

---

## Plugin inclusi via Composer

| Plugin | Scopo |
|---|---|
| ACF PRO | Custom fields e page builder |
| Yoast SEO | SEO |
| Wordfence | Sicurezza |
| Gravity Forms | Form di contatto |
| Redirection | Gestione redirect 301 |
| SVG Support | Caricamento SVG in media library |
| Google Tag Manager | GTM integration |
| Classic Editor | Editor classico WordPress |
| Duplicate Page | Duplicazione pagine |
| Login reCAPTCHA | Protezione login WordPress |
