# ADRs — a11y-media-organizer

Registro de decisões de arquitetura. Um arquivo por decisão (`NNNN-titulo.md`), criado **quando a decisão for tomada** — no início do desenvolvimento de cada frente, ao escolher entre as opções listadas em [../../REQUISITOS.md](../../REQUISITOS.md).

Formato: contexto → opções consideradas (com trade-offs) → decisão → consequências.

## Decisões em aberto (a registrar ao decidir)

- **ADR-1 (proposto)** — Motor de descrição: VLM local × pipeline determinístico × híbrido. Trade-off: qualidade da descrição × custo × VRAM disponível na máquina.
- **ADR-2 (proposto)** — Reconhecimento facial: qual biblioteca (face_recognition/dlib × alternativas), como armazenar o índice de pessoas com segurança (LGPD/biometria).
- **ADR-3 (proposto)** — Detecção de duplicatas/semelhantes: hash perceptual × embedding × combinação; limiar de similaridade.
- **ADR-4 (proposto)** — NSFW: qual detector (NudeNet × alternativa), calibração de limiar para minimizar falso negativo sem inundar de falso positivo.
- **ADR-5 (proposto)** — OCR/contexto de print: Tesseract × VLM para extrair app/hora/data/transcrição.
- **ADR-6 (proposto)** — Integração com NVDA (Frente C): arquitetura do add-on, como chama o motor local.
- **ADR-7 (proposto)** — Vídeo: estratégia de amostragem de frames.

Nenhuma decisão foi tomada ainda; estas entradas marcam o que precisará de ADR.
