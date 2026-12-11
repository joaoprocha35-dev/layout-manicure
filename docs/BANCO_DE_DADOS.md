# Banco de dados — Sistema Manicure Vilma

Versão: 1.1 — consolidação documental para revisão final, em 11/12/2026.
Situação: arquitetura v1 aprovada como base e D01–D10 consolidadas nos limites autorizados; ajustes da v1.1 aguardam revisão final e estudo individual. Não implementada/testada; nenhuma autorização para migrações.
Arquivo único desta etapa: `docs/BANCO_DE_DADOS.md`.

## 1. Introdução e objetivos

Este documento propõe o modelo relacional da plataforma de Vilma: site público, painel administrativo e um backend Flask, com PostgreSQL como fonte única de verdade. Explica as escolhas, a integridade e os relacionamentos antes da implementação.

As fontes locais são [REQUISITOS.md](REQUISITOS.md), [REGRAS_NEGOCIO.md](REGRAS_NEGOCIO.md), [SEGURANCA.md](SEGURANCA.md), [ARQUITETURA.md](ARQUITETURA.md), [CHECKLIST.md](CHECKLIST.md) e [CLAUDE.md](../CLAUDE.md). A instrução do responsável para esta etapa atualiza pontualmente essas fontes; os demais arquivos não foram modificados.

**Distinção de status:** estrutura v1 e recomendações D01–D10 foram aprovadas nos limites da consolidação atual. O §18 separa APROVADA, APROVADA COM DETALHAMENTO TÉCNICO PENDENTE e DEFINIÇÃO OPERACIONAL FUTURA; não reabre o que já foi decidido nem resolve exceções por presunção. Ajustes físicos da v1.1 passam por revisão final e estudo, antes de API.md/implementação. O protótipo antigo não é fonte automática de requisitos.

Atualizações incorporadas: cancelamento de pendentes até antes do início; confirmado com 24 horas ou mais; duplicatas ativas vedadas; confirmação e recusas transacionais; reagendamento atômico sem perder o original em falha; grade de 15 minutos com duração real; telefone com titularidade histórica; reativação administrativa; reembolsos totais/parciais sem exceder recebimento; ausência de multas; categorias personalizáveis; propostas de áudio com cinco minutos; Gemini como integração externa escolhida. Hospedagem continua independente de fornecedor.

Não existem tabelas, modelos SQLAlchemy ou migrações implementados por esta entrega. Não há scripts SQL neste documento.

## 2. Tecnologias utilizadas

| Tecnologia | Papel |
|---|---|
| PostgreSQL | Persistência, FKs, unicidade, intervalos, transações, bloqueios e restrições. Versão suportada concreta será escolhida na implementação. |
| Flask | Autoridade de autenticação, autorização, validação e execução de negócio. |
| SQLAlchemy | Mapeamento e unidade de trabalho; não substitui restrições PostgreSQL. |
| Alembic | Evolução versionada e revisada do esquema, sem recriar dados a cada deploy. |
| pgAdmin 4 | Ferramenta administrativa opcional para inspeção; não é servidor nem dependência de execução do produto. |
| API REST | Comunicação HTTPS/JSON entre interfaces e Flask, com contratos futuros em API.md. |
| Cookies de sessão e CSRF | Sessões opacas, revogáveis no servidor; **sem JWT**. |
| WhatsApp Cloud API | Integração externa futura, com autenticação de webhook e permissões por canal. |
| Google Gemini API | Interpretação/transcrição a validar tecnicamente; nunca acesso direto ao banco. Sem pressupor gratuidade. |

Recursos PostgreSQL usados são independentes de Neon, Render ou Vercel. Na V1, a exclusão temporal utiliza apenas um range; não necessita de `btree_gist`. Se houver profissionais múltiplas no futuro, a combinação de profissional e intervalo poderá demandar essa extensão, após avaliação.

Referências técnicas consultadas: [ranges e exclusão](https://www.postgresql.org/docs/current/rangetypes.html), [restrições e limites de CHECK](https://www.postgresql.org/docs/current/ddl-constraints.html), [índices parciais](https://www.postgresql.org/docs/current/indexes-partial.html), [bloqueios e ordem consistente](https://www.postgresql.org/docs/current/explicit-locking.html), [isolamento](https://www.postgresql.org/docs/current/transaction-iso.html), [colunas geradas](https://www.postgresql.org/docs/current/ddl-generated-columns.html) e [triggers](https://www.postgresql.org/docs/current/trigger-definition.html). Essas referências fundamentam mecanismos, não políticas de negócio ou prazos legais.

## 3. Escopo da modelagem

A proposta possui **26 entidades: 20 do núcleo e 6 de integrações futuras**. A quantidade resulta das responsabilidades identificadas, não de uma meta de tabelas. A classificação de domínio é organizacional; uma entidade pode servir a mais de um módulo.

| Domínio | Núcleo | Futuras | Total |
|---|---:|---:|---:|
| Autenticação e segurança | 3 | 0 | 3 |
| Clientes | 2 | 0 | 2 |
| Serviços | 1 | 0 | 1 |
| Agenda e disponibilidade | 5 | 0 | 5 |
| Financeiro | 4 | 0 | 4 |
| Notificações | 1 | 0 | 1 |
| Auditoria | 1 | 0 | 1 |
| Privacidade | 1 | 0 | 1 |
| Tarefas e automações | 2 | 0 | 2 |
| WhatsApp e inteligência artificial | 0 | 6 | 6 |
| **Total** | **20** | **6** | **26** |

A inclusão de consentimentos e tarefas no núcleo permite registrar aceites e concluir atendimentos automaticamente sem WhatsApp. Seus tipos específicos de integração só serão usados na fase autorizada.

**Não são tabelas adicionais:** solicitação separada de atendimento; estado financeiro duplicado; saldo/lucro mensal; dashboard; relatórios; receita espelhando recebimento; catálogo de dias da semana; pausa semanal; usuário Google separado; perfis/RBAC; salão/profissional múltipla; estoque; carrinho; multa; áudio bruto ou transcrição integral. Esses conceitos são estados, atributos, consultas ou funcionalidades fora do escopo. Pausas são lacunas entre janelas de trabalho; indisponibilidades excepcionais são bloqueios.

## 4. Convenções e padrões

- Português brasileiro, `snake_case`, sem acentos nos identificadores. Tabelas de coleções no plural; `administradora` e `configuracao_agenda` no singular por serem configurações de linha única.
- PK interna `id bigint GENERATED ALWAYS AS IDENTITY`; IDs não são senhas nem segredos públicos. Somente os dois singletons têm CHECK id = 1. Sequências podem conter lacunas; não usar id como contagem de atendimentos.
- FK termina em `_id`; índices `ix_<tabela>_<finalidade>`, unicidades `uq_<tabela>_<finalidade>`, CHECKs `ck_<tabela>_<regra>`, FKs `fk_<tabela>_<referencia>`, exclusão `ex_<tabela>_<regra>`. Nomes físicos devem respeitar o limite do PostgreSQL e continuar legíveis.
- Toda FK deste modelo usa **ON DELETE RESTRICT e ON UPDATE RESTRICT**: IDs são estáveis; não apagar história por cascata. O §7 enumera cada referência, inclusive opcionais. Purga legítima exige ordem explícita e revisão das dependências.
- `Obrigatório = Sim` significa NOT NULL; `Não` significa coluna anulável. Ausência de DEFAULT significa valor fornecido explicitamente, ou NULL se opcional. PKs recebem identidade. Nenhum nome de restrição ou índice neste texto é instrução de execução.
- `criado_em` e `atualizado_em`, quando presentes, têm DEFAULT CURRENT_TIMESTAMP. O Flask atualiza `atualizado_em` em toda alteração pertinente, inclusive automações; o default não faz isso sozinho. Tabelas de fatos imutáveis usam somente criação e metadados de correção/consumo.
- Instantes: `timestamptz`, finitos, serializados com offset; conexões preferencialmente em UTC. PostgreSQL representa o instante, não conserva automaticamente a zona original. `America/Sao_Paulo` é o fuso operacional proposto, coerente com os documentos anteriores.
- Datas financeiras: `date` para o dia civil efetivo informado; auditoria registra o instante do lançamento separadamente. Isso evita inventar uma hora de recebimento quando só o dia é conhecido.
- Jornada recorrente: dia da semana e minutos locais. Converter para instantes da data escolhida no Flask, com biblioteca de zona IANA; não aplicar offset fixo eterno.
- Grade: inícios candidatos a cada 15 minutos do relógio local, com segundos/microssegundos zero. Duração pode ser 45, 50 ou 90 minutos; término **não** é arredondado. Se janela começa fora da grade, primeiro início é o próximo alinhado que caiba integralmente.
- Dinheiro em BRL, `numeric(12,2)`, de 0 até 9.999.999.999,99 para preços e estritamente positivo para movimentos. CHECK com limite inferior e superior rejeita NaN e infinitos; não usar apenas valor > 0. Aplicação usa Decimal, sem conversão intermediária para FLOAT. Política de arredondamento/ajuste excepcional depende de D03.
- Identificadores secretos: tokens aleatórios independentes de pelo menos 256 bits, codificados para URL quando necessário; hash de 32 bytes para verificação. Hash de token aleatório não substitui Argon2id de senha humana. Chaves de criptografia autenticada, Meta e Gemini ficam fora do banco e do Git.
- Estados: `varchar` com CHECK explícito, sem tabela de estados nem enum de provedor; mudanças do conjunto passam por migração. Estado permitido não significa transição permitida.
- JSONB restrito a propostas externas, parâmetros de tarefas, resultado mínimo e recortes de auditoria. Dados relacionais de negócio permanecem em colunas/FKs, não em listas JSON de serviços/clientes.
- Valores e horários dos exemplos são fictícios e não aprovam tabela comercial ou jornada real de Vilma.

### 4.1 Catálogos usados no dicionário

| Nome | Valores / significado |
|---|---|
| AGENDA | PENDENTE, CONFIRMADO, RECUSADO, CANCELADO, CONCLUIDO, NAO_COMPARECEU |
| ORIGEM | SITE, PAINEL, WHATSAPP, WHATSAPP_AUDIO, CLIENTE_LINK, AUTOMACAO. Login e tentativas sem identidade também são auditados com a origem conhecida; cliente não escolhe sua autoridade. |
| TAREFA | CONCLUIR_ATENDIMENTO no núcleo; ENVIAR_WHATSAPP, PROCESSAR_EVENTO_WHATSAPP e PROCESSAR_AUDIO apenas na integração. |
| TAREFA_ESTADO | PENDENTE, EM_EXECUCAO, CONCLUIDA, FALHOU, CANCELADA |
| MENSAGEM_FINALIDADE | ALERTA_ADMIN, CONFIRMACAO, RECUSA, CANCELAMENTO, LEMBRETE, PROPOSTA, ESCLARECIMENTO, RESULTADO |
| MENSAGEM_ESTADO | PENDENTE, EM_ENVIO, ACEITA, ENTREGUE, LIDA, FALHOU, RESULTADO_DESCONHECIDO, CANCELADA |

Conjuntos específicos menores estão escritos integralmente em suas entidades. Erro de tipo ou estado desconhecido é rejeitado; não convertido silenciosamente em sucesso.

## 5. Modelo Entidade-Relacionamento (MER)

**Conceitual:** descreve os fatos do negócio, sem escolher índices ou sintaxe. Uma cliente possui contatos e solicita atendimentos; um serviço define o catálogo; um atendimento recebe decisões, pode originar outro e pode ter recebimento; recebimentos podem ter devoluções; despesas possuem categorias; operações relevantes deixam histórico.

**Lógico:** transforma esses conceitos em entidades, atributos e relacionamentos com cardinalidade. Solicitação e atendimento são uma única entidade `agendamentos` com estados. Telefone é vínculo temporal, não identidade da pessoa. Recebimento e reembolso são fatos diferentes. A administradora é única, mas tem muitas sessões históricas.

**Físico:** escolhe `bigint`, `numeric`, `timestamptz`, FKs, índices parciais, range temporal, exclusão GiST, privilégios e transações. Os §§6–12 registram essa proposta física; Alembic a materializará somente após aprovação.

### 5.1 Leitura das cardinalidades

- **1:N:** uma cliente possui zero ou muitos agendamentos; cada agendamento tem exatamente uma cliente.
- **1:0..1:** um evento externo pode iniciar no máximo uma proposta; toda proposta tem exatamente um evento de origem. Unicidade na FK limita o máximo, mas não obriga o pai a possuir filho.
- **Autorrelacionamento:** um agendamento pode apontar para um anterior e ter no máximo um sucessor direto. Outro vínculo próprio identifica a confirmação que causou uma recusa por conflito.
- **Associação histórica:** `telefones_clientes` materializa o vínculo pessoa–contato ao longo do tempo. O número é um atributo, não uma entidade artificial criada só para demonstrar N:N.
- **N:N:** no catálogo geral, clientes podem consumir muitos serviços e um serviço pode ser escolhido por muitas clientes. `agendamentos` é a entidade associativa desse vínculo ao longo do tempo, com data, preço e estado próprios. Isso não significa múltiplos serviços no mesmo atendimento.
- **1:1 obrigatório dos dois lados:** não há necessidade de criar um exemplo artificial. Credenciais Google ficam na mesma identidade; não se cria tabela vazia apenas para ensinar esse relacionamento.

Participação obrigatória é expressa pelo NOT NULL da FK; participação do pai geralmente é opcional (pode ainda não ter filhos). Um CHECK isolado não garante que toda cliente tenha contato nem que o singleton exista: operações de criação e inicialização controlada garantem esses fatos.

## 6. Entidades e dicionário de dados

As descrições, atributos, exemplos e regras abaixo são a proposta completa. Toda coluna está enumerada. As FKs e suas cardinalidades, ações de exclusão/atualização e justificativas estão consolidadas no §7; o DER do §8 repete exatamente estes atributos.

**Regra comum das correções financeiras:** os trios `anulado_em`, `anulado_por_id` e `motivo_anulacao` devem estar todos NULL ou todos preenchidos. Anulação por erro factual não representa dinheiro devolvido. Os vínculos `substitui_id` apontam para linha anterior anulada, sem ciclos, com apenas um substituto direto e sem alterar o fato original.

### Domínio: Autenticação e segurança

### Entidade: administradora

Representa a única identidade administrativa autorizada de Vilma.
Armazena credenciais locais e vínculo Google na mesma conta; não possui chaves estrangeiras.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| nome | varchar(120) | — | Sim — NOT NULL | CHECK texto não vazio | Nome administrativo. |
| email | varchar(254) | UNIQUE | Sim — NOT NULL | UNIQUE sobre lower(email); CHECK texto não vazio | E-mail autorizado, normalizado pelo Flask. |
| senha_hash | text | — | Sim — NOT NULL | NOT NULL; hash Argon2id com parâmetros embutidos | Somente hash, nunca senha reversível. |
| google_sub | varchar(255) | UNIQUE | Não — NULL | UNIQUE; NULL até vinculação aprovada | Identidade estável Google; não é token OAuth. |
| ativa | boolean | — | Sim — NOT NULL | DEFAULT true | Habilitação da identidade. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração; não existe ON UPDATE automático de timestamp. |

**Regras e justificativa:**

- CHECK id = 1 limita a no máximo uma identidade; a inicialização controlada garante a existência da linha. Não há cadastro público.
- Email não é chave de identidade Google: verificar sub e fluxo OIDC no Flask.

**Exemplo:** Vilma entra com senha ou Google e ambas as sessões apontam para id 1.

### Entidade: sessoes_administrativas

Representa sessões web opacas e revogáveis, inclusive as já encerradas.
Armazena resumos protegidos de segredos e vencimento absoluto; referencia administradora.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| administradora_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Vincula cada sessão à única identidade autorizada. |
| token_hash | bytea | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK octet_length = 32 | Resumo SHA-256 de token aleatório de pelo menos 256 bits. |
| csrf_hash | bytea | — | Sim — NOT NULL | CHECK octet_length = 32 | Resumo do segredo CSRF separado do cookie HttpOnly. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| expira_em | timestamptz | — | Sim — NOT NULL | CHECK expira_em = criado_em + intervalo de 2 horas | Vencimento absoluto, sem renovação por atividade. |
| revogada_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Logout, troca de senha ou novo login. |
| ultimo_uso_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Metadado opcional, sem prolongar validade. |

**Regras e justificativa:**

- UNIQUE parcial em administradora_id quando revogada_em IS NULL; uma sessão expirada deve ser revogada na substituição.
- Validade exige ausência de revogação E instante atual estritamente anterior a expira_em; não usar now() no predicado do índice.

**Exemplo:** Login no celular revoga a sessão anterior do computador na mesma transação.

### Entidade: tokens_recuperacao_senha

Representa autorizações temporárias para redefinir a senha local.
Guarda hash, prazo e consumo; referencia administradora e não guarda o token em claro.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| administradora_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Conta cuja senha local poderá ser redefinida. |
| token_hash | bytea | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK octet_length = 32 | Resumo de token criptograficamente aleatório. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| expira_em | timestamptz | — | Sim — NOT NULL | CHECK expira_em = criado_em + intervalo de 15 minutos | Prazo absoluto. |
| usado_em | timestamptz | — | Não — NULL | CHECK NULL ou entre criado_em e expira_em, exclusivo no fim | Consumo único. |
| revogado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Invalidação antes do vencimento. |

**Regras e justificativa:**

- Consumo exige bloqueio da linha e condição usado_em IS NULL, revogado_em IS NULL e tempo válido.
- Troca de senha consome o token, revoga os demais tokens pendentes e todas as sessões, na mesma transação.

**Exemplo:** Link usado uma vez não pode redefinir a senha novamente.

### Domínio: Clientes

### Entidade: clientes

Representa a pessoa cliente, cuja identidade interna independe do telefone.
Guarda nome e situação cadastral; telefones e atendimentos são relacionados em tabelas próprias. Não possui FKs.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| nome | varchar(120) | — | Sim — NOT NULL | CHECK texto não vazio | Nome informado, com validação de tamanho. |
| ativa | boolean | — | Sim — NOT NULL | DEFAULT true | Desativar não elimina histórico. |
| bloqueio_reativacao | boolean | — | Sim — NOT NULL | DEFAULT false; CHECK bloqueio implica ativa = false | Impede reativação automática ou rotineira. |
| motivo_bloqueio | text | — | Não — NULL | CHECK obrigatório e não vazio quando bloqueio_reativacao = true | Justificativa restrita; minimizar dados pessoais. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração; não existe ON UPDATE automático de timestamp. |

**Regras e justificativa:**

- Não há telefone único nesta tabela: a titularidade do contato tem histórico próprio.
- Reativação é ação administrativa auditada. Bloqueio de segurança/privacidade exige resolução administrativa apropriada (D04), nunca simples novo formulário.

**Exemplo:** Cliente desativada conserva seus atendimentos e pode ter reativação validada por Vilma.

### Entidade: telefones_clientes

Representa o vínculo temporal entre um telefone normalizado e uma cliente.
Guarda titularidade atual e histórica; referencia clientes e, opcionalmente, a administradora que validou o vínculo.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| cliente_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Identifica a titular interna deste vínculo de contato. |
| telefone_normalizado | varchar(16) | UNIQUE parcial | Sim — NOT NULL | CHECK formato + seguido de 2 a 15 dígitos; unicidade apenas enquanto encerrado_em IS NULL | Contato canônico; formato não comprova posse. |
| iniciado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Início do vínculo conhecido. |
| encerrado_em | timestamptz | — | Não — NULL | CHECK NULL ou > iniciado_em | Fim da titularidade; linha não é sobrescrita. |
| validado_em | timestamptz | — | Não — NULL | CHECK par com validado_por_id; >= iniciado_em | Validação administrativa, sem presumir OTP. |
| validado_por_id | bigint | FK | Não — NULL | Sem DEFAULT | Responsável por validar troca ou titularidade do contato. |
| motivo_encerramento | text | — | Não — NULL | CHECK obrigatório quando encerrado_em não for NULL | Mudança de número/titularidade, sem expor a outra cliente. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- UNIQUE parcial adicional em cliente_id com encerrado_em IS NULL garante um contato principal atual por cliente, conforme D04 aprovada.
- UNIQUE (id, cliente_id) é alvo da FK composta de agendamentos; é índice adicional necessário para provar a titularidade referenciada.
- Novo vínculo encerra o anterior sem reatribuir os registros antigos; não reutilizar o mesmo id para outra titular.

**Exemplo:** Número transferido para outra pessoa gera outro vínculo, mantendo o telefone histórico do atendimento anterior.

### Domínio: Serviços

### Entidade: servicos

Representa o catálogo de serviços individuais ou combinados agendáveis.
Guarda nome, preço, duração e situação; não possui FKs. Agendamentos copiam os fatos históricos relevantes.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| nome | varchar(120) | — | Sim — NOT NULL | CHECK texto não vazio | Ex.: Mão ou Pé e Mão. |
| preco | numeric(12,2) | — | Sim — NOT NULL | CHECK finito e >= 0 | Preço vigente; zero depende de validação de política D03. |
| duracao_minutos | smallint | — | Sim — NOT NULL | CHECK > 0 | Duração real; não arredondar para múltiplo de 15. |
| ativo | boolean | — | Sim — NOT NULL | DEFAULT true | Disponibilidade para novos pedidos. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração; não existe ON UPDATE automático de timestamp. |

**Regras e justificativa:**

- Nome não é UNIQUE por presunção: variantes devem ser diferenciadas administrativamente.
- Duração é obrigatória, inclusive para combinados. Adicionais do protótipo não criam relação N:N nesta versão.

**Exemplo:** Pé e Mão é um único serviço com preço e duração próprios.

### Domínio: Agenda e disponibilidade

### Entidade: configuracao_agenda

Representa a configuração única da agenda de Vilma.
Guarda fuso e grade e serve de ponto estável de bloqueio transacional da agenda; não possui FKs.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| fuso_operacional | varchar(64) | — | Sim — NOT NULL | DEFAULT America/Sao_Paulo; CHECK igual a essa zona na V1 | Zona IANA da interpretação local. |
| grade_minutos | smallint | — | Sim — NOT NULL | DEFAULT 15; CHECK = 15 | Distância entre inícios candidatos. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração; não existe ON UPDATE automático de timestamp. |

**Regras e justificativa:**

- CHECK id = 1; linha criada por migração controlada, antes de qualquer operação de agenda.
- Bloquear esta linha serializa alterações curtas da agenda da única profissional; não criar tabela artificial de locks.

**Exemplo:** Uma confirmação e um bloqueio de horário concorrentes passam pela mesma configuração travada.

### Entidade: jornadas_semanais

Representa janelas contínuas de trabalho em cada dia da semana.
Guarda início e fim em minutos locais; referencia configuracao_agenda. Pausas são os espaços entre janelas.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| configuracao_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Jornada pertence à configuração única da profissional. |
| dia_semana | smallint | — | Sim — NOT NULL | CHECK entre 0 e 6; 0 = domingo | Dia local da semana. |
| inicio_minuto | smallint | — | Sim — NOT NULL | CHECK entre 0 e 1439 | Minutos após meia-noite local. |
| fim_minuto | smallint | — | Sim — NOT NULL | CHECK entre 1 e 1440; fim > início | 1440 representa o fim do dia. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração; não existe ON UPDATE automático de timestamp. |

**Regras e justificativa:**

- UNIQUE (configuracao_id, dia_semana, inicio_minuto, fim_minuto) evita repetição exata.
- Não aceitar janelas sobrepostas no mesmo dia: Flask verifica sob lock da configuração. Não é garantido por esse UNIQUE.
- Para jornada atravessando meia-noite, usar duas janelas; pausas não precisam de tabela própria.

**Exemplo:** Segunda pode ter janelas 09h–12h e 13h–18h, com almoço fora delas; valores são apenas exemplo.

### Entidade: bloqueios_agenda

Representa indisponibilidade excepcional de um dia ou intervalo.
Guarda instantes, motivo e revogação; referencia configuracao_agenda e administradora.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| configuracao_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Configuração afetada pelo bloqueio. |
| criado_por_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Administradora que criou a indisponibilidade. |
| inicio_em | timestamptz | — | Sim — NOT NULL | CHECK isfinite | Início inclusivo. |
| fim_em | timestamptz | — | Sim — NOT NULL | CHECK isfinite e > inicio_em | Fim exclusivo. |
| motivo | varchar(240) | — | Sim — NOT NULL | CHECK texto não vazio | Justificativa operacional mínima. |
| revogado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Desativação preservando a ocorrência. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração; não existe ON UPDATE automático de timestamp. |

**Regras e justificativa:**

- Bloqueios podem se sobrepor entre si sem criar inconsistência; a disponibilidade considera a união.
- Mudanças não cancelam atendimentos antigos automaticamente; conflitos são destacados para decisão (D06).

**Exemplo:** Uma ausência das 14h às 17h impede novos horários que atravessem esse período.

### Entidade: agendamentos

Representa o ciclo completo de uma solicitação, da pendência ao resultado do atendimento.
Guarda intervalo e snapshots do serviço; referencia cliente, telefone histórico, serviço, administradora e a si própria para reagendamento/conflito.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| cliente_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Cada pedido pertence a exatamente uma cliente. |
| telefone_cliente_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Contato associado ao pedido; FK composta também confere cliente_id. |
| servico_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Serviço único do catálogo que originou o pedido. |
| criado_por_id | bigint | FK | Não — NULL | Sem DEFAULT | Administradora na criação direta; NULL na solicitação pública. |
| anterior_id | bigint | FK; UNIQUE | Não — NULL | UNIQUE;  | Registro anterior de uma cadeia de reagendamento. |
| conflito_com_id | bigint | FK | Não — NULL | Sem DEFAULT | Confirmação que motivou a recusa automática deste pedido. |
| status | varchar(20) | — | Sim — NOT NULL | DEFAULT PENDENTE; CHECK conjunto AGENDA | Estado operacional, não financeiro. |
| origem | varchar(24) | — | Sim — NOT NULL | CHECK conjunto ORIGEM | Canal de criação. |
| nome_servico_historico | varchar(120) | — | Sim — NOT NULL | CHECK texto não vazio | Nome contratado, preservado. |
| preco_historico | numeric(12,2) | — | Sim — NOT NULL | CHECK finito e >= 0; imutável | Preço original do serviço no pedido; gratuito ainda depende de regra D03. |
| valor_ajustado | numeric(12,2) | — | Não — NULL | CHECK finito e >= 0; trio de metadados obrigatório se preenchido | Valor final contratado após desconto/acréscimo autorizado, separado do original. |
| justificativa_ajuste | text | — | Não — NULL | CHECK texto não vazio quando houver ajuste | Motivo obrigatório da autorização. |
| ajustado_por_id | bigint | FK | Não — NULL | Sem DEFAULT; preenchido com o ajuste | Administradora que autorizou o desconto/acréscimo. |
| ajustado_em | timestamptz | — | Não — NULL | CHECK NULL ou isfinite; preenchido com o ajuste | Instante da autorização, com histórico antes/depois na auditoria. |
| duracao_minutos | smallint | — | Sim — NOT NULL | CHECK > 0 | Duração contratada preservada. |
| inicio_em | timestamptz | — | Sim — NOT NULL | CHECK isfinite | Instante inicial, alinhado à grade local pelo Flask. |
| fim_em | timestamptz | — | Sim — NOT NULL | CHECK isfinite, > inicio_em e diferença = duração em minutos | Término real previsto, sem arredondamento. |
| periodo | tstzrange | — | Sim — NOT NULL | GENERATED ALWAYS, STORED: intervalo [inicio_em, fim_em) | Derivação imutável dos dois instantes; recebe EXCLUDE. |
| contato_previo_em | timestamptz | — | Não — NULL | CHECK NULL ou isfinite; revisão do contato no Flask | Declaração administrativa auditada de contato; não prova externa. |
| motivo_estado | text | — | Não — NULL | CHECK obrigatório e não vazio para RECUSADO, CANCELADO ou NAO_COMPARECEU | Motivo de recusa, cancelamento ou correção. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração; não existe ON UPDATE automático de timestamp. |

**Regras e justificativa:**

- UNIQUE parcial (cliente_id, servico_id, inicio_em) para status PENDENTE/CONFIRMADO: definição APROVADA de pedido ativo idêntico (D01).
- EXCLUDE GiST por periodo &&, somente status CONFIRMADO; não usa cliente como parte da exclusão.
- CHECK anterior_id e conflito_com_id diferentes do próprio id; impedir ciclos e alterações retrospectivas por trigger/Flask.
- FK composta (telefone_cliente_id, cliente_id) → telefones_clientes(id, cliente_id). Snapshot e início/fim são imutáveis após criação, ressalvada correção futura expressamente aprovada.
- UNIQUE em anterior_id permite 0 ou 1 sucessor direto e uma cadeia; cancelamento e recriação não sobrescrevem o anterior.
- valor_ajustado, justificativa_ajuste, ajustado_por_id e ajustado_em ficam todos NULL ou todos preenchidos. Valor contratado regular = valor_ajustado quando presente, senão preco_historico; não guardar desconto como alteração do snapshot.
- Bloquear agendamento ao ajustar e registrar autoria/motivo e antes/depois em auditoria. Recebimento integral regular corresponde ao contratado vigente; ajuste que gere diferença com dinheiro já recebido/devolvido depende das exceções D03/D05, sem inventar saldo parcial.
- CHECK em status CONFIRMADO exige contato_previo_em; motivo de conflito exige conflito_com_id e status RECUSADO. Trigger valida a confirmação causadora no instante da recusa, sem invalidar o vínculo se ela for cancelada depois.

**Exemplo:** Pedido das 14h por 50 minutos termina às 14h50; o próximo início de grade pode ser 15h.

### Entidade: links_privados_agendamento

Representa credenciais de posse para consulta mínima e cancelamento de um pedido.
Guarda hash para validação e cópia cifrada para compartilhamento administrativo posterior; referencia agendamentos.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno, sem função de segredo. |
| agendamento_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Cada link autoriza somente um pedido. |
| token_hash | bytea | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK octet_length = 32 | Hash de token aleatório de pelo menos 256 bits. |
| token_cifrado | bytea | — | Sim — NOT NULL | Criptografia autenticada; chave fora do PostgreSQL | Permite copiar o mesmo link depois, sem texto puro em repouso. |
| versao_chave | smallint | — | Sim — NOT NULL | CHECK > 0 | Identifica chave externa para rotação; não é a chave. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| expira_em | timestamptz | — | Sim — NOT NULL | 30 dias após fim previsto; conferido no Flask/trigger | Validade por pedido, não por cliente. |
| revogado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Revogação explícita. |

**Regras e justificativa:**

- UNIQUE parcial agendamento_id quando revogado_em IS NULL. Reemissão revoga o anterior, inclusive se já expirado.
- Reemitir não prolonga o prazo além de fim_em + 30 dias; negar emissão após esse limite.
- Não confundir validade com exclusão da linha. Revogar links não apaga atendimentos.

**Exemplo:** Vilma copia um link vigente; em vazamento, revoga e emite outro dentro da mesma validade.

### Domínio: Financeiro

### Entidade: categorias_despesas

Representa categorias personalizáveis para classificar despesas.
Guarda nome e situação cadastral; não possui FKs. Desativação não apaga despesas antigas.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| nome | varchar(80) | UNIQUE | Sim — NOT NULL | UNIQUE sobre lower(nome); CHECK texto não vazio | Categoria escolhida por Vilma. |
| ativa | boolean | — | Sim — NOT NULL | DEFAULT true | Uso em novas despesas. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração. |

**Regras e justificativa:**

- Categorias não são geradas a partir do estoque do protótipo.
- Categoria desativada continua referenciada por despesas históricas.

**Exemplo:** Vilma cria Material de consumo e depois desativa a categoria sem perder relatórios antigos.

### Entidade: recebimentos

Representa um recebimento integral efetivamente registrado e sua eventual realocação auditada.
Guarda fatos monetários originais e total devolvido controlado pelo banco; referencia agendamentos, administradora e recebimento substituído.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| agendamento_origem_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Pedido no qual o dinheiro foi originalmente registrado; imutável. |
| agendamento_creditado_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Pedido atualmente coberto pelo recebimento; inicia igual à origem. Realocação aprovada em D05, com exceções específicas pendentes. |
| registrado_por_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Responsável por declarar o recebimento real. |
| substitui_id | bigint | FK; UNIQUE | Não — NULL | UNIQUE;  | Recebimento incorreto substituído, sem apagar o original. |
| valor | numeric(12,2) | — | Sim — NOT NULL | CHECK finito e > 0 | Valor integral efetivamente recebido; preço original e contratado ajustado são distintos (D03). |
| forma | varchar(12) | — | Sim — NOT NULL | CHECK PIX, DINHEIRO, CREDITO ou DEBITO | Forma de recebimento; sem integração de cobrança. |
| data_recebimento | date | — | Sim — NOT NULL | CHECK isfinite | Dia civil efetivo do recebimento em America/Sao_Paulo. |
| total_reembolsado | numeric(12,2) | — | Sim — NOT NULL | DEFAULT 0; CHECK entre 0 e valor; escrita exclusiva por trigger | Acumulador transacional de reembolsos válidos. |
| anulado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Anulação por erro factual; não é devolução de dinheiro. |
| anulado_por_id | bigint | FK | Não — NULL | Sem DEFAULT | Responsável por corrigir o registro. |
| motivo_anulacao | text | — | Não — NULL | CHECK trio de anulação todo preenchido ou todo NULL; texto não vazio | Justificativa obrigatória na correção. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- UNIQUE parcial adicional (agendamento_origem_id) quando anulado_em IS NULL impede outro recebimento integral da mesma origem, inclusive após realocação.
- UNIQUE parcial (agendamento_creditado_id) quando anulado_em IS NULL: no máximo um recebimento integral válido por pedido.
- Origem, valor, data e forma não são sobrescritos. Correção anula fato incorreto e insere substituto em uma transação, com vínculo substitui_id.
- Realocação aprovada mantém agendamento_origem_id, exige mesma cliente, cadeia, ausência de recebimento no destino, valor contratado compatível e confirmação explícita. Diferenças de preço, devoluções anteriores e compensações dependem de regras específicas D03/D05.
- Trigger rejeita anulação/correção do recebimento enquanto total_reembolsado > 0; correções com devoluções exigem fluxo específico ainda pendente D03.
- Não existe tabela de receita duplicando este registro; entradas vêm diretamente dos recebimentos válidos.

**Exemplo:** R$ 80 recebidos por Pix geram uma entrada; reenvio da mesma ação não gera outra.

### Entidade: reembolsos

Representa devolução manual total ou parcial de dinheiro efetivamente recebido.
Guarda valor, data, justificativa e correções; referencia recebimentos, administradora e eventual reembolso substituído.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| recebimento_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Recebimento real que limita a soma das devoluções. |
| registrado_por_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Administradora que confirma a devolução. |
| substitui_id | bigint | FK; UNIQUE | Não — NULL | UNIQUE;  | Devolução lançada incorretamente e substituída. |
| valor | numeric(12,2) | — | Sim — NOT NULL | CHECK finito e > 0 | Valor efetivamente devolvido. |
| data_reembolso | date | — | Sim — NOT NULL | CHECK isfinite | Dia civil efetivo da devolução. |
| justificativa | text | — | Sim — NOT NULL | CHECK texto não vazio | Motivo obrigatório. |
| anulado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Anulação por erro factual; não é devolução de dinheiro. |
| anulado_por_id | bigint | FK | Não — NULL | Sem DEFAULT | Responsável por corrigir o registro. |
| motivo_anulacao | text | — | Não — NULL | CHECK trio de anulação todo preenchido ou todo NULL; texto não vazio | Justificativa obrigatória na correção. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- Trigger atualiza atomicamente o total_reembolsado do recebimento, incluindo diferenças de anulação/substituição; nunca comparar somente um SUM prévio no Flask.
- Imutáveis recebimento_id, valor e data após registro; mudança é anulação por erro + substituição. Substituto deve referir o mesmo recebimento.
- Devolução real não deve ser anulada para simular dinheiro que voltou ao caixa. Novo recebimento, se ocorrer, requer política aprovada D03.

**Exemplo:** Recebimento de R$ 100 admite devoluções de R$ 30 e R$ 70; uma terceira devolução positiva é rejeitada.

### Entidade: despesas

Representa saída operacional lançada manualmente, distinta de reembolso.
Guarda descrição, valor, data e correções; referencia categoria, administradora e eventual despesa substituída.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| categoria_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Classificação da saída; preservada mesmo se categoria for desativada. |
| registrado_por_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Responsável pelo lançamento. |
| substitui_id | bigint | FK; UNIQUE | Não — NULL | UNIQUE;  | Despesa incorreta substituída por esta linha. |
| descricao | varchar(240) | — | Sim — NOT NULL | CHECK texto não vazio | Finalidade da despesa. |
| valor | numeric(12,2) | — | Sim — NOT NULL | CHECK finito e > 0 | Valor efetivo, sem FLOAT. |
| data_despesa | date | — | Sim — NOT NULL | CHECK isfinite | Dia civil efetivo da despesa. |
| anulado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Anulação por erro factual; não é devolução de dinheiro. |
| anulado_por_id | bigint | FK | Não — NULL | Sem DEFAULT | Responsável por corrigir o registro. |
| motivo_anulacao | text | — | Não — NULL | CHECK trio de anulação todo preenchido ou todo NULL; texto não vazio | Justificativa obrigatória na correção. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- Nova despesa exige categoria ativa no Flask, sob lock da categoria; alteração concorrente de situação usa o mesmo lock.
- Correção preserva linha original e justificativa, sem editar os fatos originais ou apagar registro.

**Exemplo:** Compra de materiais é despesa; devolução a cliente é reembolso, não despesa genérica.

### Domínio: Notificações

### Entidade: notificacoes

Representa avisos internos destinados à administradora no painel.
Guarda tipo, referência e leitura; referencia administradora e, quando pertinente, agendamentos. Não comprova envio WhatsApp.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| administradora_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Destinatária autorizada do aviso. |
| agendamento_id | bigint | FK | Não — NULL | Sem DEFAULT | Pedido associado; ausente em aviso operacional geral. |
| tipo | varchar(32) | — | Sim — NOT NULL | CHECK NOVA_SOLICITACAO, CANCELAMENTO ou AVISO_OPERACIONAL | Categoria do aviso interno. |
| chave_evento | varchar(160) | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK texto não vazio | Identidade determinística do fato notificado. |
| lida_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Leitura do painel, sem marcar mensagem externa como lida. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- Nome e telefone da cliente são consultados sob autorização, não replicados no aviso.
- Uma chave de evento só produz uma notificação; novos eventos têm novas chaves.

**Exemplo:** Nova solicitação cria um aviso mesmo quando WhatsApp estiver indisponível.

### Domínio: Tarefas e automações

### Entidade: operacoes_idempotentes

Representa a identidade de uma operação com efeito para reconhecer retentativas.
Guarda chave, impressão do pedido, contexto público protegido e resultado mínimo; referencia opcionalmente administradora. Chave idempotente não é autorização.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| chave | uuid | UNIQUE composta | Sim — NOT NULL | Gerada pela origem antes do envio; sem DEFAULT que mude a cada retentativa | Identifica a intenção de operação. |
| escopo | varchar(80) | UNIQUE composta | Sim — NOT NULL | UNIQUE (escopo, chave); CHECK texto não vazio | Ex.: registrar_recebimento. |
| origem | varchar(24) | — | Sim — NOT NULL | CHECK conjunto ORIGEM | Canal, validado independentemente da chave. |
| administradora_id | bigint | FK | Não — NULL | Sem DEFAULT | Identidade autorizada para ações administrativas; NULL no público/automação. |
| hash_requisicao | bytea | — | Sim — NOT NULL | CHECK octet_length = 32 | Hash do escopo/payload canônico e identidade/contexto da operação. |
| contexto_publico_hash | bytea | — | Não — NULL | CHECK NULL ou 32 bytes; par com contexto_publico_expira_em | Hash do contexto opaco do navegador; exigido na criação pública recuperável. |
| contexto_publico_expira_em | timestamptz | — | Não — NULL | CHECK NULL ou finito e > criado_em; prazo curto a definir no API.md | Limite de recuperação daquela resposta pública, sem ampliar validade do link. |
| estado | varchar(20) | — | Sim — NOT NULL | CHECK EM_PROCESSAMENTO ou CONCLUIDA | Reserva e conclusão na mesma transação local curta. |
| resultado_minimo | jsonb | — | Não — NULL | Objeto validado; sem segredos ou corpo HTTP bruto | IDs e resultado seguro para repetir a resposta. |
| codigo_http | smallint | — | Não — NULL | CHECK NULL ou entre 100 e 599 | Quando a origem for HTTP. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| concluida_em | timestamptz | — | Não — NULL | CHECK par com estado CONCLUIDA; >= criado_em | Conclusão da operação local. |

**Regras e justificativa:**

- Mesma chave/escopo com hash diferente é conflito, não reaproveitamento de sucesso.
- Criação pública recuperável exige os dois campos de contexto; ações administrativas/automação não os usam. Contexto não é identidade da cliente nem sessão administrativa. Repetir resposta com link exige cookie validado, escopo/payload compatíveis, prazo vigente e link ainda utilizável (SEGURANCA.md SEG-API-004).
- Uma operação pode possuir muitos eventos de auditoria; EM_PROCESSAMENTO não deve ficar com efeitos parciais persistidos.
- Chaves financeiras não são descartadas após cinco minutos; política de retenção D08 considera replays e fatos históricos.

**Exemplo:** Duas requisições com a mesma chave de pagamento devolvem o mesmo identificador de recebimento.

### Entidade: tarefas

Representa trabalho persistente que não depende de uma aba aberta.
Guarda agendamento, estado, tentativas e lease de execução; referencia agendamentos quando a tarefa for daquele atendimento.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| agendamento_id | bigint | FK | Não — NULL | Sem DEFAULT | Atendimento que motiva a tarefa; NULL para processamento externo geral. |
| tipo | varchar(40) | — | Sim — NOT NULL | CHECK catálogo TAREFA | Tipo permitido; tipos WhatsApp só são usados na fase futura. |
| chave_deduplicacao | varchar(160) | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK texto não vazio | Identidade estável do trabalho lógico. |
| parametros | jsonb | — | Sim — NOT NULL | DEFAULT objeto vazio; esquema por tipo | Somente IDs e parâmetros permitidos, sem mídia ou credenciais. |
| status | varchar(20) | — | Sim — NOT NULL | DEFAULT PENDENTE; CHECK conjunto TAREFA_ESTADO | Ciclo da tarefa. |
| executar_em | timestamptz | — | Sim — NOT NULL | CHECK isfinite | Próximo instante elegível. |
| tentativas | integer | — | Sim — NOT NULL | DEFAULT 0; CHECK >= 0 | Contador incrementado em cada claim. |
| lease_token | uuid | — | Não — NULL | Par obrigatório com lease_ate somente em EM_EXECUCAO | Identifica a posse desta tentativa. |
| lease_ate | timestamptz | — | Não — NULL | CHECK NULL ou finito; prazo definido operacionalmente em D09 | Limite de posse, não garantia contra worker atrasado. |
| concluida_em | timestamptz | — | Não — NULL | CHECK quando CONCLUIDA; >= criado_em | Conclusão terminal. |
| ultimo_erro_codigo | varchar(80) | — | Não — NULL | Somente código seguro | Erro mais recente; eventos detalhados na auditoria. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração. |

**Regras e justificativa:**

- Claim com bloqueio de linha e SKIP LOCKED; retomar lease vencido não autoriza repetir efeito externo desconhecido.
- Finalização e efeitos locais exigem lease_token atual e idempotência do negócio; worker antigo não finaliza lease substituído.
- JSON não substitui FKs: agendamento é coluna própria; IDs externos no payload são revalidados no executor.

**Exemplo:** Após reinício, a tarefa de conclusão ainda existe e só altera um atendimento que continua confirmado e já terminou.

### Domínio: Auditoria

### Entidade: eventos_auditoria

Representa fatos auditáveis e mudanças de negócio ou segurança.
Guarda origem, resultado e recortes mínimos antes/depois; referencia administradora e operação idempotente quando existirem.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| administradora_id | bigint | FK | Não — NULL | Sem DEFAULT | Responsável humana; NULL para cliente, tentativa desconhecida ou automação. |
| operacao_id | bigint | FK | Não — NULL | Sem DEFAULT | Agrupa todos os efeitos de uma mesma operação. |
| origem | varchar(24) | — | Sim — NOT NULL | CHECK conjunto ORIGEM | Canal real, sem confiar no payload do navegador. |
| evento | varchar(80) | — | Sim — NOT NULL | CHECK texto não vazio; catálogo permitido no Flask | Ex.: AGENDAMENTO_CONFIRMADO. |
| recurso_tipo | varchar(80) | — | Sim — NOT NULL | CHECK catálogo no Flask | Nome lógico do recurso afetado. |
| recurso_id | bigint | — | Não — NULL | CHECK NULL ou > 0; deliberadamente não é FK polimórfica | Identificador contextual, sem promessa de referência universal. |
| resultado | varchar(16) | — | Sim — NOT NULL | CHECK SUCESSO, REJEITADO ou FALHA | Resultado do fato. |
| antes | jsonb | — | Não — NULL | Objeto mínimo e filtrado | Valores anteriores relevantes, sem tokens. |
| depois | jsonb | — | Não — NULL | Objeto mínimo e filtrado | Valores posteriores relevantes. |
| justificativa | text | — | Não — NULL | Obrigatória conforme a operação; texto mínimo | Motivo de correção, cancelamento ou recusa. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- recurso_tipo/recurso_id são contexto de log, não substituem as FKs das tabelas de negócio; nenhum relacionamento fictício aparece no DER.
- Inserção de eventos de sucesso deve compartilhar a transação do fato. Falha com rollback pode ser registrada em transação própria, sem declarar sucesso.
- Papel da aplicação não altera/apaga auditoria livremente; manutenção de retenção usa privilégio separado.

**Exemplo:** Confirmação e três recusas automáticas geram quatro eventos ligados à mesma operação.

### Domínio: Privacidade

### Entidade: consentimentos_comunicacao

Representa evidência de aceite operacional para um vínculo específico de telefone.
Guarda finalidade, versão do aviso e revogação; referencia telefones_clientes, cuja titularidade identifica a cliente.

**Fase:** Núcleo.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| telefone_cliente_id | bigint | FK | Sim — NOT NULL | Sem DEFAULT | Aceite pertence ao vínculo com a titular, não ao número para sempre. |
| finalidade | varchar(32) | — | Sim — NOT NULL | CHECK = WHATSAPP_OPERACIONAL | Não habilita publicidade. |
| versao_aviso | varchar(40) | — | Sim — NOT NULL | CHECK texto não vazio | Versão identificável do aviso apresentado. |
| texto_aceito | text | — | Sim — NOT NULL | CHECK texto não vazio; imutável | Evidência do texto efetivamente aceito. |
| origem | varchar(24) | — | Sim — NOT NULL | CHECK conjunto ORIGEM | Local onde ocorreu o aceite. |
| concedido_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Momento do aceite. |
| revogado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= concedido_em | Retirada do consentimento. |

**Regras e justificativa:**

- UNIQUE parcial (telefone_cliente_id, finalidade) quando revogado_em IS NULL. Nova concessão revoga a evidência anterior na mesma transação.
- Novo titular não herda consentimentos antigos; antes de enviar, revalidar titularidade e política aplicável.
- Base legal e texto final dependem de revisão D08; registrar aceite não torna todo tratamento automaticamente legítimo.

**Exemplo:** Troca de titularidade encerra o vínculo antigo e exige novo aceite para comunicações à nova pessoa.

### Domínio: WhatsApp e inteligência artificial

### Entidade: canais_whatsapp

Representa os três números configurados, com papéis distintos e sem segredos de API.
Guarda número e identificação de provedor; referencia administradora nos dois canais pessoais autorizados.

**Fase:** Integração futura.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| papel | varchar(24) | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK BUSINESS_COMANDOS, PESSOAL_ALERTAS ou BOT | Permissão estrutural do canal. |
| telefone_normalizado | varchar(16) | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK formato canônico de telefone | Número configurado por procedimento administrativo. |
| administradora_id | bigint | FK | Não — NULL | — | Obrigatória em BUSINESS_COMANDOS/PESSOAL_ALERTAS; NULL em BOT. |
| identificador_provedor | varchar(160) | UNIQUE | Não — NULL | UNIQUE; obrigatório no BOT habilitado | Phone number ID externo, sem token de API. |
| ativo | boolean | — | Sim — NOT NULL | DEFAULT false | Só habilitar após validação real. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração. |

**Regras e justificativa:**

- CHECK combina papel e presença/ausência de administradora_id; no máximo um número de cada papel.
- Mudanças de número/papel exigem reautenticação e invalidam ações/propostas pendentes na mesma transação; histórico fica na auditoria.
- Não guardar Meta App Secret, tokens de acesso nem chave Gemini.
- Unicidade dos três papéis limita a dois os vínculos administrativos na V1; o DER expressa a relação estrutural 1:N, refinada por esse CHECK/UNIQUE.

**Exemplo:** Canal pessoal recebe alertas, mas é rejeitado ao tentar iniciar interpretação de áudio administrativo.

### Entidade: eventos_whatsapp

Representa um evento mínimo de webhook já autenticado pela aplicação.
Guarda identidade de deduplicação e processamento; referencia o canal BOT, sem presumir que todo remetente seja cliente ou administradora.

**Fase:** Integração futura.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| canal_bot_id | bigint | FK | Sim — NOT NULL | — | Conta/número BOT ao qual o evento foi entregue; papel conferido no Flask/trigger. |
| chave_evento | varchar(240) | UNIQUE | Sim — NOT NULL | UNIQUE; chave canônica conforme tipo de evento | Distingue mensagem e cada mudança de status. |
| mensagem_provedor_id | varchar(240) | — | Não — NULL | Não é UNIQUE isoladamente | Mesmo id pode aparecer em enviado, entregue e lido. |
| tipo | varchar(20) | — | Sim — NOT NULL | CHECK MENSAGEM ou STATUS | Natureza do evento. |
| remetente_normalizado | varchar(16) | — | Não — NULL | CHECK NULL ou formato canônico | Identificador externo, não autenticação suficiente. |
| ocorrido_em | timestamptz | — | Não — NULL | CHECK NULL ou isfinite | Instante informado pelo provedor. |
| dados_minimos | jsonb | — | Sim — NOT NULL | DEFAULT objeto vazio; esquema e saneamento | Só campos indispensáveis; excluir tokens, corpo bruto, áudio e transcrição. |
| status | varchar(16) | — | Sim — NOT NULL | DEFAULT RECEBIDO; CHECK RECEBIDO, PROCESSADO, REJEITADO ou FALHOU | Processamento local. |
| processado_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Término local. |
| erro_codigo | varchar(80) | — | Não — NULL | Código seguro, sem corpo externo | Motivo técnico de falha/rejeição. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- Assinatura é verificada sobre corpo bruto ANTES de qualquer gravação, interpretação ou download; não gravar webhook inválido como evento confiável.
- Para status, chave inclui identidade da mensagem, categoria/status e identificador/instante pertinente; não deduplicar tudo apenas pelo message id.
- Referência externa não é FK do PostgreSQL. Correlacionar retornos com tentativas_mensagem, tolerando callback anterior à resposta HTTP.

**Exemplo:** Reentrega de um evento não cria outra proposta nem outro pagamento.

### Entidade: propostas_whatsapp

Representa uma operação administrativa proposta por áudio ou por decisão interativa.
Guarda parâmetros não confiáveis até validação, prazo e execução; referencia eventos, canal autorizado, agendamento opcional e operação idempotente.

**Fase:** Integração futura.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| evento_origem_id | bigint | FK; UNIQUE | Sim — NOT NULL | UNIQUE | Áudio ou primeira escolha interativa que iniciou a proposta. |
| canal_autor_id | bigint | FK | Sim — NOT NULL | — | Business para áudio; pessoal para decisão interativa. |
| agendamento_id | bigint | FK | Não — NULL | — | Pedido alvo quando já existe; NULL para criação ou outro módulo. |
| evento_confirmacao_id | bigint | FK; UNIQUE | Não — NULL | UNIQUE | Evento que confirmou a proposta específica. |
| operacao_id | bigint | FK; UNIQUE | Não — NULL | UNIQUE | Operação efetivamente executada após confirmação. |
| tipo | varchar(24) | — | Sim — NOT NULL | CHECK AUDIO ou DECISAO_INTERATIVA | Determina autorização do canal. |
| intencao | varchar(80) | — | Sim — NOT NULL | Lista explícita de intenções existentes no painel | Nunca SQL, URL de ferramenta ou código executável. |
| parametros | jsonb | — | Sim — NOT NULL | DEFAULT objeto vazio; validação por esquema | Proposta estruturada, não estado oficial de negócio. |
| status | varchar(28) | — | Sim — NOT NULL | CHECK AGUARDANDO_DADOS, AGUARDANDO_CONFIRMACAO, EXECUTADA, EXPIRADA, REJEITADA ou FALHOU | Ciclo da proposta. |
| proposta_em | timestamptz | — | Não — NULL | Par com expira_em; obrigatório quando pronta para confirmação | Marco local único de emissão/congelamento do resumo para primeiro envio; não é prova de entrega/leitura. |
| expira_em | timestamptz | — | Não — NULL | CHECK expira_em = proposta_em + intervalo de 5 minutos | Cinco minutos aprovados para áudio e decisão interativa; atraso/reenvio não renova (D09). |
| confirmada_em | timestamptz | — | Não — NULL | CHECK NULL ou >= proposta_em e < expira_em | Instante de aceitação válida pelo Flask. |
| erro_codigo | varchar(80) | — | Não — NULL | Código saneado | Falha sem transcrição integral. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração. |

**Regras e justificativa:**

- Estado EXECUTADA exige evento_confirmacao_id, operacao_id e confirmada_em; demais combinações são restringidas na implementação.
- Parâmetros ambíguos mantêm AGUARDANDO_DADOS; mudar dados após resumo invalida proposta/ações anteriores. Nova janela exige nova proposta identificável e resumo explícito, nunca apenas retry, callback ou reutilização de confirmação antiga.
- proposta_em é fixado ao congelar o resumo para primeiro envio e expira_em = proposta_em + 5min, inclusive no interativo. Tempo em fila/transporte reduz a janela; prazo não inicia de novo com aceitação, entrega ou leitura. Não enviar proposta já expirada; regras em SEGURANCA.md SEG-WA-005.
- Propostas JSON podem conter IDs ainda não validados: não são FKs nem autorização; execução resolve referências reais e valida cada FK do domínio.
- credenciais e exclusões irreversíveis não são intenções executáveis neste canal; fluxo encaminha ao painel.

**Exemplo:** Áudio para registrar pagamento gera resumo; somente a confirmação dentro de cinco minutos permite executar a regra financeira.

### Entidade: mensagens_whatsapp

Representa a intenção persistente de enviar uma mensagem, antes da chamada externa.
Guarda destino, finalidade e conteúdo cifrado mínimo; referencia canais, telefone de cliente, agendamento e proposta quando pertinentes.

**Fase:** Integração futura.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| canal_bot_id | bigint | FK | Sim — NOT NULL | — | Remetente BOT autorizado. |
| canal_destino_id | bigint | FK | Não — NULL | — | Número administrativo destinatário; exclusivo com telefone_cliente_id. |
| telefone_cliente_id | bigint | FK | Não — NULL | — | Vínculo de cliente destinatária; exclusivo com canal_destino_id. |
| agendamento_id | bigint | FK | Não — NULL | — | Pedido que fundamenta confirmação, recusa, cancelamento ou lembrete. |
| proposta_id | bigint | FK | Não — NULL | — | Proposta à qual o resumo/confirmação/resposta se refere. |
| finalidade | varchar(32) | — | Sim — NOT NULL | CHECK conjunto MENSAGEM_FINALIDADE | Restringe contexto e política de envio. |
| chave_deduplicacao | varchar(160) | UNIQUE | Sim — NOT NULL | UNIQUE; derivada do fato e finalidade, não da tentativa | Uma intenção de mensagem por fato lógico. |
| template_nome | varchar(160) | — | Não — NULL | Nome aprovado quando exigido pela Meta | Não presume aprovação ou gratuidade. |
| conteudo_cifrado | bytea | — | Não — NULL | Criptografia autenticada; par com versao_chave | Payload exato necessário ao envio, inclusive tokens de botões; eliminar após necessidade. |
| versao_chave | smallint | — | Não — NULL | CHECK NULL ou > 0; par com conteudo_cifrado | Chave externa, jamais armazenada aqui. |
| status | varchar(24) | — | Sim — NOT NULL | DEFAULT PENDENTE; CHECK conjunto MENSAGEM_ESTADO | Estado agregado, tolerante a callbacks fora de ordem. |
| enviar_em | timestamptz | — | Sim — NOT NULL | CHECK isfinite | Instante elegível; worker revalida as condições. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |
| atualizado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP; atualização pelo Flask | Última alteração. |

**Regras e justificativa:**

- CHECK exatamente um destinatário: canal_destino_id ou telefone_cliente_id. Eventos para clientes não apontam ficticiamente a canais administrativos.
- Botões estão em acoes_whatsapp; tentativas físicas estão em tentativas_mensagem. Esta tabela funciona como outbox da integração.
- Pedido e telefone devem corresponder à titularidade correta antes do envio; não redirecionar automaticamente para número novo/novo titular.
- Conteúdo só é decifrado no executor autorizado; payload cifrado não torna desnecessária a minimização e a política de descarte.

**Exemplo:** A confirmação grava uma intenção; uma tarefa envia depois do commit sem prender a transação da agenda.

### Entidade: acoes_whatsapp

Representa uma credencial opaca de ação de botão, limitada a mensagem, destino e operação.
Guarda hash, validade e consumo; referencia mensagens_whatsapp e o evento que consumiu a ação. O contexto vem da mensagem/proposta.

**Fase:** Integração futura.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| mensagem_id | bigint | FK | Sim — NOT NULL | — | Mensagem que define destinatário, pedido e proposta autorizados. |
| evento_consumo_id | bigint | FK; UNIQUE | Não — NULL | UNIQUE | Evento autenticado que consumiu esta ação. |
| token_hash | bytea | UNIQUE | Sim — NOT NULL | UNIQUE; CHECK octet_length = 32 | Token aleatório independente por botão; original somente no payload cifrado. |
| tipo | varchar(32) | — | Sim — NOT NULL | CHECK INICIAR_CONFIRMACAO, INICIAR_RECUSA, CONFIRMAR_PROPOSTA, REJEITAR_PROPOSTA ou CANCELAR_ATENDIMENTO | Operação específica permitida. |
| expira_em | timestamptz | — | Sim — NOT NULL | CHECK > criado_em; nunca além de expira_em da proposta, se houver | Prazo inicial dos botões D09. |
| consumida_em | timestamptz | — | Não — NULL | CHECK par com evento_consumo_id; >= criado_em e < expira_em | Uso único. |
| revogada_em | timestamptz | — | Não — NULL | CHECK NULL ou >= criado_em | Invalidação por nova proposta, mudança de canal ou segurança. |
| criado_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Instante de criação. |

**Regras e justificativa:**

- Um botão inicial de decisão apenas inicia proposta e segunda etapa. Não confirmar agendamento diretamente na primeira escolha.
- Autorizar destinatário derivado da mensagem e tipo da ação, revalidando webhook, canal e estado; telefone em texto não autoriza.
- Cancelamento de cliente aplica prazo conforme estado; segunda confirmação visual/interativa não contorna as regras de cancelamento.

**Exemplo:** Repetição do botão de confirmação consumido não executa novamente a operação.

### Entidade: tentativas_mensagem

Representa cada tentativa física de envio de uma intenção de mensagem.
Guarda correlação externa, resultado e erro mínimo; referencia mensagens_whatsapp. Diferencia falha comprovada de resultado desconhecido.

**Fase:** Integração futura.

| Atributo | Tipo PostgreSQL | Chave | Obrigatório | Restrições / padrão | Descrição |
|---|---|---|---|---|---|
| id | bigint | PK | Sim — NOT NULL | GENERATED ALWAYS AS IDENTITY; UNIQUE | Identificador interno. |
| mensagem_id | bigint | FK | Sim — NOT NULL | — | Intenção lógica à qual a tentativa pertence. |
| numero | integer | UNIQUE composta | Sim — NOT NULL | CHECK > 0; UNIQUE (mensagem_id, numero) | Ordem de tentativa, reservada sob lock. |
| correlacao | uuid | UNIQUE | Sim — NOT NULL | UNIQUE; gerada antes da chamada externa | Identidade local; não presume deduplicação pelo provedor. |
| provedor_mensagem_id | varchar(240) | UNIQUE | Não — NULL | UNIQUE quando presente | ID recebido da Meta para correlacionar callbacks. |
| status | varchar(16) | — | Sim — NOT NULL | CHECK INICIADA, ACEITA, FALHOU ou DESCONHECIDO | ACEITA não significa entregue. |
| iniciada_em | timestamptz | — | Sim — NOT NULL | DEFAULT CURRENT_TIMESTAMP | Commit anterior à chamada de rede. |
| finalizada_em | timestamptz | — | Não — NULL | CHECK NULL ou >= iniciada_em; exigida em estado terminal | Fim conhecido desta tentativa. |
| erro_codigo | varchar(80) | — | Não — NULL | Código saneado; não guardar respostas integrais | Erro para diagnóstico e política de retentativa. |

**Regras e justificativa:**

- Reserva do número sob lock da mensagem; no máximo uma tentativa INICIADA por mensagem via UNIQUE parcial.
- Se conexão cair após envio e não houver resposta, marcar DESCONHECIDO; reconciliar por callback/consulta possível ou análise humana, sem retry cego.
- Não prometer entrega externa exatamente uma vez: banco garante deduplicação local, mas chamada remota não participa da transação PostgreSQL.

**Exemplo:** Timeout após aceitação possível deixa resultado desconhecido; não dispara automaticamente uma segunda mensagem.

## 7. Relacionamentos e cardinalidades

Cada linha abaixo documenta uma FK real. A cardinalidade é lida como **pai → filhos** e **filho → pai**; o pai pode ainda não ter filhos. UNIQUE na FK limita um filho por pai; índices únicos parciais limitam apenas o subconjunto vigente e não eliminam o histórico 1:N.

Todas as FKs apontam para id, exceto a referência composta de contato. DELETE/UPDATE RESTRICT conserva história e proíbe mudar IDs. Uma FK opcional admite NULL, mas um valor preenchido deve existir; NULL não significa autorização dispensada.

| Tabela filha e atributo(s) FK | Tabela e coluna(s) referenciadas | Pai → filhos | Filho → pai | Obrigatória | DELETE | UPDATE | Justificativa |
|---|---|---|---|---|---|---|---|
| sessoes_administrativas.administradora_id | administradora(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Vincula cada sessão à única identidade autorizada. |
| tokens_recuperacao_senha.administradora_id | administradora(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Conta cuja senha local poderá ser redefinida. |
| telefones_clientes.cliente_id | clientes(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Identifica a titular interna deste vínculo de contato. |
| telefones_clientes.validado_por_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Responsável por validar troca ou titularidade do contato. |
| jornadas_semanais.configuracao_id | configuracao_agenda(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Jornada pertence à configuração única da profissional. |
| bloqueios_agenda.configuracao_id | configuracao_agenda(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Configuração afetada pelo bloqueio. |
| bloqueios_agenda.criado_por_id | administradora(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Administradora que criou a indisponibilidade. |
| agendamentos.cliente_id | clientes(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Cada pedido pertence a exatamente uma cliente. |
| agendamentos.telefone_cliente_id, cliente_id | telefones_clientes(id, cliente_id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Contato associado ao pedido; FK composta também confere cliente_id. |
| agendamentos.servico_id | servicos(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Serviço único do catálogo que originou o pedido. |
| agendamentos.criado_por_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Administradora na criação direta; NULL na solicitação pública. |
| agendamentos.ajustado_por_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Autora do desconto/acréscimo autorizado, com justificativa e histórico. |
| agendamentos.anterior_id | agendamentos(id) | 0..1 | 0..1 | Não | RESTRICT | RESTRICT | Registro anterior de uma cadeia de reagendamento. |
| agendamentos.conflito_com_id | agendamentos(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Confirmação que motivou a recusa automática deste pedido. |
| links_privados_agendamento.agendamento_id | agendamentos(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Cada link autoriza somente um pedido. |
| recebimentos.agendamento_origem_id | agendamentos(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Pedido no qual o dinheiro foi originalmente registrado; imutável. |
| recebimentos.agendamento_creditado_id | agendamentos(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Pedido atualmente coberto pelo recebimento; inicia igual à origem. Realocação aprovada em D05, com exceções específicas pendentes. |
| recebimentos.registrado_por_id | administradora(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Responsável por declarar o recebimento real. |
| recebimentos.substitui_id | recebimentos(id) | 0..1 | 0..1 | Não | RESTRICT | RESTRICT | Recebimento incorreto substituído, sem apagar o original. |
| recebimentos.anulado_por_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Responsável por corrigir o registro. |
| reembolsos.recebimento_id | recebimentos(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Recebimento real que limita a soma das devoluções. |
| reembolsos.registrado_por_id | administradora(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Administradora que confirma a devolução. |
| reembolsos.substitui_id | reembolsos(id) | 0..1 | 0..1 | Não | RESTRICT | RESTRICT | Devolução lançada incorretamente e substituída. |
| reembolsos.anulado_por_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Responsável por corrigir o registro. |
| despesas.categoria_id | categorias_despesas(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Classificação da saída; preservada mesmo se categoria for desativada. |
| despesas.registrado_por_id | administradora(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Responsável pelo lançamento. |
| despesas.substitui_id | despesas(id) | 0..1 | 0..1 | Não | RESTRICT | RESTRICT | Despesa incorreta substituída por esta linha. |
| despesas.anulado_por_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Responsável por corrigir o registro. |
| notificacoes.administradora_id | administradora(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Destinatária autorizada do aviso. |
| notificacoes.agendamento_id | agendamentos(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Pedido associado; ausente em aviso operacional geral. |
| operacoes_idempotentes.administradora_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Identidade autorizada para ações administrativas; NULL no público/automação. |
| eventos_auditoria.administradora_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Responsável humana; NULL para cliente, tentativa desconhecida ou automação. |
| eventos_auditoria.operacao_id | operacoes_idempotentes(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Agrupa todos os efeitos de uma mesma operação. |
| consentimentos_comunicacao.telefone_cliente_id | telefones_clientes(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Aceite pertence ao vínculo com a titular, não ao número para sempre. |
| tarefas.agendamento_id | agendamentos(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Atendimento que motiva a tarefa; NULL para processamento externo geral. |
| canais_whatsapp.administradora_id | administradora(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Obrigatória em BUSINESS_COMANDOS/PESSOAL_ALERTAS; NULL em BOT. |
| eventos_whatsapp.canal_bot_id | canais_whatsapp(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Conta/número BOT ao qual o evento foi entregue; papel conferido no Flask/trigger. |
| propostas_whatsapp.evento_origem_id | eventos_whatsapp(id) | 0..1 | 1 | Sim | RESTRICT | RESTRICT | Áudio ou primeira escolha interativa que iniciou a proposta. |
| propostas_whatsapp.canal_autor_id | canais_whatsapp(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Business para áudio; pessoal para decisão interativa. |
| propostas_whatsapp.agendamento_id | agendamentos(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Pedido alvo quando já existe; NULL para criação ou outro módulo. |
| propostas_whatsapp.evento_confirmacao_id | eventos_whatsapp(id) | 0..1 | 0..1 | Não | RESTRICT | RESTRICT | Evento que confirmou a proposta específica. |
| propostas_whatsapp.operacao_id | operacoes_idempotentes(id) | 0..1 | 0..1 | Não | RESTRICT | RESTRICT | Operação efetivamente executada após confirmação. |
| mensagens_whatsapp.canal_bot_id | canais_whatsapp(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Remetente BOT autorizado. |
| mensagens_whatsapp.canal_destino_id | canais_whatsapp(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Número administrativo destinatário; exclusivo com telefone_cliente_id. |
| mensagens_whatsapp.telefone_cliente_id | telefones_clientes(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Vínculo de cliente destinatária; exclusivo com canal_destino_id. |
| mensagens_whatsapp.agendamento_id | agendamentos(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Pedido que fundamenta confirmação, recusa, cancelamento ou lembrete. |
| mensagens_whatsapp.proposta_id | propostas_whatsapp(id) | 0..N | 0..1 | Não | RESTRICT | RESTRICT | Proposta à qual o resumo/confirmação/resposta se refere. |
| acoes_whatsapp.mensagem_id | mensagens_whatsapp(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Mensagem que define destinatário, pedido e proposta autorizados. |
| acoes_whatsapp.evento_consumo_id | eventos_whatsapp(id) | 0..1 | 0..1 | Não | RESTRICT | RESTRICT | Evento autenticado que consumiu esta ação. |
| tentativas_mensagem.mensagem_id | mensagens_whatsapp(id) | 0..N | 1 | Sim | RESTRICT | RESTRICT | Intenção lógica à qual a tentativa pertence. |

**Leitura prática:** uma cliente pode ter zero ou vários agendamentos, mas cada agendamento pertence obrigatoriamente a uma única cliente. Um recebimento pode ter zero ou vários reembolsos, e cada reembolso pertence a exatamente um recebimento. Um agendamento pode ter zero ou muitos links históricos, mas apenas um não revogado. Uma proposta pertence a exatamente um evento de origem; esse evento pode não gerar proposta ou gerar apenas uma.

**1:1 e opcionais:** anterior_id e substitui_id admitem NULL e são UNIQUE. Isso permite cadeias, não obriga criar sucessor/substituto. operacao_id de proposta é opcional e UNIQUE: uma operação executada pode estar vinculada a no máximo uma proposta nessa função. Não confundir com os muitos eventos de auditoria da mesma operação.

**Associações e referências externas:** agendamentos materializa cliente–serviço ao longo do tempo; telefones_clientes preserva a associação de titularidade. Ids da Meta não têm FK para um banco remoto. recurso_id da auditoria e parâmetros de propostas/tarefas são contextuais, não FKs fictícias.

**História e privacidade:** um vínculo antigo de telefone continua apontando à mesma cliente. O agendamento guarda sua cliente e o vínculo de contato; a FK composta impede ligar o contato de outra cliente. Não existe cascata que apague despesas por categoria inativa, atendimento por serviço inativo ou receita por cancelamento.

## 8. Diagrama Entidade-Relacionamento (DER)

O geral inclui todas as 26 entidades, inclusive as futuras. Os dez recortes por domínio repetem os mesmos atributos e mostram apenas relações internas ao recorte; relações externas continuam no §7 e no geral. Uma tabela sem aresta no recorte não significa ausência de FKs.

**Legenda:** `||` = exatamente um; `|o` à esquerda/`o|` à direita = zero ou um; `o{` = zero ou muitos. Linhas pontilhadas são relações não identificadoras: cada filho tem PK própria. Obrigatoriedade está no marcador da FK, não no estilo da linha. Os máximos parciais (ex.: apenas um link vigente) e restrições compostas estão no dicionário, pois Mermaid não representa todo CHECK/predicado. Sintaxe baseada na [documentação Mermaid ER](https://mermaid.js.org/syntax/entityRelationshipDiagram.html).

Nos diagramas, `varchar_120` equivale a `varchar(120)` e `numeric_12_2` a `numeric(12,2)`; são rótulos gráficos, não tipos SQL novos. PK/FK/UK indicam chaves; unicidade composta ou parcial aparece em comentário e é detalhada no dicionário, sem declarar que cada componente sozinho é único. NULL/NOT NULL também aparece em cada atributo.

### 8.1 DER geral

```mermaid
erDiagram
    administradora {
        bigint id PK "NOT NULL"
        varchar_120 nome "NOT NULL"
        varchar_254 email UK "NOT NULL"
        text senha_hash "NOT NULL"
        varchar_255 google_sub UK "NULL"
        boolean ativa "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    sessoes_administrativas {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NOT NULL"
        bytea token_hash UK "NOT NULL"
        bytea csrf_hash "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz revogada_em "NULL"
        timestamptz ultimo_uso_em "NULL"
    }
    tokens_recuperacao_senha {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NOT NULL"
        bytea token_hash UK "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz usado_em "NULL"
        timestamptz revogado_em "NULL"
    }
    clientes {
        bigint id PK "NOT NULL"
        varchar_120 nome "NOT NULL"
        boolean ativa "NOT NULL"
        boolean bloqueio_reativacao "NOT NULL"
        text motivo_bloqueio "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    telefones_clientes {
        bigint id PK "NOT NULL"
        bigint cliente_id FK "NOT NULL"
        varchar_16 telefone_normalizado "NOT NULL; UNIQUE parcial"
        timestamptz iniciado_em "NOT NULL"
        timestamptz encerrado_em "NULL"
        timestamptz validado_em "NULL"
        bigint validado_por_id FK "NULL"
        text motivo_encerramento "NULL"
        timestamptz criado_em "NOT NULL"
    }
    servicos {
        bigint id PK "NOT NULL"
        varchar_120 nome "NOT NULL"
        numeric_12_2 preco "NOT NULL"
        smallint duracao_minutos "NOT NULL"
        boolean ativo "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    configuracao_agenda {
        bigint id PK "NOT NULL"
        varchar_64 fuso_operacional "NOT NULL"
        smallint grade_minutos "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    jornadas_semanais {
        bigint id PK "NOT NULL"
        bigint configuracao_id FK "NOT NULL"
        smallint dia_semana "NOT NULL"
        smallint inicio_minuto "NOT NULL"
        smallint fim_minuto "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    bloqueios_agenda {
        bigint id PK "NOT NULL"
        bigint configuracao_id FK "NOT NULL"
        bigint criado_por_id FK "NOT NULL"
        timestamptz inicio_em "NOT NULL"
        timestamptz fim_em "NOT NULL"
        varchar_240 motivo "NOT NULL"
        timestamptz revogado_em "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    agendamentos {
        bigint id PK "NOT NULL"
        bigint cliente_id FK "NOT NULL"
        bigint telefone_cliente_id FK "NOT NULL"
        bigint servico_id FK "NOT NULL"
        bigint criado_por_id FK "NULL"
        bigint anterior_id FK, UK "NULL"
        bigint conflito_com_id FK "NULL"
        varchar_20 status "NOT NULL"
        varchar_24 origem "NOT NULL"
        varchar_120 nome_servico_historico "NOT NULL"
        numeric_12_2 preco_historico "NOT NULL"
        numeric_12_2 valor_ajustado "NULL"
        text justificativa_ajuste "NULL"
        bigint ajustado_por_id FK "NULL"
        timestamptz ajustado_em "NULL"
        smallint duracao_minutos "NOT NULL"
        timestamptz inicio_em "NOT NULL"
        timestamptz fim_em "NOT NULL"
        tstzrange periodo "NOT NULL"
        timestamptz contato_previo_em "NULL"
        text motivo_estado "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    links_privados_agendamento {
        bigint id PK "NOT NULL"
        bigint agendamento_id FK "NOT NULL"
        bytea token_hash UK "NOT NULL"
        bytea token_cifrado "NOT NULL"
        smallint versao_chave "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz revogado_em "NULL"
    }
    categorias_despesas {
        bigint id PK "NOT NULL"
        varchar_80 nome UK "NOT NULL"
        boolean ativa "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    recebimentos {
        bigint id PK "NOT NULL"
        bigint agendamento_origem_id FK "NOT NULL"
        bigint agendamento_creditado_id FK "NOT NULL"
        bigint registrado_por_id FK "NOT NULL"
        bigint substitui_id FK, UK "NULL"
        numeric_12_2 valor "NOT NULL"
        varchar_12 forma "NOT NULL"
        date data_recebimento "NOT NULL"
        numeric_12_2 total_reembolsado "NOT NULL"
        timestamptz anulado_em "NULL"
        bigint anulado_por_id FK "NULL"
        text motivo_anulacao "NULL"
        timestamptz criado_em "NOT NULL"
    }
    reembolsos {
        bigint id PK "NOT NULL"
        bigint recebimento_id FK "NOT NULL"
        bigint registrado_por_id FK "NOT NULL"
        bigint substitui_id FK, UK "NULL"
        numeric_12_2 valor "NOT NULL"
        date data_reembolso "NOT NULL"
        text justificativa "NOT NULL"
        timestamptz anulado_em "NULL"
        bigint anulado_por_id FK "NULL"
        text motivo_anulacao "NULL"
        timestamptz criado_em "NOT NULL"
    }
    despesas {
        bigint id PK "NOT NULL"
        bigint categoria_id FK "NOT NULL"
        bigint registrado_por_id FK "NOT NULL"
        bigint substitui_id FK, UK "NULL"
        varchar_240 descricao "NOT NULL"
        numeric_12_2 valor "NOT NULL"
        date data_despesa "NOT NULL"
        timestamptz anulado_em "NULL"
        bigint anulado_por_id FK "NULL"
        text motivo_anulacao "NULL"
        timestamptz criado_em "NOT NULL"
    }
    notificacoes {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NOT NULL"
        bigint agendamento_id FK "NULL"
        varchar_32 tipo "NOT NULL"
        varchar_160 chave_evento UK "NOT NULL"
        timestamptz lida_em "NULL"
        timestamptz criado_em "NOT NULL"
    }
    operacoes_idempotentes {
        bigint id PK "NOT NULL"
        uuid chave "NOT NULL; UNIQUE composta"
        varchar_80 escopo "NOT NULL; UNIQUE composta"
        varchar_24 origem "NOT NULL"
        bigint administradora_id FK "NULL"
        bytea hash_requisicao "NOT NULL"
        bytea contexto_publico_hash "NULL"
        timestamptz contexto_publico_expira_em "NULL"
        varchar_20 estado "NOT NULL"
        jsonb resultado_minimo "NULL"
        smallint codigo_http "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz concluida_em "NULL"
    }
    eventos_auditoria {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NULL"
        bigint operacao_id FK "NULL"
        varchar_24 origem "NOT NULL"
        varchar_80 evento "NOT NULL"
        varchar_80 recurso_tipo "NOT NULL"
        bigint recurso_id "NULL"
        varchar_16 resultado "NOT NULL"
        jsonb antes "NULL"
        jsonb depois "NULL"
        text justificativa "NULL"
        timestamptz criado_em "NOT NULL"
    }
    consentimentos_comunicacao {
        bigint id PK "NOT NULL"
        bigint telefone_cliente_id FK "NOT NULL"
        varchar_32 finalidade "NOT NULL"
        varchar_40 versao_aviso "NOT NULL"
        text texto_aceito "NOT NULL"
        varchar_24 origem "NOT NULL"
        timestamptz concedido_em "NOT NULL"
        timestamptz revogado_em "NULL"
    }
    tarefas {
        bigint id PK "NOT NULL"
        bigint agendamento_id FK "NULL"
        varchar_40 tipo "NOT NULL"
        varchar_160 chave_deduplicacao UK "NOT NULL"
        jsonb parametros "NOT NULL"
        varchar_20 status "NOT NULL"
        timestamptz executar_em "NOT NULL"
        integer tentativas "NOT NULL"
        uuid lease_token "NULL"
        timestamptz lease_ate "NULL"
        timestamptz concluida_em "NULL"
        varchar_80 ultimo_erro_codigo "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    canais_whatsapp {
        bigint id PK "NOT NULL"
        varchar_24 papel UK "NOT NULL"
        varchar_16 telefone_normalizado UK "NOT NULL"
        bigint administradora_id FK "NULL"
        varchar_160 identificador_provedor UK "NULL"
        boolean ativo "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    eventos_whatsapp {
        bigint id PK "NOT NULL"
        bigint canal_bot_id FK "NOT NULL"
        varchar_240 chave_evento UK "NOT NULL"
        varchar_240 mensagem_provedor_id "NULL"
        varchar_20 tipo "NOT NULL"
        varchar_16 remetente_normalizado "NULL"
        timestamptz ocorrido_em "NULL"
        jsonb dados_minimos "NOT NULL"
        varchar_16 status "NOT NULL"
        timestamptz processado_em "NULL"
        varchar_80 erro_codigo "NULL"
        timestamptz criado_em "NOT NULL"
    }
    propostas_whatsapp {
        bigint id PK "NOT NULL"
        bigint evento_origem_id FK, UK "NOT NULL"
        bigint canal_autor_id FK "NOT NULL"
        bigint agendamento_id FK "NULL"
        bigint evento_confirmacao_id FK, UK "NULL"
        bigint operacao_id FK, UK "NULL"
        varchar_24 tipo "NOT NULL"
        varchar_80 intencao "NOT NULL"
        jsonb parametros "NOT NULL"
        varchar_28 status "NOT NULL"
        timestamptz proposta_em "NULL"
        timestamptz expira_em "NULL"
        timestamptz confirmada_em "NULL"
        varchar_80 erro_codigo "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    mensagens_whatsapp {
        bigint id PK "NOT NULL"
        bigint canal_bot_id FK "NOT NULL"
        bigint canal_destino_id FK "NULL"
        bigint telefone_cliente_id FK "NULL"
        bigint agendamento_id FK "NULL"
        bigint proposta_id FK "NULL"
        varchar_32 finalidade "NOT NULL"
        varchar_160 chave_deduplicacao UK "NOT NULL"
        varchar_160 template_nome "NULL"
        bytea conteudo_cifrado "NULL"
        smallint versao_chave "NULL"
        varchar_24 status "NOT NULL"
        timestamptz enviar_em "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    acoes_whatsapp {
        bigint id PK "NOT NULL"
        bigint mensagem_id FK "NOT NULL"
        bigint evento_consumo_id FK, UK "NULL"
        bytea token_hash UK "NOT NULL"
        varchar_32 tipo "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz consumida_em "NULL"
        timestamptz revogada_em "NULL"
        timestamptz criado_em "NOT NULL"
    }
    tentativas_mensagem {
        bigint id PK "NOT NULL"
        bigint mensagem_id FK "NOT NULL"
        integer numero "NOT NULL; UNIQUE composta"
        uuid correlacao UK "NOT NULL"
        varchar_240 provedor_mensagem_id UK "NULL"
        varchar_16 status "NOT NULL"
        timestamptz iniciada_em "NOT NULL"
        timestamptz finalizada_em "NULL"
        varchar_80 erro_codigo "NULL"
    }
    administradora ||..o{ sessoes_administrativas : "administradora_id"
    administradora ||..o{ tokens_recuperacao_senha : "administradora_id"
    clientes ||..o{ telefones_clientes : "cliente_id"
    administradora |o..o{ telefones_clientes : "validado_por_id"
    configuracao_agenda ||..o{ jornadas_semanais : "configuracao_id"
    configuracao_agenda ||..o{ bloqueios_agenda : "configuracao_id"
    administradora ||..o{ bloqueios_agenda : "criado_por_id"
    clientes ||..o{ agendamentos : "cliente_id"
    telefones_clientes ||..o{ agendamentos : "telefone_cliente_id"
    servicos ||..o{ agendamentos : "servico_id"
    administradora |o..o{ agendamentos : "criado_por_id"
    agendamentos |o..o| agendamentos : "anterior_id"
    agendamentos |o..o{ agendamentos : "conflito_com_id"
    agendamentos ||..o{ links_privados_agendamento : "agendamento_id"
    agendamentos ||..o{ recebimentos : "agendamento_origem_id"
    agendamentos ||..o{ recebimentos : "agendamento_creditado_id"
    administradora ||..o{ recebimentos : "registrado_por_id"
    recebimentos |o..o| recebimentos : "substitui_id"
    administradora |o..o{ recebimentos : "anulado_por_id"
    recebimentos ||..o{ reembolsos : "recebimento_id"
    administradora ||..o{ reembolsos : "registrado_por_id"
    reembolsos |o..o| reembolsos : "substitui_id"
    administradora |o..o{ reembolsos : "anulado_por_id"
    categorias_despesas ||..o{ despesas : "categoria_id"
    administradora ||..o{ despesas : "registrado_por_id"
    despesas |o..o| despesas : "substitui_id"
    administradora |o..o{ despesas : "anulado_por_id"
    administradora ||..o{ notificacoes : "administradora_id"
    agendamentos |o..o{ notificacoes : "agendamento_id"
    administradora |o..o{ operacoes_idempotentes : "administradora_id"
    administradora |o..o{ eventos_auditoria : "administradora_id"
    operacoes_idempotentes |o..o{ eventos_auditoria : "operacao_id"
    telefones_clientes ||..o{ consentimentos_comunicacao : "telefone_cliente_id"
    agendamentos |o..o{ tarefas : "agendamento_id"
    administradora |o..o{ canais_whatsapp : "administradora_id"
    canais_whatsapp ||..o{ eventos_whatsapp : "canal_bot_id"
    eventos_whatsapp ||..o| propostas_whatsapp : "evento_origem_id"
    canais_whatsapp ||..o{ propostas_whatsapp : "canal_autor_id"
    agendamentos |o..o{ propostas_whatsapp : "agendamento_id"
    eventos_whatsapp |o..o| propostas_whatsapp : "evento_confirmacao_id"
    operacoes_idempotentes |o..o| propostas_whatsapp : "operacao_id"
    canais_whatsapp ||..o{ mensagens_whatsapp : "canal_bot_id"
    canais_whatsapp |o..o{ mensagens_whatsapp : "canal_destino_id"
    telefones_clientes |o..o{ mensagens_whatsapp : "telefone_cliente_id"
    agendamentos |o..o{ mensagens_whatsapp : "agendamento_id"
    propostas_whatsapp |o..o{ mensagens_whatsapp : "proposta_id"
    mensagens_whatsapp ||..o{ acoes_whatsapp : "mensagem_id"
    eventos_whatsapp |o..o| acoes_whatsapp : "evento_consumo_id"
    mensagens_whatsapp ||..o{ tentativas_mensagem : "mensagem_id"
    administradora |o..o{ agendamentos : "ajustado_por_id"
```

### 8.2 Autenticação e segurança

```mermaid
erDiagram
    administradora {
        bigint id PK "NOT NULL"
        varchar_120 nome "NOT NULL"
        varchar_254 email UK "NOT NULL"
        text senha_hash "NOT NULL"
        varchar_255 google_sub UK "NULL"
        boolean ativa "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    sessoes_administrativas {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NOT NULL"
        bytea token_hash UK "NOT NULL"
        bytea csrf_hash "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz revogada_em "NULL"
        timestamptz ultimo_uso_em "NULL"
    }
    tokens_recuperacao_senha {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NOT NULL"
        bytea token_hash UK "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz usado_em "NULL"
        timestamptz revogado_em "NULL"
    }
    administradora ||..o{ sessoes_administrativas : "administradora_id"
    administradora ||..o{ tokens_recuperacao_senha : "administradora_id"
```

### 8.3 Clientes

```mermaid
erDiagram
    clientes {
        bigint id PK "NOT NULL"
        varchar_120 nome "NOT NULL"
        boolean ativa "NOT NULL"
        boolean bloqueio_reativacao "NOT NULL"
        text motivo_bloqueio "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    telefones_clientes {
        bigint id PK "NOT NULL"
        bigint cliente_id FK "NOT NULL"
        varchar_16 telefone_normalizado "NOT NULL; UNIQUE parcial"
        timestamptz iniciado_em "NOT NULL"
        timestamptz encerrado_em "NULL"
        timestamptz validado_em "NULL"
        bigint validado_por_id FK "NULL"
        text motivo_encerramento "NULL"
        timestamptz criado_em "NOT NULL"
    }
    clientes ||..o{ telefones_clientes : "cliente_id"
```

### 8.4 Serviços

```mermaid
erDiagram
    servicos {
        bigint id PK "NOT NULL"
        varchar_120 nome "NOT NULL"
        numeric_12_2 preco "NOT NULL"
        smallint duracao_minutos "NOT NULL"
        boolean ativo "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
```

### 8.5 Agenda e disponibilidade

```mermaid
erDiagram
    configuracao_agenda {
        bigint id PK "NOT NULL"
        varchar_64 fuso_operacional "NOT NULL"
        smallint grade_minutos "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    jornadas_semanais {
        bigint id PK "NOT NULL"
        bigint configuracao_id FK "NOT NULL"
        smallint dia_semana "NOT NULL"
        smallint inicio_minuto "NOT NULL"
        smallint fim_minuto "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    bloqueios_agenda {
        bigint id PK "NOT NULL"
        bigint configuracao_id FK "NOT NULL"
        bigint criado_por_id FK "NOT NULL"
        timestamptz inicio_em "NOT NULL"
        timestamptz fim_em "NOT NULL"
        varchar_240 motivo "NOT NULL"
        timestamptz revogado_em "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    agendamentos {
        bigint id PK "NOT NULL"
        bigint cliente_id FK "NOT NULL"
        bigint telefone_cliente_id FK "NOT NULL"
        bigint servico_id FK "NOT NULL"
        bigint criado_por_id FK "NULL"
        bigint anterior_id FK, UK "NULL"
        bigint conflito_com_id FK "NULL"
        varchar_20 status "NOT NULL"
        varchar_24 origem "NOT NULL"
        varchar_120 nome_servico_historico "NOT NULL"
        numeric_12_2 preco_historico "NOT NULL"
        numeric_12_2 valor_ajustado "NULL"
        text justificativa_ajuste "NULL"
        bigint ajustado_por_id FK "NULL"
        timestamptz ajustado_em "NULL"
        smallint duracao_minutos "NOT NULL"
        timestamptz inicio_em "NOT NULL"
        timestamptz fim_em "NOT NULL"
        tstzrange periodo "NOT NULL"
        timestamptz contato_previo_em "NULL"
        text motivo_estado "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    links_privados_agendamento {
        bigint id PK "NOT NULL"
        bigint agendamento_id FK "NOT NULL"
        bytea token_hash UK "NOT NULL"
        bytea token_cifrado "NOT NULL"
        smallint versao_chave "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz revogado_em "NULL"
    }
    configuracao_agenda ||..o{ jornadas_semanais : "configuracao_id"
    configuracao_agenda ||..o{ bloqueios_agenda : "configuracao_id"
    agendamentos |o..o| agendamentos : "anterior_id"
    agendamentos |o..o{ agendamentos : "conflito_com_id"
    agendamentos ||..o{ links_privados_agendamento : "agendamento_id"
```

### 8.6 Financeiro

```mermaid
erDiagram
    categorias_despesas {
        bigint id PK "NOT NULL"
        varchar_80 nome UK "NOT NULL"
        boolean ativa "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    recebimentos {
        bigint id PK "NOT NULL"
        bigint agendamento_origem_id FK "NOT NULL"
        bigint agendamento_creditado_id FK "NOT NULL"
        bigint registrado_por_id FK "NOT NULL"
        bigint substitui_id FK, UK "NULL"
        numeric_12_2 valor "NOT NULL"
        varchar_12 forma "NOT NULL"
        date data_recebimento "NOT NULL"
        numeric_12_2 total_reembolsado "NOT NULL"
        timestamptz anulado_em "NULL"
        bigint anulado_por_id FK "NULL"
        text motivo_anulacao "NULL"
        timestamptz criado_em "NOT NULL"
    }
    reembolsos {
        bigint id PK "NOT NULL"
        bigint recebimento_id FK "NOT NULL"
        bigint registrado_por_id FK "NOT NULL"
        bigint substitui_id FK, UK "NULL"
        numeric_12_2 valor "NOT NULL"
        date data_reembolso "NOT NULL"
        text justificativa "NOT NULL"
        timestamptz anulado_em "NULL"
        bigint anulado_por_id FK "NULL"
        text motivo_anulacao "NULL"
        timestamptz criado_em "NOT NULL"
    }
    despesas {
        bigint id PK "NOT NULL"
        bigint categoria_id FK "NOT NULL"
        bigint registrado_por_id FK "NOT NULL"
        bigint substitui_id FK, UK "NULL"
        varchar_240 descricao "NOT NULL"
        numeric_12_2 valor "NOT NULL"
        date data_despesa "NOT NULL"
        timestamptz anulado_em "NULL"
        bigint anulado_por_id FK "NULL"
        text motivo_anulacao "NULL"
        timestamptz criado_em "NOT NULL"
    }
    recebimentos |o..o| recebimentos : "substitui_id"
    recebimentos ||..o{ reembolsos : "recebimento_id"
    reembolsos |o..o| reembolsos : "substitui_id"
    categorias_despesas ||..o{ despesas : "categoria_id"
    despesas |o..o| despesas : "substitui_id"
```

### 8.7 Notificações

```mermaid
erDiagram
    notificacoes {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NOT NULL"
        bigint agendamento_id FK "NULL"
        varchar_32 tipo "NOT NULL"
        varchar_160 chave_evento UK "NOT NULL"
        timestamptz lida_em "NULL"
        timestamptz criado_em "NOT NULL"
    }
```

### 8.8 Tarefas e automações

```mermaid
erDiagram
    operacoes_idempotentes {
        bigint id PK "NOT NULL"
        uuid chave "NOT NULL; UNIQUE composta"
        varchar_80 escopo "NOT NULL; UNIQUE composta"
        varchar_24 origem "NOT NULL"
        bigint administradora_id FK "NULL"
        bytea hash_requisicao "NOT NULL"
        bytea contexto_publico_hash "NULL"
        timestamptz contexto_publico_expira_em "NULL"
        varchar_20 estado "NOT NULL"
        jsonb resultado_minimo "NULL"
        smallint codigo_http "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz concluida_em "NULL"
    }
    tarefas {
        bigint id PK "NOT NULL"
        bigint agendamento_id FK "NULL"
        varchar_40 tipo "NOT NULL"
        varchar_160 chave_deduplicacao UK "NOT NULL"
        jsonb parametros "NOT NULL"
        varchar_20 status "NOT NULL"
        timestamptz executar_em "NOT NULL"
        integer tentativas "NOT NULL"
        uuid lease_token "NULL"
        timestamptz lease_ate "NULL"
        timestamptz concluida_em "NULL"
        varchar_80 ultimo_erro_codigo "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
```

### 8.9 Auditoria

```mermaid
erDiagram
    eventos_auditoria {
        bigint id PK "NOT NULL"
        bigint administradora_id FK "NULL"
        bigint operacao_id FK "NULL"
        varchar_24 origem "NOT NULL"
        varchar_80 evento "NOT NULL"
        varchar_80 recurso_tipo "NOT NULL"
        bigint recurso_id "NULL"
        varchar_16 resultado "NOT NULL"
        jsonb antes "NULL"
        jsonb depois "NULL"
        text justificativa "NULL"
        timestamptz criado_em "NOT NULL"
    }
```

### 8.10 Privacidade

```mermaid
erDiagram
    consentimentos_comunicacao {
        bigint id PK "NOT NULL"
        bigint telefone_cliente_id FK "NOT NULL"
        varchar_32 finalidade "NOT NULL"
        varchar_40 versao_aviso "NOT NULL"
        text texto_aceito "NOT NULL"
        varchar_24 origem "NOT NULL"
        timestamptz concedido_em "NOT NULL"
        timestamptz revogado_em "NULL"
    }
```

### 8.11 WhatsApp e inteligência artificial

```mermaid
erDiagram
    canais_whatsapp {
        bigint id PK "NOT NULL"
        varchar_24 papel UK "NOT NULL"
        varchar_16 telefone_normalizado UK "NOT NULL"
        bigint administradora_id FK "NULL"
        varchar_160 identificador_provedor UK "NULL"
        boolean ativo "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    eventos_whatsapp {
        bigint id PK "NOT NULL"
        bigint canal_bot_id FK "NOT NULL"
        varchar_240 chave_evento UK "NOT NULL"
        varchar_240 mensagem_provedor_id "NULL"
        varchar_20 tipo "NOT NULL"
        varchar_16 remetente_normalizado "NULL"
        timestamptz ocorrido_em "NULL"
        jsonb dados_minimos "NOT NULL"
        varchar_16 status "NOT NULL"
        timestamptz processado_em "NULL"
        varchar_80 erro_codigo "NULL"
        timestamptz criado_em "NOT NULL"
    }
    propostas_whatsapp {
        bigint id PK "NOT NULL"
        bigint evento_origem_id FK, UK "NOT NULL"
        bigint canal_autor_id FK "NOT NULL"
        bigint agendamento_id FK "NULL"
        bigint evento_confirmacao_id FK, UK "NULL"
        bigint operacao_id FK, UK "NULL"
        varchar_24 tipo "NOT NULL"
        varchar_80 intencao "NOT NULL"
        jsonb parametros "NOT NULL"
        varchar_28 status "NOT NULL"
        timestamptz proposta_em "NULL"
        timestamptz expira_em "NULL"
        timestamptz confirmada_em "NULL"
        varchar_80 erro_codigo "NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    mensagens_whatsapp {
        bigint id PK "NOT NULL"
        bigint canal_bot_id FK "NOT NULL"
        bigint canal_destino_id FK "NULL"
        bigint telefone_cliente_id FK "NULL"
        bigint agendamento_id FK "NULL"
        bigint proposta_id FK "NULL"
        varchar_32 finalidade "NOT NULL"
        varchar_160 chave_deduplicacao UK "NOT NULL"
        varchar_160 template_nome "NULL"
        bytea conteudo_cifrado "NULL"
        smallint versao_chave "NULL"
        varchar_24 status "NOT NULL"
        timestamptz enviar_em "NOT NULL"
        timestamptz criado_em "NOT NULL"
        timestamptz atualizado_em "NOT NULL"
    }
    acoes_whatsapp {
        bigint id PK "NOT NULL"
        bigint mensagem_id FK "NOT NULL"
        bigint evento_consumo_id FK, UK "NULL"
        bytea token_hash UK "NOT NULL"
        varchar_32 tipo "NOT NULL"
        timestamptz expira_em "NOT NULL"
        timestamptz consumida_em "NULL"
        timestamptz revogada_em "NULL"
        timestamptz criado_em "NOT NULL"
    }
    tentativas_mensagem {
        bigint id PK "NOT NULL"
        bigint mensagem_id FK "NOT NULL"
        integer numero "NOT NULL; UNIQUE composta"
        uuid correlacao UK "NOT NULL"
        varchar_240 provedor_mensagem_id UK "NULL"
        varchar_16 status "NOT NULL"
        timestamptz iniciada_em "NOT NULL"
        timestamptz finalizada_em "NULL"
        varchar_80 erro_codigo "NULL"
    }
    canais_whatsapp ||..o{ eventos_whatsapp : "canal_bot_id"
    eventos_whatsapp ||..o| propostas_whatsapp : "evento_origem_id"
    canais_whatsapp ||..o{ propostas_whatsapp : "canal_autor_id"
    eventos_whatsapp |o..o| propostas_whatsapp : "evento_confirmacao_id"
    canais_whatsapp ||..o{ mensagens_whatsapp : "canal_bot_id"
    canais_whatsapp |o..o{ mensagens_whatsapp : "canal_destino_id"
    propostas_whatsapp |o..o{ mensagens_whatsapp : "proposta_id"
    mensagens_whatsapp ||..o{ acoes_whatsapp : "mensagem_id"
    eventos_whatsapp |o..o| acoes_whatsapp : "evento_consumo_id"
    mensagens_whatsapp ||..o{ tentativas_mensagem : "mensagem_id"
```

## 9. Normalização

### 9.1 Primeira Forma Normal — 1FN

Cada célula relacional guarda um valor do atributo: um telefone por vínculo, um serviço por agendamento, um valor por recebimento. Não há colunas serviço_1/serviço_2 nem lista de pagamentos em uma célula. Jornadas são linhas separadas por janela; múltiplos reembolsos são múltiplas linhas.

JSONB não guarda as relações oficiais entre clientes, serviços e agenda. Propostas e payloads são documentos externos temporários, validados antes de gerar fatos relacionais. Um id dentro de JSON não recebe garantia de FK; por isso a execução precisa resolvê-lo e conferir o registro atual.

### 9.2 Segunda Forma Normal — 2FN

Os atributos descrevem o fato identificado por sua PK. O nome da categoria pertence à categoria, não a cada despesa. Os dados cadastrais da cliente não são repetidos em todos os recebimentos. As unicidades compostas representam regras de negócio ou alvos de FK, sem fazer atributos dependerem de apenas parte de uma chave composta.

Adicionar uma PK artificial não prova normalização por si só: as dependências funcionais foram consideradas pelo significado de cada atributo.

### 9.3 Terceira Forma Normal — 3FN e duplicações deliberadas

Serviço guarda o catálogo atual; agendamento guarda **nome, preço e duração originais daquele momento**. Esses snapshots não são atualizados por sincronização. valor_ajustado e sua autorização descrevem outra decisão sobre o contrato; recebimentos.valor descreve dinheiro real. A auditoria mantém os ajustes sucessivos sem sobrescrever o preço original.

`periodo` duplica de forma derivada início/fim, mas é uma coluna gerada pelo PostgreSQL, sem segunda escrita manual. `total_reembolsado` é uma desnormalização controlada: permite atualização atômica com limite no recebimento; somente o mecanismo de integridade do banco o modifica. Uma conferência administrativa pode comparar o acumulador com a soma de reembolsos válidos, sinalizando divergência sem corrigir silenciosamente fatos financeiros.

O texto aceito no consentimento e o payload cifrado necessário ao envio são evidências/versionamentos intencionais, sujeitos à retenção. Não são fontes alternativas do cadastro.

Saldo, status financeiro exibido, serviços mais vendidos e clientes frequentes são calculados; não criar tabelas de totais precocemente. Materialização futura exige medição e processo de atualização explícito.

## 10. Restrições e integridade referencial

### 10.1 Separação das garantias

| Regra | PostgreSQL declarativo | PostgreSQL procedural planejado | Flask/transação |
|---|---|---|---|
| PK e existência dos alvos | PK, NOT NULL, FKs com RESTRICT | — | Respostas compreensíveis |
| Uma identidade/configuração | CHECK id = 1 | — | Inicialização controlada garante a linha |
| Um vínculo atual por telefone/cliente | UNIQUE parcial | — | Normalização e validação administrativa |
| Contato histórico da mesma cliente | FK composta do agendamento | — | Validar vínculo vigente ao criar |
| Pedido ativo idêntico | UNIQUE parcial por cliente/serviço/início | — | Explicar duplicidade sem vazar link alheio; D01 |
| Confirmados sem sobreposição | EXCLUDE GiST em periodo, apenas CONFIRMADO | — | Lock da agenda e feedback de conflito |
| Início/fim/duração coerentes | CHECK local + coluna gerada | Proteção de snapshots contra sobrescrita | Grade, jornada, antecedência e bloqueios |
| Soma devolvida não supera recebido | CHECK local sobre acumulador | Trigger com atualização atômica do recebimento | Autorização, motivo, locks e idempotência |
| Recebimento integral único | UNIQUE parcial por origem e por destino | Validação de substituição/realocação | Comparar ao contratado ajustado; exceções D03/D05 |
| Ajuste autorizado | CHECK dos quatro campos juntos e limites monetários; FK da autora | — | Autorização de Vilma, lock do pedido e auditoria antes/depois |
| Resposta pública recuperada | Hash/contexto/prazo persistidos | — | Cookie público validado + chave/escopo/payload; nunca chave isolada |
| Transições permitidas | CHECK limita conjunto de estados | Trigger de OLD/NEW e vínculos históricos | Canal, prazo, contato, motivo e autorização |
| Sessão única não revogada | UNIQUE parcial | — | Revogação e criação sob lock administrativo |
| Uso único de token/botão | UNIQUE do segredo/evento | Checks locais de pares de consumo | Lock, validação de prazo e consumo atômico |
| Tarefa/envio lógico único | UNIQUE de deduplicação | — | Claim, lease, revalidação e reconciliação |
| Remetente e papel WhatsApp | FKs e CHECKs locais | Trigger de coerência quando cruza tabelas | Assinatura, identidade, consentimento e regras Meta |

CHECK não é ferramenta para consultar outras linhas ou somar tabelas. Para essas regras usam-se transações e mecanismos procedurais específicos; não escrever um CHECK com subconsulta para reembolsos, disponibilidade ou titularidade. Ver [limites de CHECK no PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html).

### 10.2 Intervalo e EXCLUSION CONSTRAINT

`agendamentos.periodo` será gerado com limites **[início, fim)** a partir de dois timestamptz finitos. CHECK garante fim maior que início e diferença exatamente igual à duração histórica em minutos. Não calcular fim por expressão gerada dependente de timezone; guardar ambos os instantes validados e gerar apenas o range.

A restrição proposta `ex_agendamentos_confirmados_periodo` é uma **EXCLUDE USING GiST**, operador de sobreposição `&&` sobre `periodo`, com predicado estático **status = CONFIRMADO**. Não inclui cliente: clientes diferentes também não podem ser atendidas simultaneamente. Não inclui tempo atual no predicado. É imediata; o reagendamento cancela o registro anterior antes de confirmar o novo, dentro da mesma transação que pode sofrer rollback.

Exemplo: [14h, 15h30) conflita com [15h, 16h), mas não com [15h30, 16h30). Pendentes podem sobrepor-se. UNIQUE em início não resolveria durações diferentes. A exclusão cria seu índice GiST; não criar outro igual. Ranges e exclusão são recursos próprios do PostgreSQL ([referência](https://www.postgresql.org/docs/current/rangetypes.html)).

Essa restrição garante ausência de dois confirmados sobrepostos, inclusive diante de uma escrita concorrente que ignore o calendário do navegador. Não garante, sozinha, a recusa das pendências, a jornada ou os motivos: essas partes exigem a operação transacional comum.

### 10.3 Estados e vínculos históricos

Transições de agenda propostas conforme as decisões existentes e as atualizações desta etapa:

| Origem | Destino | Condições |
|---|---|---|
| PENDENTE | CONFIRMADO | Administradora, contato prévio, revisão, prazo ainda futuro e disponibilidade válida |
| PENDENTE | RECUSADO | Decisão manual ou conflito com confirmação efetiva; motivo e origem |
| PENDENTE | CANCELADO | Cliente antes do início ou cancelamento administrativo permitido |
| CONFIRMADO | CANCELADO | Cliente com pelo menos 24h; Vilma pode cancelar administrativamente |
| CONFIRMADO | CONCLUIDO | Automação após término previsto, sem inferir presença/pagamento |
| CONFIRMADO ou CONCLUIDO | NAO_COMPARECEU | Vilma registra falta e motivo/correção auditável |
| NAO_COMPARECEU | CONCLUIDO | Correção excepcional recomendada após término, com justificativa e auditoria; casos/efeitos remanescentes em D10 |

Criação administrativa diretamente em CONFIRMADO é autorizada, inclusive com menos de 24h, e recusa pendências sobrepostas com auditoria/notificações na mesma transação (D07 aprovada). Repetição idempotente não cria nova mudança. RECUSADO/CANCELADO/NAO_COMPARECEU não retornam arbitrariamente a CONFIRMADO. D10 autoriza corrigir falta equivocada: recomenda-se NAO_COMPARECEU → CONCLUIDO após término, sem nova reserva/pagamento; casos antes do término e efeitos excepcionais ainda exigem validação.

Trigger de estado deve validar combinações locais e impedir que uma atualização comum reescreva snapshots. Regras dependentes do usuário/canal e do relógio são novamente conferidas no Flask. Ciclos em anterior_id/substitui_id não podem ser impedidos apenas por CHECK id diferente de si: trigger percorre a cadeia sob locks e os vínculos são imutáveis depois de criados. Reagendamento mantém a mesma cliente; substituições financeiras mantêm o mesmo fato lógico/recebimento, conforme a entidade.

### 10.4 Integridade financeira

- Limites monetários explícitos, sem NaN/infinitos; valores efetivos positivos; preços não negativos sujeitos a D03.
- Dois índices únicos parciais de recebimento: um para a origem e outro para o destino creditado. Eles protegem fatos diferentes quando houver realocação; não são redundantes.
- O banco manterá `total_reembolsado` por trigger. Inserir reembolso válido incrementa o pai; anular por erro decrementa; substituição aplica as diferenças na mesma transação. Valor/recebimento de uma linha já registrada não são editados diretamente.
- A atualização do acumulador bloqueia a mesma linha de recebimento e rejeita resultado negativo ou acima de valor. Duas devoluções concorrentes não conseguem ultrapassar juntas o teto. A transação que excede falha integralmente.
- Anular recebimento com devolução válida é vedado no mecanismo inicial proposto; o fluxo de correção desse cenário precisa de decisão D03. Não apagar a devolução real para liberar o teto.
- A aplicação não pode alterar o acumulador, desabilitar triggers ou apagar fatos financeiros. A implementação deve usar privilégios de coluna/função estreitos; se houver função com SECURITY DEFINER, proprietário restrito e search_path fixo, sem execução genérica ou acesso público.
- Sem gatilho que gere receita por confirmação, conclusão ou reagendamento; sem gatilho de multa ou nova dívida por reembolso.

Não há cálculo de limite via simples soma lida sem bloqueio. Os triggers e privilégios são **parte necessária da futura implementação**, ainda não existentes ou testados.

## 11. Índices e desempenho

PKs, UNIQUEs e a exclusão já criam estruturas de índice. Não duplicar suas colunas com outro índice equivalente. FKs não criam automaticamente índice no lado filho; escolher acesso segundo as consultas reais.

### 11.1 Índices de integridade

| Nome proposto | Chave / predicado | Motivo |
|---|---|---|
| uq_administradora_email_ci | lower(email) | Impedir variantes de caixa do e-mail |
| uq_sessoes_administrativas_vigente | administradora_id; revogada_em IS NULL | Uma sessão candidata a válida |
| uq_telefones_clientes_numero_atual | telefone_normalizado; encerrado_em IS NULL | Um titular atual do contato |
| uq_telefones_clientes_principal_atual | cliente_id; encerrado_em IS NULL | Um contato principal atual; D04 |
| uq_telefones_clientes_id_cliente | (id, cliente_id) | Alvo necessário da FK composta |
| uq_agendamentos_pedido_ativo | (cliente_id, servico_id, inicio_em); PENDENTE/CONFIRMADO | Evitar duplicata ativa; D01 |
| ex_agendamentos_confirmados_periodo | GiST(periodo); CONFIRMADO | Excluir sobreposição |
| uq_links_privados_agendamento_vigente | agendamento_id; revogado_em IS NULL | Um link não revogado por pedido |
| uq_categorias_despesas_nome_ci | lower(nome) | Categoria sem duplicata de caixa |
| uq_recebimentos_origem_valida | agendamento_origem_id; anulado_em IS NULL | Um recebimento integral original |
| uq_recebimentos_credito_valido | agendamento_creditado_id; anulado_em IS NULL | Um recebimento integral cobrindo destino |
| uq_consentimentos_comunicacao_vigente | (telefone_cliente_id, finalidade); revogado_em IS NULL | Um aceite atual por finalidade |
| uq_operacoes_idempotentes_chave | (escopo, chave) | Retentativas da mesma intenção |
| uq_tentativas_mensagem_numero | (mensagem_id, numero) | Ordem sem repetição |
| uq_tentativas_mensagem_em_andamento | mensagem_id; status = INICIADA | Uma chamada em andamento por intenção |

Unicidades simples do dicionário — hashes, chaves de evento/deduplicação, Google sub, canais, correlação, ids de provedor, FKs de origem/consumo com UNIQUE, anterior_id e substitui_id — também são implementadas. Os UNIQUE de colunas anuláveis permitem várias linhas NULL, preservando o caráter opcional. Não acrescentar indiscriminadamente NULLS NOT DISTINCT.

Predicados parciais usam valores estáveis da linha, nunca `expira_em > now()`. O tempo é validado nas consultas/execução. Consultas devem conter predicados compatíveis para aproveitar o índice ([índices parciais](https://www.postgresql.org/docs/current/indexes-partial.html)).

### 11.2 Índices de consulta propostos

| Tabela / índice | Colunas / predicado | Consulta atendida |
|---|---|---|
| agendamentos / ix_agendamentos_agenda | (inicio_em, id); status = CONFIRMADO | Agenda por janela e paginação |
| agendamentos / ix_agendamentos_fila | (criado_em, id); status = PENDENTE | Fila e pendências vencidas |
| agendamentos / ix_agendamentos_cliente | (cliente_id, inicio_em DESC, id) | Histórico da cliente; não equivale ao índice de duplicatas |
| agendamentos / ix_agendamentos_servico | (servico_id, inicio_em) | Rankings e referências ao serviço |
| agendamentos / ix_agendamentos_contato | (telefone_cliente_id, cliente_id) | Histórico e verificação da FK composta |
| agendamentos / ix_agendamentos_conflito | (conflito_com_id); não NULL | Recusas motivadas pela confirmação |
| clientes / ix_clientes_lista | (ativa, nome, id) | Lista administrativa; não acelera qualquer busca por trecho |
| telefones_clientes / ix_telefones_clientes_historico | (cliente_id, iniciado_em DESC) | Histórico inclusive vínculos encerrados |
| sessoes_administrativas / ix_sessoes_administrativas_expiracao | (expira_em); revogada_em IS NULL | Revogação/limpeza; autenticação usa UNIQUE token_hash |
| tokens_recuperacao_senha / ix_tokens_recuperacao_senha_conta | (administradora_id, criado_em DESC) | Revogar tokens pendentes da identidade |
| jornadas_semanais / UNIQUE da janela | (configuracao_id, dia_semana, inicio_minuto, fim_minuto) | Já cobre leitura semanal por configuração/dia |
| bloqueios_agenda / ix_bloqueios_agenda_periodo | GiST do range [inicio_em, fim_em); revogado_em IS NULL | Busca de bloqueios sobrepostos |
| recebimentos / ix_recebimentos_periodo | (data_recebimento, id); anulado_em IS NULL | Entradas por data efetiva |
| reembolsos / ix_reembolsos_recebimento | (recebimento_id, data_reembolso) | Devoluções e reconciliação do acumulador |
| reembolsos / ix_reembolsos_periodo | (data_reembolso, id); anulado_em IS NULL | Saídas por devolução no mês |
| despesas / ix_despesas_periodo | (data_despesa, id); anulado_em IS NULL | Saídas operacionais no mês |
| despesas / ix_despesas_categoria | (categoria_id, data_despesa) | Despesas por categoria, inclusive desativada |
| notificacoes / ix_notificacoes_nao_lidas | (administradora_id, criado_em DESC, id); lida_em IS NULL | Sino do painel |
| notificacoes / ix_notificacoes_agendamento | (agendamento_id); não NULL | Avisos do atendimento |
| eventos_auditoria / ix_eventos_auditoria_recurso | (recurso_tipo, recurso_id, criado_em, id) | Histórico contextual |
| eventos_auditoria / ix_eventos_auditoria_operacao | (operacao_id); não NULL | Efeitos da transação |
| eventos_auditoria / ix_eventos_auditoria_tempo | (criado_em, id) | Investigação e retenção por lote |
| consentimentos_comunicacao / ix_consentimentos_comunicacao_historico | (telefone_cliente_id, concedido_em DESC) | Evidências, inclusive revogadas |
| tarefas / ix_tarefas_elegiveis | (executar_em, id); status = PENDENTE | Claim eficiente |
| tarefas / ix_tarefas_lease | (lease_ate, id); status = EM_EXECUCAO | Recuperação de trabalho interrompido |
| tarefas / ix_tarefas_agendamento | (agendamento_id); não NULL | Cancelar/revalidar tarefas do pedido |
| eventos_whatsapp / ix_eventos_whatsapp_mensagem | (mensagem_provedor_id, ocorrido_em); não NULL | Status fora de ordem e reconciliação |
| propostas_whatsapp / ix_propostas_whatsapp_expiracao | (expira_em, id); AGUARDANDO_CONFIRMACAO | Expiração das propostas |
| propostas_whatsapp / ix_propostas_whatsapp_agendamento | (agendamento_id); não NULL | Propostas associadas ao pedido |
| mensagens_whatsapp / ix_mensagens_whatsapp_fila | (enviar_em, id); status = PENDENTE | Outbox a enviar |
| mensagens_whatsapp / ix_mensagens_whatsapp_agendamento | (agendamento_id, finalidade) | Invalidar lembretes/avisos obsoletos |
| mensagens_whatsapp / ix_mensagens_whatsapp_proposta | (proposta_id); não NULL | Mensagens/ações de uma proposta |
| acoes_whatsapp / ix_acoes_whatsapp_mensagem | (mensagem_id) | Revogar botões de uma mensagem |

O UNIQUE do hash já atende recuperação, links, sessões e ações; o UNIQUE (mensagem_id, numero) já atende histórico de tentativas por mensagem. Não criar índice GIN genérico em todos os JSONBs, índice em toda coluna de baixa seletividade ou particionamento preventivo. FKs de administradora e canais têm cardinalidade pequena; medir antes de adicionar índices apenas por convenção. Validação futura com EXPLAIN e dados fictícios representativos; nenhum desempenho foi medido nesta etapa.

## 12. Transações e concorrência

### 12.1 Protocolo comum

Uma operação local é uma unidade de trabalho SQLAlchemy com commit único, rollback integral e auditoria de sucesso no mesmo commit. Isolamento inicial recomendado: READ COMMITTED com locks explícitos, unicidades e exclusão. SERIALIZABLE é alternativa em operações justificadas, com tratamento obrigatório de falhas de serialização; não elimina a necessidade de regras e retentativas ([isolamento](https://www.postgresql.org/docs/current/transaction-iso.html)).

A API reserva a chave idempotente antes dos efeitos. Retentativa concorrente da mesma chave aguarda a primeira transação e retorna o resultado concluído, se hash e autorização coincidirem. Mudança de payload com chave reaproveitada é conflito. Se houver rollback, não persistir estado de negócio parcialmente processado. Operações financeiras também têm unicidade de negócio: outra chave não pode cobrar o mesmo atendimento novamente.

Ordem para locks de **linhas já existentes**, quando aplicável: guarda da identidade para sessão web (compartilhada em operação crítica; exclusiva em login/revogação) → operação idempotente → configuração da agenda → canais → eventos externos → mensagens → ações → propostas → clientes/telefones → serviços/categorias → agendamentos em id crescente → recebimentos em id crescente → reembolsos/despesas → tarefas. A guarda web não é reutilizada como autenticação WhatsApp. Recuperação bloqueia identidade antes de token/sessões. Operações que atravessam agenda adquirem a configuração antes das demais linhas de domínio, depois da guarda da sessão web quando aplicável. Recebimentos são bloqueados antes de inserir/anular reembolsos; triggers seguem a mesma ordem. Novas linhas e suas FKs devem ser consideradas na revisão de deadlocks da implementação.

Não manter locks enquanto a pessoa confirma, a IA interpreta ou o provedor responde. Claims de tarefas e chamadas externas têm transações separadas. Deadlock ou falha de serialização exige rollback e retentativa limitada da unidade inteira, com a mesma intenção idempotente e nova validação; erro de negócio não é repetido automaticamente. Manter ordem consistente reduz deadlocks ([bloqueios](https://www.postgresql.org/docs/current/explicit-locking.html)).

Após adquirir os locks, conferir **hora atual do servidor**, não a hora do navegador ou um timestamp de início de transação já antigo. Validade é estrita antes da expiração; 24 horas exatas permitem cancelamento de confirmado.

### 12.2 Criação pública e cadastro concorrente da cliente

1. Validar serviço, formulário, telefone, consentimento aplicável e antecedência; não aceitar preço/duração/status do cliente.
2. Validar contexto público, vincular a operação a seu hash/prazo, reservar idempotência e bloquear configuracao_agenda.
3. Procurar vínculo atual do telefone e bloquear cliente/vínculo existentes. Cadastro inativo/bloqueado não é reativado automaticamente; fluxo final está em D04.
4. Se não houver vínculo, criar cliente e telefone na mesma transação. A unicidade parcial do telefone resolve disputa com outro cadastro: ao conflito, rollback de toda a criação e reconsulta/revalidação; não deixar cliente órfã.
5. Sob lock, ler catálogo e agenda atual, gerar snapshots e inserir PENDENTE. Pedido público exige início pelo menos 24h após o instante de validação e duração inteira válida.
6. Duplicata ativa é barrada pelo UNIQUE, mesmo com chaves de requisição diferentes. Não devolver o link privado anterior só porque alguém digitou o mesmo telefone.
7. Gravar link protegido, notificação interna, consentimento quando concedido e tarefas pertinentes. Commit único. Uma falha em qualquer parte não deixa pedido incompleto.

O índice parcial é o mecanismo de conflito; não confundir seu nome com uma UNIQUE CONSTRAINT convencional ao planejar o upsert. A estratégia SQL exata será definida na migração/repositório futuros.

### 12.2.1 Vinculação e recuperação segura da resposta pública

Proposta técnica vinculada a SEGURANCA.md SEG-API-004: emitir antes do envio um contexto opaco aleatório do navegador (pelo menos 256 bits), entregue em cookie HttpOnly, Secure em produção, SameSite e escopo restritos. Ele só permite provar continuidade da criação específica, não identifica a cliente, não é sessão administrativa e não autoriza consultar lista/histórico.

Persistir hash e expiração do contexto em operacoes_idempotentes junto da chave, escopo e hash do pedido canônico. A recuperação exige simultaneamente: cookie/contexto conferido em tempo constante, prazo vigente, mesma chave/escopo e payload compatível, operação concluída e resultado original ainda permitido. Hash/prazo ficam todos NULL fora desse fluxo; na criação recuperável são ambos obrigatórios. Prazo curto e emissão/rotação serão definidos no API.md e não podem ultrapassar a validade do link.

Somente após isso, a aplicação resolve o id do pedido original e obtém seu link cifrado, verificando validade/revogação. resultado_minimo guarda IDs seguros, não token em claro. Chave isolada, telefone, mesmo nome ou payload semelhante não substituem o contexto. Usar resposta genérica para vínculo ausente/diferente/expirado e recuperação assistida quando necessário, sem revelar se existe pedido de outra pessoa.

Cookie bloqueado ou perda da primeira resposta antes de estabelecer contexto não autoriza enfraquecer a regra. A topologia de domínios/proxy deve permitir esse fluxo seguro, com CSRF/CORS, limites de tentativas e ausência de cache/telemetria de segredos. Não emitir outro link do mesmo pedido apenas por uma colisão de duplicata ativa; não usar IP como autenticação.

### 12.3 Confirmação e recusas automáticas

1. Autenticar e autorizar o canal, verificar confirmação explícita e contato prévio.
2. Reservar operação, bloquear configuração e obter locks dos pedidos afetados em ordem crescente.
3. Revalidar PENDENTE, horário futuro, snapshots históricos, disponibilidade, jornada e bloqueios atuais. Serviço desativado exige revisão explícita de Vilma; snapshots permanecem e disponibilidade atual é revalidada (D06 aprovada).
4. Atualizar o escolhido para CONFIRMADO; a EXCLUDE é a barreira final contra outra confirmação sobreposta.
5. Recusar todas as outras PENDENTES cujo range sobreponha o escolhido, com motivo CONFLITO_COM_HORARIO_CONFIRMADO e conflito_com_id.
6. Inserir auditoria de cada mudança, notificações/tarefas e, na fase habilitada, intenções WhatsApp de confirmação/recusa e lembrete.
7. Commit de tudo ou rollback de tudo. Não enviar mensagens antes do commit.

Todas as operações de criação pública, confirmação, cancelamento, reagendamento, alteração de disponibilidade e mudanças de serviço que afetem seleção seguem o mesmo lock de configuração. Assim, uma nova pendência não entra entre a varredura das concorrentes e o commit da confirmação. O gargalo é deliberadamente pequeno e proporcional a uma profissional; não executar rede dentro desse lock.

O navegador desabilita botões e informa processamento. Flask aplica regra e idempotência. PostgreSQL impõe integridade. Uma camada não substitui as outras.

### 12.4 Cancelamento

Sob o lock de agenda e do pedido, usar estado e relógio atuais. Cliente pode cancelar PENDENTE somente **antes** do início; CONFIRMADO, com **24h ou mais**. Com menos de 24h, orientar contato; a administradora pode cancelar conforme transições, com motivo. Token/link/ação deve estar vigente e no escopo correto.

Mudar estado, auditar e cancelar ou tornar inelegíveis as tarefas/mensagens correspondentes no mesmo commit. Worker também revalida, pois uma tarefa pode ter sido reivindicada antes do cancelamento. Não apagar recebimentos nem criar reembolso automático.

### 12.5 Reagendamento atômico

1. Confirmar a intenção e reservar idempotência; bloquear configuração, original e recebimentos pertinentes em ordem definida.
2. Validar o estado permitido do original, novo serviço/intervalo e política financeira escolhida. O novo pedido conserva a cliente, mas recebe snapshots e link próprios.
3. Para verificar sobreposição, tratar o original como candidato a substituição; não ignorar outros confirmados.
4. Dentro da transação, cancelar o original com motivo de reagendamento e criar o sucessor com anterior_id. Se for confirmação administrativa direta, recusar pendências sobrepostas, com motivos e notificações, na mesma transação (D07 aprovada).
5. Validar e inserir o novo registro, novo link, auditoria e tarefas. Qualquer violação, inclusive EXCLUDE ou UNIQUE, causa rollback: **o original volta a permanecer exatamente como estava**, sem cancelamento, recusa, link ou pagamento parcialmente alterado.
6. Não reativar recusas antigas após reagendar ou cancelar uma confirmação; elas representam decisões históricas. Cliente pode enviar novo pedido.

**Pagamento existente — D05 APROVADA:** preservar recebimento original e sua origem. Vilma pode realocar crédito integral para o sucessor por confirmação explícita, mesma cliente, valor contratado compatível e ausência de outro crédito no destino; cenários com diferença de preço/devolução prévia/compensação continuam pendentes. Alterar somente agendamento_creditado_id, registrando antes/depois e responsável na auditoria financeira retida. Não inserir nova entrada, mover a data efetiva do dinheiro ou apagar reembolsos.

Sem decisão financeira explícita, não realocar por suposição: dinheiro continua vinculado ao original e o sucessor ainda não tem recebimento creditado. PENDENTE é ausência de recebimento, não criação automática de título a cobrar. Reagendamento com devolução já realizada, diferença de preço ou compensação de valores fica bloqueado para decisão D03/D05; não implementar saldo parcial disfarçado.

### 12.6 Recebimento, reembolso e correção financeira

**Recebimento:** bloquear pedido e recebimentos; revalidar ausência de recebimento válido na origem/destino, valor integral contratado (valor_ajustado ou preco_historico), data, forma e confirmação. O ajuste exige autoria/justificativa e histórico, sem substituir snapshot; não aceitar valor parcial. Inserir uma linha de recebimento, auditoria e resultado idempotente. Não criar uma segunda tabela de receita.

**Reembolso:** bloquear recebimento antes dos filhos; validar que não foi anulado e exigir valor/data/justificativa. Inserir devolução e aplicar o incremento atômico do total no banco. Se superar o limite, rejeitar e fazer rollback integral: nenhuma devolução é registrada, nenhuma auditoria de sucesso é persistida e nenhuma resposta de sucesso é retornada. A tentativa rejeitada pode ser auditada separadamente como rejeição/falha.

Situação de recebimento é calculada: existe recebimento integral válido creditado ao pedido → PAGO; sem ele → PENDENTE, que não é título de dívida. Reembolso parcial/total tem indicador próprio e não apaga o recebimento válido, não o converte automaticamente em PENDENTE e não cria nova dívida. Na realocação, o original conserva histórico de origem/crédito transferido; receita é somada uma vez por recebimento, nunca por ambos os vínculos. Novo recebimento após devolução depende de regra ainda não aprovada.

**Correção:** confirmar erro factual, bloquear linha e pai, registrar motivo, anular a linha errada e inserir substituta com substitui_id. O efeito líquido é recalculado pelas consultas; fatos originais continuam legíveis. Anular uma despesa não é nova receita; anular um recebimento incorreto não é reembolso. Correção de recebimento com devoluções e novos recebimentos após devolução dependem de D03.

Despesas e categorias usam locks nas linhas pertinentes para não aceitar categoria desativada entre validação e commit.

### 12.7 Sessão administrativa e recuperação

Após verificar credenciais/OIDC, bloquear administradora (modo de linha suficiente para serializar substituição sem alterar sua chave), revogar todas as sessões não revogadas e inserir a nova com criação/expiração derivadas do instante real do login. O índice parcial evita segunda sessão não revogada. Commit único; não emitir cookie de sucesso antes de persistir.

A operação crítica web adquire primeiro guarda compartilhada na linha administradora, revalida sessão após obtê-la e a mantém até commit/rollback. Login/revogação usam guarda exclusiva sobre essa linha, antes de sessões. Assim, o efeito crítico termina antes do commit de revogação, ou a requisição com sessão antiga é negada; não validar somente antes de esperar. Login pode aguardar operação curta já protegida, mas só responde sucesso após revogar. Nenhum lock é mantido durante áudio, interação humana ou chamada externa. Conferir expiração novamente antes de efeitos/finalização; não ampliar expires_at. Dados/efeitos já enviados ou commit anterior não são recuperáveis; latência e commit em andamento impedem promessa de aborto instantâneo.

No segundo login, sessões expiradas mas ainda não marcadas revogadas também são revogadas. Expirar não requer job para negar acesso: cada requisição compara o prazo no servidor. Troca de senha identifica a conta sem consumir o token, bloqueia primeiro administradora, depois token de recuperação e sessões, revalida o token e só então o consome e invalida sessões/outros tokens na mesma unidade. Login e recuperação respeitam essa ordem, sem inversões. A resposta da recuperação não revela existência de e-mail.

### 12.8 Webhooks e execução de propostas

Recepção: verificar HMAC-SHA256 do corpo bruto, identificadores do BOT e escopo; decompor o lote em eventos; deduplicar cada evento por chave adequada; gravar evento mínimo e tarefa na mesma transação. Responder à Meta conforme contrato futuro, sem esperar Gemini. Evento já persistido não agenda trabalho lógico duplicado.

Áudio: só Business autorizado, mídia validada e obtida de forma segura. Processamento externo fora de transação longa. Gemini devolve intenção/parametros; Flask valida, pede esclarecimento ou persiste proposta pronta com prazo de cinco minutos e intenção de mensagem. Não guardar áudio integral/transcrição como log.

Decisão interativa: primeiro botão do pessoal gera proposta e resumo/segunda confirmação. Consumo do segundo botão exige evento autêntico, destino autorizado, token válido, proposta ainda vigente e conteúdo inalterado.

Execução: adquirir locks na ordem comum, revalidar ação, proposta e estado de domínio, consumir ação e executar a mesma função do painel. Marcar proposta EXECUTADA com operacao_id, marcar evento processado, auditar e criar tarefas/mensagens no mesmo commit. Falha de negócio não pode deixar pagamento/agendamento parcial nem confirmação reaproveitável. Uma rejeição terminal ou expiração pode ser persistida separadamente como resultado, sem efeitos de sucesso. Confirmação após prazo não executa mesmo que o job de expiração ainda não tenha passado.

### 12.9 Tarefas, notificações e envio externo

Tarefas e notificações são gravadas junto com o fato que as originou. A tabela tarefas é a fila durável simples; mensagens_whatsapp é a outbox específica de comunicação. Não criar Redis/Celery ou outro banco nesta etapa.

Worker reivindica lote pequeno com FOR UPDATE SKIP LOCKED, grava lease/token e incremento de tentativa e faz commit rápido. Revalida lease e estado antes do efeito local; efeito + conclusão local usam mesma transação. Reexecução da conclusão de atendimento altera somente CONFIRMADO com término atingido e não gera evento de conclusão duas vezes.

Para envio, reservar tentativa e estado antes da rede, enviar fora da transação e registrar resposta depois. Lease não é garantia de exclusão de efeitos externos: worker lento pode continuar vivo após vencimento. Por isso não iniciar outra chamada para mensagem com tentativa INICIADA ou DESCONHECIDO sem reconciliação. Callback autenticado pode resolver o resultado; caso não seja possível, encaminhar para verificação manual. Não prometer exatamente uma entrega remota nem repetir às cegas.

Status fora de ordem não deve rebaixar LIDA para ENTREGUE ou ACEITA. Em lembrete, antes da chamada conferir horário, status CONFIRMADO, consentimento, destino e ausência de lembrete já válido. Confirmação tardia e lembrete são finalidades diferentes, mas cada uma tem uma chave estável e não pode duplicar por replay.

Retry por falha comprovada usa backoff/limites D09 e registra resultado. Reinício não perde trabalhos; notificações não dependem de painel aberto. Garantia de prazo exige executor sempre ativo, ainda a contratar/definir.

## 13. Segurança e auditoria

### 13.1 Identidade, sessão e cookies

Uma identidade previamente autorizada, dois métodos de login e nenhuma rota pública de cadastro administrativo. Senha hash Argon2id com parâmetros revisáveis; Google sub vinculado por fluxo OIDC validado, sem confiar em nome/e-mail coincidente. Reautenticação para credenciais e vínculo Google.

Cookie contém token opaco, com HttpOnly, Secure em produção, host/Path restritos e SameSite adequado à implantação. Não usar JWT nem localStorage/sessionStorage para credenciais. CSRF tem segredo separado, atrelado à sessão e validado no servidor para operações pertinentes, inclusive proteção adequada a login/logout. Hash de CSRF não resolve sozinho o protocolo de emissão; isso pertence ao futuro contrato de API.

CORS com origens explícitas; painel Vercel e API em outro site podem exigir domínio relacionado ou proxy. Configuração segura e teste em navegadores são pendências de implantação, não justificativa para liberar cookies indiscriminadamente.

### 13.2 Segredos, links e autorização

Sessões, recuperação e ações só precisam de hash do token para conferência. Links privados precisam também de cópia cifrada porque a administradora deve poder copiar novamente o mesmo link; um hash sozinho não é reversível. Chave externa, cifra autenticada e versão de chave permitem acesso controlado e rotação. Mensagens futuras podem conter payload cifrado de uso temporário para botões/envio.

Somente operação administrativa autorizada pode recuperar token de link para compartilhamento. Logs, URLs de analytics e Referer não recebem o segredo integral. Página privada não é indexável, não tem cache público e mostra somente nome abreviado, serviço histórico, data, horário e status. Posse do link não é prova forte de identidade.

Telefone é contato, não senha. Não entregar link antigo ou histórico porque uma requisição conhece o telefone; normalização evita duplicata cadastral, mas não autentica a cliente. Alteração de titularidade não transfere links, consentimentos, pagamentos ou histórico.

Fatos e consultas usam autorização no Flask em todos os canais. PostgreSQL não fica exposto diretamente ao navegador/Gemini. Usar parâmetros/ORM, validar limites de consultas e evitar SQL dinâmico não controlado.

### 13.3 Auditoria e privilégios

Auditar confirmação, recusas automáticas/manuais, cancelamento, reagendamento, conclusão/falta, alterações cadastrais, pagamentos, devoluções, correções, vínculos de telefone/Google, sessões, links e automações. Todo evento tem origem e resultado; responsável é opcional somente quando não houver identidade humana autenticada.

`eventos_auditoria` é trilha, não autorização e não tabela substituta de relacionamentos do domínio. Recortes JSON preservam somente campos permitidos. Na realocação financeira, guardar origem/destino, valor de referência, responsável, decisão e operação; retenção desses eventos segue a necessidade do fato financeiro, não purga indiscriminada de logs.

Privilégios separados para aplicação, migrações e manutenção de retenção; aplicação não é superusuária e não pode desabilitar constraints/triggers. UPDATE de snapshots, fatos monetários e chaves históricas deve ser negado fora dos caminhos controlados. Backups e logs são acessos restritos; chave de cifra não acompanha a mesma cópia do banco sem proteção separada.

Tentativas rejeitadas não guardam senhas, tokens ou corpo bruto. Rate limiting, cabeçalhos, TLS, verificação OIDC, HMAC da Meta e prevenção de prompt injection dependem de aplicação/infraestrutura, não de uma FK.

### 13.4 Proteção contra XSS

Aplicar obrigatoriamente SEGURANCA.md SEG-XSS-001–SEG-XSS-008 ao exibir campos textuais, parâmetros e auditoria. PostgreSQL armazena dados canônicos, não HTML previamente escapado como defesa. React/DOM fazem saída segura; Flask valida entradas e evita reflexão executável; CSP/cabeçalhos são responsabilidade da resposta que serve cada aplicação. Não criar tabelas XSS nem tratar cookie HttpOnly como prevenção suficiente. Testes de Stored, Reflected e DOM-based XSS permanecem futuros.

### 13.5 WhatsApp e Gemini

O backend verifica assinatura sobre corpo bruto antes de consumir mídia. Número Business inicia áudio; pessoal recebe alertas/decisões; BOT é o terceiro número. Canal pessoal não herda comandos administrativos por áudio. Autorização do WhatsApp é independente da sessão web de duas horas.

Gemini é integração externa escolhida; modelo, limites, custo e condições de tratamento de dados serão avaliados. Recebe apenas o mínimo necessário e devolve proposta estruturada. Não recebe credenciais de banco nem ferramentas arbitrárias, não executa SQL e não determina permissões. Prompt injection e conteúdo de cliente são entradas não confiáveis.

Não guardar uma chave API em canais, propostas, JSON, logs ou bundles Vite. Ações sensíveis encaminham ao painel. Mensagens respeitam consentimento e políticas vigentes da Meta; o banco não garante aprovação de templates ou disponibilidade comercial da integração.

## 14. Privacidade e retenção

### 14.1 Conceitos diferentes

| Conceito | Efeito no projeto |
|---|---|
| Validade | Janela na qual um token/proposta pode autorizar a finalidade prevista |
| Expiração | Fim dessa janela, mesmo que a linha ainda exista |
| Revogação | Invalidação antecipada de sessão, token, link, ação ou consentimento |
| Retenção | Período de conservação por finalidade/obrigação/política; distinto da janela de autorização de um token |
| Desativação | Impede uso cadastral futuro, sem apagar o histórico |
| Anonimização | Remoção efetiva de possibilidade de identificar a pessoa; trocar nome por id reversível é apenas pseudonimização |
| Exclusão | Remoção física, sujeita a FKs, dependências e política de conservação |
| Anulação financeira | Correção de erro factual, sem representar reembolso nem apagar o lançamento original |

Passar do prazo não apaga automaticamente a linha nem autoriza apagar fatos financeiros. Um status persistido AGUARDANDO_CONFIRMACAO não torna proposta expirada utilizável; o servidor confere o relógio a cada ação.

### 14.2 Prazos e status das decisões

| Dado | Prazo / diretriz | Natureza |
|---|---|---|
| Sessão | 2 horas absolutas desde login | Decisão técnica aprovada; sem renovação |
| Recuperação | 15 minutos, uso único | Decisão aprovada |
| Link privado | Até 30 dias após fim previsto do pedido | Decisão aprovada; revogável |
| Proposta administrativa por áudio ou decisão interativa | 5 minutos desde emissão local do resumo específico | Prazo inicial aprovado; transporte/reenvio não reinicia |
| Áudio bruto | Eliminar após processamento, salvo necessidade justificada | Diretriz aprovada; também limpar em falhas/timeout |
| Transcrição | Preferir processamento efêmero e descarte após extração | Recomendação; política detalhada D08 |
| Logs técnicos de acesso | 90 dias | Proposta inicial, não obrigação legal |
| Auditoria geral | 12 meses | Proposta inicial, não regra legal nem ordem de apagar auditoria financeira necessária |
| Cliente/atendimento | Conforme finalidade e política de privacidade | Prazo ainda não definido |
| Fatos financeiros e evidência associada | Conforme obrigações aplicáveis e finalidade | Definição com responsável; não presumir prazo legal neste documento |
| Eventos, payloads cifrados, propostas e chaves idempotentes | Minimizar conteúdo; manter deduplicação enquanto replay puder ter efeito | Política detalhada D08/D09 |

Logs técnicos de servidor não exigem nova tabela relacional; retenção será aplicada no armazenamento operacional escolhido. Auditoria de negócio é outra coisa.

RESTRICT não impede anonimizar/sanar atributos que não sejam chaves, mas impede apagar pais ainda referenciados. Nem toda troca de nome é anonimização: revisar telefones, snapshots, JSONs, payloads e backups reidentificadores. Quando conservação legítima exigir manter relacionamento, preservar PK e fatos necessários, minimizando dados pessoais sem reatribuir a outra pessoa. Exclusão física só após revisão de retenção e remoção/saneamento explícito dos filhos elegíveis, em ordem, sem desabilitar FKs ou cascata destrutiva. Fatos financeiros e autoria legítima não são apagados para liberar uma FK.

Rotina de descarte deve processar lotes pequenos, verificar dependências e evitar cascata destrutiva. Propostas expiradas podem ter parâmetros saneados, mantendo identificadores mínimos de resultado/deduplicação quando necessários. Invalidar chaves financeiras muito cedo pode permitir replay; não usar os cinco minutos de proposta como retenção dos recebimentos.

Telefone pode ser necessário para contato, mas não deve ser eternamente replicado em cada log. Quando atendimento e financeiro precisarem ser conservados, avaliar desidentificação apropriada e restrição de acesso, sem alegar anonimização irreversível se houver outros vínculos reidentificadores. Um vínculo encerrado não transfere consentimento ao novo titular.

Solicitações de titulares terão procedimento administrativo; não se cria uma plataforma de privacidade nova. A trilha de análise pode ser auditada com conteúdo mínimo. Base legal, texto de aviso, direitos e obrigações de conservação devem ser revisados antes da produção, sem transformar prazos propostos em exigências legais.

Backups automáticos diários continuam exigidos. Definir destino, retenção, criptografia e restauração em ambiente separado. Eliminação no banco ativo não elimina instantaneamente todas as cópias: a política deve abordar rotação, acesso e prevenção de reintrodução indevida após restore. Não depender somente de uma tarefa dentro do próprio banco para recuperar um banco perdido.

## 15. Escalabilidade

- **Múltiplas profissionais:** evolução futura adicionaria entidade profissional e sua disponibilidade, vinculando agendamentos ao recurso. A exclusão passaria a combinar profissional e intervalo. O lock global seria substituído por locks por recurso; migrar primeiro atribuindo os dados existentes a Vilma. Nada disso é implementado na V1.
- **Múltiplos serviços no atendimento:** futura entidade associativa de itens substituiria o serviço único, preservando snapshots por item e regras aprovadas de soma, sequência e preço. Migrar cada agendamento atual para um item, sem reinterpretar o passado. A V1 não cria uma tabela vazia de itens.
- **Novas formas de recebimento:** evoluir CHECK via migração ou adotar catálogo somente se configuração administrativa passar a ser requisito. Não exigir gateway para registrar dinheiro.
- **Integrações:** manter intenções/tentativas e regras comuns; um provedor novo não recebe acesso direto às tabelas. Dados específicos WhatsApp permanecem separados.
- **Relatórios:** começar com consultas, limites de período e índices. Somente medir e, se necessário, adotar views/materializações, índices adicionais ou particionamento.
- **Automações:** fila persistente simples e leases podem ser consumidos por mais de um worker; SKIP LOCKED e idempotência continuam necessários. Fila externa só se necessidade observada justificar.
- **Identidade:** id interno da cliente não muda com seu contato. Não generalizar agora para múltiplos salões, tenants, equipes ou perfis.

Portabilidade é do PostgreSQL suportado, não promessa de trocar por qualquer banco sem adaptação: range e EXCLUDE são escolhas conscientes. Hospedagem e plano serão definidos depois. Dimensionamento deve preservar manutenção individual, custo e simplicidade.

## 16. Ordem sugerida de criação das tabelas

A ordem é planejamento de dependências, não autorização de execução.

1. `administradora`, `clientes`, `servicos`, `configuracao_agenda`, `categorias_despesas`.
2. `sessoes_administrativas`, `tokens_recuperacao_senha`, `telefones_clientes`, `jornadas_semanais`, `bloqueios_agenda`, `operacoes_idempotentes`.
3. `agendamentos` (autorrelacionamentos definidos na própria criação ou adicionados após a tabela).
4. `links_privados_agendamento`, `recebimentos`, `despesas`, `notificacoes`, `consentimentos_comunicacao`, `eventos_auditoria`, `tarefas`.
5. `reembolsos`; instalar a integridade procedural financeira antes de permitir qualquer escrita de produção.
6. **Somente na integração futura:** `canais_whatsapp` → `eventos_whatsapp` → `propostas_whatsapp` → `mensagens_whatsapp` → `acoes_whatsapp` e `tentativas_mensagem`.

Aplicar alvos UNIQUE de FKs compostas antes das FKs. Constraints, triggers, privilégios e índices críticos pertencem às mesmas entregas revisadas; não deixar uma janela de produção com tabelas financeiras graváveis sem teto/idempotência. Criar os dois singletons por procedimento controlado; não criar administradoras a partir de um login Google desconhecido.

## 17. Estratégia futura de migrações

- D01–D10 estão aprovadas nos limites do §18. Estudar entidades/atributos/PKs/FKs, revisar a v1.1 e depois elaborar API.md; aprovar implementação explicitamente antes de classes, scripts ou banco, resolvendo as exceções do módulo.
- Mapear tipos, nomes e índices em SQLAlchemy; usar Alembic para evolução. Autogenerate é apoio, não garantia de capturar corretamente predicados, exclusão, triggers e privilégios.
- Desenvolver em banco independente com dados fictícios. Nenhuma migração ou teste destrutivo em produção.
- Criar constraints com nomes estáveis; revisar casts, locks e compatibilidade com dados existentes. Mudanças futuras seguem expansão, preenchimento validado e contração, quando necessário.
- Antes de NOT NULL/UNIQUE/EXCLUDE em dados legados, identificar e resolver conflitos explicitamente. Não descartar registros para fazer migração passar.
- Testar upgrade e procedimento de recuperação. Downgrade de código não é garantia de reverter dados ou migração destrutiva; documentar quando restauração/ação manual for necessária.
- Backup diário monitorado e cópia extraordinária antes de migração arriscada; testar restore. Separar credenciais de runtime, migração e backup.
- Executar verificação de integridade após publicação, inclusive reconciliação financeira e retomada de tarefas. Frontend/backend não executam recriação destrutiva de esquema ao iniciar.
- Sem dependência de recurso exclusivo de provedor. Nenhuma contratação, deploy, instalação, SQL ou migração foi realizada nesta etapa.

## 18. Decisões consolidadas e questões remanescentes

A aprovação de D01–D10 tem os limites abaixo; não significa implementação nem resolve automaticamente casos excepcionais. A versão 1.1 incorpora seis atributos e uma FK sem mudar as 26 entidades aprovadas como base.

### 18.1 Registro D01–D10

| ID | Decisão consolidada | Situação | Limite / detalhamento remanescente |
|---|---|---|---|
| D01 | Ativa idêntica = cliente + serviço + instante inicial em PENDENTE/CONFIRMADO; UNIQUE parcial, EXCLUDE, transação e idempotência | APROVADA | Implementação/testes futuros; não reabrir definição de duplicata |
| D02 | Contato prévio só para confirmar; recusa manual/automática dispensa contato; decisão manual WhatsApp em duas etapas | APROVADA | Resumo e autorização vinculados à proposta; não executar só por interpretação |
| D03 | Desconto/acréscimo autorizado com justificativa/histórico; separar preço original, ajustado e recebido integral; reembolsos totais/parciais com teto, sem multa | APROVADA COM DETALHAMENTO TÉCNICO PENDENTE | Correção com devoluções existentes, gratuidade e novos recebimentos após devolução não foram resolvidos |
| D04 | Identidade independente; um principal vigente; vínculos históricos; validação administrativa de titularidade e reativação | APROVADA COM DETALHAMENTO TÉCNICO PENDENTE | Fluxo proposto para inativas e comprovação em casos duvidosos ainda exigem validação |
| D05 | Reagendamento atômico e crédito auditado, explícito, mesma cliente; preservar origem/valor/data, sem nova receita/dívida automática | APROVADA COM DETALHAMENTO TÉCNICO PENDENTE | Diferenças de preço, devoluções anteriores e compensações requerem regras específicas |
| D06 | Snapshots imutáveis; jornada não cancela confirmados; sinalizar conflitos; pendência de serviço desativado exige revisão de Vilma | APROVADA | Revalidar disponibilidade atual; não substituir valores silenciosamente |
| D07 | Cadastro direto pode ter menos de 24h; respeita disponibilidade e recusa pendências sobrepostas na mesma transação | APROVADA | Antedência pública continua 24h; auditoria/notificações preservadas |
| D08 | Validades aprovadas; distinguir expiração, revogação, retenção, desativação, anonimização e exclusão | APROVADA COM DETALHAMENTO TÉCNICO PENDENTE | Logs 90 dias e auditoria geral 12 meses permanecem propostas; política definitiva e backups serão definidos |
| D09 | Gemini escolhido; áudio e interativo com cinco minutos por proposta, invalidação por mudança e deduplicação | APROVADA | Modelo, custos, limites, botões iniciais, lease/backoff/reconciliação e infraestrutura: DEFINIÇÃO OPERACIONAL FUTURA |
| D10 | Vilma pode corrigir falta equivocada com justificativa/auditoria, sem retorno arbitrário de terminais | APROVADA COM DETALHAMENTO TÉCNICO PENDENTE | Transição recomendada NAO_COMPARECEU → CONCLUIDO após término; casos anteriores ao término e efeitos excepcionais ainda em revisão |

### 18.2 Pendências reais — não reabrem decisões aprovadas

1. **Financeiro (D03/D05):** correção de recebimento com reembolsos, atendimentos gratuitos, novo recebimento após devolução, diferenças de preço/devoluções prévias/compensação em transferência. Não editar fatos nem simular pagamentos parciais para resolver esses casos.
2. **Clientes (D04):** validar fluxo proposto para inativa: resposta pública genérica → contato/revisão por Vilma → validação do principal/titularidade → reativação expressa → novo pedido pelo fluxo normal. Cadastro com bloqueio de segurança/privacidade exige análise específica; titularidade duvidosa não autoriza fusão ou transferência e ainda requer política de comprovação.
3. **Correção de falta (D10):** a autoridade para corrigir está aprovada. Recomenda-se NAO_COMPARECEU → CONCLUIDO somente após fim previsto e justificativa, sem reserva nova nem lançamento financeiro. Rankings por concluídos devem refletir a correção uma vez; validar relatórios históricos já emitidos, notificações e eventual falta indevida antes do fim, sem liberar retorno arbitrário a CONFIRMADO.
4. **Privacidade (D08):** textos/base legal, conservação de clientes/financeiro, auditoria financeira necessária, payloads e evidências, anonimização e descarte nos backups. Prazos técnicos de 90 dias/12 meses não são obrigação legal nem ordem automática de apagar provas.
5. **Operação (D09):** modelo Gemini, limites/custos de mídia, prazo dos botões iniciais, parâmetros das tarefas, retries/backoff, reconciliação e executor/hospedagem. Gemini e os cinco minutos de áudio/interativo já estão decididos.
6. **Contratos e implantação:** API.md após estudo das entidades; especificar prazo/emissão/rotação do contexto público, resposta recuperada e topologia segura de cookies/proxy. Definir CSP/origens/cabeçalhos finais no desenvolvimento e testar navegadores, sem assumir proteção já instalada.

### 18.3 Inconsistências corrigidas nesta consolidação

- Conclusão automática alinhada a REQUISITOS.md RF-027 e REGRAS_NEGOCIO.md RN-015, sem inferir presença/pagamento; removida referência antiga de conclusão exclusivamente manual.
- Cancelamento por estado alinhado a REGRAS_NEGOCIO.md RN-016 e SEGURANCA.md SEG-LINK-002.
- Link até 30 dias após término; grade de 15 minutos e serviço único/combinado deixaram de aparecer como decisões abertas.
- Multa de 50% do protótipo não integra esta versão. Reembolso parcial não significa pagamento parcial; ajuste não sobrescreve preço original.
- Google Gemini é provedor escolhido. Render/Neon continuam candidatos sem dependência obrigatória; hospedagem definitiva permanece aberta.
- Referências indicam origem + identificador; resumos antigos não criam outro conjunto normativo de RN. Etapas 0–8 estão harmonizadas em CHECKLIST.md, ARQUITETURA.md e CLAUDE.md.
- API.md foi preservado sem elaboração nesta etapa; documentação não equivale a implementação/teste.

### 18.4 Rastreabilidade

| Fonte | Cobertura principal |
|---|---|
| REQUISITOS.md RF-001–RF-011 | Serviços, disponibilidade, agendamentos e links; §§6, 10 e 12 |
| REQUISITOS.md RF-012–RF-017; SEGURANCA.md SEG-001–SEG-005 | Identidade, Google, sessões, recuperação; §§6, 12.7 e 13 |
| REQUISITOS.md RF-018–RF-036; REGRAS_NEGOCIO.md RN-001–RN-019 | Estados, snapshots, concorrência, clientes e serviço único; §§5–12 |
| REQUISITOS.md RF-037–RF-046; REGRAS_NEGOCIO.md RN-020–RN-024 | Ajustes, recebimentos, despesas, devoluções e relatórios |
| REQUISITOS.md RF-051–RF-071; SEGURANCA.md SEG-WA-001–SEG-WA-005 | Notificações, tarefas, integração e propostas |
| SEGURANCA.md SEG-API-004, SEG-SES-002 e SEG-XSS-001–SEG-XSS-008 | Recuperação pública, concorrência de revogação e prevenção XSS |
| ARQUITETURA.md §§6, 11–13 | PostgreSQL, tarefas, backups e continuidade |
| D01–D10, consolidação de 11/12/2026 | Registro de aprovação com limites e pendências acima |

## 19. Checklist de validação

### 19.1 Revisão documental desta entrega

- [x] Entidades justificadas por responsabilidade e classificadas em núcleo/futuras.
- [x] Todos os atributos possuem tipo, chave, nulabilidade, restrição/default e descrição.
- [x] FKs têm alvo, cardinalidade, obrigatoriedade, DELETE/UPDATE e justificativa no §7.
- [x] DER geral e recortes usam o mesmo conjunto de atributos e FKs do dicionário.
- [x] Modelo explica 1:1, 1:N, N:N, participação e autorrelacionamentos sem inventar tabelas.
- [x] Snapshots, financeiro independente, telefone histórico e reagendamento foram considerados.
- [x] Reembolsos parciais não implicam pagamentos parciais nem nova dívida.
- [x] Ranges, exclusão, unicidades, locks e acumulador financeiro têm responsabilidades diferenciadas.
- [x] Retenção técnica foi separada de validade e de obrigação legal.
- [x] Propostas dependentes de aprovação estão identificadas e não foram implementadas.
- [x] Somente BANCO_DE_DADOS.md é objeto de edição nesta etapa.

### 19.2 Validações obrigatórias na futura implementação — ainda não executadas

- [x] Consolidar D01–D10 nos limites aprovados e identificar separadamente exceções/definições futuras.
- [ ] Revisão final da v1.1 e estudo individual das entidades, atributos, PKs/FKs e relacionamentos.
- [ ] Elaborar API.md posteriormente, antes da autorização de implementação.
- [ ] Renderizar Mermaid no visualizador utilizado e validar legibilidade dos recortes.
- [ ] Testar FKs, nulabilidade, checks monetários inclusive NaN e unicidades parciais.
- [ ] Duas confirmações simultâneas, mesma hora e sobreposição parcial: só uma confirmação válida.
- [ ] Pedido público entrando durante confirmação: sem pendência sobreposta perdida na varredura.
- [ ] Pedido duplicado com chaves distintas: não duplica cliente nem solicitação ativa.
- [ ] Cadastro direto e alterações de disponibilidade concorrentes seguem a política aprovada.
- [ ] Reagendamento inválido/conflitante mantém original, links, pagamentos e tarefas intactos.
- [ ] Reagendamento válido preserva cadeia; realocação não altera receita/data original.
- [ ] Dois recebimentos concorrentes e correção repetida não duplicam entrada.
- [ ] Duas devoluções concorrentes não ultrapassam valor recebido; rollback mantém acumulador correto.
- [ ] Anulação/substituição financeira não apaga fatos nem trata devolução real como erro.
- [ ] Cancelamento de pendente antes/no início e confirmado com 24h/23h59 aplica limites exatos.
- [ ] Sessão expira no limite de 2h; login concorrente invalida anterior sem janela de duas sessões.
- [ ] Recuperação e botões não são consumidos duas vezes; CSRF e autorização não são contornados.
- [ ] Telefone transferido não revela histórico/link nem herda consentimento da titular anterior.
- [ ] Worker reiniciado recupera tarefas; worker com lease antigo não aplica efeito local duplicado.
- [ ] Webhook duplicado/fora de ordem e áudio ambíguo não duplicam alteração ou expõem dados.
- [ ] Proposta de áudio confirmada após 5min é rejeitada sem depender do job de expiração.
- [ ] Timeout externo não provoca reenvio cego nem promessa falsa de entrega exatamente uma vez.
- [ ] EXPLAIN, restauração de backup, migrações e políticas de retenção são verificados em ambiente separado.

A revisão estática da v1.1 comparou 26 entidades, 261 atributos do dicionário, suas 522 ocorrências nos 11 diagramas e 50 FKs do registro de relacionamentos com as arestas do DER geral. Não foram encontradas divergências de nomes, tipos, nulabilidade, alvos ou cardinalidades representadas. O diff também foi verificado quanto a erros de whitespace e ao escopo de arquivo único.

Os itens marcados são revisão estrutural/documental. Não representam testes de um PostgreSQL real, execução de triggers, renderização de diagramas ou aprovação do responsável.

## 20. Conclusão

O modelo proposto centraliza estado e integridade no PostgreSQL, usa Flask como autoridade de negócio e mantém apresentação, integrações e execução externa fora das garantias que só uma transação local pode oferecer. Unifica solicitações/atendimentos, conserva snapshots e contatos históricos e evita duplicar receita para alimentar relatórios.

As vinte entidades do núcleo suportam a operação sem WhatsApp ou IA. As seis entidades futuras registram canais, eventos, propostas, mensagens, ações e tentativas sem entregar permissões ao Gemini. D01–D10 foram consolidadas nos limites aprovados; exceções remanescentes e ajustes da v1.1 estão expostos para revisão.

Próximo: revisão final da v1.1 e estudo individual de entidades, atributos, PKs/FKs e relacionamentos; depois API.md. Aprovação da base arquitetural não autoriza criar tabelas, modelos, endpoints, migrações ou integrações automaticamente.
