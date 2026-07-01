# simbolo-digito2026

Teste digital de substituição símbolo→dígito (paradigma semelhante ao **SDMT**),
multiplataforma (celular, tablet, desktop), com resposta **oral** (microfone) ou
por **teclado visual** (touch/mouse). PWA de arquivo único, sem back-end — todos
os dados ficam no aparelho até serem exportados.

Plataforma: **CogNexus / Nexo Cognitivo** · foco em decompor a velocidade de
processamento em variáveis com constructo mais limpo (RT de onset, tempo de
decisão × movimento/articulação, custo de substituição, curva de aprendizagem,
ICV, recall incidental) minimizando contaminação motora, visual e mnêmica.

## Como usar / publicar

É um PWA estático: sirva a pasta por **HTTPS** (ex.: GitHub Pages) — o microfone
e o service worker exigem contexto seguro. `abrir index.html` direto (file://)
não habilita microfone nem instalação.

Fluxo: boas-vindas (modalidade + ID) → perfil automático do dispositivo →
calibração de tela opcional (cartão, px→mm) → calibração de sensor → prática com
critério → baseline de resposta direta → bloco de substituição (chave fixa) →
recall incidental → resultados + exportação (JSON/CSV).

## Módulos

- **Clock** — `performance.now()` + dupla-rAF (onset real de paint), refresh estimado.
- **Forms** — gerador de formas alternadas balanceadas (PRNG semeado, reprodutível).
- **Device/QC** — captura automática de tela/entrada/áudio e flags de validade.
- **Teclado** — paradigma *home-button* separando tempo de **decisão** × **movimento** (Fitts).
- **Áudio (VAD)** — AudioWorklet detecta onset/offset de voz (TEMPO puro, relógio do
  AudioContext) **e** extrai o segmento falado para o reconhecedor (IDENTIDADE).

### Reconhecedor de dígitos on-device (novo)

Reconhecimento de dígitos **offline, no próprio aparelho** — fecha a via oral no
**iOS/Safari**, que não expõe a Web Speech API.

- **MFCC + DTW, dependente do falante.** A calibração de abertura (dizer 1..9) já
  serve de **enrolamento**: cada dígito falado vira um *template*. No teste, a fala
  capturada é comparada por *Dynamic Time Warping* a cada template; escolhe-se o
  dígito mais próximo, com **confiança pela margem** entre o melhor e o 2º melhor.
- Features: MFCC (13) + **deltas** (13) = 26 dim, com pré-ênfase, banco mel, DCT e
  CMN. FFT radix-2 própria (validada contra DFT). Sem dependências externas.
- **Web Speech** (quando existir, ex.: Chrome/Android) entra como **reforço**: os
  dois motores são registrados por trial (`response_digit_ondevice`,
  `response_digit_webspeech`, `recognizer_engine`) — permitindo validar o
  reconhecedor on-device contra o do navegador.
- Templates de voz **persistem por participante** (mesmo ID) e são reaproveitados
  entre sessões (adaptação, com teto por dígito).

### Persistência local em IndexedDB (novo)

Registro durável para uso remoto **não supervisionado**:

- **Trial-a-trial**: cada trial é gravado ao ser fechado (resiliente a queda/fechamento).
- **Sessões**: stub gravado no início e atualizado com os agregados no fim (`status`).
- **Templates de voz** por participante (calibração reaproveitável).
- Tela **Dados salvos**: listar, exportar (por sessão ou tudo) e apagar. Nada sai
  do aparelho automaticamente.

## Esquema de dados

Exportação JSON (`schema: sdmt-digital/1.1`) com `session`, `device`, `derived`,
`trials` (trial-a-trial) e `recall`; CSV com uma linha por trial. Consulte os
campos em `App.packet()` / `exportCSV()` no `index.html`.

## Limitações / validação em campo

- O reconhecedor é **dependente do falante**: exige a calibração de abertura; se
  algum dígito não for captado, o reconhecimento daquele dígito pode falhar
  (sinalizado em `voice_enrolled`).
- Acurácia do reconhecedor foi verificada numericamente (pipeline MFCC/DTW) e o
  fluxo por teclado end-to-end em navegador; a **via oral com voz real** deve ser
  validada em dispositivo.
- O banco de 18 símbolos é abstrato por design; **não-nomeabilidade** e
  **discriminabilidade** par-a-par são etapa de validação do estudo.
- Normas não se herdam do papel: derivar por idade/escolaridade/modalidade/dispositivo.
