# Como colaborar no Vice Drive: Ocean Drive 🚗💨

Este guia rápido foi feito para facilitar a edição e o aprendizado de Git e GitHub **usando apenas o celular**.

## 1. Antes de começar
- Aceite o convite de colaborador no repositório (chega por e-mail ou nas notificações do GitHub).
- Sempre dê uma olhada no [`index.html`](./index.html) atual antes de mexer, para não sobrescrever algo que outra pessoa acabou de alterar.

## 2. Como fazer uma mudança pelo celular

### Jeito simples (mudanças pequenas, direto na `main`)
1. Abra o arquivo que você quer editar (geralmente `index.html`).
2. Toque no ícone de **lápis** (*Edit this file*).
3. Edite o código com cuidado (tente mudar **uma coisa de cada vez** para ficar fácil descobrir se algo quebrar).
4. Toque em **Commit changes...**.
5. Escreva uma mensagem clara de commit. Exemplos:
   - `feat: adiciona cor roxo neon no carro`
   - `fix: ajusta posicao do botao de nitro no celular`
   - `docs: atualiza controles no README`
6. Confirme o commit na branch `main`.

### Jeito mais seguro (usando Branch + Pull Request)
Quando for testar uma ideia grande (como uma pista nova ou mudança de física):
1. Na hora de salvar em **Commit changes...**, escolha **Create a new branch for this commit and start a pull request** (ex.: `ideia-novo-carro`).
2. Toque em **Propose changes** e depois em **Create pull request**.
3. Assim podemos revisar juntos as diferenças linha por linha antes de juntar (*Merge*) na `main`!

## 3. Como testar depois de salvar
- Assim que o commit entra na branch `main`, o **GitHub Pages** atualiza automaticamente em **1 a 2 minutos**.
- Abra o link do jogo: https://felipejunqueira.github.io/vice-drive-ocean-drive/
- Se parecer que não mudou, recarregue a página ou abra em uma **aba anônima** (às vezes o navegador do celular guarda a versão antiga no cache).

## 4. Quebrou alguma coisa? Sem pânico!
A grande vantagem do GitHub é que **nada se perde**: todo commit fica salvo no histórico, então sempre dá para voltar para a versão anterior que estava funcionando.
