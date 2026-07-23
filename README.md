# a11y-media-organizer

Organizador de mídia (fotos, vídeos **e PDFs**) para **acessibilidade** — dar a uma pessoa cega ou de baixa visão autonomia para entender, classificar, renomear e organizar conteúdo que é inerentemente visual e, sem visão, opaco.

> **Estado:** esqueleto. Nada de IA implementado ainda. Requisitos detalhados em [REQUISITOS.md](REQUISITOS.md); decisões de ferramenta/modelo em aberto vivem em [docs/adr/](docs/adr/) (a criar ao decidir). O que é futuro aparece como **proposto**.

## As três frentes

O projeto tem **três frentes** que compartilham o mesmo motor de análise de imagem, mas diferem no *modo de uso*:

1. **Frente A — Fluxo em lote (pastas com milhares de mídias).** Varre pastas de fotos/vídeos e classifica: duplicatas exatas (propor exclusão), semelhantes (agrupar sem excluir), conteúdo íntimo/NSFW, prints de tela (com contexto: app, hora/data, transcrição se for conversa), objetos, paisagens. Alvo: faxina e organização de acervo grande.

2. **Frente B — Reconhecimento de pessoas conhecidas (treinável).** A pessoa treina o modelo informando quem aparece nas fotos (rostos de si, amigos, familiares). Depois, o sistema agrupa o acervo por pessoa ("onde estão as fotos com fulano"), e permite filtrar desconhecidos para curadoria posterior com ajuda de alguém vidente. É uma capacidade que alimenta a Frente A.

3. **Frente C — Add-on para o NVDA (mídia única, sob demanda).** Um complemento do leitor de tela NVDA que, por atalho de teclado, descreve **uma** mídia por vez e pode **renomear o arquivo automaticamente**. Mesmo motor da Frente A, mas fluxo unitário (uma foto/PDF de cada vez), para o dia a dia: baixou 3 imagens do WhatsApp (nomes ilegíveis) → descreve e renomeia; abriu um PDF escaneado → lê e descreve.

**PDF é mídia.** Nas três frentes, um PDF (sobretudo escaneado) é conteúdo visual que a pessoa cega pode não conseguir ler. A leitura de PDF aqui pode reutilizar o projeto irmão **pdf-parser**.

## Princípios inegociáveis (segurança/privacidade)

Este projeto processa os dados **mais sensíveis possíveis**: rostos, imagens íntimas, conversas privadas.

- **Local por padrão.** Nada de mídia sai da máquina sem intenção explícita.
- **Nada de mídia, rosto, print ou índice de pessoas no git.** Só código é versionado (ver [.gitignore](.gitignore)).
- **Biometria facial sob LGPD.** Dado de rosto exige consentimento e finalidade; o índice de pessoas conhecidas fica local e protegido.
- **Qualquer componente em nuvem é opt-in**, documentado e cifrado — nunca padrão.

## Estrutura

```
a11y-media-organizer/
├── src/            # motor de análise + frentes A/B/C
├── tests/          # testes com mídia sintética não-sensível
├── samples/        # exemplos NÃO sensíveis para dev
├── docs/
│   └── adr/        # decisões (modelo, ferramentas) — criar ao decidir
├── REQUISITOS.md   # requisitos funcionais detalhados
└── README.md
```

## Roadmap (alto nível)

- [ ] Esqueleto (feito)
- [ ] **proposto** — Frente A: duplicatas, semelhantes, prints, NSFW, objetos/paisagens
- [ ] **proposto** — Frente B: treino e reconhecimento de pessoas conhecidas
- [ ] **proposto** — Frente C: add-on NVDA (descrição + renomear, foto e PDF)
- [ ] **proposto** — avaliação medida das ferramentas/modelos candidatos

Requisitos completos, casos de uso e ferramentas candidatas: **[REQUISITOS.md](REQUISITOS.md)**.
