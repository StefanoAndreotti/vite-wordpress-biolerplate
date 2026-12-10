---
name: wp-vite-boilerplate
description: Avvio e sviluppo di un nuovo sito WordPress con tema custom partendo dal boilerplate StefanoAndreotti/vite-wordpress-boilerplate (ACF PRO + Vite + Bootstrap 5 + GSAP/Lenis/Swiper + Gravity Forms, bun). Usala per creare un nuovo progetto/sito WordPress, impostare un tema, creare blocchi del page builder ACF, campi ACF, CPT, SCSS/JS del tema, o quando l'utente nomina il boilerplate.
---

# Sito WordPress da boilerplate Vite + ACF

Punto di partenza **sempre**: il boilerplate `StefanoAndreotti/vite-wordpress-boilerplate`
(GitHub `https://github.com/StefanoAndreotti/vite-wordpress-boilerplate.git`, copia locale
`~/Personale/Progetti/vite-wordpress-boilerplate-main`). Prima di inventare qualcosa, guarda come è fatto lì
e nei progetti di riferimento qui sotto. Rispondi all'utente in italiano.

## Regole non negoziabili
1. **Mai cancellare file in autonomia** (rm, svuotare cartelle, `git clean`, `git reset --hard`, sovrascrivere file
   esistenti non letti). Se serve eliminare qualcosa: elenca i file e chiedi conferma.
2. Mai committare/pushare senza richiesta esplicita. `.env`, `auth.json`, `wp-config.php` sono gitignored: mai stamparli né committarli.
3. Segreti (licenze, API key) solo in `.env`/`auth.json`/`wp-config.php`, mai nel tema, nel DB o in ACF.
4. `bun` (non npm). `bun run build`, `bun run lint:js`, `bun run lint:css` devono passare a fine lavoro; `php -l` sui PHP toccati.
5. Ad ogni consegna dì all'utente **cosa fare nel pannello WordPress** (dove cliccare per le parti nuove).

## Progetti di riferimento (stesso stack, consultali prima di scrivere codice)
Tutti in `~/Personale/Progetti/`:
- `new-pellicanohotels.com` (tema `pellicanohotels`) — il più recente e maturo: stack JS senza jQuery, accessibilità
  WCAG 2.2 AA, sicurezza (mu-plugin), Bootstrap ridotto, brand con CSS variables, Polylang. Leggi il suo `CLAUDE.md`.
- `new-navigando.it` (tema `navigando`) — `CLAUDE.md` completo, **generatore ACF in Python** (`.claude/tools/`),
  seed dei blocchi, screenshot headless, agenti in `.claude/agents/` (acf-architect, block-builder, design-to-spec, theme-qa).
- `splendido.travel` (tema `splendido`) e `target.travel` (tema `target-travel`) — siti viaggi con CPT tour/destinazioni,
  tassonomie, listing AJAX (`config/ajax-*.php`), molti blocchi e componenti (`template/components/*-item.php`).
Cerca prima un blocco simile in questi temi (`template/blocks`, `assets/src/sass/blocks`, `.claude/tools/blocks`) e riusa
struttura e nomi di campo.

## 1. Nuovo progetto
1. Copia il boilerplate nella nuova cartella `~/Personale/Progetti/<dominio>` (clone da GitHub o copia della cartella
   locale **senza** `node_modules` e `.git`), poi `git init` se l'utente lo vuole.
2. Rinomina il tema `wp-content/themes/default-theme` → `<nome-tema>`; aggiorna `style.css` (Theme Name), il text domain
   `default-theme` in PHP e in `phpcs.xml`.
3. `.env` da `.env.example`: `LOCAL_DOMAIN=<dominio>.test`, `THEME_NAME=<nome-tema>`, `VITE_PORT` **diversa per ogni
   progetto** (in uso: 5173 boilerplate, 5180 splendido, 5181 target… controlla gli `.env` esistenti con `grep VITE_PORT ~/Personale/Progetti/*/.env`).
4. `auth.json` da `auth.json.example` (licenze ACF PRO / Gravity Forms: le inserisce l'utente).
5. `composer install` (scarica WP core e plugin; attenzione: `post-update-cmd` rimuove `vendor/` e `composer.lock`), `bun install`.
6. `wp-config.php` locale (Valet, dominio `.test`): `define('VITE_DEV', true); define('VITE_PORT', <porta>);`,
   `define('LOCAL_DOMAIN', '<dominio>.test');` se HTTPS Valet, `WP_ENVIRONMENT_TYPE=local`. DB e credenziali: chiedi all'utente.
7. Crea un `CLAUDE.md` di progetto sul modello di `new-navigando.it/CLAUDE.md` (stack, comandi, URL locale, design,
   font, token, helper, regole). Tienilo aggiornato con lo stato dei lavori.
8. Se il progetto ha molti blocchi, copia da `new-navigando.it/.claude/tools/` il generatore ACF (`acf.py`, `common.py`,
   `build_acf.py`, `blocks/`, `seed.php`, `shot.sh`) e adatta `OUT` al nuovo tema. Chiedi prima se copiare anche gli agenti.

## 2. Struttura del tema (dal boilerplate)
```
config/      theme-config.php (menu, ACF options page "Campi globali", CSP, render_options…), postType-config.php,
             taxonomy-config.php, thumbnail-config.php, disableComment.php, class-wp-bootstrap-navwalker.php
template/    tmpl-functions.php (Vite, render_builder, render_theme_block/component, get_svg, get_acf_link,
             get_image_size, theme_get_breadcrumb_items), blocks/<nome>.php, components/<nome>.php
pages/       page-home.php, page-template-block.php (Template Name) → chiamano render_builder()
acf-json/    Local JSON versionato: builder flexible `blocks` = group_652fdc070896c, "Block - Options" = group_68a5e9a2bd6b3
assets/src/  js/main.js (+ lib/*.js auto-importati), sass/style.scss (+ blocks/ components/ pages/ lib/), fonts/
images/      svg/ (get_svg('nome')), favicon
```
`header.php` apre `<main id="main">`, `footer.php` lo chiude. Font self-hosted in `assets/src/fonts` (no Google Fonts: CSP).

## 3. Page builder: ogni blocco = 4 pezzi insieme
1. `template/blocks/<nome>.php` (+ eventuali `template/components/*.php`)
2. `assets/src/sass/blocks/_<nome>.scss` + `@use "blocks/<nome>";` in `style.scss` (sezione Blocks)
3. Campi ACF: field group "Block - <Nome>" con un `group` `block-<nome>` + clone `options` → `group_68a5e9a2bd6b3`
   (display seamless) e layout `block-<nome>` nel flexible `blocks` di `group_652fdc070896c.json`.
   Se c'è il generatore: `.claude/tools/blocks/<nome>.py` (`NAME`, `TITLE`, `fields()`) + aggiunta in `BUILDERS`, poi
   `python3 .claude/tools/build_acf.py`. **Non modificare a mano i JSON generati.** Chiavi deterministiche/uniche.
4. JS solo se serve: `assets/src/js/lib/<nome>.js`, auto-importato da `import.meta.glob`, si inizializza su
   `DOMContentLoaded` solo se il suo markup è in pagina. Non toccare `main.js`.

`render_builder()` passa al template `$fields` (gruppo del blocco) e `$options` (Block - Options).

Template di un blocco:
```php
<?php
// Breve descrizione del blocco (commenti in italiano, solo il perché).
$title = $fields['title'] ?? '';
$text  = $fields['text'] ?? '';
$image = is_array( $fields['image'] ?? null ) ? $fields['image'] : array();

if ( '' === $title && '' === $text && empty( $image['url'] ) ) {
    return; // early return se vuoto
}
?>
<section class="nome-blocco<?= render_options( $options ) ?>"<?= render_bg_color( $options ) ?>>
    <div class="nome-blocco__inner">
        <h2 class="nome-blocco__title" data-reveal><?= esc_html( $title ) ?></h2>
        <div class="nome-blocco__text rte"><?= wp_kses_post( $text ) ?></div>
    </div>
</section>
```
Back-office curato (come navigando): tab (Contenuto / Immagine / Bottoni / Aspetto), `wrapper.width` 50 per coppie,
`instructions` in italiano, toggle + conditional logic per le opzioni, select per il tag SEO del titolo, immagini/link
`return_format: array`, textarea titolo `new_lines: br`, wysiwyg senza media upload.

## 4. Stile codice
- **PHP**: WordPress Coding Standards (`phpcs.xml`), `array()`, spazi nelle parentesi, tipi nelle firme, early return.
  Escape sempre in output (`esc_html`, `esc_url`, `esc_attr`, `wp_kses_post` per wysiwyg, `wp_kses($v, ['br'=>[]])` per
  textarea con `<br>`). Link ACF con `get_acf_link()`. **Mai `?>` dentro un commento `//`** (chiude PHP e stampa codice).
  Prefisso di progetto per le funzioni nuove (`theme_`, o sigla del sito come `ph_`).
- **SCSS**: BEM (`.blocco__elemento`, `.is-stato`). In ogni partial: `@use "bootstrap" as *; @use "../variables" as *; @use "../functions" as *;`.
  Token in `_variables.scss` (`$clr-*`, `$font-heading`, `$font-text`, `$container-max`, `$site-padding-x`, `$radius-*`, `$z-*`).
  **Niente nomi che collidono con Bootstrap** (né variabili come `$container-padding-x`/`$transition-base`, né classi
  come `.card`, `.modal`, `.popover`, `.btn-check`): prefissa i componenti. Spazi fluidi `fluid-space()`, font fluidi con
  il mixin `fluid-typography` del boilerplate o `fluid-font(max, min)` + `$type-scale` (da copiare da navigando), breakpoint Bootstrap (`media-breakpoint-up/down`) o mixin `media()`.
  Padding base del blocco con `:where(.blocco)` così le classi `.padd-*` delle opzioni lo sovrascrivono.
  Non usare il mixin `delete-outline` su elementi interattivi (serve focus visibile).
- **JS**: ES modules, niente jQuery/Slick/AOS/Masonry nei progetti nuovi (rimossi in pellicano: valuta di toglierli da
  `package.json` all'avvio, chiedendo). Stack: **Lenis** (`lib/smooth-scroll.js`, `getLenis()`), **GSAP + ScrollTrigger**
  (`lib/animations.js` con attributi `data-reveal`, `data-reveal-stagger`, `data-parallax`), **Swiper** (`lib/slider.js`,
  markup `.slider[data-slider='{…}'] > .swiper > .swiper-wrapper > .swiper-slide`, frecce/puntini creati dal JS),
  Bootstrap 5 (solo i moduli usati). Copia `animations.js`/`slider.js` da navigando o pellicano invece di riscriverli.
  Tutto rispetta `prefers-reduced-motion`.

## 5. Accessibilità, sicurezza, prestazioni
- Un solo H1 per pagina; tag del titolo scelto da ACF; `alt` sulle immagini; label sui form; bersagli ≥ 24 px (44 px per
  i pulsanti principali); contrasto testo ≥ 4,5:1; focus visibile; menu/modali con `aria-expanded`, ESC, focus trap.
- CSP in `config/theme-config.php` (filtro `theme_csp_directives` per domini nuovi; disattivata con `VITE_DEV`).
- Tracciamenti/integrazioni esterne da options page ACF e solo in produzione (`wp_get_environment_type()`).
- Immagini con `get_image_size( $image, 'large' )` e `loading="lazy"` (non sulla hero).

## 6. Design: skill esterne (installate in `~/.claude/skills/`)
Usale per **decidere e controllare l'aspetto**, mai per cambiare stack o struttura del tema.
- **Impeccable** (`/impeccable`): direzione visiva e rifinitura. `init` → PRODUCT.md, `document` → DESIGN.md
  (tienili in `docs/design/`), poi `shape`, `typeset`, `layout`, `colorize`, `animate`, `polish`, `audit`, `critique` sui blocchi.
- **Taste Skill** (`/design-taste-frontend`): gusto "premium" per siti da zero senza design Figma. Prendi palette, coppie di
  font, ritmo delle sezioni, regole di copy e il checklist finale; **non** copiare il suo kit (`assets/`, `starter.html`,
  `system.css`) nel tema e non usare i suoi "deal" casuali al posto delle scelte concordate con l'utente.
- **Hallmark** (`/hallmark audit <url|file>`): controllo finale della pagina renderizzata (sito su `*.test`), lista di
  problemi senza modifiche. `/hallmark redesign` solo se l'utente lo chiede.
- **Jury** (`/jury <url>`): voto stile giuria Awwwards (Design, Usabilità, Creatività, Contenuti + aree tecniche) con
  lista di correzioni, da un critico "cieco" che vede solo screenshot e misure. Non modifica il progetto (scrive in
  `.jury/`, Playwright in `~/.cache/jury`). Va lanciato sul sito **compilato**: `bun run build` e `VITE_DEV` a `false`
  in `wp-config.php` (chiedi prima di cambiarlo e rimettilo a `true` dopo). Utile soprattutto sui siti senza Figma.
  `/awwwards` non è installato: se Jury lo propone per un redesign, ignora il suggerimento.

Precedenze, in ordine: richieste dell'utente e design Figma/`docs/design/` del cliente > questa skill (stack, struttura,
blocchi in 4 parti, accessibilità) > le skill di design. Quindi:
- Il codice resta nel nostro stack: PHP + SCSS (BEM, token in `_variables.scss` e/o CSS custom properties in `:root`),
  Bootstrap 5, Lenis/GSAP/Swiper. **Mai** Tailwind, React, HTML statico o file CSS/JS fuori da `assets/src`.
- I token proposti (colori, font, scala tipografica, raggi, spazi) si traducono in `_variables.scss`/`_fonts.scss`;
  font sempre self-hosted in `assets/src/fonts` (niente Google Fonts per la CSP).
- Le regole delle skill sulle animazioni (es. "niente fade-in allo scroll") sono consigli: se l'utente vuole `data-reveal`
  o il parallax, si fanno, con `prefers-reduced-motion`.
- Foto segnaposto prese da Wikimedia/picsum: solo come stand-in dichiarati, elencati all'utente, da sostituire.
- **Prima di eseguire i loro script chiedi all'utente**: il launcher di Impeccable scarica un binario da GitHub al primo
  uso; Taste e Hallmark lanciano Chrome headless e scaricano foto; `imagegen` di Hallmark usa l'API a pagamento di
  Together AI (mai senza ok esplicito). Non attivare i loro hook (`/impeccable hooks on`, `install-hook.mjs`) senza richiesta.
- Le cartelle di lavoro che creano (`.impeccable/`, `.taste-skill/`, `.hallmark/`, `.jury/`) vanno in `.gitignore` del progetto.

## 7. Verifica prima di consegnare
1. `bun run lint:js && bun run lint:css && bun run build`, `php -l` sui file PHP modificati (phpcs se disponibile).
2. Coerenza: ogni layout ACF ha il suo `template/blocks/<nome>.php` e lo SCSS con `@use`; JSON ACF validi, chiavi uniche.
3. Verifica visiva: con `VITE_DEV=true` serve `bun run dev` attivo (`bun run dev > /tmp/vite-dev.log 2>&1 &`);
   screenshot headless con Chrome (vedi `new-navigando.it/.claude/tools/shot.sh`) a 1440 e a larghezza mobile, confrontati
   con il design in `docs/design/` se presente.
4. Riassunto finale: file creati/modificati, campi ACF esposti, **cosa fare in WP admin** (es. ACF → Sync, assegnare
   template di pagina, menu in Aspetto → Menu), cosa resta da fare.
