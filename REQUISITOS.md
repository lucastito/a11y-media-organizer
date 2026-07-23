# Requisitos — a11y-media-organizer

Requisitos funcionais das três frentes. Cada requisito é numerado (RF-N). Onde há **várias opções de ferramenta/abordagem**, elas estão listadas como candidatas — a escolha final sai de trade-off medido na hora de desenvolver e vira um ADR em [docs/adr/](docs/adr/).

> Convenção: **proposto** = ainda não implementado. Um requisito não afirma estar pronto.

---

## Frente A — Fluxo em lote (pastas com milhares de fotos e vídeos)

Analisa pastas inteiras e produz classificação/ações, sem excluir nada sem confirmação.

- **RF-A1 — Duplicatas exatas.** Detectar arquivos/imagens idênticos e **propor exclusão** (nunca excluir sozinho). Determinístico (hash). *(proposto)*
- **RF-A2 — Semelhantes (quase-duplicatas).** Agrupar imagens parecidas mas não idênticas (mesma cena, recorte, compressão diferente) **sem excluir** — só agrupar. Via *perceptual hash* e/ou similaridade de embedding. *(proposto)*
- **RF-A3 — Conteúdo íntimo / NSFW.** Sinalizar fotos e vídeos com nudez/conteúdo íntimo, para que a pessoa **saiba que existem** e decida. Nunca expor sem intenção. *(proposto)*
- **RF-A4 — Prints de tela (com contexto).** Distinguir print de foto real e, quando print, extrair o **contexto**: o que há na tela, qual app está aberto, hora/data se visível, e — se for conversa — **transcrever** o texto. *(proposto)*
- **RF-A5 — Objetos, paisagens e cenas.** Detectar e rotular objetos, paisagens e o tipo de cena. *(proposto)*
- **RF-A6 — Vídeo.** Aplicar RF-A1..A5 a vídeos por amostragem de frames (incluindo transcrição de texto que apareça em vídeo). *(proposto)*
- **RF-A7 — Saída acessível.** Toda classificação produz descrição textual navegável por leitor de tela; ações destrutivas (exclusão) sempre exigem confirmação. *(proposto)*

## Frente B — Reconhecimento de pessoas conhecidas (treinável)

Alimenta a Frente A permitindo agrupar o acervo por pessoa.

- **RF-B1 — Treino por pessoa individual.** A pessoa informa fotos de alguém (si, amigo, familiar) para o modelo aprender aquele rosto. *(proposto)*
- **RF-B2 — Treino por foto com múltiplas pessoas.** Alternativamente, a pessoa informa "na foto X aparecem, em ordem, pessoa A, B, C, D" e o sistema associa cada rosto ao nome. *(proposto)*
- **RF-B3 — Mínimo de 3 fotos por pessoa.** Cada pessoa deve aparecer em **pelo menos 3 fotos de treino** para reduzir ambiguidade em fotos de multidão. *(proposto)*
- **RF-B4 — Agrupamento por pessoa.** Com base no treino, agrupar o acervo por pessoa ("onde estão os conteúdos com fulano"). *(proposto)*
- **RF-B5 — Filtro de desconhecidos + curadoria assistida.** Permitir filtrar rostos desconhecidos; depois, com ajuda de uma pessoa vidente, marcar se importam ou não — e **usar essa marcação para retreinar**. *(proposto)*

## Frente C — Add-on para NVDA (mídia única, sob demanda)

Mesmo motor de análise, fluxo unitário, acionado por atalho de teclado no leitor de tela NVDA.

- **RF-C1 — Descrição por atalho.** Um atalho descreve **a mídia atual** (uma por vez), cobrindo todos os tópicos das Frentes A/B (o que é, contexto, pessoas conhecidas, NSFW, objetos). *(proposto)*
- **RF-C2 — Renomear automaticamente.** Gerar um nome de arquivo acessível e renomear — resolvendo os nomes ilegíveis de imagens baixadas (ex.: WhatsApp). *(proposto)*
- **RF-C3 — PDF como mídia.** Descrever PDFs, **sobretudo escaneados**, tratando-os como conteúdo visual que a pessoa cega pode não ver. Pode reutilizar o projeto **pdf-parser**. *(proposto)*
- **RF-C4 — Caso de uso guia.** "Baixei 3 imagens do WhatsApp em Downloads (nomes ruins) → uso o add-on → sei o que é cada uma e renomeio automaticamente." *(proposto)*

### Diferença Frente A × Frente C
Mesmo motor, modo de uso oposto: **A** = lote (pastas com milhares, processamento em massa); **C** = unitário (uma mídia por vez, interativo, no fluxo do dia a dia via NVDA).

---

## Ferramentas candidatas (a avaliar — nada fixado; decisão vira ADR)

O motor pode usar **VLM** (descrição rica da imagem) e/ou **ferramentas determinísticas**. Candidatas mencionadas — **não se limitando a elas**:

| Capacidade | Candidatas |
|---|---|
| Hash / duplicata exata / quase-duplicata | imagehash, Pillow, OpenCV (opencv-python) |
| OCR (prints, texto em imagem/vídeo, PDF escaneado) | pytesseract (Tesseract) |
| Detecção de nudez/NSFW | NudeNet |
| Reconhecimento facial | face_recognition, dlib, cmake (build de dlib) |
| Embeddings / classificação visual | torch, open_clip_torch, CLIP |
| Descrição rica / contexto de print / cena | VLMs locais |

**Restrição de hardware:** o modelo/VLM escolhido deve ser o que **a máquina do usuário suporta**. A escolha entre determinístico e VLM (e qual VLM) é trade-off de qualidade × custo × VRAM × velocidade, decidido por medição.

**Viés e ética:** detecção de pessoas e de nudez exige atenção a viés e falsos positivos/negativos; medir com cuidado antes de confiar.
