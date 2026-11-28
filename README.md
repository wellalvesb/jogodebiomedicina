# A Viagem do Alimento

Experiência interativa em 3D sobre o sistema digestório, feita para crianças e adolescentes neurodivergentes (TEA, TDAH, TOC, dislexia e deficiência intelectual). A criança escolhe um alimento e acompanha o que acontece com ele da boca ao intestino grosso, parada por parada, tocando ou só observando, sem pressa e sem respostas erradas.

Projeto desenvolvido no âmbito do **BioDesign Inclusivo (FMU)**.

- **Repositório oficial:** [Bsalvo/jogodebiomedicina: jogo do projeto de IA](https://github.com/Bsalvo/jogodebiomedicina)
- **Autores:**
  - **Bruno Salvo** — RA 2025112838
  - **Welton Alves** — RA 2025112821

![Capa](docs/prints/capa.png)

---

## Vídeo de Demonstração

A gravação completa do protótipo em execução — demonstrando o fluxo principal de ponta a ponta (da capa e escolha do alimento até a montagem final dos órgãos e a atividade de interocepção) — está disponível diretamente no repositório:

- **[Assistir ao Vídeo de Demonstração (`docs/prints/demonstracao.webm`)](docs/prints/demonstracao.webm)**

---

## A viagem (Fluxo Principal e Capturas de Tela)

| Parada | O que acontece | O que a criança faz |
| --- | --- | --- |
| **1. Escolha** | Maçã, pão, cenoura ou ovo | Escolhe o alimento que vai viajar |
| **2. Primeira mordida** | A mão leva o alimento até a boca | Dá a primeira mordida no alimento |
| **3. Boca** | Os 28 dentes trituram e a saliva umedece sobre a língua | Mastiga cinco vezes até formar o bolo alimentar |
| **4. Garganta** | A epiglote fecha o caminho do ar e guia o alimento | Engole e vê o alimento descer com segurança |
| **5. Esôfago** | Ondas musculares empurram o alimento para baixo | Aperta os três anéis peristálticos, um por vez |
| **6. Estômago** | Sucos gástricos misturam tudo e formam o quimo | Pinga suco gástrico e enzimas |
| **7. Intestino delgado** | As vilosidades absorvem os nutrientes | Absorve energia, proteínas e vitaminas |
| **8. Intestino grosso** | A água volta para o corpo | Reabsorve as gotas de água |
| **9. Caminho completo** | O trajeto inteiro dentro do corpo | Monta a ordem dos cinco órgãos no diorama 3D |

### Galeria das Etapas em Funcionamento

#### 1. Escolha do Alimento e Primeira Mordida
| Escolha o alimento | A primeira mordida |
| --- | --- |
| ![Escolha o alimento](docs/prints/escolha.png) | ![A primeira mordida](docs/prints/mordida.png) |

#### 2. Boca (Mastigação) e Garganta (Deglutição e Epiglote)
| Boca e arcada dentária 3D | Garganta e epiglote |
| --- | --- |
| ![Boca](docs/prints/boca.png) | ![Garganta e epiglote](docs/prints/garganta.png) |

#### 3. Esôfago (Peristaltismo) e Estômago (Quimo)
| Esôfago | Estômago |
| --- | --- |
| ![Esôfago](docs/prints/esofago.png) | ![Estômago](docs/prints/estomago.png) |

#### 4. Intestino Delgado (Vilosidades) e Intestino Grosso (Água)
| Intestino delgado | Intestino grosso |
| --- | --- |
| ![Intestino delgado](docs/prints/intestino-delgado.png) | ![Intestino grosso](docs/prints/intestino-grosso.png) |

#### 5. O Caminho Completo e Atividade Complementar de Interocepção
| O caminho completo | Meu corpo está falando comigo |
| --- | --- |
| ![O caminho completo](docs/prints/caminho-completo.png) | ![Meu corpo está falando comigo](docs/prints/meu-corpo.png) |

Cada parada traz um **"Você sabia?"** sobre o alimento escolhido e pode ser ouvida em narração calma (opcional).

A atividade complementar, **Meu corpo está falando comigo**, trabalha interocepção: a criança toca numa parte do corpo, reconhece uma sensação e diz do que precisa, com a opção *"não sei"* sempre disponível.

---

## Conforto sensorial

Regras que valem em toda a aplicação:

- **Sem som obrigatório.** Tudo funciona em silêncio; o áudio é opcional e desliga com um toque.
- **Sem luz piscante.** Cores calmas, movimentos lentos, nenhum flash.
- **Sem pressa.** Não há cronômetro. "Voltar" e "Próxima parada" nunca travam.
- **Sem certo ou errado.** Nenhuma resposta é punida; na montagem final, só o que está certo acende.
- **Observar sem tocar.** Toda parada pode ser assistida automaticamente sem exigir interação motora fina.
- **Quero uma pausa.** Botão sempre visível no cabeçalho que abre uma tela neutra de descanso sensorial.
- **Baixo estímulo e tamanho do texto** ajustáveis em três níveis, persistidos no navegador (`localStorage`).

O detalhamento pedagógico completo está em [`docs/domain/business-rules.md`](docs/domain/business-rules.md), acompanhado de [`docs/domain/glossary.md`](docs/domain/glossary.md) e [`docs/domain/personas.md`](docs/domain/personas.md). O documento do projeto para mediadores fica em [`public/assets/docs/projeto-biodesign-fmu.pdf`](public/assets/docs/projeto-biodesign-fmu.pdf) e também abre pelo botão **"Roteiro"** dentro da aplicação.

---

## Evolução desde o Checkpoint 1

O projeto evoluiu de uma prova de conceito inicial para uma plataforma educacional 3D completa, validada e publicada (detalhes técnicos adicionais em [`docs/V1.md`](docs/V1.md)):

1. **Redesign de Interface Focado em Acessibilidade Cognitiva e Sensorial:**
   - Substituição de múltiplas barras sobrepostas e jargões técnicos por um layout limpo em duas colunas: palco 3D amplo à esquerda e painel com **uma ação clara por parada** à direita.
   - Adição do modo **"Observar sem tocar"** em todas as paradas, permitindo que crianças com barreiras motoras ou sensoriais acompanhem toda a animação sem bloqueios.
   - Tipografia **Lexend** auto-hospedada localmente (três escalas de fonte) e modo de **baixo estímulo** visual e sonoro.
2. **Reconstrução Anatômica 3D Procedural (`src/components/three/stations/`):**
   - **Boca (`MouthStation.ts`):** Modelo anatômico 3D completo com maxila e mandíbula articuladas, gengivas esculpidas em ferradura com festão gengival e eminências alveolares, 28 dentes diferenciados (incisivos, caninos, pré-molares e molares com fossas oclusais), palato duro, arcos palatoglossos com úvula, faringe, língua com sulco mediano, secreção de saliva e formação gradual do bolo alimentar.
   - **Garganta, Esôfago, Estômago, Intestinos e Diorama Final:** Tubos dinâmicos com ondas peristálticas em tempo real, fechamento da epiglote bloqueando a traqueia, suco gástrico progressivo, 160 vilosidades instanciadas com absorção para a corrente sanguínea, haustros do cólon e montagem interativa dos cinco órgãos.
3. **Qualidade de Engenharia, Testes e Deploy Contínuo:**
   - Tipagem estrita em TypeScript (`tsc --noEmit`), suíte de testes automatizados com **Vitest** (`src/data/etapas.test.ts`) garantindo a integridade pedagógica e de navegação sem punição, e pipeline **GitHub Actions** (`.github/workflows/deploy.yml`) para publicação automática no GitHub Pages.

---

## Como rodar localmente

### Pré-requisitos
- **Node.js** (versão 20 ou superior recomendada)
- **npm** (incluído com o Node.js)

### Instalação e Execução

1. Clone o repositório e acesse a pasta do projeto:
```bash
git clone https://github.com/Bsalvo/jogodebiomedicina.git
cd jogodebiomedicina
```

2. Instale as dependências:
```bash
npm install
```

3. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```
O projeto abrirá em `http://localhost:5173`.

### Outros comandos disponíveis

```bash
npm test          # executa os testes automatizados (Vitest)
npm run build     # verificação estrita de tipos (TypeScript) + build de produção em dist/
npm run preview   # serve o build de produção localmente para validação
npm run lint      # verifica tipos com tsc --noEmit
```

---

## Tecnologias Utilizadas

- **React 19** & **TypeScript** — arquitetura de componentes, estado da jornada e tipagem estrita.
- **Three.js** — renderização 3D WebGL, iluminação de estúdio (`RoomEnvironment`), controles orbitais, raycasting acessível e geometrias anatômicas procedurais.
- **Tailwind CSS 4** — sistema de tokens de design acolhedores (paleta verde-mar, areia, ameixa e pêssego) e temas de acessibilidade (`data-fonte`, `data-baixo-estimulo`).
- **Vite 8** — bundler e servidor de desenvolvimento rápido.
- **Vitest** — testes unitários e validação das regras pedagógicas.
- **Web Audio API & Web Speech API** — efeitos sonoros orgânicos não-invasivos e narração por voz em português (`pt-BR`).
- **Lucide React** — iconografia limpa e acessível.

---

## Estrutura de Pastas

```text
jogodebiomedicina/
├── docs/
│   ├── V1.md                         # Documentação detalhada da evolução para a V1
│   ├── domain/                       # Regras de negócio pedagógicas, glossário e personas
│   └── prints/                       # Capturas de tela de todas as etapas e vídeo de demonstração
├── public/
│   └── assets/                       # Sprites 2D, texturas e PDF do roteiro BioDesign FMU
├── src/
│   ├── App.tsx                       # Orquestração entre Capa, Viagem, Meu Corpo e modais
│   ├── index.css                     # Tokens de design Tailwind v4 e regras de acessibilidade
│   ├── components/
│   │   ├── Cabecalho.tsx             # Navegação global, menu de acessibilidade e botão de pausa
│   │   ├── Capa.tsx                  # Tela inicial com escolha rápida e compromissos sensoriais
│   │   ├── Jornada.tsx               # Máquina de estados das 9 paradas + painel interativo
│   │   ├── PedagogicalScriptModal.tsx# Modal do roteiro pedagógico para mediadores
│   │   ├── Proposta2Interocepcao.tsx # Atividade complementar "Meu corpo está falando comigo"
│   │   ├── SensoryPauseOverlay.tsx   # Tela de pausa sensorial imediata
│   │   └── three/
│   │       ├── Proposta1HD2DScene3D.tsx # Palco 3D, câmera, iluminação e raycasting
│   │       └── stations/             # As 9 estações anatômicas 3D isoladas + toolkit anatomia.ts
│   ├── data/
│   │   ├── etapas.ts                 # Ordem, nomes, trilha de progresso e validação sem punição
│   │   ├── etapas.test.ts            # Testes automatizados (Vitest)
│   │   └── scriptData.ts             # Narrações e curiosidades ("Você sabia?") por alimento
│   └── utils/
│       └── audioSystem.ts            # Síntese de áudio calmo e narrador Web Speech API
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## Autores e Créditos

- **Bruno Salvo** — **RA 2025112838**
- **Welton Alves** — **RA 2025112821**
- **Repositório:** [Bsalvo/jogodebiomedicina: jogo do projeto de IA](https://github.com/Bsalvo/jogodebiomedicina)

Projeto desenvolvido no contexto do **BioDesign Inclusivo (FMU)**.
