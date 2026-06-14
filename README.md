# Ricard Awwwards — Immersive Restyling

Un concept di restyling immersivo per [ricard.com](https://www.ricard.com/), ispirato ai siti premiati Awwwards.

## Stack

- **GSAP 3.12** + ScrollTrigger — animazioni scroll-driven e entrance
- **Video scrub** — la bottiglia Ricard animata frame-by-frame via scroll
- **Custom cursor** — dot con mix-blend-mode difference + ring con easing
- **Google Fonts** — Bebas Neue (display) + DM Serif Display (editorial) + Inter (body)

## Struttura

```
ricard-awwwards/
├── index.html          # Entry point — tutto self-contained
├── ricard_bottle.mp4   # Video bottiglia (scroll scrub, 10s / 240 frame / 24fps)
└── README.md
```

## Come usarlo

1. Clona la repo
2. Metti `index.html` e `ricard_bottle.mp4` nella **stessa cartella**
3. Apri con un server locale (es. `npx serve .` oppure Live Server in VS Code)
4. Scrolla — il video è controllato interamente dallo scroll

> ⚠️ Il video non funziona aprendo `index.html` direttamente da file system (limitazione browser su `file://`). Serve un server locale.

## Sezioni

| Sezione | Tecnica |
|---|---|
| Hero | GSAP entrance, parallax scrub |
| Intro | ScrollTrigger fade-in staggered |
| Video Scrub | `video.currentTime` mappato su `ScrollTrigger.progress` |
| Ingredienti | Grid hover invertita navy/cream |
| Manifesto | Fade-in tipografico |
| Footer CTA | Display massiccio Bebas Neue |

## Brand tokens

```css
--yellow:     #FFC700;
--navy:       #00226D;
--navy-dark:  #001540;
--cream:      #F5EDDA;
```

## Note

Progetto concept — non affiliato a Pernod Ricard S.A.  
L'abuso di alcool è pericoloso per la salute. Consumare con moderazione.
