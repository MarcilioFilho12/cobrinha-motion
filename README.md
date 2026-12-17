# 🐍 Cobrinha Motion

Jogo da cobrinha com movimento contínuo e foco em performance — nas cores da **Lemar** (azul-marinho + dourado).

**▶ Jogar:** https://marciliofilho12.github.io/cobrinha-motion/

## Por que é performático

- **Motion suave de verdade:** a lógica roda em timestep fixo na grade, mas a renderização interpola entre os passos — a cobrinha desliza continuamente, sem pular de quadrado em quadrado.
- **60 FPS:** `requestAnimationFrame`, DPR limitado a 2 e contador de FPS na tela.
- **Zero alocação no loop quente:** pool de partículas pré-alocado e reutilizado.
- **Grade pré-renderizada** num canvas offscreen e apenas "blitada" a cada frame.
- **Um arquivo só** (`index.html`), sem dependências, sem build.

## Como jogar

| Ação | PC | Celular |
|---|---|---|
| Mover | Setas ou `WASD` | Deslizar o dedo |
| Pausar | `Espaço` | — |
| Começar | `Enter` ou botão | Botão |

- Esfera comum: **10 pontos** · esfera dourada rara: **30 pontos**
- A velocidade aumenta a cada comida
- Recorde salvo no navegador (`localStorage`)

## Stack

HTML5 Canvas · JavaScript puro · CSS

---

Feito por [Marcílio Alano Filho](https://github.com/MarcilioFilho12) — desenvolvedor front-end · UI/UX, cofundador da Lemar.
*Visão de águia. Execução de máquina.* 🦅
