# ARA 2980 — Host · Reading at Home: Detailed Usage Guide

## English
ARA 2980 is the Host for Reading at Home: a local-first, trilingual (EN/PT/ES) page that helps you welcome people into a calm reading session at home. Open `index.html` directly or via GitHub Pages; no account, build step, or network is required after loading.

### Getting started
1. Choose EN, PT, or ES in the language switcher; the choice is remembered in this browser only.
2. Use the quiz to describe the evening: number of guests, available time, mood, and whether people want to read aloud, silently together, or discuss one shared text.
3. Follow the Host checklist: arrange seats in a loose circle, set warm low-glare lighting, place water and a simple drink within reach, silence notifications, and put a small stack of varied books where guests can browse without pressure.

### Hosting flow
- **Before guests arrive:** pick a short opening excerpt (5–10 minutes), prepare bookmarks, and note allergies or seating needs.
- **Opening:** greet everyone, explain the format and end time, and invite—never require—sharing.
- **During:** alternate reading, quiet pages, and conversation; watch energy, refill drinks, and offer breaks every 40–50 minutes.
- **Closing:** ask each guest for one line or image they will keep, record next date preferences locally, and thank people for coming.

### Privacy and data
Preferences stay in `localStorage` under the `ara2980:` namespace. Export or clear them from the page controls; nothing is sent to a server. Reset before lending the device.

### Troubleshooting
If text looks untranslated, switch language once more; if saved choices seem stale, clear site data for this page and reload. Run `node tests/run.mjs` to verify files and language parity.

## Português
O ARA 2980 é o Anfitrião de Leitura em Casa: uma página local-first e trilíngue (EN/PT/ES) para receber pessoas em uma sessão de leitura tranquila em casa. Abra `index.html` diretamente ou pelo GitHub Pages, sem conta ou etapa de build.

1. Escolha EN, PT ou ES; a preferência fica apenas neste navegador.
2. Responda ao quiz sobre convidados, tempo, clima e formato: leitura em voz alta, leitura silenciosa compartilhada ou conversa sobre um texto comum.
3. Siga a lista do anfitrião: assentos em círculo aberto, luz quente sem ofuscar, água e uma bebida simples por perto, notificações silenciadas e uma pilha variada de livros para folhear sem pressão.

Antes da chegada, escolha um trecho curto de abertura e prepare marcadores. Ao abrir, explique formato e horário de término e convide—sem obrigar—ao compartilhamento. Durante a sessão, alterne leitura, páginas silenciosas e conversa, com pausas a cada 40–50 minutos. Ao fechar, peça uma frase ou imagem que cada pessoa levará consigo. Os dados ficam em `localStorage` no namespace `ara2980:`; exporte ou apague pelos controles da página.

## Español
ARA 2980 es el Anfitrión de Lectura en Casa: una página local-first y trilingüe (EN/PT/ES) para recibir a personas en una sesión de lectura tranquila en casa. Abre `index.html` directamente o mediante GitHub Pages, sin cuenta ni paso de compilación.

1. Elige EN, PT o ES; la preferencia se guarda solo en este navegador.
2. Responde el cuestionario sobre invitados, tiempo, ambiente y formato: lectura en voz alta, lectura silenciosa compartida o conversación sobre un texto común.
3. Sigue la lista del anfitrión: asientos en círculo abierto, luz cálida sin deslumbrar, agua y una bebida sencilla cerca, notificaciones en silencio y una pila variada de libros para hojear sin presión.

Antes de que lleguen, elige un fragmento breve de apertura y prepara marcapáginas. Al abrir, explica el formato y la hora de cierre e invita—sin obligar—a compartir. Durante la sesión, alterna lectura, páginas silenciosas y conversación, con pausas cada 40–50 minutos. Al cerrar, pide una frase o imagen que cada persona se llevará. Los datos quedan en `localStorage` bajo el namespace `ara2980:`; expórtalos o bórralos desde los controles de la página.
