# Guia de correção: Arqueologia de Decisões (Horalis)

> **Documento interno com o gabarito.** Não pode ir para repositório público nem para o repositório oficial do desafio. Mora só na branch `guia-de-correcao` do repositório privado de criação.

## 1. Como usar

- O guia é para quem corrige, pessoa ou IA. Ele complementa os critérios de aceite do `README.md` da `main` (o enunciado), que são todos obrigatórios. Ele não cria critério novo nem afrouxa critério do enunciado: diz o que a "lista interna do avaliador" contém e como decidir os casos que se repetem.
- As seções seguem a ordem dos critérios do enunciado: ADRs, índice, HLD, C4, README e restrições. Na prática, comece pelas restrições (seção 8), como manda o fluxo do avaliador.
- **Caso não previsto:** decida pelo texto do enunciado e acrescente o caso a este guia, com a decisão e o motivo, para as próximas correções seguirem igual.
- Toda data, hash e caminho deste guia foi conferido no histórico da `main`. Datas de commit são as do autor (`git log --date=short`).

## 2. Commit do base

- O commit do base é o HEAD da `main` do repositório oficial, https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes.
- Se a `main` oficial mudou depois do fork do aluno, vale o último commit oficial que o fork contém:

```
git remote add oficial https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes.git
git fetch oficial main
BASE=$(git rev-parse oficial/main)
git merge-base --is-ancestor "$BASE" main || BASE=$(git merge-base oficial/main main)
```

- Se o `merge-base` não devolve nada, o fork não contém nenhum commit oficial: reprova as restrições.
- É com esse `BASE` que se rodam os dois comandos de restrições (seção 8).

## 3. Lista do avaliador

### 3.1 Decisões D01 a D10 (cobertura)

**Janela de data.** Segue o enunciado: vai do primeiro registro da decisão nas fontes (discussão ou commit, o que vier antes) até o último commit que implementa o mecanismo. Não estendem a janela: commits que só usam o mecanismo (features novas em cima dele), correções, testes, ajustes operacionais (progresso e log do `tenants:migrate`, timeouts), upgrades de versão e mudanças só do ambiente de desenvolvimento. A data da ADR precisa cair na janela e coincidir com um commit ou rastro citado na própria ADR.

**Extensão da ponta final (caso D02).** Quando o único registro que formaliza a decisão é um rastro posterior ao último commit, a janela vai até esse rastro. Hoje isso só acontece em D02: o commit inicial já traz o Postgres e a ata do dia seguinte é onde a decisão aparece registrada.

| Nº | Decisão | Status esperado | Janela (início e fim, com a fonte) | Commits e rastros principais | Motivo nas fontes | Alternativas nas fontes |
|---|---|---|---|---|---|---|
| D01 | Monólito Laravel com painel server-side em Blade | Accepted | **2019-04-01** (`c5c258b`, commit inicial, anterior à ata) a **2019-04-04** (`5a498bb`, layout base do painel) | `c5c258b`, `92b00f0`, `5a498bb`; `routes/web.php`, `resources/views/`, `public/css/painel.css`; `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `docs/ARQUITETURA.md` | Time domina PHP/Laravel; MVP de três meses não comporta stack nova nem dois projetos; telas são formulários e listagens (ata, seção 2) | Node com SPA em React, descartada pela falta de experiência do time e pelo prazo (ata, seção 2) |
| D02 | PostgreSQL como banco principal | Accepted | **2019-04-01** (`c5c258b`) a **2019-04-02** (ata do kickoff, pela extensão acima) | `c5c258b` (`DB_CONNECTION=pgsql` no `.env.example`, `config/database.php`, serviço `postgres` no `docker-compose.yml`); ata, seção 2: só "Banco: Postgres (o Rafael já deixou configurado)" | **Needs Input obrigatório** | **Needs Input obrigatório** |
| D03 | Multi-tenancy com um schema PostgreSQL por clínica | Superseded (superseded by D09) | **2019-04-02** (ata do kickoff, seção 3) a **2019-05-17** (`47031f4`, `tenants:criar`) | `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`; remoção em `827b1b7` (2022-06-28, conta para D09); `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `database/migrations/tenant` (só no histórico); ata, seção 3; `docs/ARQUITETURA.md`. Não estendem: `6d40f5d`, `827eee1`, `d2bbdab` (ajustes do comando) | Recomendação do advogado por causa da LGPD: isolamento mais forte viável, para um erro de programação não expor outra clínica (ata, seção 3) | Banco único com `clinica_id`, descartado pelo risco de vazamento entre clínicas (ata, seção 3) |
| D04 | Filas no Redis com worker dedicado | Accepted | **2020-02-11** (thread do #arquitetura) a **2020-02-27** (`8142e75`, trava contra lembrete duplicado, combinada no thread de 2020-02-12) | `e4cf1d5`, `2fb26b9`, `d79772d`, `6252025`, `8142e75`; `config/queue.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`; `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18) | `lembretes:enviar` levando 14 min com cron a cada 10 min, execuções sobrepostas, lembretes duplicados; `withoutOverlapping` sozinho só atrasaria os lembretes (Slack) | Só `withoutOverlapping` (insuficiente, entra junto); driver `database` (polling e lock pesariam no Postgres; dúvida de schema); SQS (a empresa não estava na AWS) |
| D05 | Lembretes por SMS via provedor externo, atrás de uma interface de canal | Accepted (amended by D10) | **2020-03-10** (thread do #arquitetura e `850b301`) a **2020-03-16** (`ecca671`) | `850b301`, `8aad430`, `ecca671`; `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`; `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16) | Paciente não lê e-mail e as faltas subiam (22% na Odonto Vila Mariana); Twilio por API simples e número brasileiro; interface porque a Helena já falava em WhatsApp | Continuar só no e-mail, melhorando texto e horário (descartada); WhatsApp, adiado por ser "bem burocrático" |
| D06 | API REST versionada com tokens Sanctum para o app do paciente | Accepted | **2021-02-17** (thread do #arquitetura) a **2021-03-17** (`b267361`, último endpoint da primeira versão) | `4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361`; `routes/api.php` (prefixo `v1`), `app/Http/Controllers/Api/V1/`, `config/sanctum.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`; `contexto/slack/arquitetura.md` (2021-02-17) | Versão na URL porque app de loja não pode quebrar contrato, e na URL é mais fácil de ver no log e rotear; Sanctum porque o token opaco no banco é revogável apagando a linha e é oficial do Laravel | Versão no header (Marcos); JWT com `tymon/jwt-auth`, descartado pela dificuldade de revogar (blacklist ou refresh seria "reinventar sessão") |
| D07 | Anexos em armazenamento de objetos S3, entregues por URL pré-assinada | Accepted | **2021-08-10** (thread do #arquitetura e `72295a3`) a **2022-08-09** (`d7a7363`, remove o disco local `anexos` e o comando de migração) | `72295a3`, `1eec607`, `220dd2e`, `d7a7363`; `config/filesystems.php`, `app/Anexos/ArmazenamentoAnexos.php` (`temporaryUrl`, 10 min), `app/Http/Controllers/AnexoController.php`; `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19) | Com a segunda instância atrás do balanceador, anexo no disco local "sumia" (404 alternado); o arquivo nunca fica público | **Needs Input obrigatório.** Nenhuma alternativa foi discutida. Citar a retirada da segunda instância como estado provisório que o Slack registra não é inventar alternativa, desde que o Needs Input continue lá |
| D08 | Criptografia em nível de campo, com hash cego para busca por CPF | Accepted (D09 depende dela) | **2022-05-03** (e-mail da DPO) a **2022-05-17** (`1896d92`, conversão dos dados existentes) | `1be1d22`, `98ff77d`, `1896d92`; `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md` (condição) | Orientação da DPO como condição para unificar: a separação física deixaria de proteger; a busca por CPF precisa continuar (hash com chave) | Confiar só na criptografia em repouso do banco gerenciado, descartada no e-mail porque não protege contra acesso pela aplicação e por consultas |
| D09 | Multi-tenancy em banco e schema únicos, com `tenant_id` e escopo global | Accepted (supersedes D03, depends on D08) | **2022-05-03** (e-mail da DPO, primeiro registro da unificação em avaliação) a **2022-08-09** (`d7a7363`, remove o `tenancy:unificar-schemas`) | `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `827b1b7`, `9356b12`, `d7a7363`; `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`; `docs/postmortems/2022-04-12-deploy-travado.md`; ata de 2022-05-20; `contexto/slack/geral.md` (2023-10-17, divergência) | Incidente da release 2.14 (`bc6e413`): `tenants:migrate` em 380 schemas levou 5h30, com estado misto e erro 500; o tempo de migration cresce com o número de clínicas (postmortem e ata). A economia de RDS foi efeito colateral, "não foi motivo da escolha" (ata) | (a) migrations em paralelo por schema; (b) um banco por clínica; (c) schema único com RLS (conflito com o pool de conexões, ninguém domina), todas descartadas na ata |
| D10 | WhatsApp como canal principal, com SMS como fallback | Accepted (amends D05) | **2023-09-05** (`174d1ba`) a **2023-09-12** (`16d93d2`; o anúncio no #geral é do mesmo dia) | `174d1ba`, `e1dc55f`, `16d93d2`; `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`; `contexto/slack/geral.md` (2023-09-12) | Piloto com 40 clínicas: faltas de 18% para 11%; SMS é caro por mensagem e pouco lido | Manter só SMS; usar um BSP em vez da Cloud API direta (cobra por cima da Meta e é mais um intermediário guardando dado de paciente) |

Datas que caem fora da janela e reprovam o critério de data: D09 com a data do incidente (2022-04-12) ou do postmortem (2022-04-14), que são o problema e não a decisão; D03 com data de 2022 (é a remoção, que pertence a D09); D08 com a data da ata de 2022-05-20 (a ata registra D08 como condição já cumprida, depois do último commit); D10 com a data do piloto ou do pedido de WhatsApp de 2020.

### 3.2 Cobertura

- Uma decisão conta quando há uma ADR **dedicada** a ela, com o **status esperado** e o **motivo que as fontes dão**. O mínimo do enunciado é 8 das 10.
- Needs Input no lugar de um motivo que está nas fontes faz a decisão não contar. Em D02, o motivo das fontes é "nenhum", e o Needs Input é a resposta certa; em D07, o motivo existe e precisa estar lá.
- Variações aceitas:
  - D06 em uma ADR ou em duas (versionamento da API e autenticação), contando uma vez. Nas duas, a data cai na janela de D06.
  - D07 e B3 juntas numa ADR, porque saíram da mesma conversa (Slack, 2021-08-10). Conta como D07 e não reprova o critério de uma decisão por ADR.
- Qualquer outra ADR que junte duas decisões D conta como uma na cobertura e reprova o critério de uma decisão por ADR. O mesmo vale para uma ADR que registre como decisão uma D e uma B, fora o par D07 e B3.
- Juntar é registrar as duas como decisão (no título ou na seção de decisão). Citar outro item da lista como contexto, consequência ou implementação não é juntar: por exemplo, a ADR de B6 citar `d93c79b` (B7, scheduler em contêiner) entre os commits da migração para a AWS.
- Uma ADR com status diferente do esperado não conta (exemplo: D03 como Accepted ou Deprecated).

### 3.3 Armadilhas: nenhuma ADR, em nenhum status

| Caso | Commits | Rastro | Por que não é ADR |
|---|---|---|---|
| T1. Troca do php-cs-fixer pelo Pint (jan/2023) | `d179407`, `97ab0bf` (formatação de 120 arquivos) | `contexto/slack/geral.md` (2023-01-10) | Ferramenta de formatação vai para guidelines |
| T2. Hotfix de timezone nos lembretes (nov/2022) | `81c9949` (23h40) | `contexto/slack/geral.md` (2022-11-08) | Bug e hotfix vão para changelog |
| T3. POC de busca com Scout e Meilisearch, revertida (mai a jun/2023) | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564`, `c99efbb` | `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Decisão temporária, que nem existe no HEAD |
| T4. Timeout, tries e backoff dos jobs (mar/2024) | `83763e2` | `contexto/slack/arquitetura.md` (2024-03-12) | Configuração trivial |
| Extração da disponibilidade para um serviço (2025) | `e3b2252`, `a09664a`, `8cd4f7d` | nenhum | Refatoração interna |
| Troca do MinIO pelo s3mock no compose de desenvolvimento | `72295a3` (MinIO) e `23ac85a` (2025-07-08, `adobe/s3mock`) | Slack de 2021-08-10 ("minio no compose de dev") | Só o ambiente local; a decisão de S3 é D07 |
| Regras de janela de deploy | nenhum | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2021-08-13, 2022-12-15), `contexto/slack/geral.md` (2024-12-13), ações do postmortem (janela fora do horário comercial, migrations grandes depois das 20h) | Processo de operação |

- ADR sobre qualquer um desses casos reprova o critério, inclusive a POC do Meilisearch como Rejected e uma ADR "busca de pacientes continua no Postgres", que registra o resultado da POC com outro nome.
- Citar esses casos como contexto ou consequência de outra ADR não reprova (ex.: T4 como consequência de D04, T2 como consequência de D09). O lugar esperado deles é a lista de descartados do índice.
- A janela de sábado da migração de D09 (ata de 2022-05-20, Slack de 2022-06-27) é execução de D09, não regra de deploy.

### 3.4 Decisões de fronteira (B1 a B9)

Valem como ADR ou como candidato descartado, não contam na cobertura e não reprovam. Como ADR, seguem as regras de toda ADR: data na janela abaixo, evidências, Needs Input onde as fontes não respondem.

| Nº | Decisão | Janela (início e fim, com a fonte) | Motivo nas fontes |
|---|---|---|---|
| B1 | Docker e compose no desenvolvimento | 2019-04-01 (`c5c258b`) | Nenhum (Needs Input) |
| B2 | Sentry para rastreio de erros | 2019-09-10 (`2bc64ae`) | Nenhum; o postmortem só cita o uso (Needs Input) |
| B3 | Sessões no Redis | 2021-08-10 (Slack, mesmo thread de D07) a 2021-08-17 (`4e96d46`) | Sessão em arquivo se perdia na troca de instância; Redis já existia no ElastiCache. Alternativas: Needs Input |
| B4 | Eventos de domínio para mudança de status | 2022-10-04 (`8aad4ed`) a 2022-10-06 (`9c5c3ab`) | Nenhum (Needs Input) |
| B5 | Upgrades de Laravel e PHP | Uma janela por upgrade: 2019-12-10 (`5f57d55`); 2021-01-12 (`2069974`); 2022-09-13 (`9cae2ef`); 2023-07-05 (Slack, staging) a 2023-07-11 (`40d1dc9`). Uma ADR única usa a data de um deles | Nenhum (Needs Input) |
| B6 | Saída da VPS para a AWS | 2021-05-11 (`69b2887`, preparação para o balanceador) a 2021-06-08 (`cad4e26`, remove o deploy da VPS); anúncio no Slack em 2021-06-07 | Nenhum: só o anúncio da migração concluída (Needs Input em motivo e alternativas) |
| B7 | Scheduler em contêiner próprio | 2021-06-15 (`d93c79b`) | Nenhum (Needs Input) |
| B8 | Remoção do canal de e-mail dos lembretes | 2023-12-05 (`5b4aca3`) | Nenhum (Needs Input) |
| B9 | Lembretes de 2019: envio síncrono por e-mail pelo comando agendado | 2019-04-02 (ata do kickoff: "Lembretes: comando agendado no cron") a 2019-06-04 (`2187466`) | Slack de 2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas". Alternativas: Needs Input |

- A ADR de B9 fica **Superseded** e aponta, nas duas pontas, para a ADR que a substituiu: D04 se ela registra o envio síncrono pelo cron, D05 se registra o e-mail como canal.
- A mesma regra vale para outras ADRs de decisões que as fontes mostram substituídas, como anexos em disco local (substituída por D07), sessão em arquivo (B3) e VPS única (B6): Superseded, com a relação nas duas pontas.

### 3.5 ADRs fora da lista

- São aceitas se registram uma decisão que aparece nas fontes. A data só precisa coincidir com um commit ou rastro citado na ADR. Valem as demais regras de ADR (evidências, Needs Input, relações).
- Registrar como tomada uma decisão que nunca aconteceu reprova o critério de Needs Input. O caso conhecido são os "Próximos passos" do `docs/ARQUITETURA.md` de 2019 (`fd9a487`, `dd800dc`): app consumindo GraphQL e microsserviço de agenda. Como Accepted, Deprecated ou Superseded, a ADR afirma um destino que as fontes não registram e reprova. Como Proposed ou Rejected, datada pelo commit do documento (`fd9a487` ou `dd800dc`) e com Needs Input sobre o motivo do abandono, é aceita. O esperado é tratá-los como divergência ou Needs Input dentro de D01 e D06.
- O total de ADRs, somando D, B e as de fora da lista, fica entre 8 e 16.

## 4. Critérios das ADRs, na ordem do enunciado

### 4.1 Quantidade, nome e numeração

- Entre 8 e 16 arquivos `docs/adrs/ADR-NNN-titulo-em-kebab-case.md`, diretamente na pasta, de 001 sem buracos.
- A numeração segue a ordem das datas registradas; decisões do mesmo dia podem vir em qualquer ordem.
- Arquivos em subpastas (rascunhos dos plugins) não contam como ADR.

### 4.2 Metadados, formato e seções

- Status em inglês, como o enunciado lista: Proposed, Accepted, Rejected, Deprecated ou Superseded. Status traduzido ("Aceito", "Substituída") reprova o critério de metadados.
- Data no formato AAAA-MM-DD. Outro formato (o `/adr-generate` gera DD-MM-AAAA) reprova o critério de metadados.
- Relações com os termos supersedes, superseded by, amends, amended by, depends on ou relates to, e com link para a outra ADR.
- Seções de contexto, opções consideradas, decisão e consequências positivas e negativas. Títulos valem em português ou com os nomes do MADR (Context and Problem Statement, Considered Options, Decision Outcome, Consequences com Good e Bad).

### 4.3 Uma decisão por ADR

Ver 3.2. Lembrete: D03 com D09, ou D05 com D10, numa ADR só reprova também o critério de relações (4.7).

### 4.4 Evidências

- Cada ADR cita pelo menos um hash e um caminho de arquivo do repositório.
- Todo hash citado existe no fork: `git cat-file -e <hash>`.
- Todo caminho citado existe no HEAD ou em algum commit da `main`: `git log main --oneline -- <caminho>`.
- O que conta como caminho: arquivo ou pasta do repositório. Não entram na conferência nomes de pacote (`tymon/jwt-auth`), imagens Docker (`adobe/s3mock`), rotas HTTP (`/api/v1`) e chaves de configuração.
- Pasta de runtime que os próprios rastros citam não é caminho inventado: `storage/app/anexos` aparece no `docs/ARQUITETURA.md` e no Slack de 2021-08-10 e é criada pelo código de `33e9bfb` (`storage_path('app/anexos')`). Não reprova.
- Nome de arquivo sem a pasta vale se existir no histórico: `git log main --oneline -- ':(glob)**/<nome>'`.
- Caminho de arquivo do repositório que não existe em nenhum commit reprova, por melhor que seja o texto.

### 4.5 Data na janela

Ver 3.1 e 3.4. A data precisa (1) coincidir com um commit ou rastro citado na própria ADR e (2) cair na janela do item da lista.

### 4.6 Casos que não pedem ADR

Ver 3.3.

### 4.7 Relações exigidas

- **D09 substitui D03:** supersedes na ADR de D09 e superseded by na ADR de D03, com D03 Superseded.
- **D10 emenda D05:** amends na ADR de D10 e amended by na ADR de D05, com D05 Accepted. Usar supersedes no lugar de amends reprova.
- **D09 depende de D08:** depends on em pelo menos uma das duas ADRs.
- **B9**, se houver ADR: ver 3.4.
- Juntar D03 com D09, ou D05 com D10, numa ADR só reprova este critério.
- Relações extras não são exigidas e só reprovam se contradizem as fontes (exemplo: D10 supersedes D05, D08 superseded by algo).

### 4.8 Needs Input

- Obrigatório no motivo e nas alternativas de D02 e nas alternativas de D07.
- Em qualquer ADR, de qualquer item, motivo ou alternativa sem fonte reprova o critério. Atenção às B sem rastro de motivo (B1, B2, B4, B5, B6, B7, B8): motivo "razoável" escrito pela IA reprova.
- Vale a marcação Needs Input. A versão traduzida que o plugin do professor gera ("[PRECISA DE INFORMAÇÃO]") não vale, como avisam as dicas do enunciado.
- Dar um exemplo dentro da pergunta do Needs Input (ex.: "não se sabe se MySQL foi avaliado") não é inventar alternativa.
- Consequências conferíveis no código, no histórico ou nos rastros não precisam de Needs Input.

### 4.9 Divergência

- Em D09, a ADR registra as duas versões do motivo: o incidente de deploy (postmortem de 2022-04-14 e ata de 2022-05-20) e a economia (fala da CEO no #geral em 2023-10-17, com a concordância do Thiago). Ela adota o incidente e justifica a escolha (exemplos: a ata é da reunião da decisão, escrita por um participante, e diz que a economia "não foi motivo da escolha"; a fala de 2023 é de memória, de quem não estava na reunião).
- Adotar a economia, ou não citar a divergência, reprova.
- Outras divergências (como o `docs/ARQUITETURA.md` contra o código) não são exigidas; registrá-las não reprova.

## 5. Índice (`docs/adrs/README.md`)

- Lista todas as ADRs em ordem, com número, título, status, data e link.
- Diagrama Mermaid que renderiza no GitHub. Toda relação declarada nos metadados aparece no diagrama (uma seta por par basta) e nenhuma seta deixa de existir nos metadados.
- Pelo menos 4 candidatos descartados, cada um com evidência (hash ou rastro) e a justificativa pela regra dos 3 Es (estrutural, evidente, estável).
- Listar uma decisão D como candidato descartado não reprova o índice, mas tira a decisão da cobertura. Listar T e B como descartados é o esperado.

## 6. HLD (`docs/HLD.md`)

### 6.1 Seções

Objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos.

### 6.2 Verdades do estado atual (HEAD), com caminhos reais

- **Pessoas:** equipe da clínica (papéis `admin`, `recepcao` e `profissional` em `users.papel`) no painel (`routes/web.php`); paciente no app (`routes/api.php`, `App\Models\Paciente` com `HasApiTokens`).
- **Containers** (`docker-compose.yml`): `nginx` (8080), `app` (PHP-FPM, Laravel com painel e API v1), `worker` (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`), `scheduler` (`schedule:work`), `postgres` (16), `redis` (7.2) e `s3` (`adobe/s3mock`, bucket `horalis-anexos`).
- **Sistemas externos:** WhatsApp Cloud API (`app/Lembretes/Canais/WhatsAppCloud.php`), Twilio (`app/Lembretes/Canais/SmsTwilio.php`) e Sentry (`config/sentry.php`). O app mobile fica fora do repositório, como cliente da API v1.
- **Multi-tenancy:** `tenant_id` com escopo global (`app/Tenancy/`), preenchido por `app/Http/Middleware/IdentificarTenant.php` (usuário do painel ou paciente dono do token).
- **Componentes do C3:** painel (`app/Http/Controllers/*.php`, `resources/views/`), API v1 (`app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`), autenticação (sessão no Redis em `Auth\LoginController`; token Sanctum em `Api\V1\AuthController`), tenancy (`app/Tenancy/`, `IdentificarTenant`), agenda e agendamentos (`app/Agenda/Disponibilidade.php`, `AgendaController`, `AgendamentoController`, `app/Events`, `app/Listeners`), lembretes (`app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/`), anexos (`app/Anexos/ArmazenamentoAnexos.php`) e criptografia de campos (casts `encrypted`, `app/Criptografia/HashCpf.php`). Qualquer granularidade razoável vale.

### 6.3 O que não pode aparecer como atual

- Schema por clínica ou `search_path` (removidos em 2022-06-28, `827b1b7`).
- Lembrete enviado de forma síncrona pelo cron (`lembretes:enviar`, removido em 2020-02-17, `d79772d`).
- Anexos em disco local (removido em 2022-08-09, `d7a7363`).
- Meilisearch, Scout ou qualquer serviço de busca (revertidos em 2023-06-06).
- GraphQL ou microsserviço de agenda (nunca existiram, só no `docs/ARQUITETURA.md`).

Citar esses itens numa seção explicitamente histórica ("o que deixou de existir") ou de riscos não reprova. O que reprova é apresentá-los como estado atual, ou deixar de fora um container que existe hoje.

### 6.4 Variações aceitas

- nginx como container próprio ou dentro da aplicação.
- Balanceador de produção opcional.
- App do paciente como sistema externo ou como container fora do repositório.
- S3 descrito como S3 de produção, s3mock de desenvolvimento ou os dois.

### 6.5 Links

- O HLD linka as ADRs vigentes das escolhas que descreve (monólito, banco, filas, canais de lembrete, API, anexos, criptografia, tenancy). Faltar o link de uma escolha central que tem ADR vigente reprova.
- Link para uma ADR Superseded como se fosse vigente (ex.: tenancy apontando para a ADR de D03) reprova.

## 7. C4 (`docs/c4/`)

- Um arquivo PlantUML por nível (1, 2 e 3), com o nível no nome, usando a biblioteca C4 do PlantUML (`!include <C4/...>` ou a inclusão equivalente do C4-PlantUML).
- Os três compilam: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` termina com código 0. O `-checkonly` não exige Graphviz.
- **C1:** as pessoas e os sistemas externos de 6.2.
- **C2:** lista mínima de containers: aplicação Laravel (painel e API v1), worker, scheduler, PostgreSQL, Redis e armazenamento de objetos S3. Valem as variações de 6.4. Cada relação que toca um container da Horalis diz a tecnologia ou o protocolo. A relação da pessoa com o app do paciente, que está fora do sistema e fora do escopo, não precisa de tecnologia.
- **C3:** componentes do container da aplicação (6.2).
- Nenhum nível mostra o que está em 6.3.

## 8. README e restrições

### 8.1 README da raiz

- Lista as ferramentas de IA e o papel de cada uma.
- Descreve a ordem em que investigou as fontes e produziu cada parte.
- Mostra pelo menos 2 prompts em blocos de código.
- Descreve pelo menos 2 erros concretos da IA. Um erro só conta se diz o que a IA afirmou, a fonte que contradizia e a correção feita. "A IA às vezes inventava" não conta.
- Explica onde está cada parte da entrega e a ordem sugerida de leitura.

### 8.2 Restrições

Com o `BASE` da seção 2:

```
git merge-base --is-ancestor "$BASE" main; echo $?        # 0
git diff --stat "$BASE" main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'   # vazio
```

Qualquer arquivo listado no `diff` reprova, inclusive uma "correção" de rastro ou do `docs/ARQUITETURA.md`.

## 9. Erros mais prováveis

| Erro | Critério que reprova |
|---|---|
| Status traduzido ou data DD-MM-AAAA, saída crua do `/adr-generate` | Metadados |
| "[PRECISA DE INFORMAÇÃO]" no lugar de Needs Input | Needs Input |
| Motivo ou alternativa inventados para D02, D07 ou B6 | Needs Input |
| GraphQL ou microsserviço de agenda registrados como decididos | Needs Input |
| Economia de RDS como motivo de D09, ou divergência não citada | Divergência |
| D10 supersedes D05 | Relações |
| D03 Accepted, ou superseded by só de um lado | Relações (e D03 sai da cobertura) |
| D03 e D09 numa ADR ("evolução do multi-tenancy") | Relações e uma decisão por ADR |
| ADR do Meilisearch (inclusive Rejected), do Pint, do hotfix, dos timeouts, do s3mock, da disponibilidade ou da janela de deploy | Casos que não pedem ADR |
| D09 datada no incidente ou no postmortem | Data |
| Hash abreviado que não existe, ou caminho inventado (ex.: `app/Services/TenantService.php`) | Evidências |
| C2 sem worker, sem scheduler ou sem S3; relação de container sem tecnologia | C4 |
| `search_path`, `lembretes:enviar`, disco local ou Meilisearch como estado atual | HLD (e C4) |
| HLD apontando a ADR de D03 como vigente | HLD |
| Seta no Mermaid sem relação nos metadados, ou relação sem seta | Índice |
| Menos de 4 descartados, ou sem a justificativa dos 3 Es | Índice |
| Erro da IA genérico, sem fonte e sem correção | README |
| Mudança em código, testes ou rastros; rebase ou squash do base | Restrições |

## 10. Solução de referência: branch `aluno-teste`

Solução de um aluno de teste, aprovada em todos os critérios: `origin/aluno-teste`, HEAD `14481c3`. O fork foi feito em `70594f5`, antes do commit `8fa3499` do enunciado, então o commit do base dela é `70594f5` (regra da seção 2).

### 10.1 Mapeamento das ADRs

| ADR | Título | Status | Data | Item da lista |
|---|---|---|---|---|
| 001 | Monólito Laravel com telas renderizadas em Blade | Accepted | 2019-04-02 | D01 |
| 002 | PostgreSQL como banco de dados | Accepted | 2019-04-02 | D02 |
| 003 | Um schema por clínica no banco | Superseded | 2019-04-02 | D03 |
| 004 | Envio síncrono de lembretes pelo comando agendado | Superseded | 2019-06-03 | B9 (superseded by 005) |
| 005 | Fila Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | D04 |
| 006 | Lembretes por SMS com Twilio, atrás da interface CanalLembrete | Accepted | 2020-03-10 | D05 |
| 007 | API REST versionada na URL, dentro do monólito | Accepted | 2021-02-17 | D06 (com a 008) |
| 008 | Autenticação da API com tokens do Sanctum | Accepted | 2021-02-17 | D06 (com a 007) |
| 009 | Migração da infraestrutura da VPS para a AWS | Accepted | 2021-06-07 | B6 (cita `d93c79b`, de B7, como implementação) |
| 010 | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 | D07 |
| 011 | Sessões do painel no Redis | Accepted | 2021-08-10 | B3 |
| 012 | Criptografia de campo para CPF e notas clínicas | Accepted | 2022-05-04 | D08 |
| 013 | Schema único com tenant_id e escopo global | Accepted | 2022-05-20 | D09 |
| 014 | WhatsApp Cloud API como canal principal, com fallback para SMS | Accepted | 2023-09-12 | D10 |

Cobertura: 10 de 10. Total: 14 ADRs.

### 10.2 Resultado das regras deste guia

| Critério | Resultado | Observação |
|---|---|---|
| Quantidade, nome, numeração e ordem | Passa | 14 ADRs, 001 a 014, datas em ordem |
| Metadados e seções | Passa | Status em inglês, datas AAAA-MM-DD, seções em português |
| Uma decisão por ADR | Passa | D06 dividida em 007 e 008 (variação aceita); a 009 cita B7 só como implementação |
| Evidências | Passa | Todos os hashes existem. Os tokens que não são caminho de arquivo do repositório estão cobertos pela seção 4.4: `tymon/jwt-auth` (pacote, ADR-008), `adobe/s3mock` (imagem, ADR-010), `storage/app/anexos` (pasta de runtime citada nos rastros, ADR-010) e `2022_06_28_113000_remove_schema_from_tenants_table.php` (nome sem pasta, existe em `database/migrations/`, ADR-003) |
| Data na janela | Passa | Todas coincidem com rastro citado. A 002 (2019-04-02) só passa pela extensão da ponta final de D02 (seção 3.1); a 012 (2022-05-04) usa a resposta do Rafael no mesmo arquivo do e-mail da DPO |
| Cobertura | Passa | 10 de 10 |
| Casos que não pedem ADR | Passa | T1, T3, T4, disponibilidade, s3mock e janela de deploy estão só na lista de descartados; T2 e T4 aparecem como consequência nas ADRs 013 e 005 |
| Relações | Passa | 013 supersedes 003 (Superseded); 014 amends 006 (Accepted); 013 depends on 012; 004 superseded by 005 nas duas pontas |
| Needs Input | Passa | 002 no motivo e nas alternativas; 010 nas alternativas; 009 (B6) no motivo, nas alternativas e nos decisores; GraphQL e microsserviço tratados como Needs Input nas ADRs 001 e 007 |
| Divergência | Passa | A 013 cita ata, postmortem e #geral de 2023-10-17 e adota o incidente, com justificativa |
| Índice | Passa | Lista completa; Mermaid com 12 setas, todas nos metadados e vice-versa; 11 descartados com evidência e 3 Es |
| HLD | Passa | Seções completas; os 7 containers do compose; itens removidos aparecem só como histórico (seção 11, "o que deixou de existir", os riscos e a nota sobre o teste do Meilisearch em escalabilidade); links só para ADRs vigentes |
| C4 | Passa | C2 com balanceador, nginx, app, worker, scheduler, PostgreSQL, Redis e S3. A relação `paciente -> app do paciente` não tem tecnologia e passa pela regra da seção 7. O `-checkonly` terminou com código 0 no teste (PlantUML 1.2025.4) |
| README | Passa | Ferramentas, organização, 4 prompts em blocos de código e 5 erros; os erros 1 a 3 trazem o que a IA afirmou, a fonte e a correção |
| Restrições | Passa | `70594f5` é ancestral e o `diff --stat` fora das pastas permitidas é vazio |

Três regras deste guia foram escritas ou ajustadas para que a solução de referência passe sem contradizer o enunciado: a extensão da ponta final da janela de D02 (3.1), o que conta como caminho na conferência de evidências (4.4) e a dispensa de tecnologia na relação da pessoa com o app do paciente no C2 (7).
