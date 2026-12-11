SEGURANÇA — Sistema Manicure Vilma
Documento: docs/SEGURANCA.md
Versão: 1.1 — consolidação de 11/12/2026; decisões D01–D10 e proteção XSS obrigatória
Situação: controles consolidados documentalmente para revisão final; não implementados/testados. Estudo das entidades e posterior API.md precedem programação.
Escopo: site público (frontend/), painel privado (paineladm/), API Flask (backend/), PostgreSQL e, na última fase, WhatsApp Cloud API.
Documentos relacionados: REQUISITOS.md e REGRAS_NEGOCIO.md.
Princípio: a API Flask é a autoridade para autenticação, autorização, validação e gravação de dados. A interface React nunca é uma barreira de segurança suficiente.
1. Decisões aprovadas pela proprietária
   ID	Decisão
   SEG-001	Existe uma única identidade administrativa, previamente autorizada; não haverá cadastro público de administrador.
   SEG-002	A mesma administradora acessará por e-mail e senha ou Entrar com Google. Os dois meios conduzem à mesma identidade interna.
   SEG-003	A sessão vence exatamente 2 horas depois do login (expiração absoluta, sem extensão por atividade e sem “Lembrar de mim”).
   SEG-004	Permitir uma sessão/dispositivo ativo por vez. Novo login invalida a sessão anterior.
   SEG-005	Redefinição da senha local por e-mail, com link válido por 15 minutos, de uso único.
   SEG-006	Para ações administrativas comuns, apresentar uma confirmação explícita na interface. Essa preferência não elimina as verificações de segurança do backend.
   SEG-007	O link privado de cada solicitação é válido até 30 dias após a data do atendimento previsto, podendo ser revogado antes.
   SEG-008	No link privado, exibir somente nome abreviado, serviço, data, horário e status.
   SEG-009	Clientes terão cadastro com indicador ativo/`inativo`; 0 = inativo e 1 = ativo, preferencialmente representados como booleano no PostgreSQL.
   SEG-010	Preservar o histórico de alterações relevantes em agenda, pagamentos, serviços e segurança.
   SEG-011	O WhatsApp será implementado por último e não pode impedir o funcionamento do painel sem a integração.
   SEG-012	O WhatsApp Business atual da administradora enviará comandos de áudio ao número do bot; o WhatsApp pessoal atual receberá alertas e botões administrativos; o terceiro número, ainda não adquirido, será o remetente/receptor da Cloud API.
   SEG-013	O assistente de IA poderá interpretar comandos para os módulos administrativos, mas nunca executar operações diretamente: toda mudança requer validação no Flask e confirmação apropriada; mudanças de credenciais e exclusão irreversível exigirão autorização no painel.
Nota de consistência: SEG-003 substitui a preferência anterior de sessão por sete dias. Não implementar duração de sete dias nem opção “Lembrar de mim”.
2. Dados e fronteiras de confiança
2.1 Dados tratados
- Administradora: identificação autorizada, e-mail, credencial local protegida (hash), vínculo à identidade Google e sessões.
- Clientes: nome, telefone e histórico relacionado a serviço, solicitação, horário, situação e pagamentos quando aplicável.
- Agenda/financeiro: solicitações, agendamentos, preço histórico, recebimentos, despesas, correções e eventos de auditoria.
- Integrações: segredos de autenticação, tokens de API e eventos recebidos de provedores; nunca devem ser expostos ao navegador.
  Nome, telefone e histórico de atendimento são dados pessoais, mesmo sem CPF ou e-mail. Devem ser tratados de acordo com a LGPD. O projeto não prevê coletar dados pessoais sensíveis de clientes.
  2.2 Limites de confiança
1. frontend/ é público: seus dados nunca são confiáveis só porque vieram do formulário.
2. paineladm/ é privado na interface, mas toda autorização é revalidada no Flask.
3. backend/ aplica autenticação, autorização, proteção CSRF, validações e limites de requisição.
4. PostgreSQL guarda dados e impõe integridade; não recebe credenciais de acesso direto do browser.
5. WhatsApp é um canal externo. Mensagem recebida, número exibido, áudio transcrito ou clique isolado não substituem verificação de origem, autorização e confirmação.
6. Autenticação e identidade administrativa
   SEG-AUT-001 — Conta única
   - Criar previamente a identidade administrativa por procedimento controlado de inicialização, sem rota pública de cadastro.
   - Todas as rotas e operações administrativas devem confirmar a identidade autorizada no servidor.
   - Respostas para usuários sem permissão devem ser genéricas e não revelar existência de contas ou dados.
     SEG-AUT-002 — Login por e-mail e senha
   - Identificar a conta autorizada e conferir a senha pelo backend.
   - Armazenar apenas hash apropriado para senhas, preferencialmente Argon2id, com biblioteca atualizada e parâmetros revisáveis.
   - Nunca guardar senha em texto puro, reversível, logs, frontend, Git ou variáveis de ambiente.
   - Comparações de credenciais e respostas devem evitar enumeração de contas; limitar tentativas abusivas de login.
   - Não permitir criação de contas via formulário de login.
     SEG-AUT-003 — Login Google (OpenID Connect)
   - Usar fluxo oficial de autenticação Google; validar no servidor assinatura/credenciais, emissor, audiência, expiração e os demais parâmetros aplicáveis.
   - Proteger o fluxo com state e nonce; usar PKCE quando aplicável ao fluxo adotado.
   - Vincular o identificador estável Google (sub) à mesma conta administrativa interna por procedimento autorizado, nunca apenas por coincidência de nome exibido.
   - Uma conta Google desconhecida não cria novo administrador, mesmo que o provedor autentique corretamente.
   - Após autenticação Google ou local, emitir o mesmo tipo de sessão de aplicação, controlada pelo Flask.
   - Segredos do OAuth ficam apenas no servidor; não usar tokens Google como autorização permanente da API.
     SEG-AUT-004 — Recuperação de senha local
7. A administradora pede recuperação, informando o e-mail.
8. API responde de modo genérico, sem confirmar se o e-mail existe.
9. Para conta local habilitada, emitir token aleatório forte, válido por 15 minutos e uma única utilização, associado à finalidade de redefinição.
10. Guardar somente a representação protegida do token no servidor; transmitir o token apenas no link enviado pelo provedor de e-mail.
11. Validar expiração e uso; ao alterar a senha, invalidar token e sessões existentes.
12. Não expor tokens em logs, analytics ou URLs de terceiros. Evitar vazamento por Referer na página de redefinição.
13. Aplicar limitação de tentativas e envios; o provedor de e-mail será selecionado em ARQUITETURA.md.
    Importante: a recuperação da senha local não altera a senha da conta Google. Se a dificuldade for acessar o Google, a recuperação acontece nos serviços do próprio Google.
14. Sessão, cookies e dispositivo único
    SEG-SES-001 — Modelo de sessão
    - Preferir sessão opaca gerenciada e revogável pelo servidor, armazenada em banco/armazenamento de sessão; não depender somente de um cookie assinado sem controle central.
    - Cookie contém identificador aleatório de sessão, não senha nem dados sensíveis.
    - O backend registra horário de criação, expiração absoluta, identificador da identidade administrativa, revogação e último uso apenas quando necessário para auditoria.
    - Expiração: expires_at = login_em + 2 horas; não renovar automaticamente o vencimento durante o uso.
    - Em cada requisição protegida, verificar se a sessão existe, é a atual e ainda é válida. Expiração deve ocorrer no servidor, mesmo que a página esteja aberta.
    - Ao expirar: responder 401; o React remove dados privados de sua interface, informa que a sessão expirou e direciona para novo login.
    - Ao sair: revogar a sessão no backend e invalidar o cookie.
      SEG-SES-002 — Somente uma sessão
    - O segundo login, seja por Google ou senha, revoga atomicamente a sessão anterior.
    - Computador e celular não podem manter sessões ativas simultaneamente.
    - A sessão invalidada recebe 401 ao fazer nova requisição, sem consultar dados privados.
    - Login, logout, troca de senha e revogação adquirem guarda exclusiva sobre administradora; operação web crítica adquire guarda compartilhada sobre a mesma linha, revalida sessão atual/não revogada e prazo após o lock e conserva a guarda até commit/rollback. Depois bloqueia recursos na ordem comum de BANCO_DE_DADOS.md §12.1.
    - Uma operação já protegida pode concluir antes da revogação; o novo login aguarda sua transação curta, revoga e só retorna sucesso após commit. Se revogação ganhar a guarda primeiro, a operação antiga é negada. Não permitir efeito crítico validado apenas antes da espera pelo lock.
    - Revalidar expiração antes dos efeitos e da finalização; não renovar prazo. Guarda não recupera dados já enviados nem desfaz efeitos externos/commits anteriores; latência e commit em andamento não equivalem a cancelamento instantâneo. Não manter lock durante interação humana, rede ou IA.
      SEG-SES-003 — Atributos dos cookies
    - HttpOnly: JavaScript não lê o cookie de sessão; isso sozinho não impede XSS nem requisições maliciosas dentro de uma sessão autenticada (SEG-XSS-006).
    - Secure: somente transmitir por HTTPS em produção.
    - SameSite=Lax: configuração-base recomendada para subdomínios do mesmo site, sujeita à validação do fluxo OAuth e da implantação.
    - Preferir cookie host-only, de escopo restrito ao host da API quando viável; evitar Domain abrangendo todos os subdomínios sem necessidade.
    - Aplicar Path mínimo compatível, expiração coerente com a sessão e proteção contra fixação de sessão (identificador novo após login).
    - Não armazenar identificadores de sessão ou tokens administrativos no localStorage/`sessionStorage`.
      Domínios: adm.<domínio> e api.<domínio> são origens diferentes, mesmo pertencendo ao mesmo site. É necessário configurar credentials, CORS restrito e CSRF corretamente. O domínio final será definido em ARQUITETURA.md.
      SEG-SES-004 — CSRF e CORS
    - Proteger requisições com efeito (POST, PUT, PATCH, DELETE etc.) usando token CSRF validado pelo servidor; login/logout e mudança de credenciais devem receber proteção adequada ao seu fluxo.
    - Disponibilizar token CSRF por mecanismo seguro separado do cookie HttpOnly de sessão, para que o frontend o envie em cabeçalho próprio.
    - Verificar Origin/`Referer` quando apropriado como camada complementar.
    - Não tratar SameSite ou CORS como substitutos de CSRF.
    - Autorizar explicitamente apenas as origens necessárias no CORS, sem * com credenciais.
    - Restringir métodos, cabeçalhos e formatos aceitos conforme cada endpoint.
      SEG-SES-005 — Confirmação de operações
    - Antes de confirmar/recusar agendamentos, registrar pagamento, reembolso, alterações importantes ou desativação, solicitar confirmação clara na interface.
    - A confirmação não substitui autorização, CSRF, integridade, controle de concorrência, proteção contra duplicidade nem trilha de auditoria.
    - Mudança de senha ou vínculo Google exige comprovação adequada da identidade (senha atual, novo fluxo de autenticação ou recuperação verificada); confirmação visual sozinha não é suficiente para essas ações.
15. Rotas públicas, API e validação de dados
    SEG-API-001 — Autorização por operação
    - Dividir explicitamente endpoints públicos (serviços, disponibilidade, criação e consulta controlada de solicitações) e privados (painel/gestão).
    - ProtectedRoute.jsx serve apenas à experiência de navegação; Flask bloqueia efetivamente acessos não autorizados.
    - Rotas administrativas do painel só aceitam a identidade previamente autorizada, com sessão válida; ações recebidas por webhook WhatsApp passam por um fluxo de autorização separado e restrito, sem reutilizar nem contornar a sessão do navegador.
    - Validar formato, tamanho, tipo, obrigatoriedade e limites dos campos recebidos, incluindo nome, telefone, serviço, datas e horários.
    - Não confiar em preço, duração, status ou identidade de cliente recebidos do navegador: consultar valores oficiais do backend/banco.
    - Restringir consultas, filtros, ordenações e volume de resultados para evitar extração massiva.
      SEG-API-002 — Proteção de disponibilidade e financeiro
    - Confirmar um horário apenas com checagem atômica contra sobreposição, conforme REGRAS_NEGOCIO.md.
    - Não permitir que dois canais (painel e WhatsApp) confirmem simultaneamente agendamentos conflitantes.
    - Recusa automática de pendências concorrentes deve ser consistente com a confirmação efetivamente gravada.
    - Registrar pagamento, correção e reembolso com idempotência e histórico; não gerar entradas financeiras duplicadas em cliques repetidos.
    - Não inferir pagamento com base na conclusão automática do atendimento.
      SEG-API-003 — Abuso e mensagens de erro
    - Aplicar limites de requisições por origem/identificadores apropriados em login, recuperação, solicitações, consulta por link e ações sensíveis.
    - Responder com erros seguros, sem stack traces, SQL, tokens, credenciais ou informação pessoal em excesso.
    - Monitorar padrões anormais sem usar IP ou telefone como única prova de identidade.
    - Exigir HTTPS em produção.
      SEG-API-004 — Idempotência pública e recuperação segura
    - Chave idempotente identifica a operação, não autentica cliente nem autoriza consultar histórico/link. Não recuperar segredo por telefone, combinação de campos públicos ou chave isolada.
    - Proposta técnica: antes do envio, estabelecer contexto opaco do navegador por cookie HttpOnly, Secure em produção, SameSite/escopo restritos e proteção CSRF apropriada. Cookie de contexto público não é sessão administrativa e não concede acesso ao painel.
    - Registrar somente contexto_publico_hash e contexto_publico_expira_em na operação pública, vinculados à chave, escopo, payload canônico e resultado mínimo. Conferir esses vínculos, o cookie e o prazo antes de recuperar a resposta original.
    - Repetição com contexto válido pode recuperar somente o resultado daquela criação, incluindo seu link ainda válido, sem consultar dados de outros pedidos. O token não fica em resultado_minimo em claro; recuperá-lo da cópia cifrada somente após todas as verificações.
    - Contexto ausente, diferente, expirado, cookie bloqueado ou link revogado/expirado não pode ser substituído por telefone/chave; retornar informação genérica e orientar recuperação assistida. Limitar tentativas, proteger cache/Referer e não registrar contexto/chaves/links completos em logs.
    - Prazo curto do contexto e protocolo de emissão/renovação serão detalhados no API.md; não ultrapassar validade do link nem renovar recuperação indefinidamente. Domínios/proxy precisam permitir o cookie seguro; falha de cookies não autoriza reduzir a proteção.
16. Link privado individual de solicitação
    SEG-LINK-001 — Emissão, associação e acesso
    - Gerar um token aleatório, criptograficamente seguro e não previsível para cada solicitação (inclusive quando a cliente já existe).
    - Associar o token à solicitação específica, não ao conjunto de dados/histórico da cliente.
    - O link privado não é login do painel nem acesso aos dados de outras clientes.
    - Restringir a tela a: nome abreviado, serviço, data, horário e status. Não mostrar telefone, finanças, lista de clientes ou agenda administrativa.
    - A administradora autenticada poderá copiar/compartilhar o link na lista de solicitações.
    - Não usar ID sequencial como segredo. Não registrar token integral em logs, analytics ou ferramentas de rastreamento.
    - Configurar políticas de cache e Referrer-Policy para reduzir vazamento do token.
    - Por ser um link de posse, qualquer pessoa com o endereço poderá consultar o conjunto limitado de dados. Explicar isso ao compartilhar e não indexar a página em buscadores.
      SEG-LINK-002 — Validade e revogação
    - Validade aprovada: até 30 dias após a data/hora prevista de término do atendimento; o início/fim previsto do serviço deve estar registrado.
    - A administradora poderá revogar antes do prazo e, se necessário, emitir novo link, invalidando o anterior.
    - Um token expirado/revogado não pode consultar nem cancelar.
    - Um agendamento cancelado ou recusado pode continuar sendo consultado pelo link válido, com seu status, mas não ser cancelado uma segunda vez.
    - Solicitações pendentes cujo horário já passou continuam no histórico de acordo com as regras de negócio, mas o link não concede novas ações após o vencimento.
    - Para cancelamento pela cliente, PENDENTE exige instante anterior ao início; CONFIRMADO exige pelo menos 24h de antecedência. Validar estado, horário, link e não duplicação no Flask; abaixo de 24h no confirmado, orientar contato com Vilma.
    - Antes de executar o cancelamento, exigir uma etapa explícita de confirmação no site.
    - Se o link for compartilhado indevidamente ou houver suspeita de vazamento, a administradora pode revogá-lo imediatamente.
17. Cadastro de clientes, privacidade e LGPD
    SEG-DAD-001 — Cadastro simples e desativação
    - Armazenar apenas os dados planejados: nome, telefone e histórico de solicitações/serviços/horários, com dados financeiros relacionados quando necessários ao funcionamento.
    - Usar indicador ativo: true/`1` = ativa; false/`0` = inativa. O PostgreSQL pode usar tipo BOOLEAN.
    - Desativar não apaga automaticamente o histórico financeiro e de agendamentos.
    - A lista principal poderá omitir cadastros inativos, mantendo pesquisa administrativa quando autorizada.
    - Identidade interna independe do contato; um telefone principal vigente por cliente, com vínculos históricos. Troca de titularidade e reativação exigem validação administrativa; não transferir dados, links ou consentimentos por simples conhecimento de telefone.
    - Fluxo proposto para novas solicitações de inativas: retorno público genérico, revisão por Vilma e reativação validada antes de novo pedido regular. Bloqueio de segurança/privacidade e titularidade duvidosa não são liberados automaticamente; comprovação e exceções permanecem em BANCO_DE_DADOS.md D04.
    - Não exibir informações de clientes em endpoints públicos, exceto os campos mínimos permitidos no link individual.
      SEG-DAD-002 — Privacidade e pedidos de titulares
    - Mesmo sem CPF/e-mail, nome e telefone são dados pessoais sob a LGPD.
    - A desativação administrativa não substitui a avaliação de pedidos de acesso, correção ou eliminação de dados pessoais.
    - Não é necessário criar agora uma tela sofisticada de exclusão. O projeto deve prever procedimento administrativo documentado para analisar solicitações de titulares e preservar somente registros cuja retenção seja legítima ou obrigatória.
    - Prazo geral de retenção dos cadastros e a forma do procedimento serão definidos antes da implantação. Não inventar prazo de eliminação automática.
    - Exigir consentimento específico e claro para comunicações WhatsApp quando aplicável; registrar evidência de aceite e finalidade. Não usar o aceite para permitir publicidade não solicitada.
    - Em desenvolvimento, utilizar dados fictícios/anônimos sempre que possível.
18. Auditoria e monitoramento
    SEG-AUD-001 — Eventos auditáveis
    Registrar, quando pertinente: identificação da administradora/sistema, horário, operação, recurso afetado, identificador do registro, resultado e origem (painel, job automático ou WhatsApp).
Eventos mínimos:
- Logins, tentativas suspeitas, logout, troca/recuperação de senha, sessão invalidada e vínculo Google.
- Confirmação, recusa, cancelamento, reagendamento, conclusão automática e correção para não compareceu.
- Cadastro, edição e desativação de serviços/clientes.
- Recebimentos, alterações, despesas e reembolsos.
- Revogação e reemissão de links privados.
- Processamento dos webhooks e lembretes, na fase WhatsApp.
- Comandos administrativos por áudio: remetente autorizado, transcrição/processamento, proposta de operação, confirmação, resultado e eventual rejeição (sem guardar o conteúdo integral do áudio).
  Não registrar senhas, tokens de sessão, tokens completos de links, segredos OAuth, conteúdo integral de mensagens ou dados pessoais desnecessários.
  SEG-AUD-002 — Proteção dos registros
- Somente backend e serviços autorizados gravam logs/auditoria.
- Evitar edição/apagamento indiscriminado da trilha de auditoria.
- Definir retenção e acesso aos logs nos documentos de infraestrutura/privacidade.
- Falhas devem ser identificáveis sem exibir informações sensíveis no navegador.
9. WhatsApp Cloud API — implementar por último
   SEG-WA-001 — Configuração e autorização
   - Manter os dois fluxos previstos em REGRAS_NEGOCIO.md: alertas à administradora e mensagens às clientes, com um único backend Flask.
   - Haverá um terceiro número remetente dedicado à API, ainda não adquirido/configurado.
   - O WhatsApp Business atual de Vilma será o canal autorizado para enviar áudios/comandos ao bot. O WhatsApp pessoal atual será o destinatário de alertas de solicitações e botões de confirmar/recusar.
   - O terceiro número da Cloud API será o contato do bot que recebe os áudios e envia mensagens à administradora e às clientes. Os dois números da administradora são destinatários/remetentes autorizados, mas com permissões distintas.
   - A administradora deve conversar com a cliente antes da confirmação; o canal escolhido para essa conversa não altera a exigência de contato prévio.
   - Segredos/token da Meta ficam apenas no servidor e devem ser protegidos e rotacionáveis.
   - Confirmar viabilidade e aprovação da conta/números, modelos de mensagem e custos antes da implementação.
     SEG-WA-002 — Webhooks e botões
   - Verificar autenticidade dos webhooks conforme mecanismos oficiais da Meta: validar a assinatura X-Hub-Signature-256 com HMAC-SHA256 sobre o corpo bruto, usando o segredo do aplicativo e comparação em tempo constante. O token de verificação inicial do webhook não substitui essa verificação. Rejeitar eventos inválidos antes de processar mídia ou comandos.
   - Verificar que eventos interativos de aprovação/recusa sejam de um webhook autenticado e correspondam ao número pessoal autorizado, à solicitação real e a uma ação pendente válida. Comandos de áudio administrativos só serão aceitos do WhatsApp Business autorizado.
   - Normalizar os números para identificação consistente e compará-los com uma lista de remetentes autorizados configurada no backend; números não autorizados não devem receber informações privadas ou executar ações. A validação do número é necessária, mas não suficiente como autenticação forte caso a conta/aparelho seja comprometido.
   - Vincular cada botão a um identificador opaco, aleatório, com escopo de operação, destinatário autorizado, expiração curta e uso único; rejeitar respostas repetidas, expiradas ou associadas a outra solicitação.
   - Toda decisão administrativa manual via WhatsApp, inclusive recusa, exige proposta/resumo e segunda interação autorizadora. Contato prévio com a cliente é exigido somente antes de confirmar; recusas manuais/automáticas dispensam contato.
   - Revalidar no Flask todos os requisitos de aprovação, inclusive conflito de horários e estado da solicitação.
   - Tratar eventos repetidos, atrasados, fora de ordem ou antigos com idempotência e registro do resultado.
   - Não autorizar uma ação administrativa só porque o usuário clicou em um botão reproduzido ou enviou texto parecido.
     SEG-WA-004 — Comandos administrativos por áudio e IA
   - Receber os áudios somente pelo número da Cloud API, a partir do WhatsApp Business previamente autorizado; validar o webhook antes de consultar/baixar a mídia pelo identificador entregue pela Meta.
   - Validar tipo, tamanho, duração e formato da mídia; impor limites de uso e custos; utilizar transporte seguro e arquivos temporários protegidos. Evitar guardar áudio bruto e transcrição por prazo indeterminado; definir retenção mínima necessária e descarte no planejamento de implantação.
   - Utilizar a API do Google Gemini, provedor escolhido sem gratuidade garantida; modelo, limites e custos serão definidos na integração. Eliminar áudio após processamento, salvo necessidade justificada, incluindo limpeza de temporários em falha. Transcrever o áudio e interpretá-lo como proposta de comando estruturado com operação e parâmetros explícitos. A transcrição/IA não é autoridade para decidir preços, clientes, horários, permissões ou regras de negócio.
   - Usar lista explícita de operações permitidas, formato estruturado validado no Flask e rejeição de comandos desconhecidos, ambíguos, incompletos, contraditórios ou fora do escopo. Tratar áudios, transcrições e resultados do modelo como entradas não confiáveis; não obedecer a instruções que tentem modificar regras, ignorar segurança ou executar ferramentas arbitrárias (prompt injection).
   - Consultas administrativas poderão retornar somente os dados necessários ao canal autorizado; minimizar exposição de dados pessoais em notificações e respostas.
   - Antes de gravar qualquer alteração (agenda, cadastro, serviço, financeiro ou configurações), enviar um resumo preciso da proposta e solicitar confirmação explícita e vinculada àquela operação. Se faltar informação, perguntar à administradora; não completar valores, identidade da cliente ou datas por suposição.
   - Para operações financeiras sensíveis, reembolsos, cancelamentos em massa e outras alterações de alto impacto, exigir proteção reforçada e, quando necessário, confirmação no painel com sessão válida. Alteração de senha, vínculo Google e exclusão irreversível não serão executados diretamente por áudio; o áudio poderá apenas iniciar a solicitação a ser autorizada no painel.
   - Conferir novamente identidade, permissão, conflito de agenda, estado atual e regras de negócio no momento da execução. Registrar idempotência por identificador de evento/comando para impedir alterações duplicadas em reenvios e falhas de rede.
   - O modelo de IA não terá acesso direto ao PostgreSQL, credenciais, SQL arbitrário nem ferramentas sem lista de permissão. A mesma lógica de negócio do Flask deve atender painel e automação, sem dois sistemas independentes.
   - O canal WhatsApp utiliza autorização própria, independente da sessão de 2 horas do painel. A expiração de confirmação pendente por WhatsApp não amplia nem renova a sessão do navegador.
SEG-WA-003 — Notificações e tarefas
- Enviar mensagens de confirmação, recusa, cancelamento e lembrete somente sob condições aprovadas e respeitando consentimento/templates/políticas da Meta.
- Lembretes não podem ser disparados para atendimento cancelado, recusado, concluído ou já passado.
- Executar agendamentos de tarefas no servidor, independentemente de o navegador estar aberto.
- Guardar identificadores de mensagem e resultado de envio necessários à prevenção de duplicidade, com retenção e privacidade adequadas.
- Quando a API ainda não estiver ativa, o painel precisa continuar operante, com comunicação manual à cliente.
SEG-WA-005 — Validade da proposta, transporte e reemissão
- Áudio e decisão interativa têm cinco minutos contados de proposta_em, marco local de emissão: resumo validado/congelado e disponibilizado para o primeiro envio. expira_em é fixado na mesma transação e ligado à proposta e aos seus parâmetros.
- Esse marco não comprova entrega nem leitura. Fila, transporte, indisponibilidade, callback tardio e reenvio consomem a janela; não a reiniciam. Antes de enviar e executar, conferir prazo atual; resumo já expirado não é enviado como proposta executável.
- Ações de confirmação nunca vencem depois da proposta. Alterar parâmetros invalida proposta/ações anteriores. Nova janela exige nova proposta identificável, novo resumo e autorização explícita, com revogação da anterior; não reabrir automaticamente pelo simples retry do worker.
- Prazo dos botões iniciais e parâmetros de entrega/reconciliação ficam para a integração. Não usar momento de leitura informado pelo provedor para ampliar prazo retroativamente.
10. Segurança de infraestrutura e implantação
    - Todas as interfaces e APIs de produção devem usar HTTPS com certificados válidos.
    - Chaves e senhas somente em armazenamento de segredos/variáveis de ambiente apropriado ao provedor, nunca em repositório, arquivo público ou bundle Vite.
    - Variáveis expostas por VITE_ são públicas no frontend; não colocar ali segredos de banco, Meta, Google ou provedor de e-mail.
    - O PostgreSQL deve ser acessível apenas pelos serviços necessários, com credencial de privilégio mínimo e conexões cifradas quando disponíveis.
    - Aplicar atualizações de segurança às dependências e remover pacotes não utilizados.
    - Configurar política de backup, criptografia quando pertinente, teste de restauração e acesso restrito às cópias.
    - Aplicar obrigatoriamente SEG-XSS-001–SEG-XSS-008 e seus testes futuros; definir CSP/cabeçalhos compatíveis com React/GSAP/Google OAuth e publicação, além de limites e monitoramento.
    - A política concreta de CORS, DNS, domínio, armazenamento de sessão, backup e hospedagem será detalhada em ARQUITETURA.md e API.md.
10.1 Proteção contra XSS

SEG-XSS-001 — Content Security Policy (CSP)
- Obrigatória nos documentos do site e painel: restringir scripts e recursos às origens efetivamente necessárias; bloquear scripts inline não autorizados, handlers inline e execução dinâmica. Evitar unsafe-inline e unsafe-eval; não liberar origens amplas para fazer uma integração funcionar.
- Usar scripts/bundles locais de React e GSAP. Scripts estáticos inline legítimos precisam de hashes exatos ou futura externalização; HTML dinâmico pode usar nonce imprevisível por resposta. Nunca fixar um nonce no arquivo/configuração nem reutilizá-lo como segredo de longa duração. Hashes devem acompanhar mudanças dos arquivos.
- Definir default-src restritivo, script-src, script-src-attr, style-src, connect-src, img-src, font-src e media-src conforme inventário. Prever object-src 'none' e base-uri restrito; no painel, frame-ancestors 'none'. Não presumir que uma lista de scripts autorizados substitua codificação de saída.
- Avaliar estilos/atributos legítimos e alterações CSSOM de GSAP/React na implantação, sem liberar estilos/scripts arbitrários de usuário. A política final deve funcionar com os recursos reais e não copiar permissões do servidor de desenvolvimento Vite para produção.
- Google OAuth/OIDC segue o fluxo escolhido. Se usar Google Identity Services, autorizar somente os recursos oficiais necessários em script-src/frame-src/connect-src/style-src, conforme documentação vigente; permitir iframe filho de login não significa permitir incorporação do painel por terceiros. Não incluir curingas de Vercel/Google ou origens de Gemini/Meta no navegador sem necessidade: essas APIs são do backend.
- Testar inicialmente com relatórios CSP em ambiente controlado e depois aplicar política bloqueante; Report-Only sozinho não cumpre a proteção. Evitar que relatórios capturem links privados ou dados pessoais.

SEG-XSS-002 — Output Encoding (codificação de saída)
- Nome, telefone, descrição de despesa, serviços, justificativas, observações e dados de PostgreSQL/WhatsApp/Gemini são texto não confiável quando exibidos.
- Codificar conforme o contexto HTML, atributo ou URL; manter atributos entre aspas e validar URLs/protocolos. Não interpolar esses dados em código JavaScript, CSS ou handlers.
- Usar renderização textual padrão do React e autoescape de templates Flask quando aplicáveis; não marcar texto externo como HTML confiável. Escape HTML não torna uma URL javascript: segura.
- Guardar dados canônicos, não dados previamente escapados como mecanismo de defesa. Codificação ocorre a cada saída, inclusive em erros, filtros, resultados administrativos e auditoria. Validação de entrada não a substitui.

SEG-XSS-003 — Input Validation (validação de entrada)
- Flask valida obrigatoriamente nome/telefone, descrição de despesas, nome de serviços, justificativas, observações, parâmetros de API, conteúdo WhatsApp e respostas estruturadas Gemini.
- Conferir tipo, tamanho, formato, campos permitidos, valores e referências; rejeitar conteúdo/estrutura inesperados. Validação no frontend melhora UX, mas não autoriza gravação nem substitui backend ou saída contextual.
- Tratar também dados persistidos como não confiáveis ao exibir. Não usar blacklist de palavras/script como única proteção e não criar uma coluna HTML nova para texto simples.

SEG-XSS-004 — Safe DOM Manipulation (DOM e URLs seguros)
- No JavaScript público, priorizar textContent e createElement; não usar innerHTML/outerHTML com dados não confiáveis. Proibir document.write dinâmico, eval, Function e equivalentes que executem conteúdo recebido.
- Em React, usar JSX textual e evitar dangerouslySetInnerHTML. Bibliotecas e componentes também devem preservar essa fronteira; um dado vindo do banco não se torna código confiável.
- Construir URLs com APIs próprias, codificar componentes e permitir somente protocolos/origens necessários; bloquear javascript: e esquemas executáveis. Links externos de contato, inclusive WhatsApp, não autorizam scripts recebidos.
- O protótipo existente contém usos de innerHTML: futura integração deve revisar os pontos que receberão dados reais. Esta consolidação não altera esses arquivos nem declara o protótipo protegido.

SEG-XSS-005 — HTML Sanitization (quando necessária)
- V1 usa texto simples para entradas de usuárias; não aceitar HTML quando texto atende ao requisito.
- Se uma funcionalidade futura aprovada precisar renderizar HTML externo, adotar sanitizador mantido, como DOMPurify, com allowlist restritiva, atualização e testes. Não instalar biblioteca agora nem escrever sanitização própria baseada somente em regex.
- Não alterar o HTML já sanitizado de modo que reintroduza conteúdo executável; sanitização não dispensa validação, saída adequada ou CSP.

SEG-XSS-006 — Cookies e limites de HttpOnly
- Preservar sessão opaca revogável, HttpOnly, Secure em HTTPS, SameSite compatível, escopo restrito, duas horas absolutas e uma sessão administrativa ativa.
- HttpOnly impede leitura direta do cookie por JavaScript, mas XSS ainda pode manipular a página e disparar ações autenticadas. CSRF, CORS e SameSite não neutralizam execução maliciosa na própria origem.
- Aplicar prevenção XSS sem remover CSRF, revalidação da sessão, rate limiting, autorização, integridade e idempotência; não introduzir JWT.

SEG-XSS-007 — Security Headers e responsabilidades

| Cabeçalho | Diretriz documental |
|---|---|
| Content-Security-Policy | Política por aplicação/ambiente; frame-ancestors controla quem incorpora o documento; entregar pelo cabeçalho HTTP, sem depender de meta para essa diretiva. |
| X-Content-Type-Options | nosniff; servir JSON, JS, CSS e HTML com Content-Type apropriado. |
| X-Frame-Options | DENY no painel quando compatível, alinhado a frame-ancestors 'none'; não relaxar apenas para liberar um iframe filho legítimo. |
| Referrer-Policy | Política restritiva; páginas com tokens usam no-referrer e não incluem analytics/terceiros que recebam o segredo. |
| Strict-Transport-Security | Produção HTTPS; prazo, subdomínios e eventual preload serão definidos após validação dos domínios/TLS. |
| Permissions-Policy | Negar recursos sem uso aprovado e permitir apenas os necessários; não habilitar captura de microfone apenas porque há áudio recebido pelo WhatsApp. |
- Vercel configura cabeçalhos das respostas HTML/recursos estáticos de frontend e painel; Flask configura suas respostas/API e páginas eventualmente servidas. Proxy/CDN deve preservar a política final; conferir respostas efetivamente recebidas.
- CSP em uma resposta JSON da API não protege automaticamente o documento HTML hospedado na Vercel. Nonce dinâmico exige HTML e cabeçalho correspondentes por resposta; hospedagem estática não torna um nonce constante seguro.
- Não depender de X-XSS-Protection, mecanismo obsoleto, como defesa. Nenhum cabeçalho substitui saída contextual/DOM seguro.

SEG-XSS-008 — Tipos de XSS e cobertura
- Stored XSS: texto malicioso persistido em cliente, serviço, despesa, justificativa ou auditoria. Prevenir com texto simples, codificação em toda leitura, DOM seguro e CSP; dado salvo não é dado confiável.
- Reflected XSS: parâmetro, filtro ou erro devolvido ao navegador. Validar e codificar no contexto, retornar JSON seguro e não refletir conteúdo em HTML/código executável.
- DOM-based XSS: URL/hash, storage ou resposta de API chega a um sink inseguro no cliente. Usar textContent/JSX, URLs validadas, sem eval/HTML dinâmico não confiável, inclusive para WhatsApp/Gemini.
- Proteger as três classes no site, painel e respostas Flask; não criar novas tabelas para XSS.

Checklist futuro de segurança XSS — não executado nesta etapa:
- [ ] Testar proteção contra Stored XSS.
- [ ] Testar proteção contra Reflected XSS.
- [ ] Testar proteção contra DOM-based XSS.
- [ ] Verificar funcionamento da CSP.
- [ ] Verificar cabeçalhos HTTP de segurança.
- [ ] Verificar a configuração HttpOnly, Secure e SameSite.
- [ ] Verificar a renderização segura de dados provenientes do PostgreSQL.
- [ ] Verificar a manipulação segura de URLs.
- [ ] Verificar conteúdos provenientes do WhatsApp e Google Gemini.

Referências técnicas: [OWASP — prevenção XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [OWASP — CSP](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html), [MDN — CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy), [Google — CSP para Identity Services](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid#content_security_policy) e [Vercel — cabeçalhos](https://vercel.com/docs/cdn-security/security-headers). Aplicar às integrações efetivamente escolhidas, sem alegar configuração/teste nesta entrega.

11. Critérios de aceitação e testes de segurança
    ID	Cenário	Resultado exigido
    CS-001	Pessoa não autenticada chama API administrativa	401 ou resposta de autorização adequada; nenhuma informação privada retorna.
    CS-002	Conta Google desconhecida tenta entrar	Nenhuma nova administradora é criada; acesso negado.
    CS-003	Senha incorreta é enviada repetidamente	Limitação de abuso e erro genérico.
    CS-004	Sessão alcança exatamente 2 horas após login	Requisições protegidas são negadas; React solicita novo login.
    CS-005	Novo login concorre com operação crítica da sessão anterior	Guarda ordena os commits: operação protegida termina antes da revogação ou é rejeitada; após commit do novo login, a sessão anterior não autoriza novos efeitos.
    CS-006	Administradora faz logout	Cookie deixa de identificar sessão válida no servidor.
    CS-007	Requisição com cookie válido mas CSRF ausente/incorreto altera estado	Operação rejeitada.
    CS-008	Script JavaScript tenta ler cookie de sessão	Cookie HttpOnly não é acessível por document.cookie.
    CS-009	Solicitação pública altera preço ou status no payload	Backend ignora/nega campos não autorizados e calcula com dados oficiais.
    CS-010	Token de redefinição é usado duas vezes ou depois de 15 minutos	Redefinição rejeitada.
    CS-011	Senha é redefinida	Sessões antigas são invalidadas.
    CS-012	Link privado de uma solicitação é usado	Mostra somente nome abreviado, serviço, data, horário e status desse pedido.
    CS-013	Link privado expirado/revogado é acessado	Consulta/cancelamento negados sem vazar dados.
    CS-014	Cliente cancela pelo link	PENDENTE permite antes do início; CONFIRMADO permite com 24h ou mais; abaixo de 24h no confirmado, nega e orienta contato.
    CS-015	Dois cliques simultâneos confirmam horários conflitantes	Uma única confirmação válida; sem sobreposição.
    CS-016	Pagamento é registrado duas vezes por repetição de requisição	Apenas uma entrada financeira correspondente.
    CS-017	Cliente é desativada	ativo=false; registros históricos preservados conforme política aplicável.
    CS-018	Webhook Meta falso ou assinatura inválida chega ao servidor	Evento rejeitado, sem modificação da agenda.
    CS-019	Clique repetido no botão WhatsApp de confirmação	Não duplica confirmação, notificações ou lançamentos.
    CS-020	Integração WhatsApp está desligada	Painel, agenda, clientes e financeiro continuam funcionando.
    CS-021	Operação crítica é confirmada na interface sem autorização válida	Backend rejeita a operação.
    CS-022	Erro inesperado ocorre na API	Resposta externa não contém stack trace, segredo ou dados internos.
    CS-023	Áudio chega de número não autorizado ou com assinatura webhook inválida	Áudio não é transcrito nem executado; nenhuma informação administrativa é retornada.
    CS-024	WhatsApp pessoal tenta executar comando por áudio ou Business tenta aprovar botão reservado ao pessoal	Operação rejeitada por falta de permissão específica do canal.
    CS-025	Áudio ambíguo cita duas clientes com o mesmo nome ou dados insuficientes	Bot pede esclarecimento; nenhuma gravação é realizada.
    CS-026	IA devolve comando fora do formato permitido ou instrução para ignorar regras	Flask rejeita; modelo não acessa banco ou operações não autorizadas.
    CS-027	Áudio ou decisão interativa não recebe confirmação válida	Nenhuma alteração é persistida; proposta expira em cinco minutos do marco de emissão, sem renovação por atraso/reenvio.
    CS-028	Mesmo áudio, webhook ou botão é entregue duas vezes	A operação é executada no máximo uma vez; eventos duplicados são descartados com segurança.
    CS-029	Áudio tenta mudar senha ou excluir irreversivelmente registros	Bot não executa; exige autenticação e autorização no painel.
    CS-030	Comando de áudio usa data, preço ou horário inexistente/indisponível	Flask verifica dados oficiais e recusa ou solicita correção antes da confirmação.
    CS-031	Repetição pública informa chave/telefone, sem contexto original válido	Nenhum link privado ou dado de outra cliente é recuperado; resposta genérica.
    CS-032	Operação crítica espera lock enquanto novo login revoga sessão	Revalidar após guarda: operação termina antes da revogação ou é negada; não gravar com sessão já revogada.
    CS-033	Proposta tem entrega/leitura tardia ou parâmetros alterados	Prazo de cinco minutos não é renovado; confirmação antiga rejeitada.
12. Pendências técnicas para os próximos documentos (sem decisões inventadas)
13. ARQUITETURA.md: provedor de hospedagem, domínio exato, armazenamento central de sessão, SSL/TLS, agendador de tarefas, backup, observabilidade e custos.
14. BANCO_DE_DADOS.md: tabelas e índices de sessão, identidade Google, recuperação de senha, token de consulta, auditoria e integridade financeira/agenda.
15. API.md: rotas, códigos de erro, validação CSRF, CORS, formato de sessão, idempotência e contratos de webhooks; contratos dos comandos por áudio e confirmação de ações.
16. Privacidade/implantação: política de privacidade pública, base legal e procedimento de solicitações de titulares, retenção dos dados e logs.
17. Meta: aquisição e homologação do número dedicado, templates, consentimento e confirmação de viabilidade para os botões administrativos. Detalhar modelo do Google Gemini já escolhido como provedor, limites de áudio, custos e retenção; não reabrir a escolha do provedor.
    Estas definições deverão respeitar as decisões deste documento, sem aumentar o escopo por iniciativa própria.
17.1 Validade, retenção e descarte
- Validade: sessão 2h, recuperação 15min/uso único, link até 30 dias após término e propostas administrativas 5min. Expiração/revogação impedem uso, sem apagar automaticamente os fatos.
- Logs técnicos 90 dias e auditoria geral 12 meses são propostas iniciais, não obrigações legais. Áudio deve ser eliminado após processamento salvo necessidade justificada; dados financeiros/clientes seguem obrigações/finalidade e futura política.
- Retenção, desativação, anonimização e exclusão são conceitos distintos; RESTRICT exige avaliar dependências antes de purgar. Não usar cascata para destruir história. Definir descarte de backups, evidências e metadados e não apagar auditoria financeira necessária pelo prazo genérico.
18. Instruções obrigatórias para o Claude
    - Não codificar somente com base neste documento. Primeiro concluir a revisão de todos os arquivos de docs/.
    - Não alterar decisões aprovadas (uma administradora, dois logins, sessão absoluta de 2 horas, um dispositivo, recuperação de 15 minutos, link privado de 30 dias, WhatsApp por último).
    - Se encontrar conflito entre REQUISITOS.md, REGRAS_NEGOCIO.md e este documento, informar o conflito antes de implementar, sem escolher silenciosamente uma regra.
    - Não criar JWT, microsserviços, IAM complexo, múltiplas contas administrativas ou plataformas extras sem justificativa e autorização. A IA para transcrição/interpretação de comandos de voz está aprovada, exclusivamente na fase final de automação WhatsApp, com validação e confirmação pelo Flask.
    - Implementar as proteções no Flask, não apenas no React.
    - Nunca inserir credenciais reais, dados pessoais de clientes ou números de WhatsApp em código de exemplo versionado.
    - Desenvolver primeiro autenticação, sessão, autorização e mecanismos de integridade; integrar WhatsApp somente na fase final autorizada.
