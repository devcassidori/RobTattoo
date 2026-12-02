<div align="center">

<img src="assets/logo.png" alt="Rob Tattoo — Tattoo Studio" width="320">

# Rob Tattoo — Tattoo Studio

**Landing page do Rob, tatuador e professor especialista em Fine line, Aquarela e Fauna & Flora Brasileira — São Paulo, SP.**

Preto e dourado, fundo de pelagem de pantera negra, máquina de tatuagem em 3D e galeria em carrossel — 100% responsiva.

[Instagram @robson.oficial520](https://www.instagram.com/robson.oficial520/) · [WhatsApp](https://wa.me/5511975606334)

</div>

---

![Página inicial — desktop](docs/prints/desktop-hero.jpg)

## ✦ Destaques

| | |
|---|---|
| **Fundo de pantera negra** | Pelagem gerada proceduralmente no navegador (milhares de fios com rosetas sutis, como numa pantera negra real), com reflexo dourado em movimento, partículas douradas e brilho que segue o cursor. Nenhuma imagem pesada de fundo. |
| **Máquina de tatuagem 3D** | Máquina rotativa modelada em Three.js (corpo do motor, braço curvo com fendas, regulagem, grip emborrachado, ponteira transparente) com “ROB TATTOO” gravado em dourado. Gira sozinha, pode ser arrastada e “vibra” ao passar o mouse. |
| **Galeria em carrossel** | Loop infinito que roda automaticamente e **pausa no hover**, com setas, arraste/swipe, filtros por estilo e lightbox com navegação por teclado e gesto. |
| **Agendamento direto** | Todos os CTAs abrem o WhatsApp com uma mensagem pronta de orçamento, incluindo o botão flutuante. |
| **Responsivo de verdade** | Testado em celular (retrato e paisagem), tablet, notebook e desktop, sem rolagem lateral e com fontes e 3D que nunca são cortados. |
| **Leve e acessível** | Animações só rodam quando visíveis, `prefers-reduced-motion` respeitado, foco por teclado, textos alternativos e um único arquivo HTML sem build. |

## ✦ Prints

### Desktop

| Sobre | Estilos |
|---|---|
| ![Sobre](docs/prints/desktop-sobre.jpg) | ![Estilos](docs/prints/desktop-estilos.jpg) |

| Máquina 3D | Trabalhos (carrossel) |
|---|---|
| ![Máquina 3D](docs/prints/desktop-maquina.jpg) | ![Trabalhos](docs/prints/desktop-trabalhos.jpg) |

| Como funciona | Contato |
|---|---|
| ![Como funciona](docs/prints/desktop-processo.jpg) | ![Contato](docs/prints/desktop-contato.jpg) |

### Mobile

| Início | Sobre | Máquina 3D |
|---|---|---|
| <img src="docs/prints/mobile-hero.jpg" alt="Início no celular" width="240"> | <img src="docs/prints/mobile-sobre.jpg" alt="Sobre no celular" width="240"> | <img src="docs/prints/mobile-maquina.jpg" alt="Máquina 3D no celular" width="240"> |

| Trabalhos | Menu |
|---|---|
| <img src="docs/prints/mobile-trabalhos.jpg" alt="Galeria no celular" width="240"> | <img src="docs/prints/mobile-menu.jpg" alt="Menu no celular" width="240"> |

## ✦ Seções

1. **Início** — logo, chamada “Arte na pele, para sempre” e botão de agendamento.
2. **Sobre** — o artista, especialidades e localização.
3. **Estilos** — Fine line, Aquarela, Fauna & Flora e Aulas & Workshop.
4. **A arte em cada detalhe** — máquina de tatuagem 3D interativa.
5. **Trabalhos** — carrossel automático com filtros e lightbox.
6. **Como funciona** — Orçamento → Reserva → Sessão.
7. **Contato** — WhatsApp, Instagram, Threads e região de atendimento.

## ✦ Tecnologias

- HTML, CSS e JavaScript puros (sem framework e sem build)
- [Three.js](https://threejs.org/) 0.170 via CDN, para a máquina 3D
- Canvas 2D para a pelagem procedural e as partículas douradas
- Google Fonts: Cinzel, Great Vibes e Montserrat

## ✦ Estrutura

```
.
├── index.html            # página completa (estilos e scripts embutidos)
├── assets/
│   ├── logo.png          # logo com fundo transparente
│   ├── rob.webp          # foto do artista
│   └── trabalhos/        # fotos das tatuagens (t01…t17)
└── docs/prints/          # prints usados neste README
```

## ✦ Rodando localmente

A página é estática; basta servir a pasta (o 3D precisa de um servidor, não abre direto via `file://` em todos os navegadores):

```bash
# Python
python -m http.server 5173

# ou Node
npx serve .
```

Depois acesse http://localhost:5173.

## ✦ Personalização rápida

| O que mudar | Onde |
|---|---|
| Número / mensagem do WhatsApp | busque por `wa.me/5511975606334` no `index.html` |
| Perfil do Instagram | busque por `robson.oficial520` |
| Fotos da galeria | adicione em `assets/trabalhos/` e inclua no array `works` do script |
| Cores | variáveis `--gold`, `--gold-l`, `--gold-d` e `--bg` no `:root` |

## ✦ Publicação

Por ser 100% estático, funciona direto no **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root), Netlify ou Vercel.

---

<div align="center">

Desenvolvido por <a href="https://cassidori.dev" target="_blank">cassidori.dev</a>

</div>
