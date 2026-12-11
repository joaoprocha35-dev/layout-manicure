REQUISITOS — Sistema Manicure Vilma
Documento: docs/REQUISITOS.md
Versão de referência: 1.1 — consolidação documental de 11/12/2026, preservando o levantamento de 15/11/2026
Situação: decisões D01–D10 e requisitos XSS consolidados para revisão final; arquitetura v1 aprovada como base, sem autorização de implementação. Próximas atividades: estudo individual das entidades e posterior elaboração do API.md.
Finalidade: orientar o desenvolvimento, os testes e os critérios de aceite. Este documento não autoriza iniciar a implementação.
1. Visão geral
   Desenvolver uma plataforma de gestão para a profissional Manicure Vilma, composta por um site público, um painel administrativo de acesso exclusivo da proprietária, uma API de backend e banco de dados relacional. O público poderá consultar serviços e solicitar horários. A profissional decidirá se aceita cada solicitação, administrará a agenda, clientes e finanças e receberá alertas no WhatsApp.
Objetivos: reduzir conflitos de agenda; organizar solicitações e atendimentos; permitir aprovação manual; oferecer acompanhamento privado do pedido; registrar recebimentos e despesas; fornecer relatórios; automatizar comunicações pelo WhatsApp e permitir comandos administrativos por áudio em etapa final.
1.1 Partes do projeto já definidas
Parte	Papel	Tecnologia aprovada
frontend/	Site público; seleção de serviço, data e horário; solicitação e acompanhamento	HTML, SCSS, JavaScript e GSAP
paineladm/	Área administrativa privada	React, Vite, JavaScript, SCSS Modules
backend/	API, autenticação, validação de horários e regras de negócio	Python + Flask
Banco de dados	Fonte única de dados de clientes, agenda, financeiro e histórico	PostgreSQL; modelo documentado em BANCO_DE_DADOS.md
docs/	Documentação normativa do projeto	Markdown

Decisão de processo: finalizar e alinhar os documentos antes de iniciar a implementação. A integração oficial do WhatsApp será desenvolvida por último, após a construção e os testes dos módulos centrais. O produto desejado, porém, inclui o WhatsApp; a etapa final não está cancelada.
2. Perfis e permissões
- Visitante/cliente: pode visualizar serviços e horários, enviar solicitação e consultar/cancelar a própria solicitação ou agendamento mediante link privado válido. Não acessa o painel administrativo.
- Administradora (Vilma): única pessoa autorizada a entrar no painel; pode administrar solicitações, agenda, serviços, clientes, finanças, configurações e histórico.
- Serviço automático: executa lembretes, envio e recebimento de eventos do WhatsApp e processamento de comandos de áudio autorizados sob regras do backend; não equivale a uma conta administrativa aberta ao público.
  Não haverá cadastro público de usuários administrativos, outros funcionários ou múltiplas profissionais na primeira versão.
3. Escopo funcional — requisitos funcionais (RF)
   Prioridades: P0 = obrigatório para o núcleo; P1-WA = obrigatório no produto final, implementado na última fase por depender da Meta. Todos os itens abaixo fazem parte do escopo aprovado, salvo quando explicitamente indicados como futuros.
   3.1 Site público e solicitações
   ID	Prioridade	Requisito
   RF-001	P0	Apresentar os serviços disponíveis para agendamento.
   RF-002	P0	Exibir horários disponíveis somente após a escolha de um serviço, levando em conta sua duração.
   RF-003	P0	Solicitar nome, telefone/WhatsApp, serviço, data e horário no formulário.
   RF-004	P0	Impedir o envio de solicitações para horários passados ou com antecedência inferior a 24 horas.
   RF-005	P0	Considerar horário de funcionamento, pausas, dias bloqueados e agendamentos confirmados ao oferecer horários.
   RF-006	P0	Registrar novas solicitações como pendentes, sem bloquear a agenda oficial.
RF-007	P0	Permitir solicitações pendentes concorrentes de clientes diferentes, sem reserva; impedir pedidos ativos idênticos da mesma cliente por cliente + serviço + instante inicial, nos estados PENDENTE/CONFIRMADO.
   RF-008	P0	Apresentar confirmação de recebimento da solicitação, deixando claro que não é confirmação do atendimento.
   RF-009	P0	Fornecer um link privado e não previsível para a cliente consultar o status e os dados básicos do pedido.
RF-010	P0	Permitir cancelar PENDENTE antes do início previsto e CONFIRMADO com pelo menos 24 horas de antecedência, por link privado válido; abaixo desse prazo para confirmado, orientar contato com Vilma.
   RF-011	P0	O WhatsApp de contato do salão poderá encaminhar a cliente ao link do formulário/agendamento; conversas comuns no WhatsApp não criarão agendamentos automaticamente.
3.2 Autenticação e acesso administrativo
ID	Prioridade	Requisito
RF-012	P0	Disponibilizar login por e-mail e senha.
RF-013	P0	Disponibilizar Entrar com Google, usando autenticação oficial e validada pelo backend.
RF-014	P0	Oferecer Esqueceu sua senha?, com redefinição por link enviado ao e-mail da conta local, token temporário e uso único.
RF-015	P0	Autorizar exclusivamente a conta administrativa previamente cadastrada; não criar administradoras automaticamente a partir do login Google.
RF-016	P0	Vincular os dois métodos de login à mesma identidade administrativa autorizada.
RF-017	P0	Permitir encerrar sessão; bloquear acesso às operações e aos dados administrativos quando não houver sessão válida.

3.3 Solicitações, agenda e atendimento
ID	Prioridade	Requisito
RF-018	P0	Mostrar no painel uma fila de novas solicitações e sua situação atual.
RF-019	P0	Permitir confirmar ou recusar solicitações, com histórico da decisão; ao confirmar uma solicitação, recusar automaticamente todas as outras solicitações pendentes com horários sobrepostos, registrando as recusas no histórico.
RF-020	P0	Exigir contato prévio antes de confirmar e revisão explícita da ação. Recusas manuais e automáticas não exigem contato; decisões manuais no WhatsApp exigem resumo e segunda confirmação.
RF-021	P0	Ao confirmar, validar novamente no backend a disponibilidade; impedir sobreposição de atendimentos considerando início e duração.
RF-022	P0	Permitir apenas um atendimento por vez, pois há uma única profissional.
RF-023	P0	Disponibilizar visualização de agenda por dia e navegação entre datas, com horários e atendimentos.
RF-024	P0	Permitir cadastro administrativo direto, inclusive com menos de 24h, validando disponibilidade e recusando pendências sobrepostas na mesma transação, com auditoria e notificações.
RF-025	P0	Configurar jornada semanal, pausas e bloqueios; oferecer inícios a cada 15 minutos respeitando a duração real, sem arredondar o término. Mudanças sinalizam conflitos, sem cancelar confirmados automaticamente.
RF-026	P0	Registrar e apresentar estados distintos: pendente, confirmado, concluído, cancelado, recusado e não compareceu.
RF-027	P0	Concluir automaticamente após o término previsto se ainda confirmado, sem comprovar presença/pagamento; permitir marcar falta e corrigir falta incorreta por Vilma, com justificativa e histórico. Transição recomendada e limites: REGRAS_NEGOCIO.md RN-014/RN-015 e BANCO_DE_DADOS.md D10.
RF-028	P0	Reagendar criando sucessor vinculado ao original, com cancelamento e criação atômicos; falha mantém original intacto. Transferir crédito somente com confirmação de Vilma, mesma cliente e auditoria, preservando origem, valor e data do dinheiro, sem nova receita; exceções financeiras permanecem pendentes.
RF-029	P0	Preservar nome, preço e duração históricos do serviço e intervalo do atendimento; descontos/acréscimos autorizados ficam separados do preço original, com justificativa e autoria.
RF-030	P0	Após aprovação, refletir o atendimento na agenda e no histórico mensal, independentemente do canal de aprovação.

3.4 Clientes e serviços
ID	Prioridade	Requisito
RF-031	P0	Criar ou localizar cliente por vínculo de telefone principal vigente normalizado, mantendo identidade interna independente do contato e histórico de titularidade; concorrência não pode duplicar cadastros.
RF-032	P0	Manter nome, histórico e situação ativa/inativa; mudanças de titularidade e reativação exigem validação administrativa. Número conhecido não autentica nem transfere histórico, pagamentos, consentimentos ou links.
RF-033	P0	Permitir à administradora consultar a lista de clientes e seu histórico.
RF-034	P0	Cadastrar, editar e desativar serviços com nome, preço e duração obrigatórios; permitir combinados como Pé e Mão. Pendência de serviço desativado exige revisão de Vilma sem alterar snapshots.
RF-035	P0	Permitir somente um serviço por agendamento.
RF-036	P0	Utilizar o preço e a duração configurados no momento da solicitação; não alterar atendimentos históricos ao editar um serviço.

3.5 Financeiro e relatórios
ID	Prioridade	Requisito
RF-037	P0	Não cobrar pagamentos no site e não integrar gateway de pagamento. O recebimento é realizado diretamente pela profissional.
RF-038	P0	Mostrar, para cada atendimento, situação financeira Pago ou Pendente, independente do status do atendimento.
RF-039	P0	Registrar manualmente recebimento integral, data efetiva e forma (Pix, dinheiro, crédito ou débito). Permitir descontos/acréscimos autorizados por Vilma, distinguindo preço histórico, valor ajustado e recebido, com justificativa e histórico; sem pagamentos parciais.
RF-040	P0	Ao registrar um pagamento como recebido, gerar uma única entrada financeira correspondente; evitar duplicidade mesmo com cliques/requisições repetidas.
RF-041	P0	Permitir corrigir um lançamento feito por engano, preservando histórico de alteração e ajustando os totais sem apagamento indevido.
RF-042	P0	Registrar devoluções totais/parciais manuais ligadas ao recebimento original, limitadas ao efetivamente recebido. Exibir devolução separada do estado de recebimento, sem nova dívida automática. Não implementar multa por falta/cancelamento.
RF-043	P0	Cadastrar despesas com descrição, valor, data e categoria personalizável; desativar categoria preserva despesas históricas.
RF-044	P0	Apresentar receitas, despesas, saldo/lucro operacional exibido conforme definições do documento de regras, e histórico mensal.
RF-045	P0	Apresentar relatórios de atendimentos, serviços mais vendidos e clientes frequentes.
RF-046	P0	Não implementar pagamentos parciais: o registro do atendimento terá somente Pago/Pendente; não haverá controle de parcelas ou saldos devedores parciais.

3.6 Painel e experiência da usuária
ID	Prioridade	Requisito
RF-047	P0	Após o login, abrir Dashboard com resumo do dia, próximas clientes e solicitações.
RF-048	P0	Disponibilizar seções: Dashboard, Solicitações, Agenda, Clientes, Financeiro, Serviços e Configurações.
RF-049	P0	Oferecer modo claro e modo escuro, com controle de alternância.
RF-050	P0	Funcionar adequadamente em computador e celular, sem priorizar um em detrimento do outro.
RF-051	P0	Mostrar notificações de novas solicitações dentro do painel administrativo.

3.7 WhatsApp e notificações — desenvolver por último
ID	Prioridade	Requisito
RF-052	P1-WA	Integrar a WhatsApp Cloud API oficial para notificações e comandos administrativos por áudio; a inteligência artificial será utilizada apenas para transcrever e interpretar os comandos, não para executar regras de negócio diretamente.
RF-053	P1-WA	Utilizar um número remetente dedicado à API (ainda não adquirido) para comunicações automáticas.
RF-054	P1-WA	Receber os comandos de áudio enviados pela profissional a partir do WhatsApp Business atual; enviar alertas de solicitações, cancelamentos e outras notificações ao WhatsApp pessoal dela, que também poderá responder aos alertas e manter contato prévio com clientes.
RF-055	P1-WA	Incluir nos alertas destinados ao WhatsApp pessoal da administradora nome, telefone, serviço, data e horário, com opções Confirmar e Recusar quando tecnicamente habilitadas pelo canal.
RF-056	P1-WA	Decisões administrativas manuais de confirmar ou recusar no WhatsApp exigem duas etapas: proposta/resumo e autorização explícita. Contato prévio obrigatório só para confirmar; Flask valida origem, estado e disponibilidade antes de gravar.
RF-057	P1-WA	Após confirmação da administradora, enviar à cliente uma mensagem automática com serviço, data e horário confirmados.
RF-058	P1-WA	Enviar à cliente, pelo WhatsApp, aviso automático quando o pedido for recusado ou o atendimento cancelado, conforme situação e consentimento.
RF-059	P1-WA	Agendar um lembrete 24 horas antes do atendimento confirmado; caso a confirmação ocorra com menos de 24 horas restantes, enviar o lembrete após a confirmação, sem duplicá-lo.
RF-060	P1-WA	Incluir no lembrete a identificação do serviço, data e horário e a possibilidade de solicitar cancelamento.
RF-061	P1-WA	Cancelar automaticamente PENDENTE antes do início e CONFIRMADO com pelo menos 24h; abaixo de 24h no confirmado, orientar contato. Aplicar a mesma regra do link privado.
RF-062	P1-WA	Notificar a administradora quando uma cliente cancelar e manter o painel sincronizado com a mesma fonte de dados.
RF-063	P1-WA	Registrar tentativas de envio, resultado/erro e impedir mensagens de confirmação/lembrete duplicadas por reprocessamento de eventos.
RF-064	P1-WA	Solicitar consentimento adequado no formulário para comunicações por WhatsApp e observar regras, janelas e modelos de mensagens aprovados pela Meta.
RF-065	P1-WA	Aceitar mensagens de áudio administrativas enviadas somente pelo WhatsApp Business previamente autorizado da profissional ao número dedicado à Cloud API; usar o WhatsApp pessoal como canal receptor dos alertas e decisões interativas.
RF-066	P1-WA	Obter o áudio pela API, transcrevê-lo e interpretar sua intenção e os campos necessários para operações dos módulos administrativos: agenda, solicitações, clientes, serviços, financeiro, relatórios e configurações.
RF-067	P1-WA	Antes de qualquer alteração solicitada por áudio, o backend deve validar identidade e autorização, dados obrigatórios, existência do registro, disponibilidade, valores e regras de negócio; dados ausentes ou ambíguos devem gerar pedido de esclarecimento, nunca uma escolha inventada.
RF-068	P1-WA	Antes de alterações, exigir resumo e confirmação vinculada à proposta específica de áudio ou decisão interativa, com validade inicial de cinco minutos; mudar parâmetros invalida confirmações anteriores. Credenciais, vínculo Google e exclusão irreversível exigem painel autenticado.
RF-069	P1-WA	Executar comandos de áudio pelas mesmas funções/regras do Flask utilizadas pelo painel, sem acesso direto da IA ao PostgreSQL, sem SQL gerado livremente e sem contornar validações ou auditoria.
RF-070	P1-WA	Permitir consultas por áudio a agenda, solicitações e relatórios, respondendo apenas aos números autorizados e limitando informações pessoais conforme a finalidade; registrar erros e resultados sem expor segredos.
RF-071	P1-WA	Processar áudios e webhooks de maneira confiável, com deduplicação, confirmação de operações pendentes, tratamento de falha de transcrição e retenção mínima de áudio/transcrição conforme política a documentar.

Notas de processo do WhatsApp: o backend é único; haverá dois fluxos de comunicação (administradora e clientes), com processamento adicional dos áudios administrativos no mesmo backend, não dois backends ou dois bancos. O WhatsApp Business atual enviará áudios ao terceiro número dedicado à API, e o WhatsApp pessoal receberá notificações do bot. As ações devem funcionar também pelo painel, enquanto a integração da Meta ainda estiver pendente. O sistema não pode autorizar ações apenas com base em um número de telefone exibido no texto da mensagem.
Provedor escolhido para a fase futura de áudio: API do Google Gemini; modelo específico, limites, custos e infraestrutura ainda serão definidos, sem gratuidade garantida.
4. Requisitos não funcionais (RNF)
ID	Categoria	Requisito
RNF-001	Segurança	Todas as operações administrativas precisam de autenticação e autorização no Flask, não apenas de ProtectedRoute no React.
RNF-002	Segurança	Armazenar senhas apenas como hash com algoritmo próprio para senhas; nunca em texto puro ou reversível.
RNF-003	Segurança	Usar sessões com cookies HttpOnly, Secure em produção, política SameSite adequada e proteção CSRF nas requisições relevantes.
RNF-004	Segurança	Verificar corretamente os tokens do login Google e vincular o identificador da conta à única administradora autorizada.
RNF-005	Segurança	Tokens de redefinição de senha devem ter validade limitada, uso único, armazenamento protegido e resposta que não revele se um e-mail existe.
RNF-006	Segurança	Limitar tentativas abusivas de login, recuperação de senha, criação de solicitações e acesso por links; validar dados no servidor.
RNF-007	Segurança	Links privados de consulta não devem ser sequenciais/previsíveis, não devem expor dados de outras clientes e precisam permitir expiração/revogação adequada.
RNF-008	Segurança	Validar origem/autenticidade dos webhooks e identidade da administradora nas respostas do WhatsApp; ações interativas devem ser idempotentes.
RNF-009	Integridade	Confirmação de horários e registro de recebimento devem usar operações atômicas/controles de concorrência no banco.
RNF-010	Integridade	Preservar histórico de mudanças de status, reagendamento, pagamentos, reembolsos e correções administrativas.
RNF-011	Disponibilidade	O agendador de lembretes deve executar no servidor, sem depender de o navegador/painel estar aberto.
RNF-012	Fuso horário	Interpretar e exibir agendamentos no fuso America/Sao_Paulo, tratando datas e horários de forma consistente entre navegador, backend e banco.
RNF-013	UX	Interfaces responsivas, legíveis, acessíveis por teclado, com estados de carregamento, erro, sucesso e confirmação de ações críticas.
RNF-014	Privacidade	Coletar somente dados necessários; limitar acesso a informações de clientes e prever política de retenção/exclusão conforme legislação aplicável (LGPD).
RNF-015	Operação	Manter credenciais e segredos fora do código versionado; registrar erros sem expor dados pessoais ou tokens.
RNF-016	Confiabilidade	Prever backup e procedimento de restauração do banco, além de monitorar falhas de envios e tarefas programadas.
RNF-017	Organização	Preservar frontend/, paineladm/, backend/ e docs/; evitar serviços, dependências ou camadas extras sem necessidade demonstrada.
RNF-018	Custos	Priorizar hospedagem e serviços de baixo custo, registrando separadamente eventuais cobranças de mensagens WhatsApp, domínio, e-mails e infraestrutura.
RNF-019	Segurança/IA	Transcrição e interpretação de áudio são entradas não confiáveis: restringir comandos aos números autorizados, validar eventos da Meta, impedir execução direta de código/SQL pela IA e requerer confirmação humana antes de alterações.
RNF-020	Privacidade/Operação	Definir retenção e descarte de áudios/transcrições e registrar custos, falhas e limites da API de IA; manter o sistema principal operante quando WhatsApp ou IA estiverem indisponíveis.
RNF-021	Segurança/XSS	Aplicar SEGURANCA.md SEG-XSS-001–SEG-XSS-008 no site, painel e Flask: CSP, saída contextual, validação, DOM seguro, sanitização quando necessária e cabeçalhos; testes futuros obrigatórios.
RNF-022	Segurança/Idempotência	Repetição pública não autoriza acesso privado: recuperação da resposta exige contexto do navegador validado, operação/payload compatíveis e prazo; não retornar link só por telefone ou chave idempotente.
RNF-023	Segurança/Sessão	Operações críticas revalidam sessão sob guarda transacional compartilhada com login/revogação; os limites da garantia estão em SEGURANCA.md SEG-SES-002.
5. Regras de negócio resumidas — referências consolidadas
   Estas regras remetem ao documento de origem indicado em cada item. REGRAS_NEGOCIO.md já detalha os comportamentos consolidados; identificadores RN desse arquivo não devem ser confundidos com rótulos antigos deste resumo.
   - Resumo 01 (REGRAS_NEGOCIO.md RN-008): nova solicitação não equivale a reserva; apenas atendimento confirmado ocupa o horário.
   - Resumo 02 (REGRAS_NEGOCIO.md RN-005): o período ocupado é determinado pelo início e duração do serviço; duas confirmações não podem se sobrepor para a única profissional.
   - Resumo 03 (REGRAS_NEGOCIO.md RN-007): solicitações do público devem ter antecedência de pelo menos 24 horas.
   - Resumo 04 (REGRAS_NEGOCIO.md RN-009): a profissional deve conversar com a cliente antes de confirmar; no WhatsApp, a confirmação ocorre em duas etapas.
   - Resumo 05 (REGRAS_NEGOCIO.md RN-016): PENDENTE pode ser cancelado antes do início; CONFIRMADO, com 24 horas ou mais; abaixo de 24h no confirmado, contatar Vilma.
   - Resumo 06 (REGRAS_NEGOCIO.md RN-003): um agendamento possui um serviço. Alterar o preço do catálogo não altera o valor histórico já registrado.
   - Resumo 07 (REGRAS_NEGOCIO.md RN-018): reagendar significa cancelar o registro anterior e criar novo, mantendo rastreabilidade.
   - Resumo 08 (REGRAS_NEGOCIO.md RN-020): status de atendimento e status de pagamento são independentes.
   - Resumo 09 (REGRAS_NEGOCIO.md RN-021): receita é registrada ao efetivar recebimento manual, não ao aprovar o agendamento; o mesmo recebimento não pode gerar duas entradas.
   - Resumo 10 (REGRAS_NEGOCIO.md RN-020): pagamentos parciais e cobrança online estão fora do escopo.
   - Resumo 11 (REGRAS_NEGOCIO.md RN-014/RN-015): desistência antecipada e falta sem aviso são eventos diferentes; falta é marcada pela profissional.
   - Resumo 12 (REGRAS_NEGOCIO.md RN-027): não enviar lembrete de atendimento cancelado, recusado, concluído ou já ocorrido; somente uma execução válida por lembrete programado.
   - Resumo 13 (REGRAS_NEGOCIO.md RN-016/RN-019): o botão de cancelar do WhatsApp e o link privado devem aplicar a mesma política de cancelamento.
   - Resumo 14 (REGRAS_NEGOCIO.md RN-009/RN-026): canais de aprovação (painel/WhatsApp) devem executar a mesma operação de negócio no Flask, com checagem de permissão e disponibilidade no momento da gravação.
   - Resumo 15 (REGRAS_NEGOCIO.md RN-030): comandos de áudio administrativos são propostas de operação; somente o Flask pode validar e executar após a confirmação explícita da administradora.
   - Resumo 16 (REGRAS_NEGOCIO.md RN-026/RN-031): o WhatsApp Business envia comandos de áudio; o WhatsApp pessoal recebe alertas/decisões; o terceiro número dedicado é o canal oficial de automação.
6. Fluxos de alto nível
   6.1 Solicitação → confirmação → atendimento
7. Cliente escolhe serviço e visualiza os horários disponíveis; seleciona horário com 24h ou mais de antecedência.
8. Informa nome e telefone, aceita os termos pertinentes e envia o formulário.
9. Backend valida dados e registra solicitação pendente, devolvendo confirmação de recebimento e link privado.
10. Solicitação aparece no painel; quando a integração estiver habilitada, também chega ao WhatsApp pessoal da profissional.
11. Profissional conversa com a cliente antes de aprovar e confirma pelo painel ou, futuramente, pelo alerta no WhatsApp pessoal com dupla confirmação.
12. Backend verifica novamente possíveis conflitos e confirma somente se o intervalo estiver livre.
13. Cliente recebe confirmação automática pelo WhatsApp na fase de integração; antes disso, a profissional fará comunicação manual.
14. Um lembrete é disparado 24h antes (ou imediatamente após confirmação tardia, respeitando as regras).
15. Backend conclui automaticamente após o término; Vilma registra/corrige falta com justificativa e lança pagamento efetivamente recebido de forma independente.
    6.2 Financeiro
16. Atendimento nasce financeiramente Pendente, mesmo que confirmado na agenda.
17. Sua mãe recebe o pagamento diretamente (Pix, dinheiro, crédito ou débito) e registra manualmente o recebimento, antes ou depois do atendimento.
18. Backend grava pagamento e uma única entrada com a data efetiva de recebimento.
19. O dashboard atualiza total de entradas, despesas e saldo; correções e devoluções são registradas com histórico.
20. Sem pagamentos parciais, carrinho, checkout, links de cobrança ou integração com maquininhas.
    6.3 Cancelamento
21. Cliente acessa o link privado ou o botão de cancelamento no WhatsApp.
22. Backend verifica identidade da solicitação/ação, estado atual e antecedência.
23. PENDENTE: permite cancelamento antes do início, sem reserva a liberar. CONFIRMADO: permite com 24h ou mais, libera horário e informa Vilma.
24. CONFIRMADO com menos de 24h: não cancela automaticamente; orienta contato. No início ou depois, PENDENTE não pode ser cancelado automaticamente pela cliente.
25. Se já existir pagamento recebido, não apagar a receita; devolução é ação manual e auditável.
26. Critérios de aceitação e cenários mínimos de teste
    ID	Cenário	Resultado esperado
    CA-001	Duas clientes solicitam o mesmo horário	Ambas pendentes; o horário é apresentado como tendo solicitações existentes.
    CA-002	Admin confirma a primeira e tenta confirmar a segunda em horário sobreposto	Segunda confirmação é rejeitada pela API, sem duplicidade no banco.
    CA-003	Serviço de 90 min iniciado às 14h; outro pedido às 15h	Não permitir os dois confirmados simultaneamente.
    CA-004	Cliente solicita para menos de 24h	Backend impede o envio, mesmo se interface falhar.
    CA-005	Admin altera preço de um serviço já agendado	Agendamentos anteriores mantêm valor histórico; novas solicitações usam preço vigente.
    CA-006	Admin registra pagamento e clica novamente	Um único recebimento/lançamento financeiro é criado.
    CA-007	Admin corrige pagamento incorreto	Totais ajustados; mudança auditável.
    CA-008	Cliente paga antecipadamente e cancela	Receita original preservada; eventual reembolso precisa de registro separado.
    CA-009	Cliente cancela 25h antes	Cancelamento automático permitido, horário liberado.
    CA-010	Cliente tenta cancelar confirmado 23h antes	Cancelamento automático negado; orientar contato.
    CA-011	Visitante tenta abrir rota privada do painel ou chamar API administrativa	Acesso negado sem sessão autorizada.
    CA-012	Conta Google não autorizada tenta autenticar	Não ganha acesso nem cria admin automaticamente.
    CA-013	Link de recuperação expirado ou já utilizado	Não permite trocar a senha.
    CA-014	Webhook do WhatsApp é repetido	Nenhum atendimento, recebimento ou lembrete duplicado.
    CA-015	Profissional confirma pelo WhatsApp, mas horário acaba de ficar indisponível	Backend recusa confirmação e retorna aviso apropriado.
    CA-016	Atendimento foi cancelado depois de agendar lembrete	Lembrete não é enviado.
    CA-017	Profissional confirma horário que ocorrerá em menos de 24h	Um lembrete é enviado após confirmação (quando integração ativa), sem duplicação.
    CA-018	Admin acessa pelo celular e computador	Agenda e dashboard permanecem funcionais e adaptados ao tamanho de tela.
    CA-019	Nova solicitação chega enquanto integração WhatsApp ainda não está pronta	Solicitação continua acessível e operável pelo painel.
    CA-020	Cliente tenta ver agendamento alheio sem link válido	Dados não são expostos.
    CA-021	Áudio enviado pelo WhatsApp Business autorizado	Bot transcreve/interpreta e solicita confirmação; nenhuma alteração é gravada antes da validação e aprovação.
    CA-022	Áudio enviado por número não autorizado ou webhook inválido	Comando administrativo rejeitado sem acesso a dados nem alteração.
    CA-023	Áudio menciona cliente homônima, data ambígua ou forma de pagamento ausente	Bot solicita esclarecimentos; não cria nem altera registros com suposições.
    CA-024	Áudio solicita ação crítica de segurança ou exclusão irreversível	Bot não executa pelo WhatsApp e direciona à autorização pelo painel autenticado.
    CA-025	Evento de áudio duplicado ou falha na IA	Não duplica alterações; erro tratado e operação normal do painel preservada.
27. Planejamento de implementação e dependências
    A ordem abaixo é a sequência de implementação, não uma alteração do escopo do produto final.
Etapa	Entrega	Critério de conclusão
0 — Documentação	Consolidar decisões, estudar entidades e depois elaborar API.md	Revisão final e aprovação explícita antes da implementação
1 — Banco e infraestrutura local	PostgreSQL, modelos e migrações	Persistência e integridade testadas em ambiente separado
2 — Autenticação	Login local/Google, recuperação, cookies, CSRF e autorização	Sessões, revogação concorrente e acesso testados
3 — Serviços e clientes	Catálogo, contatos históricos e cadastros	CRUD e reativação/titularidade conforme regras aprovadas
4 — Solicitações e agenda	Disponibilidade, links, concorrência e estados	Fluxos, recusas, reagendamento e correções testados
5 — Financeiro e relatórios	Recebimentos, ajustes, despesas, reembolsos e crédito	Exceções definidas; integridade e cálculos testados
6 — Testes e deploy principal	Segurança, publicação, backups e monitoramento	Núcleo operável e recuperável sem WhatsApp/IA
7 — WhatsApp operacional	Número dedicado, webhooks, decisões e mensagens	Autorização, deduplicação, tarefas e falhas testadas
8 — IA por áudio	Gemini, propostas, confirmações e auditoria	Comandos autorizados/testados sem acesso direto ao banco
Dependências externas a validar: aquisição e habilitação de terceiro número; requisitos da conta Meta Business, limites e aprovação de templates; custos de mensagens; provedor de e-mail com autenticação de domínio para redefinição de senha; serviço de hospedagem capaz de executar a API e tarefas agendadas; backup; domínio e DNS. Nenhum preço, provedor ou prazo de aprovação da Meta está garantido neste documento.

Decisão operacional: até a fase 4, a profissional deve poder receber, aprovar, recusar e consultar solicitações pelo painel e conversar manualmente com as clientes. A ausência temporária da integração WhatsApp não pode bloquear o núcleo do sistema.
9. Fora do escopo e melhorias futuras
Não implementar na primeira versão: pagamentos online/gateways; pagamentos parciais; cadastro público do painel; múltiplas administradoras/profissionais; criação automática de solicitações por chatbot de WhatsApp para clientes; atendimento conversacional livre às clientes por IA generativa; estoque de produtos; chatbot público com respostas livres; alteração automática de horário por cliente; autenticação de dois fatores (poderá ser adicionada depois). A IA para transcrição e interpretação dos áudios da administradora faz parte da última fase, não desta lista de exclusões.

Podem ser avaliados futuramente: autenticação em duas etapas; chatbot de IA voltado ao atendimento livre de clientes, se houver benefício real; recursos avançados de relatórios e gráficos, escolhendo biblioteca somente quando necessário; expansão para múltiplos profissionais.
10. Pontos que os próximos documentos devem detalhar — sem inventar decisões
Estes pontos não impedem registrar o escopo, mas deverão ser resolvidos antes de codificar as respectivas regras:
1. REGRAS_NEGOCIO.md: regras D01–D10 consolidadas; faltam somente exceções financeiras, titularidade duvidosa e efeitos excepcionais da correção de falta indicados em BANCO_DE_DADOS.md §18.2.
2. BANCO_DE_DADOS.md: versão 1.1 consolidada; estudar individualmente entidades, atributos, PKs/FKs e relacionamentos antes de elaborar API.md ou implementar.
3. SEGURANCA.md: controles documentados, inclusive XSS, sessões, CSRF, OIDC e recuperação; implementação e testes permanecem futuros.
4. API.md: contratos, erros, idempotência, endpoints de agendamento, operações financeiras, recebimento de eventos e fluxo autorizado dos comandos por áudio.
5. ARQUITETURA.md: hospedagem econômica, configuração dos domínios, processamento confiável de lembretes e áudios, observabilidade e responsabilidades dos três aplicativos.
6. Experiência/consentimento: texto de consentimento para WhatsApp e período de retenção de dados serão formalizados sem presumir opções não aprovadas; a validade dos links privados já foi definida em SEGURANCA.md (30 dias após o atendimento, com possibilidade de revogação).
7. Instruções de uso para assistentes de programação
   - Este documento registra o que o produto deve entregar. Não adicione telas, serviços, tabelas ou ferramentas apenas porque parecem interessantes.
   - Antes de implementar, consultar os demais documentos em docs/ e verificar coerência com os requisitos identificados por RF, RNF, RN e CA.
   - Se houver conflito entre documentos ou um requisito não tiver regra suficientemente definida, sinalizar a pendência em vez de inventar a decisão.
   - Priorizar a integridade de agendamento e financeiro, a autenticação de uma única administradora e a privacidade das clientes.
   - Não iniciar a integração do WhatsApp até a fase final expressamente autorizada; não bloquear as funções básicas por causa dela.
   - Não codificar com base apenas neste arquivo: primeiro finalizar e revisar os documentos restantes.
