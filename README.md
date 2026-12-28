# Painel Teacher Fabi

Painel completo da professora Fabiane Colaço: agenda, alunos, financeiro (com a imagem da mensalidade e QR Pix), atividades, gramática liberada por aluno, correções, documentos da marca e ajustes.
E a **página do aluno**: cada aluno entra pelo link dele + PIN de 4 números, faz as atividades, vê notas, aulas e mensalidade, personaliza a página e marca reposição (com a antecedência mínima definida em Ajustes, padrão 3 horas).

- **Site:** HTML/CSS/JS puros, sem build. Hospedado no **GitHub Pages**.
- **Dados:** **Supabase** (gratuito). Login com **e-mail e senha**, e só a conta da Fabi entra.
- Com o `config.js` vazio, o site abre em **modo demonstração**, com alunos de exemplo salvos só no navegador.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O painel |
| `config.js` | **Onde vão a URL e a chave do Supabase** |
| `docs/` | Arquivos da marca (aba Documentos) |
| `supabase/schema.sql` | Cria a tabela e as regras de segurança |
| `supabase/portal.sql` | Funções seguras da página do aluno (PIN) |
| `aluno/index.html` | A página do aluno |
| `modelos/` | Modelos de Excel e Word para importar atividades |
| `favicon.svg` | Ícone da aba do navegador |
| `manifest.webmanifest`, `aluno/manifest.webmanifest`, `sw.js`, `icons/` | Deixam o painel e a página do aluno instaláveis como app |

---

## Passo 1 · Supabase (uns 10 minutos)

1. Entre em **supabase.com** com a conta da Fabiane e clique em **New project**.
   - Nome: `painel-fabi`
   - Senha do banco: gere uma e guarde (não é a senha do painel)
   - Região: **South America (São Paulo)**
2. **Criar a tabela:** menu da esquerda, **SQL Editor → New query**. Cole todo o conteúdo de `supabase/schema.sql` e clique em **Run**. Deve aparecer *Success*.
3. **Criar o acesso da Fabi:** **Authentication → Users → Add user → Create new user**.
   - E-mail: o e-mail dela
   - Senha: uma senha provisória (ela troca depois dentro do painel)
   - Marque **Auto Confirm User** e clique em **Create user**.
4. **Fechar o cadastro para mais ninguém:** **Authentication → Sign In / Providers → Email** e **desative "Allow new users to sign up"**. Salve.
5. **Copiar as chaves:** **Project Settings → API** (ou **Data API / API Keys**). Copie:
   - **Project URL**, algo como `https://abcd1234.supabase.co`
   - a chave **anon public**, que começa com `eyJ…`, ou a **Publishable key**, que começa com `sb_publishable_…`
6. Cole as duas no `config.js`:
   ```js
   window.APP_CONFIG = {
     SUPABASE_URL: "https://abcd1234.supabase.co",
     SUPABASE_ANON_KEY: "eyJ...."
   };
   ```
   A chave anon/publishable pode ficar no GitHub: ela é pública por natureza, e quem protege os dados são as regras do `schema.sql`. **Nunca** use a chave `service_role` / secret.

## Passo 2 · GitHub (código e hospedagem)

1. No GitHub da Fabi: **+ → New repository**.
   - Nome: `painel`
   - Marque **Public** (o GitHub Pages gratuito exige). Os dados ficam no Supabase, protegidos pelo login; o código não tem nada pessoal.
   - Clique em **Create repository**.
2. Clique em **uploading an existing file** e arraste **o conteúdo** desta pasta: `index.html`, `config.js`, `favicon.svg`, `README.md` e as pastas `docs` e `supabase`. O `index.html` precisa ficar na **raiz**, e não dentro de outra pasta.
3. Clique em **Commit changes**.

## Passo 3 · Publicar o link

1. No repositório, **Settings → Pages**.
2. Em *Build and deployment*: **Source: Deploy from a branch**, **Branch: main**, pasta **/ (root)**, e clique em **Save**.
3. Em 1 ou 2 minutos aparece no topo: *"Your site is live at …"*.
   O link do painel fica assim: **`https://USUARIO-DA-FABI.github.io/painel/`**

## Passo 4 · Primeiro acesso da Fabi

1. Ela abre o link e entra com o e-mail e a senha provisória.
2. Em **Ajustes → Trocar senha**, ela cria a senha dela.
3. Em **Ajustes → Pix e card da mensalidade**, cadastra a chave Pix.
4. Em **Ajustes → Disponibilidade padrão**, confere os horários.
5. Em **Alunos → + Novo aluno**, cadastra a turma.

> Esqueceu a senha? No Supabase, em **Authentication → Users**, clique nos três pontinhos do usuário e defina uma nova senha.

## Bom saber

- **Salvamento automático:** tudo vai para o Supabase sozinho. O topo mostra *Salvando… / Tudo salvo*.
- **Dois aparelhos ao mesmo tempo:** se ela mexer no celular e no computador juntos, o painel carrega o que foi salvo por último e avisa. Vale fechar a aba de um antes de usar o outro.
- **Atualizar o site:** qualquer arquivo novo no GitHub publica sozinho em 1 ou 2 minutos. Os dados não se perdem.
- **Idioma e tema:** PT/EN e claro/escuro ficam no topo, e o painel lembra a escolha em cada aparelho.

---

## Página do aluno (atualização)

1. **Supabase → SQL Editor → New query:** cole todo o `supabase/portal.sql` e clique em **Run**. Deve aparecer *Success*. (Pode rodar de novo sem problema.)
2. **GitHub:** suba o `index.html` novo e a pasta **`aluno`** (com o `index.html` dela dentro).
3. Pronto. O link de cada aluno fica `https://fabianecolaco.github.io/painel/aluno/#final-do-link` e o PIN aparece no perfil do aluno no painel.

Como funciona:
- O aluno digita o PIN uma vez; o aparelho dele lembra. 8 PINs errados em 15 min bloqueiam aquele link por 15 min.
- O aluno **nunca** vê observação privada, telefones, anotações do diário ou dados de outros alunos.
- O que o aluno faz (respostas, cor/foto da página, reposição) chega no painel sozinho (ao abrir, ao voltar para a aba e a cada minuto) e aparece no sino 🔔.
- **Reposição:** só para falta dos últimos 60 dias que ainda não foi reposta, só em horário livre da disponibilidade da Fabi (a da semana, se ela editou), sem conflito com outro aluno, com a antecedência mínima de Ajustes (padrão 3 horas) e até 2 semanas à frente. Se ela não puder, basta apagar a reposição na agenda.
- Mudou o PIN no painel? O aluno precisa digitar o novo na próxima vez.

---

## Atualização · avisos, WhatsApp, conquistas, explicação e app

1. **Supabase → SQL Editor:** rode de novo o `supabase/portal.sql` inteiro (agora ele também envia os avisos para o aluno).
2. **GitHub:** suba tudo de novo: `index.html`, `manifest.webmanifest`, `sw.js`, as pastas `aluno` e `icons`.

O que tem de novo:
- **📣 Avisos:** em Alunos (para todos) ou no perfil (só para um aluno). Aparece no topo da página do aluno até a data escolhida.
- **💬 WhatsApp:** no perfil, em Atividades → Em andamento, nos alunos em alerta e em cada mensalidade. Abre o WhatsApp com a mensagem pronta (atividades, link e PIN, próxima aula ou mensalidade).
- **Conquistas:** 8 selos na página do aluno (aparecem também no perfil, para a Fabi).
- **Explicação:** nas questões de marcar X e verdadeiro/falso, um campo "Explicação" que o aluno vê quando erra. No Word, escreva numa linha logo depois das opções: `Explicação: ...`.
- **📲 Instalar app:** botão no topo do painel e da página do aluno. No iPhone: Safari → Compartilhar → Adicionar à Tela de Início. No Android e no computador (Chrome/Edge): o botão já instala.

---

## Atualização · saldo de reposição

1. **Supabase → SQL Editor:** rode de novo o `supabase/portal.sql` inteiro (a regra de reposição agora usa o saldo).
2. **GitHub:** suba o `index.html` e a pasta `aluno` novos.

Como funciona:
- **Saldo** = ajuste manual + faltas − reposições. Não vence.
- **Ajuste do saldo** (no perfil do aluno, em Reposições): para lançar aulas antigas de uma vez (ex.: 8). Número negativo tira.
- **Aluno:** pede quantas reposições quiser enquanto tiver saldo, sempre em horário livre e com a antecedência mínima de Ajustes (padrão 3 horas), e diz qual aula faltada cada uma repõe (uma falta da lista, "aula antiga" ou outra data).
- **Fabi aceita:** o pedido reserva o horário e aparece no topo da Agenda (aba "Agenda ⏳") e no perfil do aluno. ✓ Aceitar confirma; ✕ Recusar libera o horário e devolve o crédito. Reposições que a própria Fabi marca (lote, avulsa ou no modo aula) já entram confirmadas.
- **Trocar a falta de referência:** toque na reposição na Agenda e escolha "Qual aula faltada esta reposição repõe".
- **Fabi em lote:** "Marcar reposições em lote" escolhe dia e horário fixo e agenda uma por semana, pulando conflitos.
- **Falta na reposição:** na Agenda, toque na reposição e escolha "Faltou · devolver crédito" ou "Faltou · perder crédito".
- **Como saber o que foi:** na Agenda aparece "reposição de 05/10"; no calendário, ↺ antes do horário; no perfil, o histórico mostra cada falta e cada reposição, quem marcou e se foi feita.

## Novidades (outubro/2026)

> **Depois de subir os arquivos, rode o `supabase/portal.sql` de novo** (SQL Editor → New query → cole tudo → Run). Ele libera a gramática na página do aluno e a reposição com 3 horas de antecedência. Pode rodar quantas vezes quiser; não apaga dados.

- **Salvamento mais seguro:** o painel envia uma coisa por vez, junta com o que foi salvo em outro aparelho em vez de descartar, tenta de novo sozinho quando a internet cai e guarda uma cópia no aparelho até subir. Se o app fechar antes de salvar, a cópia sobe na próxima vez que abrir.
- **Atividades · Completar:** cole uma frase ou um texto inteiro e toque nas palavras que o aluno vai preencher (ficam verdes; toque de novo para desfazer). Quando o aluno envia, a palavra certa aparece em verde e a errada riscada em vermelho, com a correta ao lado. A letra da música usa o mesmo jeito.
- **Caixas de texto maiores**, que crescem sozinhas enquanto você escreve. No celular o editor ocupa a tela toda. Se faltar algo para salvar, a mensagem aparece embaixo do botão e a questão fica destacada.
- **Gramática:** aba nova, numa página centralizada e livre: títulos, tamanho da letra, espaço entre linhas, alinhar (esquerda, centro, direita, justificado), cores da letra e marca-texto (já com as cores da agenda), listas e tabelas. Não é dividida por nível. Libere por aluno, para sempre (Gramática → Liberar, ou no perfil do aluno). O aluno vê em "Minha gramática" e escolhe o tópico.
- **Reposição:** antecedência mínima de 3 horas, ajustável em **Ajustes → Disponibilidade padrão**.
- **Mensalidade na página do aluno:** o valor fica escondido (R$ ••••); só aparece pendente ou pago. O 👁 mostra o valor.
- **Aula em dupla (azul com borda pontilhada na agenda):** basta cadastrar os dois alunos no mesmo dia e horário. A agenda mostra "👥 dupla com…", e ao tocar na aula aparece **Abrir aula em dupla**: no topo da aula, um botão troca entre um aluno e o outro, cada um com as próprias atividades. Cobrança, faltas e reposições continuam separadas.
- **Aba Reposições:** lista quem tem aula para repor. **+** lança uma aula para repor e pede a data da aula que ficou faltando (não precisa marcar a reposição na hora). **−** dá baixa numa reposição feita. Cada lançamento pode ser excluído, e dá para adicionar ou tirar aluno da lista. O saldo muda na agenda, no perfil e na página do aluno.
- **Aula na agenda:** só duas opções quando não teve aula, **Marcar falta** ou **Aula cancelada**, e as duas viram reposição. O botão grande **📖 Diário de aula** abre a página da aula: última aula e o que foi falado, o registro de hoje e as atividades recentes. Também tem **Abrir aula** e **Abrir perfil**.
- **Excluir aluno:** no perfil, **Editar dados → Excluir aluno** (toque duas vezes). Apaga o aluno e todo o histórico; para só pausar, desmarque "Aluno ativo".
- **Dupla num cadastro só** (ex.: "Eliton - Paulo"): marque **👥 Aula em dupla** em Editar dados e a aula fica azul com borda pontilhada na agenda.
- **Diário de aula** também no perfil do aluno, ao lado de **Abrir aula**.
- **Perfil do aluno** com visual novo: Abrir aula e Diário em destaque, dados organizados e o link + PIN numa caixa só.

## Novidades (22/out/2026)

> Rode o `supabase/portal.sql` de novo depois de subir (reposição de meia aula e "aula perdida" na página do aluno).

- **Importar do Word:** entende o formato de texto com caixa de opções. A tabela numerada vira a caixa (o aluno escolhe numa lista em cada lacuna), o diálogo inteiro vira **uma** questão com todas as lacunas "(1) ____", o título do Word vira o título da atividade e o texto de situação/instruções fica num bloco só. Se o Word tiver um gabarito no fim ("Answer key", "Gabarito"), as respostas já entram; senão, ela escolhe a resposta certa de cada lacuna numa lista. Também dá para criar a caixa de opções à mão em qualquer "Completar".
- **Aulas cobradas por semana:** preenche sozinho com a quantidade de horários cadastrados (2 horários = 2). Se ela digitar outro número, o painel respeita.
- **Reposição de 30 min ou 1 h:** ao dar baixa (−) ela escolhe o tempo. 30 min numa aula de 1 h desconta 0,5; o saldo aparece como 1,5 e não deixa passar do saldo. Se o aluno tiver só meia aula de saldo, a página dele marca uma reposição de 30 min.
- **Não teve aula?** Duas opções: **🔁 Disponível para reposição** (entra no saldo) ou **✕ Aula perdida (sem reposição)**. Dá para trocar uma pela outra depois, tocando na aula.
- **Importar ficou mais fácil** (Atividades → 📥 Importar): arraste os arquivos ou escolha vários de uma vez (Word, Excel ou CSV).
  - **Modelo Excel** (`modelos/Modelo_Atividades.xlsx`): uma linha por questão, com o Tipo numa lista. **Cada aba vira uma atividade**, então dá para importar várias de uma vez e salvar todas na biblioteca numa pasta.
  - **Modelo Word** (`modelos/Modelo_Atividade.docx`): mostra o jeito que o painel entende. Dica: escrever a resposta entre colchetes, ex.: She [goes] to work.
  - **Copiar e colar do Word** mantém as tabelas e o negrito. Pontinhos (......) também viram lacuna, e uma caixa de palavras sem números também vira caixa de opções.
  - Atividade que ainda precisa de ajuste aparece com **⚠ Revisar** na biblioteca.

## Novidades (22/out/2026, noite)

- **Agenda em grade:** cada aula é um bloco no horário. **Arraste** para mudar o dia ou o horário e **puxe a borda de baixo** para 30 ou 60 min. Ao soltar, ela escolhe **só nesta semana** (a aula fica "remarcada", com botão para desfazer) ou **toda semana** (muda o horário fixo). O horário livre aparece sempre em verde. O botão ☰ Lista volta para o jeito antigo.
- **Horário ocupado:** ao marcar, arrastar ou cadastrar em cima de outro aluno, aparece o aviso com **👥 Dupla de alunos** ou **← Voltar e escolher outro horário**.
- **Confirmar reposição:** em cada reposição, **✓ Foi feita**, **↻ Foi remarcada** (novo dia e horário) ou faltou. As que já passaram e ainda não foram confirmadas aparecem numa caixa azul no topo da agenda.
- **Aula perdida** não entra no saldo de reposição (no painel e na página do aluno).
- **Importar do Word** reconhece os títulos do Word em português e o "Teacher's Answer Key" no formato "01. 5 — A booking".
- Aula com duração vazia ou 0 passa a valer 60 min.
- **Marcar tocando na agenda:** toque num horário vazio da grade, escolha o aluno e marque **reposição** (½ aula ou 1 aula) ou **aula extra**. Aparece na agenda e no perfil do aluno.
- **Encaixar reposições** (substitui o "em lote"): na aba Reposições, no perfil ou no topo da agenda, escolha o aluno. A agenda mostra o saldo dele e cada toque num horário marca uma reposição de ½ aula ou 1 aula; tocar de novo nela tira. O saldo não fica negativo.
- **Editar reposição:** tocando nela, dá para mudar dia, horário e duração direto no topo. As opções menos usadas ficam em "Mais opções".
- **Dupla (azul pontilhado) só para dupla de verdade:** duas aulas fixas no mesmo horário, ou uma reposição/aula extra em que ela escolheu "👥 Dupla de alunos". Se uma reposição caiu em cima de outra aula sem ser dupla, ela fica com contorno vermelho tracejado e "⚠ junto com…". Dá para tirar o pontilhado em "Não é dupla".
- **Excluir reposição ou aula extra:** botão vermelho "🗑 Excluir" na tela da aula (antes ficava escondido em "Mais opções").


## Novidades (26/out/2026)

> **Depois de subir os arquivos, rode o `supabase/portal.sql` de novo** (SQL Editor → New query → cole tudo → Run). Ele esconde a mensalidade dos alunos menores de idade e leva o recado do diário para a página do aluno. Pode rodar quantas vezes quiser; não apaga dados.

- **Agenda nova, com três jeitos de ver:**
  - **Semana** (abre assim): cada dia numa coluna, só com as aulas, sem os blocos verdes. Os horários livres ficam numa linha no fim do dia.
  - **Dia**: toque no nome do dia (ou em "Dia"). Mostra as aulas grandes, os horários livres (toque para marcar reposição ou extra) e o botão do relatório em cada aula.
  - **Grade**: a grade de antes, mais limpa, para arrastar aulas e mudar a duração.
- **Status do relatório em cada aula:** bolinha verde = relatório (diário) feito, amarela = a aula já passou e falta o relatório, vazia = aula futura. No topo, "N relatórios pendentes" abre a lista para preencher.
- **Alunos:** "Precisam de atividade" virou uma linha recolhida; toque em "Ver quem" para abrir. O botão **Alunos inativos** (ao lado de Avisos) mostra só quem está pausado; a lista principal mostra só os ativos.
- **Menor de idade:** nova caixa no cadastro (Editar dados → Contato). Para o aluno menor, a mensalidade não aparece na página dele.
- **Diário de aula:** novo campo **Recado para o aluno**. O assunto e o recado aparecem no **Diário de aulas** da página do aluno (logo abaixo de "Para fazer"). "O que foi falado" continua só para a Fabi.

## Novidades · Biblioteca (26/out/2026)

> **Rode o `supabase/portal.sql` de novo** depois de subir. Ele leva o vocabulário liberado para a página do aluno e traz de volta o resultado de cada prática. Suba também a pasta **`vocab`** (as figuras do piloto).

- **Aba Biblioteca** no lugar de Atividades e Gramática, com três partes: **Vocabulary** (novo), **Content** (a Gramática de antes) e **Exercises** (as atividades de antes).
- **Vocabulary:** cada conjunto tem título, nível, tema e parte, e as palavras (inglês, português, figura e áudio). Dá para colar uma lista inteira de uma vez ("School - Escola", uma por linha).
- **Jogos gerados sozinhos** a partir das palavras: **Flashcards**, **What is this place?** (figura → 3 opções), **Listen and choose** (ouve → toca na figura) e **Match** (liga figura e palavra). As opções embaralham a cada vez.
- **Áudio:** cada palavra aceita um arquivo de áudio. Sem áudio, o aluno ouve uma voz provisória do próprio aparelho.
- **Liberar:** igual à Gramática. O aluno só vê o que foi liberado para ele, na seção **Vocabulário** da página dele.
- **Resultados:** cada jogo terminado chega no painel (sino e "Práticas dos alunos" no vocabulário). Para aluno **menor de idade**, o resultado aparece em estrelas em vez de nota.
- **Piloto:** botão "Criar o piloto Essential Places" com as 10 palavras e as figuras do card da Fabi.

## Novidades · Aula experimental e bloqueio de agenda (13/nov/2026)

> **Rode o `supabase/portal.sql` de novo** depois de subir. Não cria tabela nem coluna nova (bloqueios e aulas experimentais ficam em `painel.dados`, como o resto do painel); ele só atualiza as funções da página do aluno. Pode rodar quantas vezes quiser.

- **Aula experimental:** toque num horário vazio da agenda → **✦ Experimental**. Serve para um aluno já cadastrado ou para uma pessoa nova (marque "É uma pessoa nova" e escreva o nome). Aparece em lilás com ✦ nas visões Semana, Dia e Grade e **não entra na mensalidade nem na cobrança**. Também dá para marcar pelo perfil do aluno (+ Aula avulsa).
- **Aluno experimental:** no cadastro, **Situação: Ativo / ✦ Experimental / Inativo**. O aluno experimental aparece na agenda, fica fora do financeiro e a página dele não mostra mensalidade. Quando fechar, use **✓ Tornar aluno ativo** (no perfil ou na aula): o cadastro é o mesmo, então diário, atividades e aulas continuam no histórico.
- **Bloquear horário:** botão **🔒 Bloquear horário** na agenda (ou "Bloquear este horário" ao tocar num horário vazio). Título, data, começo e fim, **dia inteiro**, **repetir toda semana** (com data final opcional) e observação. Aparece com listras cinza nas três visões.
- **Editar e excluir:** toque no 🔒 na agenda. Bloqueio semanal pode ser liberado **só em um dia** ou excluído inteiro. A lista "Seus bloqueios" fica no botão 🔒 Bloquear horário.
- **Aviso:** marcar, remarcar ou arrastar uma aula para cima de um bloqueio mostra "Esse horário está bloqueado" com **Marcar mesmo assim** ou **Voltar**. O horário bloqueado sai dos horários livres.
- **Aluno:** não vê o bloqueio (nem título, nem observação). O horário só deixa de aparecer como opção quando ele marca reposição, e o servidor também recusa.


---

## Atualização · férias / recesso (dez/2026)

1. **Supabase → SQL Editor:** rode de novo o `supabase/portal.sql` inteiro (agora ele não deixa marcar reposição nas férias).
2. **GitHub:** suba o `index.html` e o `aluno/index.html` novos.

Como usar: **Agenda → 🌴 Férias**. Escolha o primeiro e o último dia sem aula. As aulas fixas de todos os alunos nesse período ficam canceladas (sem cobrança e sem virar reposição), ninguém marca reposição nesses dias e, se a caixinha estiver marcada, aparece um aviso na página dos alunos até o último dia. Mensalidades ainda não pagas desses meses são recalculadas.

## Atualização · relatório mensal do aluno (dez/2026)

No perfil do aluno, botão **📄 Relatório**: escolha o mês e veja aulas dadas, faltas, frequência, assuntos do diário, atividades com resultado, evolução, conquistas e o comentário da Fabi (fica salvo por aluno e por mês). **⬇ Baixar PDF** gera o PDF em A4; **💬 Enviar no WhatsApp** manda um resumo em texto.

## Atualização · pedidos da Fabi (dez/2026)

- **Relatório para o aluno:** na página do aluno, botão "📄 Meu relatório do mês" (mesmo relatório da Fabi, com o comentário dela; dá para baixar em PDF).
- **Cores:** férias aparecem em verde-água (🌴), separadas de falta (vermelho) e cancelada (cinza) — na agenda, nos calendários e no relatório.
- **Detalhes do cancelamento:** ao cancelar uma aula, a Fabi anota quem pediu, quando avisou, motivo e anotações (dá para editar depois).
- **Música do mês (por aluno):** no perfil do aluno, "🎵 Música do mês" com nome, artista, link do YouTube e trecho para decorar (pode copiar para outros alunos). O aluno vê o trecho e o link na página dele.
- **Históricos na página do aluno:** "🎶 Músicas que já vimos" e "📚 O que já estudamos" (tópicos de gramática liberados + assuntos do diário).
- Rode de novo o `supabase/portal.sql` (agora ele também envia o comentário do relatório para o aluno).

## Atualização · contrato e férias do aluno (dez/2026)

- **Cadastro do aluno → Contrato e férias:** início, vencimento (preenche 12 meses sozinho) e semanas de férias (atalhos 4 = adulto, 8 = menor de 18).
- **Agenda → toque numa aula → 🌴 Férias do aluno:** escolha o primeiro e o último dia. Essas aulas aparecem como Férias (verde-água) no calendário, na página do aluno e no relatório; não contam como aula nem falta; quem paga por aula não é cobrado; a mensalidade de quem paga por mês não muda.
- **Perfil → 📄 Contrato e férias:** semanas no contrato, usadas e saldo (conta só dentro da vigência do contrato; uma semana conta quando tem aula marcada como férias do aluno nela) e a lista dos períodos.
- **Diário → Gramática estudada:** a Fabi preenche e entra no histórico "📚 O que já estudamos" do aluno e no relatório.
