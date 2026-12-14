<div align="center">

# 🏭 Nexus Industrial AI

**Supervisório industrial inteligente com IA generativa para monitoramento de linha de produção em tempo real**

### 🏆 1º Lugar — Hackathon Porto SENAI Vitória (2025)
*Desafio proposto pela **Buaiz Alimentos***

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-8E75B2?logo=googlegemini&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwindcss&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?logo=pwa&logoColor=white)

[🚀 Ver o sistema no Google AI Studio](https://aistudio.google.com/u/2/apps/413ca08c-e8f8-4676-b2c5-ae98dc225750?showPreview=true&showAssistant=true)

</div>

---

## 📖 Sobre o projeto

O **Nexus Industrial AI** nasceu em **4 dias** de imersão no **Hackathon Porto SENAI Vitória**, a partir de um desafio real
da **Buaiz Alimentos**: como reduzir paradas de máquina, desperdício de insumo e falhas de registro de ponto em uma
linha de produção?

A resposta foi um **supervisório com um "supervisor de IA" embutido**. O painel acompanha os sensores da máquina em tempo
real, tenta **corrigir anomalias sozinho** antes de parar a linha, calcula o **prejuízo de cada segundo parado** e conversa
com o operador em linguagem natural para explicar **o que aconteceu, por que aconteceu, quanto custou e o que fazer**.

Com o tempo curto, usamos IA também como ferramenta de desenvolvimento para acelerar a construção do protótipo e
concentrar a equipe no que importava: a ideia, a experiência do operador e a apresentação. O resultado levou o
**1º lugar**. 🥇

## 🎯 O problema

| Dor na fábrica | Como o Nexus resolve |
|---|---|
| Máquina para e ninguém sabe o motivo | Diagnóstico de causa raiz feito pela IA (bico injetor entupido, fadiga de rolamento, cavitação...) |
| Parada custa caro e ninguém mede | Contador de prejuízo em R$ em tempo real enquanto a linha está parada |
| Falta de insumo derruba a produção | Monitoramento do tanque com alerta e registro de abastecimento |
| Anomalias pequenas viram paradas grandes | Auto-correção automática com até 3 tentativas antes do desligamento seguro |
| Funcionário esquece de bater o ponto | Detecção de ponto pendente, alerta de risco trabalhista (Art. 74 da CLT) e ajuste com registro |
| Relatórios demoram a sair | Relatórios gerados pela IA em segundos, a partir dos dados do painel |

## ✨ Funcionalidades

### 📊 Monitoramento em tempo real
- Quatro sensores com faixas de operação e status **OK / ATENÇÃO / CRÍTICO**: **Temperatura** (°C), **Pressão** (bar),
  **Vibração** (mm/s) e **Dosagem** (mL).
- Atualização a cada segundo, com picos aleatórios para simular o comportamento real da linha.
- **Partida segura:** ao ligar a máquina, 25 segundos de estabilização antes de os alarmes valerem.

### 🛠️ Auto-correção e segurança
- Ao detectar uma anomalia crítica, o sistema **tenta corrigir sozinho**, levando os sensores de volta à faixa ideal.
- Até **3 tentativas** por ciclo; se a correção falhar ou o limite estourar, aciona o **desligamento de emergência**.
- Cada incidente gera automaticamente um **relatório de incidente** com causa, ação e status.

### ⛽ Controle de insumo
- Nível do tanque acompanhado em tempo real.
- Tanque vazio → parada por **falta de insumo**, com alerta crítico.
- Botão de **abastecimento** com registro de data e hora do operador.

### 💰 Impacto financeiro
- Tempo total de máquina parada e **prejuízo acumulado em R$**.
- A IA estima desperdício de matéria-prima e custo de ociosidade.

### 👥 Gestão de turno e ponto
- Cartões dos funcionários com entrada, saída e status (**ativo**, **fora do turno**, **saída pendente**).
- Alerta automático de ponto pendente e **correção manual auditada**, que gera relatório para o RH.

### 🤖 Supervisor de IA (Gemini 2.5 Flash)
- Chat em português com acesso à **telemetria completa** do painel: sensores, máquina, tanque, prejuízo e funcionários.
- **Comandos rápidos:** Diagnóstico, Funcionários, Segurança (EPIs e riscos) e Previsão de falhas para as próximas 24h.
- Respostas estruturadas em **Status geral → Detalhamento → Impacto → Ação → Notificação**.
- Respostas longas ou pedidos de relatório viram **relatórios salvos** na aba lateral, classificados em Geral,
  Financeiro, Incidente, RH, Energia e Previsão.

### 📱 Pronto para o celular
- **PWA instalável**: o supervisor leva o painel no bolso.
- Notificações visuais de alerta, sucesso e informação, simulando o envio para os dispositivos da supervisão.
- **Monitor neural** com carga da IA e latência de rede.

## 🧠 Como funciona

```mermaid
flowchart LR
    S[Sensores da linha] -->|a cada 1s| P[Painel Nexus]
    P --> C{Anomalia crítica?}
    C -- Não --> P
    C -- Sim --> A[Auto-correção<br/>tentativa 1..3]
    A -- Estabilizou --> P
    A -- Falhou / limite --> E[Desligamento de emergência]
    E --> R[Relatório de incidente]
    E --> N[Notificação para a supervisão]
    P -->|telemetria| G[Gemini 2.5 Flash]
    O[Operador] -->|pergunta| G
    G -->|diagnóstico, custo e ação| O
    G --> R
```

A cada pergunta, o painel monta um **contexto em JSON** com o estado atual da fábrica e envia ao Gemini junto com as
diretrizes do supervisor (`services/geminiService.ts`). Assim a IA responde sobre **o que está acontecendo agora**, e não
de forma genérica.

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | React 18 + TypeScript |
| Estilo | Tailwind CSS e ícones Lucide |
| Build | Vite 5 + `vite-plugin-pwa` |
| Inteligência artificial | Google Gemini 2.5 Flash (`@google/genai`) |
| Prototipação | Google AI Studio |

## 🚀 Como rodar localmente

**Pré-requisitos:** [Node.js](https://nodejs.org/) 18 ou superior e uma chave da API do Gemini
([gere a sua no Google AI Studio](https://aistudio.google.com/apikey)).

```bash
# 1. Clone o repositório
git clone https://github.com/higorsdds-bot/inova-hack-projeto-final.git
cd inova-hack-projeto-final

# 2. Instale as dependências
npm install

# 3. Rode com a sua chave do Gemini
API_KEY=sua_chave_aqui npm run dev
```

No Windows (PowerShell), o passo 3 fica assim:

```powershell
$env:API_KEY="sua_chave_aqui"; npm run dev
```

Abra o endereço que o Vite mostrar no terminal (normalmente `http://localhost:5173`).

> ⚠️ Nunca faça commit da sua chave da API. Sem a chave, o painel funciona normalmente, mas o chat com a IA responde com
> erro de conexão.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção na pasta `dist/` |
| `npm run preview` | Serve o build de produção localmente |

## 📁 Estrutura

```text
├── App.tsx                  # Painel, simulação da linha, auto-correção, chat e relatórios
├── components/
│   ├── SensorGauge.tsx      # Medidor de cada sensor
│   └── EmployeeCard.tsx     # Cartão de ponto do funcionário
├── services/
│   └── geminiService.ts     # Contexto da telemetria e integração com o Gemini
├── types.ts                 # Tipos: sensores, máquina, funcionários, relatórios
├── vite.config.ts           # Vite + configuração do PWA
└── index.html
```

## 🔭 Próximos passos

- Integrar sensores reais via **IoT / CLP** (MQTT ou OPC UA) no lugar da simulação.
- Ligar o ponto ao **sistema de RH** da empresa.
- Enviar notificações **push de verdade** para o celular da supervisão.
- Guardar o histórico para treinar a **manutenção preditiva** com dados reais da linha.

## 🙏 Agradecimentos

Ao **SENAI** pela organização do **Hackathon Porto SENAI Vitória**, à **Buaiz Alimentos** pelo desafio real e aos
mentores e avaliadores que acompanharam a equipe durante os 4 dias.

---

<div align="center">

Feito com ☕, pouco sono e muita vontade de ganhar em **Vitória – ES**. 🏆

</div>
