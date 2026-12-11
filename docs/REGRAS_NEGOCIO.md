REGRAS DE NEGÓCIO — Sistema Manicure Vilma
Documento: docs/REGRAS_NEGOCIO.md
Versão: 1.1 — consolidação de 11/12/2026; levantamento original de 15/11/2026
Status: D01–D10 consolidadas nos limites aprovados; exceções remanescentes em BANCO_DE_DADOS.md §18.2. Não autoriza implementação.
Fontes de decisão: levantamento de 15/11/2026, arquitetura v1 aprovada como base e consolidação D01–D10 de 11/12/2026; referências atuais em REQUISITOS.md v1.1 e BANCO_DE_DADOS.md v1.1.
Escopo: regras da operação; contratos de API, desenho de tabelas, segurança detalhada e infraestrutura serão especificados nos respectivos documentos, sem criar requisitos novos neste arquivo.
1. Objetivo e princípios
   O sistema permite que clientes solicitem horários no site público, mas apenas a profissional Vilma confirme atendimentos. Uma confirmação precisa respeitar a disponibilidade real de uma única profissional e a duração do serviço. O mesmo backend Flask é a autoridade para operações realizadas pelo painel ou, na última fase do projeto, por mensagens interativas e comandos de áudio do WhatsApp. O PostgreSQL registra os estados e históricos.
Princípios não negociáveis:
1. Solicitação não é reserva. Status PENDENTE não ocupa horário; CONFIRMADO ocupa.
2. Somente uma profissional. Agendamentos confirmados não podem ter períodos sobrepostos.
3. Uma cliente, um serviço por solicitação, com preço e duração históricos preservados.
4. O backend decide. Interface, WhatsApp e IA não podem aprovar, cancelar, modificar dados ou registrar recebimentos sem validação no servidor; a IA apenas interpreta e propõe operações.
5. Atendimento e pagamento têm estados independentes. Confirmar ou concluir não equivale a receber.
6. Toda alteração relevante deixa histórico. Não apagar informações para mascarar correções.
7. WhatsApp é última fase. Os fluxos administrativos funcionarão pelo painel antes da aprovação/integração Meta.
   1.1 Vocabulário
   Termo	Significado
   Cliente	Pessoa identificada no cadastro, inicialmente por nome e telefone normalizado.
   Solicitação	Pedido de data, início e serviço; nasce PENDENTE.
   Agendamento confirmado	Solicitação aprovada e registrada na agenda; ocupa intervalo de tempo.
   Atendimento	Execução do serviço agendado, com resultado CONCLUIDO ou NAO_COMPARECEU, entre outros estados.
   Link público	Página comum de solicitação, por exemplo /agendar, que a proprietária pode compartilhar.
   Link privado	URL única associada a uma solicitação específica, para visualizar seu status e solicitar cancelamento. Não concede acesso administrativo.
   Entrada financeira	Registro de dinheiro efetivamente recebido, lançado manualmente pela profissional.
   Histórico	Registro de eventos e mudanças com data, origem, responsável e estado anterior/novo, quando aplicável.
   Comando de áudio administrativo	Mensagem de voz enviada pelo WhatsApp Business autorizado para interpretação pelo assistente, com execução condicionada à validação e confirmação pela administradora.
8. Clientes e identidade
   RN-001 — Cadastro automático e identificação
   - Ao receber solicitação pública válida, normalizar o telefone informado e procurar um cadastro existente.
   - Identidade interna independe do telefone. Localizar vínculo principal vigente normalizado e validar sua situação; se não houver conflito de titularidade, associar à cliente existente ou criar cliente e vínculo juntos. Cada cliente pode ter um principal vigente, preservando vínculos anteriores.
   - Mudanças de telefone não criam outra pessoa. Troca de titularidade e reativação exigem validação administrativa; nunca transferir automaticamente históricos, pagamentos, consentimentos ou links. Conhecer o número não autentica.
   - Fluxo proposto para inativas: resposta pública genérica orienta contato; Vilma revisa cadastro/vínculo e autoriza reativação antes de receber novo pedido pelo fluxo regular. Bloqueio de segurança/privacidade exige análise própria; titularidade duvidosa permanece pendente de política e não causa fusão/reativação automática.
   - O cadastro ocorre mesmo que a solicitação ainda esteja pendente ou seja recusada depois.
   - Variações de formatação do mesmo telefone não devem criar duas clientes. O backend deve tratar concorrência para evitar duplicatas.
   - O histórico do cliente reúne solicitações e atendimentos, inclusive cancelamentos, recusas e faltas; não deve ser limitado somente a serviços realizados.
   - Não há cadastro público de usuárias do painel. A cliente não cria senha para consultar seu pedido.
     RN-002 — Múltiplas solicitações da mesma cliente
   - Uma mesma cliente pode ter várias solicitações, desde que para datas e horários diferentes.
   - Uma solicitação corresponde a um serviço, uma data e um horário de início.
   - É vedada duplicata ativa por cliente + serviço + instante inicial, nos estados PENDENTE/CONFIRMADO, com UNIQUE parcial, validação Flask e proteção de interface. Orientar consulta pelo link já possuído, sem revelar/recuperar link apenas por telefone ou chave idempotente; ver SEGURANCA.md SEG-API-004.
9. Serviços, jornada e disponibilidade
   RN-003 — Cadastro de serviços
   - A administradora cadastra, edita e desativa serviços informando nome, preço e duração.
   - Apenas serviços ativos podem ser selecionados em novas solicitações públicas.
   - Desativar serviço não cancela, reprecifica ou invalida solicitações/agendamentos já registrados.
   - Preservar nome, preço e duração históricos do pedido. Um serviço por atendimento; combinado como Pé e Mão é um único serviço do catálogo, com duração obrigatória.
   - Pendências de serviço desativado exigem revisão explícita de Vilma; revalidar disponibilidade atual sem substituir snapshots. Ajuste financeiro autorizado é separado do preço histórico.
     RN-004 — Jornada da profissional
   - Vilma atende uma cliente por vez.
   - A disponibilidade considera horários semanais configurados, pausas e intervalos/dias bloqueados.
   - A duração completa do serviço deve caber no período de trabalho e não invadir pausas, bloqueios nem agendamentos confirmados.
   - Grade de inícios de 15 minutos no fuso America/Sao_Paulo; respeitar duração real sem arredondar término. Pausas semanais são lacunas entre janelas; bloqueios cobrem exceções.
   - Mudanças posteriores na jornada não modificam silenciosamente agendamentos já confirmados; conflitos decorrentes dessas mudanças devem ser destacados para resolução administrativa.
     RN-005 — Períodos que se sobrepõem
   - O intervalo ocupado é [início, início + duração): inclui o instante inicial e exclui o instante final.
   - Dois atendimentos confirmados conflitam quando inicio_A < fim_B e inicio_B < fim_A.
   - Exemplo: serviço confirmado das 14h às 15h30 impede outro das 15h às 16h, mas permite atendimento iniciando às 15h30, se a jornada permitir.
   - A confirmação exige nova validação de disponibilidade em operação atômica, resistente a acessos simultâneos; não basta confiar no calendário exibido anteriormente.
     RN-006 — Exibição de horários para clientes
   - A cliente escolhe primeiro o serviço; só então vê horários candidatos compatíveis com sua duração.
   - Intervalos com solicitação pendente continuam podendo ser solicitados, mas devem indicar que já existem outras solicitações para aquele período.
   - Intervalos ocupados por agendamentos confirmados não podem aparecer como disponíveis para nova confirmação.
   - A interface deve explicar que o pedido enviado aguarda aprovação, mesmo se o horário parecia livre.
     RN-007 — Antecedência mínima
   - Solicitações feitas pelo site público somente são aceitas se o início estiver a pelo menos 24 horas do instante de envio, inclusive no limite exato de 24 horas.
   - Solicitações no passado, fora da jornada ou incompatíveis com a duração são rejeitadas.
   - O backend verifica a regra novamente ao gravar o pedido; não depende apenas do JavaScript do navegador.
   - Cadastro manual pela administradora: pode ser confirmado diretamente, inclusive para atendimento no mesmo dia, desde que horário/duração/jornada sejam válidos. Essa exceção é administrativa, pois a restrição de 24 horas foi definida para solicitações das clientes.
10. Solicitações, confirmação e concorrência
    RN-008 — Criação e duração da pendência
    - Nova solicitação válida nasce com status PENDENTE e não reserva o intervalo.
    - O pedido permanece pendente até decisão da administradora: aprovação ou recusa; não existe expiração automática de 24 horas.
    - Se o horário solicitado passar sem decisão, não é permitido confirmar retroativamente um atendimento. O registro permanece auditável e deve ser sinalizado como pendência vencida para decisão da profissional, sem alterar o estado automaticamente.
    - A cliente recebe confirmação do recebimento da solicitação, nunca promessa de atendimento.
      RN-009 — Confirmação pela administradora
    - Contato prévio é obrigatório: antes de aprovar, Vilma deve conversar com a cliente e confirmar os dados/horário.
    - No painel, a ação de confirmação deve exigir uma etapa explícita de revisão; no WhatsApp, dois passos, com uma segunda confirmação.
    - No momento da gravação, o backend autentica a administradora, confere o status PENDENTE, verifica se serviço/horário continuam válidos e impede qualquer sobreposição.
    - Somente depois do sucesso a solicitação passa a CONFIRMADO, ocupa a agenda e aparece no histórico mensal.
    - Se ocorrer falha de validação ou corrida por horário, a operação não deve salvar confirmação parcial; a administradora recebe mensagem clara do motivo.
      RN-010 — Recusa automática de solicitações concorrentes
    - Nova decisão aprovada: quando uma solicitação é confirmada, todas as outras solicitações ainda pendentes cujos intervalos se sobreponham ao intervalo confirmado devem ser automaticamente recusadas.
    - Essa regra vale para a mesma hora e para sobreposições parciais, considerando a duração de cada serviço, independentemente de serem clientes diferentes.
    - Solicitações em horários não conflitantes permanecem pendentes.
    - Cada recusa automática registra motivo CONFLITO_COM_HORARIO_CONFIRMADO e vínculo com a confirmação que a motivou.
    - A confirmação principal e a atualização das solicitações concorrentes precisam ser coordenadas de forma consistente, evitando que duas aprovações paralelas acabem confirmadas.
    - Na fase WhatsApp, as clientes afetadas são avisadas automaticamente usando os modelos de mensagem permitidos; antes da integração, o painel identifica quem precisa ser avisada manualmente.
      RN-011 — Recusa manual
    - Apenas a administradora pode recusar uma solicitação pendente manualmente; contato prévio não é obrigatório. Recusa automática por conflito também dispensa contato.
    - No WhatsApp, toda decisão administrativa manual exige resumo/proposta e segunda interação de autorização, inclusive recusa.
    - A recusa preserva o histórico e não ocupa horário.
    - A cliente poderá escolher outro horário criando uma nova solicitação; a recusada não será reativada/editada para representar outro atendimento.
      RN-012 — Cadastro administrativo direto
    - A administradora pode cadastrar cliente e atendimento combinado pessoalmente, por telefone ou WhatsApp.
    - Nesse fluxo é permitido confirmar imediatamente, inclusive com menos de 24 horas, sem passar pela fila pública. Disponibilidade continua obrigatória; confirmação direta recusa pendências sobrepostas e registra histórico, notificações e tarefas na mesma transação.
    - Mesmo assim são obrigatórios serviço, data, horário, duração, cliente e validação de disponibilidade/conflito.
    - A mesma operação de validação deve ser usada independentemente da origem do agendamento, inclusive quando o comando vier de áudio transcrito.
11. Estados do atendimento e transições
    RN-013 — Estados oficiais
    Estado	Significado	Ocupa horário?
    PENDENTE	Solicitação ainda não aprovada	Não
    CONFIRMADO	Atendimento aceito e reservado	Sim, até ser finalizado/cancelado
    RECUSADO	Solicitação não aceita	Não
    CANCELADO	Solicitação/agendamento retirado	Não
    CONCLUIDO	Atendimento encerrado como realizado	Histórico; não cria nova reserva futura
    NAO_COMPARECEU	Cliente faltou, decisão registrada por Vilma	Histórico; não cria nova reserva futura
RN-014 — Mudanças de estado permitidas
Origem	Destino	Quem/como	Condição
PENDENTE	CONFIRMADO	Administradora, painel/WhatsApp	Contato prévio + segunda validação + horário livre
PENDENTE	RECUSADO	Administradora ou recusa automática por conflito	Justificativa/origem registradas
PENDENTE	CANCELADO	Cliente com link válido ou administradora	Pedido ainda não aceito; sem reserva a liberar
CONFIRMADO	CANCELADO	Cliente dentro do prazo ou administradora	Respeitar regra de cancelamento e registrar origem
CONFIRMADO	CONCLUIDO	Automação de encerramento programado	Chegou o término previsto sem cancelamento/falta registrados
CONFIRMADO ou CONCLUIDO	NAO_COMPARECEU	Administradora	Registro explícito da falta, com histórico de correção se houve conclusão automática
NAO_COMPARECEU	CONCLUIDO	Vilma, correção excepcional recomendada (D10)	Após término previsto; justificativa obrigatória, estado anterior preservado e auditoria; efeitos excepcionais ainda em revisão
- RECUSADO, CANCELADO e NAO_COMPARECEU não retornam arbitrariamente a PENDENTE ou CONFIRMADO. Correção de falta equivocada é autorizada; recomenda-se NAO_COMPARECEU → CONCLUIDO após término, sem nova reserva ou efeito financeiro. Falta marcada indevidamente antes do término e efeitos excepcionais de relatórios/notificações ainda precisam de validação (BANCO_DE_DADOS.md D10).
- Mudanças fora da tabela devem ser rejeitadas; retentativas idênticas não criam eventos duplicados.
- Em especial, concluir automaticamente não prova comparecimento. A administradora pode corrigir para NAO_COMPARECEU quando identificar uma falta; a correção deve ser auditada.
  RN-015 — Conclusão automática (última decisão da proprietária)
- Conforme REQUISITOS.md RF-027, o atendimento passa automaticamente de CONFIRMADO para CONCLUIDO após o término previsto se não tiver sido cancelado ou marcado como falta.
- A automação deve executar no backend/serviço de tarefas, mesmo com o painel fechado, e revalidar status e horário ao processar.
- O sistema não deve marcar PAGO automaticamente ao concluir, nem inferir que a cliente efetivamente compareceu.
- A administradora ainda terá a opção de corrigir uma conclusão automática caso identifique não comparecimento; a correção fica no histórico.
- Falta incorreta pode ser corrigida por Vilma, com justificativa e auditoria, preservando o estado anterior; usar a correção excepcional recomendada em REGRAS_NEGOCIO.md RN-014, sem inferir pagamento.
6. Cancelamentos, reagendamento e links
   RN-016 — Cancelamento pela cliente
   - PENDENTE pode ser cancelado pela cliente antes do início previsto. CONFIRMADO pode ser cancelado pela cliente com 24 horas ou mais de antecedência, pelo link privado ou, na fase final, pela ação WhatsApp.
   - Com menos de 24 horas, o sistema não cancela automaticamente um atendimento confirmado; informa que é necessário falar com Vilma.
   - PENDENTE não exige liberar reserva; no instante inicial ou depois, não admite cancelamento automático pela cliente. Link/ação precisa estar válido, além do prazo da operação.
   - Cancelamento deve registrar data, origem e situação anterior; no caso de atendimento confirmado, liberar o horário.
   - Eventos duplicados ou repetidos de cancelamento não produzem mudanças adicionais.
     RN-017 — Cancelamento pela administradora
   - Vilma pode cancelar agendamento confirmado ou solicitação pendente com registro de origem e motivo.
   - Se o atendimento já estiver CONCLUIDO/`NAO_COMPARECEU`, não apagar o passado: qualquer ajuste excepcional deverá ser registrado como correção administrativa auditável, a detalhar no documento de API/segurança.
   - Na última fase, cancelamentos administrativos geram aviso automático à cliente no WhatsApp; antes disso, o painel destaca a necessidade de contato manual.
     RN-018 — Reagendamento
   - Reagendar significa cancelar a solicitação/agendamento anterior e criar outro com nova data/hora, preservando ligação entre registros no histórico.
   - Validar completamente o novo intervalo. Cancelamento do original e criação do sucessor são atômicos; falha faz rollback integral e mantém original, links, financeiro e tarefas intactos.
   - Transferência de crédito exige decisão explícita de Vilma, mesma cliente e auditoria; mantém origem, valor e data do recebimento, sem nova receita. Não apagar nem transferir por suposição. Diferenças de preço, devoluções prévias e compensações permanecem pendentes antes da implementação financeira (BANCO_DE_DADOS.md D03/D05).
     RN-019 — Link exclusivo por solicitação
   - Cada solicitação, inclusive de cliente já cadastrada, gera um novo link privado com identificador aleatório e não previsível; o código não pode ser o ID sequencial simples.
   - O link é associado a uma solicitação, e não a toda a conta ou histórico da cliente; vence 30 dias após o término previsto, com revogação/reemissão dentro do mesmo limite, conforme SEGURANCA.md SEG-LINK-002.
   - Na página privada a pessoa vê somente dados mínimos daquela solicitação (serviço, data, horário, status e ações permitidas). Não vê dados da agenda geral, informações de terceiros ou área administrativa.
   - O painel, na lista/histórico de solicitações, mostra o nome da cliente, dados do pedido e opção de copiar/compartilhar o link pelo WhatsApp.
   - Acesso por posse do link não equivale a prova forte de identidade. O sistema deve prever revogação do link e proteção contra tentativa de adivinhação/abuso; segredos não devem aparecer em logs públicos.
   - Se o link for revogado, não permite mais consulta/cancelamento; uma substituição segura deverá poder ser gerada pela administradora.
   - As regras de cancelamento são idênticas independentemente de a ação partir do site ou do WhatsApp.
7. Financeiro
   RN-020 — Pagamentos independentes de atendimento
   - Todo novo agendamento nasce com situação financeira PENDENTE, mesmo depois de confirmado.
   - A administradora registra manualmente pagamentos já recebidos antes ou depois do atendimento, indicando data do recebimento, valor e meio: Pix, dinheiro, crédito ou débito.
   - Não haverá cobrança pelo site, gateway de pagamento, cobrança por chatbot nem pagamentos parciais.
   - O botão PAGO apenas registra um recebimento real confirmado pela profissional; a aprovação do atendimento, a conclusão automática e o clique em lembrete não geram receita.
   - Vilma pode autorizar desconto/acréscimo com justificativa e auditoria. Preservar preço histórico original, registrar valor final ajustado separado e registrar o recebido real. Sem pagamento parcial; o recebimento regular integral corresponde ao valor contratado vigente.
   - Atendimentos gratuitos, novos recebimentos após devolução e correção excepcional com reembolsos existentes ainda precisam de regra específica. Multas por falta/cancelamento não fazem parte desta versão.
     RN-021 — Receita única e integridade
   - Ao marcar PAGO, criar uma única entrada financeira associada ao agendamento/recebimento, com valor e data efetivamente recebidos.
   - Cliques repetidos, requisições concorrentes e reprocessamento de eventos não podem criar duas entradas para o mesmo recebimento.
   - O sistema deve registrar a autoria/data do lançamento e manter a associação entre atendimento e entrada financeira.
     RN-022 — Correções de pagamento
   - Se a profissional marcar PAGO por engano, poderá corrigir a informação sem excluir o histórico.
   - Os totais do financeiro devem refletir a correção; a operação deve registrar motivo, estado anterior, novo estado e data.
   - Não confundir corrigir um erro com registrar uma devolução efetivamente realizada.
     RN-023 — Cancelamento, falta e reembolso
   - Cancelar, recusar, concluir ou marcar NAO_COMPARECEU não apaga automaticamente dinheiro já recebido.
   - Se a cliente pagou e cancelou ou não compareceu, Vilma decide se realizará reembolso e o registra manualmente.
   - Reembolso total ou parcial é manual, vinculado ao recebimento e limitado ao efetivamente recebido. O acumulador transacional, locks e CHECK do banco impedem excesso; rejeição faz rollback sem devolução, auditoria de sucesso ou resposta de sucesso.
   - Exibir devolução parcial/total separada de PAGO/PENDENTE. Recebimento válido não deixa de existir por devolução, que não gera dívida automática; preservar origem e histórico.
   - Um atendimento pode estar CANCELADO ou NAO_COMPARECEU e ter um recebimento registrado; são dimensões diferentes.
     RN-024 — Despesas e indicadores
   - Despesas são cadastradas pela profissional com descrição, valor, data e categoria personalizável. Categoria desativada preserva despesas associadas.
   - Resumo mensal: entradas efetivas menos despesas e devoluções efetivas constitui o saldo operacional exibido; evitar apresentar esse cálculo como lucro contábil líquido se não houver outros custos/impostos modelados.
   - Serviços mais vendidos: classificação por quantidade de atendimentos concluídos no período, sem contar cancelados, recusados e faltas.
   - Clientes frequentes: classificação por quantidade de atendimentos concluídos no período.
   - Valores financeiros consideram a data do recebimento/despesa/reembolso, enquanto indicadores operacionais consideram a data do atendimento; a interface deve rotular os períodos claramente.
   - Critérios operacionais sugeridos para consistência: os indicadores usam atendimentos concluídos, não meras solicitações; confirmar essa definição na revisão final dos relatórios, se desejar outra métrica.
8. Notificações e WhatsApp — última fase
   RN-025 — Operação sem integração Meta
   - Solicitações e decisões devem aparecer e funcionar no painel independentemente do WhatsApp.
   - Até a integração Meta estar pronta, Vilma entra em contato manualmente com as clientes. Não prometer notificações automáticas enquanto a integração não estiver ativa.
     RN-026 — Integração única, fluxos distintos
   - Um backend Flask atende dois fluxos via WhatsApp Cloud API: alertar a administradora e informar a cliente.
   - Configuração aprovada: um terceiro número dedicado à API, ainda a providenciar, recebe áudios e envia as mensagens do bot; o WhatsApp Business atual de Vilma envia comandos de voz administrativos ao bot; o WhatsApp pessoal recebe alertas de solicitações e botões para confirmar ou recusar. O contato prévio com a cliente continua obrigatório antes da aprovação, independentemente de qual canal ela use para conversar.
   - Os alertas enviados ao WhatsApp pessoal devem incluir nome, telefone, serviço, data e horário; quando tecnicamente habilitado, oferecer botões Confirmar e Recusar.
   - Confirmar ou recusar manualmente pelo WhatsApp exige proposta/resumo e segunda interação autorizadora, além das validações do Flask; contato prévio só é exigido para confirmar.
   - O número remetente API e o destinatário de alertas precisam ser configurados e validados; disponibilidade, custos e modelos de mensagem dependem das regras da Meta.
     RN-027 — Mensagens da cliente
   - Após confirmação, enviar mensagem automática com serviço, data e horário.
   - Após recusa/cancelamento, enviar aviso apropriado com orientação para novo pedido/contato, conforme o caso.
   - Enviar um lembrete 24 horas antes do agendamento confirmado; se a confirmação ocorrer quando faltarem menos de 24 horas, enviar o lembrete após a confirmação, sem duplicação.
   - Não enviar lembrete de atendimento cancelado, recusado, finalizado, registrado como falta ou com horário passado.
   - O lembrete poderá oferecer ação de cancelamento, aplicando a mesma política da RN-016.
   - Para mensagens iniciadas pela empresa, utilizar apenas fluxos/modelos aprovados e consentimento necessário; registrar tentativas, sucesso/falha e identificadores de entrega para reduzir duplicações.
   - Dependência externa: se alguma categoria/modelo ou botão não for aprovado pela Meta, o sistema deverá manter o fluxo manual/painel, sem simular envio bem-sucedido.
9. Autenticação, autoridade e privacidade (regras de negócio)
   RN-028 — Uma única conta administrativa
   - Somente Vilma pode administrar dados e horários.
   - A tela de login oferecerá e-mail/senha e Google, vinculados à mesma conta autorizada, sem registro público de administradores.
   - Recuperação de senha local por e-mail usa link de uso único e validade limitada; não afeta a senha da conta Google.
   - Sessão/CSRF, senha, autorização por operação, vínculo Google, links e webhook seguem os controles já documentados em SEGURANCA.md; implementação e testes continuam futuros.
   - O sistema não deve revelar dados de outras clientes nem permitir que um número de telefone enviado no formulário conceda acesso administrativo.
     RN-029 — Origem das ações e histórico
   - Registrar para eventos importantes: qual solicitação/agendamento foi afetado, estado anterior e novo, data/hora e origem (PAINEL, WHATSAPP, WHATSAPP_AUDIO, CLIENTE_LINK, AUTOMACAO).
   - Identificar a administradora nas ações administrativas e guardar motivo quando houver recusa, cancelamento especial, correção financeira ou correção de falta.
   - Processamentos repetidos de callbacks, tarefas ou chamadas de rede devem ser idempotentes.
   - Horários da operação devem ser interpretados para o salão em America/Sao_Paulo.
RN-030 — Comandos administrativos por áudio (fase final)
- Apenas mensagens de áudio vindas do WhatsApp Business da administradora, autenticadas e autorizadas conforme SEGURANCA.md, podem iniciar comandos administrativos por voz. O WhatsApp pessoal é destinado a receber alertas e responder aos botões autorizados; não deve executar comandos de áudio administrativos.
- O backend recebe o evento da WhatsApp Cloud API, recupera a mídia por meio autorizado, solicita a transcrição e a interpretação da intenção e dos dados necessários. O assistente poderá apoiar todos os módulos administrativos já aprovados (consultar agenda e relatórios, cadastrar clientes, gerenciar serviços e horários, aprovar/recusar solicitações, registrar pagamentos/despesas e outras ações existentes no painel), sem criar funcionalidades novas somente por terem sido mencionadas em um áudio.
- A API do Google Gemini é o provedor escolhido, sem gratuidade garantida; modelo/custos serão definidos na integração. A transcrição e a interpretação podem conter erros. A IA devolve apenas uma proposta estruturada; não executa SQL, não altera o banco diretamente e não substitui regras do Flask. Referências relativas como “amanhã” devem ser interpretadas com data do evento e fuso America/Sao_Paulo.
- Dados obrigatórios ausentes ou ambíguos exigem esclarecimento antes da confirmação. Não adivinhar cliente, telefone, serviço, valor, data, horário nem forma de pagamento. Serviços, preços e disponibilidade são obtidos da fonte oficial do sistema.
- Toda operação que modifica dados exige resumo legível e confirmação explícita da administradora antes de qualquer gravação. Consultas sem alteração só retornam dados após autorização do canal e avaliação de sensibilidade das informações.
- Após a confirmação, o backend executa a mesma regra de negócio já usada pelo painel; falhas devem resultar em aviso de erro, sem declarar sucesso ou persistir estados parciais.
  RN-031 — Permissões e operações sensíveis por voz
- Cada número autorizado possui permissões específicas: WhatsApp Business para iniciar comandos de áudio; WhatsApp pessoal para receber alertas e responder a aprovações/recusas com dupla confirmação. O terceiro número é o remetente do bot e não recebe privilégios administrativos por ser remetente.
- Antes de confirmar pelo WhatsApp pessoal, Vilma deve ter conversado com a cliente, conforme REGRAS_NEGOCIO.md RN-009. Recusas não exigem contato. Ambas as decisões manuais são vinculadas à proposta específica e exigem duas etapas e validação no Flask.
- Alterações de senha, vínculo da conta Google, credenciais, permissões de acesso e exclusão irreversível de dados não poderão ser efetivadas exclusivamente por áudio. O assistente pode orientar ou encaminhar a administradora a concluir essas operações pelo painel com autenticação adequada.
- Operações financeiras, cancelamentos, alteração de preços e bloqueios de agenda requerem apresentação clara dos valores/efeitos e confirmação; se a operação exigir verificação adicional em SEGURANCA.md, o bot deve encaminhar para o painel, sem contornar a proteção.
  RN-032 — Duplicidade, privacidade e rastreabilidade de áudios
- Cada comando de voz e resposta interativa deve possuir identificação de evento/operação para impedir execuções duplicadas em reenvios de webhook, cliques repetidos ou novas tentativas da mesma confirmação.
- Propostas prontas de áudio e decisões interativas expiram em cinco minutos do marco local de emissão/congelamento do resumo. Atraso, reenvio, entrega/leitura tardia não renovam prazo; parâmetros alterados invalidam ações anteriores. O Flask revalida relógio e estado antes de gravar; SEGURANCA.md SEG-WA-005 detalha transporte e reemissão.
- Registrar origem WHATSAPP_AUDIO, resultado, referência à operação e responsável, sem armazenar áudios ou transcrições por prazo indefinido. Definir retenção, descarte e acesso restrito nos documentos de segurança/privacidade.
- Se transcrição, provedor de IA, WhatsApp ou autorização estiver indisponível, o sistema informa a falha e mantém todas as operações disponíveis no painel administrativo; nenhuma ação é confirmada por suposição.
10. Cenários de validação (critérios de aceite)
    ID	Cenário	Resultado esperado
    CN-001	Primeira solicitação com telefone ainda não cadastrado	Cliente criada e solicitação PENDENTE, sem ocupar a agenda.
    CN-002	Nova solicitação com o mesmo telefone normalizado	Reutiliza cliente, acrescenta novo registro ao histórico.
    CN-003	Duas clientes solicitam períodos iguais	Ambas ficam pendentes; interface avisa que há disputa.
    CN-004	Administradora confirma uma delas após contato prévio	Confirma uma; recusa automaticamente todas as pendentes sobrepostas, com histórico.
    CN-005	Serviços de 90 e 60 minutos com sobreposição parcial	Apenas um pode ficar confirmado, mesmo com aprovações simultâneas.
    CN-006	Solicitação enviada exatamente 24 horas antes	Permitida, se horário e serviço estiverem disponíveis.
    CN-007	Solicitação enviada 23h59 antes	Rejeitada pelo backend.
    CN-008	Solicitação pendente permanece sem resposta após 24h	Não expira automaticamente; fica sinalizada se o horário passar.
    CN-009	Serviço é desativado	Não aparece para novas solicitações; pedidos antigos permanecem válidos.
    CN-010	Administradora cadastra atendimento para hoje	Pode confirmar diretamente se não houver conflito.
    CN-011	Término previsto chega e atendimento ainda está confirmado	Backend marca CONCLUIDO automaticamente, sem marcar PAGO.
    CN-012	Cliente faltou mas já foi concluída automaticamente	Administradora corrige para NAO_COMPARECEU, preservando mudança anterior.
    CN-013	Cliente cancela 25 horas antes	Cancela e libera horário, com registro de origem.
    CN-014	Cliente tenta cancelar 23 horas antes	Não cancela automaticamente; orienta contato com Vilma.
    CN-015	Reagendamento	Registro antigo cancelado; novo registro validado; histórico preservado.
    CN-016	Link privado de outra solicitação é desconhecido	Não há acesso por IDs sequenciais ou listagem de terceiros.
    CN-017	Link privado é revogado	Consulta/cancelamento pelo link antigo negados.
    CN-018	Agendamento é confirmado sem pagamento	Agenda ocupada; financeiro permanece PENDENTE.
    CN-019	Pagamento é registrado duas vezes	Existe uma entrada financeira válida, sem duplicação.
    CN-020	Pagamento antecipado + cancelamento/falta	Receita permanece; reembolso depende de decisão e lançamento manuais.
    CN-021	Cliques duplicados de Confirmar pelo WhatsApp	Não há confirmações ou avisos de sucesso duplicados.
    CN-022	Confirmação feita a menos de 24h do horário, fase WhatsApp ativa	Confirmação e um lembrete pós-confirmação são enviados conforme modelos aprovados.
    CN-023	Integração Meta ainda indisponível	Agenda, aprovações, recusas, clientes e financeiro funcionam pelo painel.
    CN-024	Google autentica usuário não autorizado	Acesso administrativo negado.
    CN-025	WhatsApp Business autorizado envia áudio para cadastrar atendimento	IA propõe dados; Flask valida e só registra após confirmação explícita.
    CN-026	WhatsApp pessoal envia áudio com comando administrativo	Comando de voz não é executado; canal reservado a alertas e decisões autorizadas.
    CN-027	Áudio contém nome de cliente ambíguo ou valor ausente	Bot pede esclarecimento e não grava dados.
    CN-028	IA interpreta serviço ou preço incompatível com o cadastro	Flask utiliza dados oficiais e recusa/grava somente após revalidação e confirmação.
    CN-029	Mesmo webhook de áudio ou clique de confirmação é recebido novamente	Nenhuma ação, pagamento ou agendamento duplicado.
    CN-030	Áudio solicita alterar senha ou vincular Google	Bot não efetiva a mudança; orienta conclusão segura pelo painel.
    CN-031	Áudio tenta registrar pagamento de atendimento já pago	Flask impede segunda entrada financeira e informa o conflito.
    CN-032	Transcrição ou IA falha durante comando	Nenhuma operação é gravada; painel permanece funcional.
    CN-033	WhatsApp pessoal recebe solicitação com botões	Somente Vilma decide após proposta e segunda autorização; contato prévio exigido só para confirmar; revalidar no Flask.
    CN-034	Confirmação de comando de áudio chega após expiração da proposta	Execução rejeitada; exige nova revisão dos dados.
11. Consistência com REQUISITOS.md e decisões pendentes
    11.1 Alterações deliberadas em relação ao requisito anterior
12. Conclusão automática: a decisão final do responsável está refletida em REQUISITOS.md RF-027. Mantém-se a possibilidade de corrigir para NAO_COMPARECEU, com histórico.
13. Recusa automática por conflito: a decisão final está refletida em REQUISITOS.md RF-019 e REGRAS_NEGOCIO.md RN-010/RN-012. Deve abranger todas as sobreposições de período, com histórico.
14. Link por solicitação: cada nova solicitação gera código privado próprio, inclusive para cliente antiga; exibir botão de compartilhar no painel. Detalha REQUISITOS.md RF-009/RF-018 e SEGURANCA.md SEG-LINK-002.
15. Duas formas de login: mantidas as decisões de REQUISITOS.md RF-012–RF-016, inclusive redefinição por e-mail para a senha local e login Google separado porém vinculado à mesma administradora.
16. Comandos administrativos por voz e os três números de WhatsApp: alinhar RN-026 e RN-030 a RN-032 aos requisitos de áudio da versão atualizada de REQUISITOS.md e às proteções correspondentes de SEGURANCA.md.
    11.2 Consolidação e questões remanescentes
    - APROVADAS: grade de 15 minutos com duração real; link até 30 dias após término; descontos/acréscimos justificados; reembolsos totais/parciais sem pagamentos parciais; categorias personalizáveis; crédito auditado no reagendamento; propostas de áudio/interativas de cinco minutos; Gemini escolhido.
    - Antes da implementação financeira: detalhar correção de recebimento com reembolsos, gratuidade, novos recebimentos após devolução, diferenças de preço/devoluções prévias/compensações em transferência de crédito.
    - Proposta para inativas e identidade duvidosa: validar administrativamente sem reativação automática; definir comprovação e casos excepcionais antes de automatizar.
    - Correção de falta: autoridade, justificativa e auditoria aprovadas; destino recomendado e efeitos excepcionais sujeitos à validação final em BANCO_DE_DADOS.md D10.
    - DEFINIÇÃO OPERACIONAL FUTURA: modelo Gemini, limites/custos de mídia, prazo dos botões iniciais, templates, consentimento, backoff, lease, reconciliação, executor, hospedagem e backups.
    - Retenção: logs técnicos de 90 dias e auditoria geral de 12 meses são propostas, não obrigações legais. Sessão de 2h, recuperação de 15min, link de 30 dias e proposta de 5min são validades; descarte e conservação financeira/clientes/backups serão definidos na política de privacidade.
    - Próximas atividades: estudar entidades/atributos/relacionamentos e depois elaborar API.md, sem iniciar implementação.
      Esses detalhes não são autorização para a IA inventar políticas. Quando uma decisão depender da proprietária, solicitar validação antes de implementá-la.
17. Orientações para o Claude e próximos documentos
    - Este arquivo determina comportamentos e restrições; não especifica a implementação concreta de tabelas, endpoints ou componentes.
    - Respeitar a ordem de trabalho: documentação primeiro; integração WhatsApp por último.
    - Não editar REQUISITOS.md nem criar código com base neste documento sem autorização.
    - Se as regras deste arquivo e o REQUISITOS.md divergirem, destacar a divergência para correção documental antes de codificar. Não escolher silenciosamente uma versão.
    - O backend Flask será a única autoridade sobre confirmação, cancelamento, estado e financeiro, independentemente do canal. Áudio e IA não autorizam novas operações nem dispensam confirmação humana; os comandos de voz só serão implementados na última fase.
