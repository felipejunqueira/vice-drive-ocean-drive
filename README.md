# Vice Drive: Ocean Drive — Turbo Edition 🌴🏎️⚡

Jogo 3D de corrida arcade para navegador, inspirado em Miami / Vice City, feito em **arquivo único HTML + Three.js (`r128`)** e pensado para rodar e ser editado **100% pelo celular**.

👉 **[Jogar agora no GitHub Pages](https://felipejunqueira.github.io/vice-drive-ocean-drive/)**

---

## ✨ Recursos da Turbo Edition

- **Cenário Ocean Drive procedural em 3D:** avenida costeira com prédios Art Déco, texturas PBR geradas por código, reflexos planares no asfalto molhado, luz volumétrica, bloom/color grading cinematográfico e trânsito.
- **Tela inicial cinematográfica:** câmera orbitando o carro sob a chuva com seletor de **6 pinturas** e neon embaixo do carro (*Underglow*):
  - Solar Gold · Miami Pink · Cyber Cyan · Crimson Vice · Stealth Carbon · Emerald Viper
- **Gameplay Arcade:**
  - **Drift** com faíscas e pontuação ao vivo
  - **Raspão (`RASPÃO!`)** ao tirar fino do trânsito, com combo até `x10`
  - **Nitro** com chamas nos 4 escapamentos (~285 km/h)
  - **Recordes salvos localmente** no navegador
- **Áudio 100% procedural (Web Audio API):**
  - Rádio Synthwave embutida (`FM 86.5`) com 2 faixas (*PULSE* e *NIGHT*), sem arquivos externos
  - Motor V8 (6 marchas), chiado de pneu, nitro e trovões
- **Personalização e desempenho mobile:**
  - **3 climas:** Chuva Neon, Tempestade (com raios e trovões) e Pôr do Sol
  - **4 câmeras** + mini radar de trânsito
  - Menu recolhível (`⚙️`) com presets de qualidade (**Alto / Médio / Leve**) e contador de FPS

---

## 🎮 Controles

### 📱 Celular (Touch — pensado para polegares)
- **◀ / ▶** (lado esquerdo): virar para esquerda e direita
- **▲ GÁS / ▼ FREIO** (lado direito): acelerar e frear/ré
- **💨 DRIFT**: derrapar e somar pontos de drift
- **⚡ NITRO**: ativar turbo
- **Barra superior:** `📻` Rádio FM 86.5 · `📷` trocar câmera (4 modos) · `⚙️` clima, qualidade e FPS

### 💻 Computador (Teclado)
- **`W` `A` `S` `D`** ou **Setas (`↑` `←` `↓` `→`)**: dirigir
- **`Espaço`**: Drift
- **`Shift`** ou **`N`**: Nitro
- **`C`**: alternar entre as 4 câmeras
- **`R`**: ligar / trocar faixa da Rádio Synthwave

---

## 🗂️ Estrutura e Histórico do Projeto

Este repositório guarda a evolução do jogo passo a passo no histórico de commits da branch `main`:

1. **Commit 1 (`feat: versao inicial do Vice Drive Ocean Drive`):** protótipo original criado do zero no celular.
2. **Commit 2 (`feat: upgrade para Vice Drive Turbo Edition`):** atualização para a Turbo Edition completa + documentação do projeto.

> Dica para aprender Git: clique em **Commits** aqui no GitHub e abra o Commit 1 e o Commit 2 para ver exatamente o que mudou no `index.html` entre a versão original e a Turbo Edition!

---

## 📱 Como editar e testar mudanças pelo celular

Você não precisa de computador para evoluir o jogo:

### Opção 1 — Direto no navegador (mais rápida)
1. Abra este repositório no navegador do celular e toque em **`index.html`**.
2. Toque no ícone de **lápis (Edit this file)** no canto superior direito.
3. Faça sua alteração (por exemplo, mudar uma cor, texto ou velocidade).
4. Toque em **Commit changes...**, escreva uma mensagem curta explicando o que mudou e confirme.
5. Aguarde cerca de **1 a 2 minutos** e recarregue o link do [GitHub Pages](https://felipejunqueira.github.io/vice-drive-ocean-drive/) para testar ao vivo.

### Opção 2 — App do GitHub + editor mobile (ideal para mudanças maiores)
- **Android:** use o **Spck Editor** (permite clonar o repositório, editar com destaque de sintaxe, testar o `index.html` na hora no preview embutido e fazer *commit/push* direto para o GitHub).
- **iOS:** use o **Koder** ou **Working Copy** para editar e enviar commits.

Quer colaborar no projeto? Veja o guia passo a passo em [`CONTRIBUTING.md`](./CONTRIBUTING.md).
