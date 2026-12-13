# Central — a central da minha vida

Um repositório só com todos os apps pessoais, publicado no GitHub Pages:
`https://messimessi26.github.io/central/`. Repositório `messimessi26/central`, branch `main`.
Tudo é publicado direto da `main`; o GitHub Pages pode levar alguns minutos para atualizar.

Todo o texto da interface, os comentários e os nomes no código são em **português do Brasil**.
Mantenha isso.

## Estrutura

| Caminho | App | Origem |
|---|---|---|
| `index.html` | **Minha Central**: menu e Início com o resumo de cada app; abre os apps em iframes | antigo `timesheet/central.html` |
| `timesheet/index.html` | **Meu Timesheet**: cronômetro, horas, tarefas, agenda, semana, relatórios, clientes | antigo repo `timesheet` |
| `vida/index.html` | **Vida**: hábitos e segundo cérebro | antigo `timesheet/vida.html` |
| `treino/index.html` | **Treino**: treinos, comida, calorias e proteína | antigo repo `Academia` |
| `financas/index.html` | **Finanças**: contas do mês, vencimentos, atrasos | antigo repo `finance` |

Os repositórios antigos (`timesheet`, `Academia`, `finance`) ainda existem e continuam no ar,
mas **o código vivo agora é este repositório**.

Cada app é **um único arquivo HTML** com CSS e JS inline. Não há build, framework nem
`package.json`. Para testar, abra o arquivo no navegador (o login do Firebase só funciona no
domínio publicado). Não introduza ferramentas de build sem pedir antes.

Para criar um app novo: crie a pasta `<nome>/index.html`, acrescente-o em `APPS`, `SEC`,
`NOMES`, `COR` e `ICON` no `index.html` da central, faça um card `c<Nome>()` no Início e
um tema em `TEMA[<nome>]`, se precisar.

## Como a central conversa com os apps

- `APPS` no `index.html` aponta para as pastas com **endereços relativos** (`timesheet/`,
  `vida/`, `treino/`, `financas/`). Cada app abre num iframe com `?v=<timestamp>`, para escapar
  do cache de 10 min do GitHub Pages.
- Rotas por hash: `index.html#timesheet/hoje` abre o Timesheet na aba `hoje`.
- A central injeta no iframe a classe `central` no `<html>` e um `<style id="central-tema">`
  (`TEMA_BASE` + `TEMA[app]`) que dá aos apps o mesmo visual. Por isso, renomear classes como
  `.tabbar`, `.hdr`, `.card`, `.seg`, `.btn.primary`, `.side` e `.app` num app pode quebrar a
  aparência dele dentro da central. Confira o `TEMA_BASE` antes.
- Cada app manda um resumo ao Início com `hubEnviar(chave, resumo)`. O resumo é gravado em
  `localStorage['resumo-<chave>']` e enviado ao pai por `postMessage({hub, r}, location.origin)`.
  As chaves são `timesheet`, `vida`, `academia` (Treino) e `financas`.
  `cTimesheet`, `cVida`, `cTreino` e `cFinancas` leem esses campos; ao mudar o resumo num app,
  atualize o card correspondente.
- Aparência (`central-tema`: claro/escuro/auto) e tamanho do texto (`central-zoom`) valem para
  a central e para todos os apps.

## Dados: navegador + Firebase

- Todos os apps usam o mesmo projeto Firebase, `jpppp-955aa`. A config fica num
  `<script type="module">` no fim de cada página e expõe `window.FB`.
- Firestore: `users/<uid>/apps/<APP_ID>` com `{estado: JSON string, atualizado}`.
  Login com Google ou e-mail e senha. As regras só deixam cada usuário ver os próprios dados.

| App | `localStorage` | `APP_ID` no Firestore |
|---|---|---|
| Timesheet | `meu-timesheet-v1` | `timesheet` |
| Vida | `minha-vida-v1` | `vida` |
| Treino | `meu-treino-v1` | `academia` |
| Finanças | `minhas-financas-v1` | `financas` |

**Não mude essas chaves nem os `APP_ID`**: são eles que ligam os apps aos dados que já existem.
Como tudo está no mesmo domínio (`messimessi26.github.io`), o `localStorage` e a conta
continuam valendo depois da mudança para este repositório.

- Os apps gravam no `localStorage` primeiro e sincronizam com o Firestore com debounce
  (`save()` → `flush()`). Ao ir para o fundo, fechar ou voltar a internet, `enviaJa()` envia na hora.
- Sincronização (`recebeNuvem`, mesmo bloco nos quatro apps): `save()` marca `S.salvoEm` e
  `<LS_KEY>-nuvem` guarda a marca da última versão em comum com a conta. Se só o aparelho mudou,
  ele vale e é enviado; se só a conta mudou, ela vale; se os dois mudaram, junta por `id` (backup em
  `<LS_KEY>-backup`) e a versão mais recente decide os valores simples, **inclusive `null`**
  (ex.: `ativo`, treino ou cronômetro em andamento). **Nunca troque isso por uma sobrescrita**, e
  nunca deixe a versão da conta ganhar sempre: foi isso que fazia treino finalizado voltar aberto.
- Ao mudar o formato do estado de um app, acrescente a migração em `migrate()`.
- A chave de API do Firebase no HTML é pública por design. A segurança vem das regras do Firestore.

## Timesheet: domínio (escritório de advocacia)

- O usuário trabalha na Gerson Branco Advogados. As horas são depois lançadas no **Espaider**.
  `ESP_ATIVS` traz os códigos de atividade e `lanc.esp` marca o que já foi lançado lá.
- Estado `S`: `clientes`, `projetos`, `ativs`, `lanc` (lançamentos), `ativo` (cronômetro com
  pausas), `dem` (tarefas), `comp` (compromissos), `check`, `jardim` e `cfg`.
- Situações das tarefas (`STS`): `fazer`, `andamento`, `cliente`, `colega`, `junta` (Junta
  Comercial, com protocolo e exigência) e `concluido`. As situações de espera ganham uma data
  de cobrança (`follow`): +3 dias (colega), +5 (Junta), +7 (cliente).
- Importar várias tarefas: `timesheet/#add/<JSON codificado>` (formato no comentário acima de
  `lerLinkTarefas`).

## Visual

- Estilo "moderno" (escolhido em dez/2026): fundo cinza-claro `#F4F6F9`, cartões brancos,
  menu lateral azul-marinho `#0F172A`, índigo `#4F46E5` para seleção (`--sel` / `--onSel`).
  Escuro: fundo `#0B1120`, cartões `#131A2A`, seleção `#818CF8`.
- O visual vale dentro dos apps porque a central injeta `TEMA_BASE` + `TEMA[app]`. Aberto sozinho,
  cada app mantém o próprio visual.
- Fonte única: Plus Jakarta Sans, com títulos em peso 700/800. Nada de serifa nem caixa alta.
- Cor de cada app: Timesheet `#4F46E5`, Vida `#0D9488`, Treino `#EA580C`, Finanças `#16A34A`.
- Layout largo: os apps ocupam a tela até 1600px (`html.central .app`). O Início tem
  4 colunas a partir de 1280px, 2 a partir de 760px e 1 no celular.
- Celular primeiro: menu embaixo no celular (5 itens) e na lateral a partir de 900px.
- Acessibilidade: `aria-*`, `:focus-visible`, `prefers-reduced-motion`, alvos de toque de
  pelo menos 44px.
- Animações: nada aparece ou some "do nada". Timesheet, Vida e Finanças têm, no fim do
  arquivo, o **mesmo bloco** `<style id="anima">` + script (telas pelo `#view` ao mudar o `#`,
  cartões em sequência, `<dialog>` abrindo e fechando, `<details>`, toque nos botões). Ao mudar
  esse bloco, mude nos três. O Treino tem as animações dele (`animaTela`, `fechaAnimado`,
  `toggleEx`), e a Central anima a troca de app em `animaTroca()`. Tudo respeita
  `prefers-reduced-motion`.

## Convenções de código

- JS ES5 dentro de uma IIFE com `'use strict'`. Use `var` e `function`, não classes nem
  frameworks. A única exceção é o módulo do Firebase.
- A interface é desenhada com strings HTML. **Sempre passe o texto do usuário por `esc()`.**
- Datas em `AAAA-MM-DD`, durações em minutos.
- Faça mudanças pequenas e cirúrgicas. Os arquivos são grandes, então edite trechos em vez de
  reescrever o arquivo inteiro.
