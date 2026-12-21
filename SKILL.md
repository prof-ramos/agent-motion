---
name: agent-motion
description: Use quando precisar escolher, projetar, implementar ou revisar animação e motion (UI e React, tweening/springs em JS, canvas/SVG, 3D na web ou Blender, vídeo programático com Remotion/HyperFrames/Motion Canvas/Manim, promos de produto, explainers, Lottie, exportação GIF), aplicando regras de craft de motion e verificação determinística.

---

# Agent motion: escolher a ferramenta certa e fazer movimento com cara de acabado

O objetivo não é instalar todas as bibliotecas listadas: é escolher **um** motor adequado ao entregável, aplicar regras de craft de motion e verificar o resultado de forma determinística.

## 1. Matriz de decisão (escolha pelo entregável)

| Entregável | Primeira escolha | Alternativas | Evite |
| --- | --- | --- | --- |
| UI React (entrada/saída, layout, gestos, presença) | motiondivision/motion (`motion/react`) | affectUI (componentes prontos com motion embutido) | Animar `width/height/top/left` na mão |
| UI vanilla JS/DOM/SVG, timelines, stagger, SVG morph | juliangarnier/anime | motiondivision/motion (vanilla `animate`), jeremyckahn/shifty | Vários motores na mesma página |
| Tween leve de valores numéricos / motor próprio | jeremyckahn/shifty | CreateJS/TweenJS (legado) | Reescrever easing do zero sem necessidade |
| Valor que persegue um alvo em tempo real (mouse, scroll, sensores) | franciscop/ola | springs do Motion | Transições CSS reiniciadas a cada evento |
| Canvas 2D interativo (editores, whiteboards, jogos simples) | konvajs/konva | jonobr1/two.js | Manipular DOM para centenas de objetos |
| Desenho 2D agnóstico de renderer (SVG, Canvas, WebGL) | jonobr1/two.js | konvajs/konva | — |
| 3D na web (WebGL/WebGPU, React Three Fiber) | three.js + CloudAI-X/threejs-skills (API atual) | lume/lume (3D declarado em HTML) | APIs antigas do three (`Clock`, `RGBELoader`) |
| 3D offline / modelagem, rig e render de cenas | Blender (EL4CTEO/blender-skills; ahujasid/mcp-for-blender como ponte MCP) | — | Usar Blender quando three.js/HTML resolve |
| Vídeo em HTML/CSS/JS renderizado para MP4; editar footage, legendas, recriar vídeo de referência | heygen-com/hyperframes | remotion-dev/skills | Gravar tela em tempo real |
| Vídeo programático em React (promos, shorts, legendas) | remotion-dev/skills (+ Remotion) | hyperframes, motion-canvas | — |
| Promo cinematográfica de produto web a partir de capturas reais da página | Vincentwei1021/video-shotcraft (sobre Remotion) | hyperframes | Recriar a UI do produto "de cabeça" |
| Animações explicativas/visuais com código TS, narração sincronizada | motion-canvas/motion-canvas | hyperframes, remotion-dev/skills | — |
| Animação matemática/educacional (Python, estilo 3Blue1Brown) | ManimCommunity/manim | — | — |
| Reproduzir animação vetorial feita no After Effects | airbnb/lottie-web | — | Recriar Lottie quadro a quadro |
| Exportar GIF (a partir de frames de canvas) | mattdesl/gifenc | ffmpeg para MP4/WebM | GIF para vídeo longo (arquivo enorme) |
| Componentes de UI de agentes com motion pronto (React 19) | flohoeller/affectui | — | — |
| Princípios de direção de motion (timing, easing, coreografia) | LottieFiles/motion-design-skill | seção 3 abaixo | — |

Regras: se o projeto já usa um motor de animação, mantenha-o, a menos que ele não cubra o entregável. Ferramentas de Blender só entram quando o trabalho já é em Blender ou pede render 3D offline.

## 2. Fluxo de trabalho

1. **Defina o entregável e o meio**: UI interativa, cena canvas/SVG, 3D, vídeo ou GIF. Anote duração, fps e resolução (vídeo/GIF), proporção (16:9, 9:16) e se há interação do usuário.
2. **Defina a intenção**: o que o espectador deve sentir (alegria, calma, urgência, elegância), qual é o elemento principal e qual é a micro-história (preparação → ação → resolução).
3. **Escolha a ferramenta** pela matriz e confirme a API atual no README/docs do repositório (versões mudam; não confie em memória).
4. **Roteirize antes de codar**: escreva uma timeline (elemento, propriedade, início, duração, easing). Em vídeo com várias cenas, escreva antes um **plano de vetores** por corte (eixo, direção, velocidade de saída e de entrada). Com narração, gere antes os tempos de palavra e use-os como relógio.
5. **Defina timing e física** (tabelas na seção 3).
6. **Implemente com propriedades seguras para o compositor**: anime `transform` e `opacity`; evite animar `width`, `height`, `top`, `left`, `margin` quando houver alternativa.
7. **Acessibilidade** (UI): respeite `prefers-reduced-motion: reduce` (troque por fades ou estado final imediato; mantenha o feedback essencial).
8. **Verifique de forma determinística**:
   - UI: rode e capture screenshots em pontos-chave; teste interrupção no meio, re-render e reduced motion.
   - Vídeo/GIF: renderize por frame (frame = f(t)); nada de `Date.now()` ou `Math.random()` sem seed fixa. Extraia frames com ffmpeg e inspecione: primeiro/último frame, cada corte, texto cortado ou sobreposto, trechos congelados, duração e fps.
   - Antes de entregar, faça uma revisão independente (outro contexto/subagente) com evidência por frame; quem fez tende a aprovar o próprio trabalho.
   - GIF: codifique com gifenc; confira paleta, loop e tamanho.

## 3. Regras de craft

### Timing (UI)
| Elemento | Duração |
| --- | --- |
| Tooltip / micro-feedback / hover | 80–120 ms |
| Botão, toggle, press | 120–180 ms |
| Transição de ícone | 150–250 ms |
| Card entrando/saindo | 200–350 ms |
| Modal / diálogo | 300–400 ms |
| Transição de página | 400–600 ms |
| Revelação dramática | 600–1200 ms |

- A distância aumenta a duração: ~200 px ≈ 1,3x; ~400 px ≈ 1,6x.
- Entradas duram 30–50% mais que saídas: o usuário se importa com o que aparece.
- Peso: elementos pesados (modais) são mais lentos e sem overshoot; leves (tooltips, ícones) são rápidos e podem ter overshoot pequeno.

### Easing e física
- **Entrada** desacelera (ease-out); **saída** acelera (ease-in); **movimento na tela** suaviza nas duas pontas (ease-in-out); loops ambientes usam seno.
- **Nunca linear em movimento espacial** (linear só para spinner/barra de progresso).
- **Springs vs cubic-bezier**: spring mantém continuidade quando o alvo muda no meio do caminho; cubic-bezier é previsível para durações fixas (vídeo). Para springs em CSS puro, use `linear()` gerado a partir de uma spring.
- Padrões: Material 3 `cubic-bezier(0.2, 0, 0, 1)`; enfatizado `(0.05, 0.7, 0.1, 1)`; saída `(0.3, 0, 1, 1)`.
- Evite `bounce`/`elastic` chamativos; overshoot leve (`back.out` ~1.4–1.7) é aceitável em entradas.

### Personalidade
Escolha **uma** personalidade por projeto e mantenha: uma easing assinatura para ~80% das animações, uma paleta de 3 durações (rápida/padrão/lenta) e um padrão de entrada consistente.
| Personalidade | Duração | Easing | Overshoot |
| --- | --- | --- | --- |
| Playful | 150–300 ms | ease-out-back | 10–20% |
| Premium | 350–600 ms | `cubic-bezier(0.4, 0, 0.2, 1)` | 0% |
| Corporate (padrão UI) | 200–400 ms | `cubic-bezier(0.2, 0, 0, 1)` | 0–3% |
| Energetic | 100–250 ms | ease-out-expo | 15–30% |

### Camadas e propriedades
- Três camadas: **primária** (ação principal), **secundária** (sombra, ícone, conteúdo que chega depois) e **ambiente** (vida de fundo sutil). Animação chapada = faltam camadas.
- Use o mínimo de propriedades: uma é direta, duas é polido, três ou mais tende a poluir. Mudança de estado importante não deve ser só opacidade.
- Antecipação e follow-through (princípios Disney adaptados à UI): leve recuo antes da ação, pequeno assentamento depois.

### Coreografia
- O elemento principal entra primeiro ou com mais destaque; todos entram da mesma direção.
- Stagger: micro cascata 20–40 ms; padrão 50–100 ms; dramático 100–200 ms. **Stagger total ≤ 500 ms**; com 8+ elementos, reduza o atraso por item.
- Regra de 1/3: nenhum movimento percorre mais de 1/3 da tela sem keyframe intermediário; com 3+ elementos, no máximo 1/3 em movimento ativo ao mesmo tempo.

### Vídeo com várias cenas
- **Lei da emenda**: a saída da cena A define a entrada da B: mesmo eixo, mesma direção, velocidade parecida, corte no meio do movimento dos dois lados. Entrada que começa parada ou saída que já assentou antes do corte é tempo morto.
- Escolha **uma direção dominante** por filme (ex.: para a esquerda = "próximo beat") e use-a nos cortes comuns; outras direções (subir, zoom para dentro/fora) são reservadas para significado. Nunca cortes consecutivos em direções opostas sem causa visível.
- **Portador**: passe um objeto concreto pelo corte (cursor, container que vira o próximo layout, marca que voa para o slot). Crossfade não tem portador.
- **Movimento causal**: cada movimento é disparado visivelmente pelo anterior (clique → squash → voo → impacto → recuo); a reação começa no mesmo frame da causa; reações escalam com a massa aparente.
- **Sem wobble de espera**: loops de "respirar/flutuar" para preencher tempo parecem vídeo esperando. Entre entrada e saída, use revelações em etapas, câmera com intenção, UI que se comporta, sequências animadas ou cursor conduzindo a ação. Teste: pause em qualquer segundo; algo significativo deve estar acontecendo.
- **Pausa antes do clímax**: 0,3–0,75 s entre a ação principal e o resultado.
- Use só 2–3 tipos de transição entre cenas por filme e repita.
- Em promos: um efeito protagonista por vídeo (não repita a mesma técnica como destaque); segure ≥1 s depois que a marca/informação principal assenta; feedback real costuma pedir mais pausa, nunca menos.
- Promo de produto: extraia a linguagem visual do próprio produto (fontes, cores, espaçamento, raios) e use capturas reais da página em vez de UI redesenhada; cuide de dados sensíveis nas capturas.
- Música com batida forte: cortes e movimentos caem na batida; impactos de tela inteira com parcimônia (≤3 por filme).
- Som: desenhe efeitos por evento (whoosh, clique, impacto) alinhados ao frame da ação.

### Performance e determinismo
- Não intercale leitura de layout (`offsetWidth`, `getBoundingClientRect`) com escrita de estilo; agrupe leituras e escritas; `will-change` com parcimônia.
- Animações de UI devem poder ser revertidas ou redirecionadas sem salto.
- Em vídeo/GIF, todo estado visual é função do frame/tempo da timeline.
- **Menos é mais**: movimento deve explicar mudança de estado, hierarquia ou narrativa; se não explica nada, corte.

### Diagnóstico rápido
| Sintoma | Causa provável | Correção |
| --- | --- | --- |
| Parece robótico | easing linear ou trajetória reta | curvas de easing + arcos |
| Parece lento | duração longa para o tipo de elemento | tabela de timing, ease-out |
| Parece barato/chapado | faltam camadas secundária e ambiente | sombra/elementos de apoio + fundo vivo |
| Distrai | elementos demais se movendo | regra de 1/3, menos amplitude |
| Sem personalidade | easing genérico em tudo | aplicar uma personalidade consistente |
| Cortes "soltos" em vídeo | cenas animadas isoladamente | plano de vetores + lei da emenda |

## 4. Catálogo

### Bibliotecas e motores
| Repositório | Papel | Melhor uso | Runtime / instalação |
| --- | --- | --- | --- |
| https://github.com/flohoeller/affectui | Biblioteca React de UI para produtos de IA com seção de motion (grid background, number ticker, shimmer loader, text reveal); traz `skills/affectui` | Componentes prontos com motion acabado e reduced motion | React 19, MIT; `npx shadcn@latest add https://www.affectui.com/r/<slug>.json` |
| https://github.com/airbnb/lottie-web | Player web de animações Lottie (JSON do After Effects) | Ícones animados, ilustrações, loaders | JS, MIT; `npm i lottie-web` |
| https://github.com/motion-canvas/motion-canvas | Animações com código (generators TS) e editor com preview | Vídeos explicativos sincronizados com narração | TS, MIT; `npm init @motion-canvas@latest` |
| https://github.com/juliangarnier/anime | Motor de animação JS (timelines, stagger, SVG) | UI vanilla, SVG, sequências | JS, MIT; `npm i animejs` |
| https://github.com/mattdesl/gifenc | Codificador GIF rápido | GIF a partir de frames de canvas | JS, MIT; `npm i gifenc` |
| https://github.com/konvajs/konva | Canvas 2D com scene graph, eventos, drag and drop, transforms | Editores, whiteboards, diagramas | TS; `npm i konva` |
| https://github.com/franciscop/ola | Interpolação suave de números em tempo real | Seguir mouse/scroll, suavizar valores | JS, MIT; `npm i ola` |
| https://github.com/motiondivision/motion | Animação para React e JS (sucessora do Framer Motion) | UI React, gestos, layout animations, springs | TS, MIT; `npm i motion` |
| https://github.com/jonobr1/two.js | Desenho 2D agnóstico de renderer (SVG/Canvas/WebGL) | Cenas 2D vetoriais portáveis | JS, MIT; `npm i two.js` |
| https://github.com/lume/lume | Elementos HTML para 2D/3D (CSS3D, WebGL, three.js) | 3D declarado em HTML | TS, MIT; `npm i lume` (0.3 alpha) |
| https://github.com/ManimCommunity/manim | Framework Python de animação matemática | Vídeos educacionais, gráficos, fórmulas | Python ≥ 3.11, MIT; `pip install manim` |
| https://github.com/CreateJS/TweenJS | Tweening JS simples (CreateJS) | Projetos legados | JS, MIT; sem push desde 2023 |
| https://github.com/jeremyckahn/shifty | Motor de tween/easing em TypeScript | Tween numérico, base de motores próprios | TS, MIT; `npm i shifty` |

### Skills e frameworks para agentes
| Repositório | Papel | Melhor uso | Instalação / notas |
| --- | --- | --- | --- |
| https://github.com/remotion-dev/skills | Agent Skills oficiais do Remotion (markup, render, captions, maps...) | Vídeos em React com Remotion | `npx remotion skills add` ou `npx skills add remotion-dev/skills` |
| https://github.com/heygen-com/hyperframes | Framework open-source (Apache-2.0) que renderiza HTML/CSS/JS e animações "seekable" em MP4 determinístico; traz skills de motion (`motion-doctrine`, `cut-the-curve`, `seam-craft`, `captions-overlay`) | Vídeo a partir de HTML, edição de footage, legendas, recriar um vídeo de referência | `npx skills add heygen-com/hyperframes` ou CLI `hyperframes` |
| https://github.com/Vincentwei1021/video-shotcraft | Skill de promo de produto com Remotion: 124 cartões de receita de plano, sincronia com batida, sound design, template | Promos cinematográficas de produtos web a partir de capturas reais | Apache-2.0; skill em chinês, Remotion |
| https://github.com/LottieFiles/motion-design-skill | Princípios universais de motion design para agentes (timing, easing, coreografia, personalidade) | Direção de motion antes de codar, revisão de animações | MIT; `npx skills add LottieFiles/motion-design-skill` |
| https://github.com/CloudAI-X/threejs-skills | 13 skills de three.js fixadas na API atual (r186), incluindo animação, performance e R3F | Cenas 3D na web sem APIs obsoletas | MIT; `npx skills add cloudai-x/threejs-skills` |
| https://github.com/EL4CTEO/blender-skills | Skills e ferramentas headless para Blender (modelagem, rig, animação, câmera, export, QA) | Pipeline 3D em Blender, quando aplicável | MIT; requer Blender |
| https://github.com/ahujasid/mcp-for-blender | Servidor MCP comunitário para controlar o Blender por LLM | Ponte agente ↔ Blender, quando aplicável | GPL-3.0; requer Blender |
