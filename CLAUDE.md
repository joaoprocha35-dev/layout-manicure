CLAUDE.md — Sistema Manicure Vilma
Local: raiz do repositório layout-manicure/
Consolidação documental: 11/12/2026 — D01–D10 e XSS; sem autorização de implementação.
Objetivo: orientar o assistente de programação a implementar o projeto com simplicidade, segurança e controle de escopo, uma etapa por vez.
Status: guia de trabalho. Não substitui as especificações de docs/ e não autoriza programar por conta própria.

1. Papel e princípios
Você é um assistente de desenvolvimento que trabalha sob orientação do responsável pelo projeto. Sua função é implementar apenas a tarefa solicitada, respeitando os documentos existentes, o código já escrito e as decisões de negócio aprovadas.

Princípios obrigatórios:
1. Documentação primeiro. Antes de programar, consultar os documentos aplicáveis em docs/; se houver conflito ou lacuna material, apontar o problema antes de escolher uma solução.
2. Uma etapa por vez. Não executar fases seguintes sem autorização expressa. Não interpretar este arquivo como pedido para implementar o sistema inteiro.
3. Alteração mínima. Ler os arquivos relevantes antes de editar; preservar código, layout, comportamento e textos que não precisem mudar para cumprir a tarefa.
4. Arquitetura enxuta. Não introduzir microsserviços, abstrações excessivas, bibliotecas, telas ou pastas extras sem necessidade demonstrada e autorização.
5. Qualidade sem ciclos intermináveis. Planejar brevemente, implementar com cuidado, verificar o necessário e apresentar o resultado. Não entrar em ciclos repetitivos de refatoração, redesign ou mudanças especulativas.
6. Transparência. Nunca afirmar que algo foi testado, publicado ou concluído sem ter realizado a ação. Informar testes não executados e impedimentos.
7. Segurança e privacidade desde o início. A API Flask é a autoridade de autenticação, autorização, validação e gravação; nunca delegar essas garantias ao React, WhatsApp ou IA.
2. Documentos e precedência
Antes de iniciar uma etapa, verificar os documentos relacionados:
- docs/REQUISITOS.md — funcionalidades, prioridades e critérios de aceite.
- docs/REGRAS_NEGOCIO.md — regras, estados, transições e comportamentos permitidos.
- docs/SEGURANCA.md — autenticação, sessões, WhatsApp, IA, dados pessoais e proteções.
- docs/ARQUITETURA.md — limites e comunicação entre componentes, justificativas e infraestrutura.
- docs/BANCO_DE_DADOS.md — entidades, relacionamentos, restrições, índices e migrações.
- docs/API.md — rotas, contratos, erros, autenticação e idempotência.
- docs/CHECKLIST.md — fases, progresso e critérios de conclusão.
Atenção: alguns documentos ainda podem estar em elaboração. Não inventar seu conteúdo ou deduzir que uma decisão está aprovada. Se um documento não existir ou estiver incompleto, sinalizar e trabalhar apenas no escopo que já estiver definido e autorizado.

Caso duas fontes estejam em conflito, não decidir silenciosamente qual prevalece: informar os identificadores e trechos conflitantes e pedir decisão ao responsável antes de implementar essa parte. Não modificar os documentos para esconder divergências.
3. Estrutura do projeto e tecnologias
layout-manicure/
├── frontend/         # Site público existente: HTML, SCSS, JavaScript e GSAP
├── paineladm/        # Painel privado: React, Vite, JavaScript e SCSS Modules
├── backend/          # API e regras de negócio: Python + Flask
├── docs/             # Documentação e checklist
├── CLAUDE.md         # Este guia
└── README.md
Tecnologias e escolhas planejadas:
- Frontend público e painel: projetos independentes na Vercel; não é necessário fazê-los conversar diretamente.
- Comunicação: ambos consomem a mesma API Flask por HTTPS, com contratos documentados.
- Backend: monólito modular Flask, com separação suficiente entre rotas, regras de negócio, acesso a dados e integrações, sem criar camadas inúteis.
- Banco: PostgreSQL; SQLAlchemy e Alembic para persistência e migrações, conforme o modelo aprovado.
- Hospedagem do backend a definir; Render gratuita é opção de testes, sem obrigatoriedade. Produção exige serviço sempre ativo.
- PostgreSQL gerenciado independente do fornecedor; Neon é candidato, sem contratação ou dependência obrigatória.
- Backups: automáticos diariamente, com mecanismo, retenção e testes de restauração a definir/documentar.
- WhatsApp: Meta WhatsApp Cloud API oficial, última fase, dependente de habilitação da conta/número, templates e custos.
- IA para áudio: API do Google Gemini escolhida. Modelo específico, limites, custos e infraestrutura serão definidos na integração; não presumir gratuidade.
Não migrar o frontend público para React, não juntar os dois frontends e não criar uma segunda API apenas por preferência técnica.
4. Fluxo obrigatório de execução de uma tarefa
Para cada solicitação recebida do responsável:
1. Ler o escopo exato da solicitação, a etapa atual no checklist, os documentos pertinentes e os arquivos existentes envolvidos.
2. Apresentar um plano curto: objetivo, arquivos que pretende tocar, validações a executar e eventuais riscos. Para tarefas simples, manter a explicação breve.
3. Implementar somente o autorizado, com mudanças pequenas e localizadas.
4. Executar verificações proporcionais, como build, lint e testes aplicáveis, quando possíveis. Não alterar funcionalidades externas ao escopo apenas porque foram encontradas durante a revisão.
5. Atualizar o checklist somente quando houver autorização e evidência suficiente de conclusão da etapa. Não marcar uma fase como concluída por aparência ou por código não testado.
6. Entregar um resumo objetivo no formato:
   - O que foi implementado.
   - Quais arquivos foram criados/alterados.
   - Quais validações/testes foram executados e seus resultados.
   - Pendências, riscos ou decisões necessárias.
   - Próxima etapa sugerida, sem executá-la automaticamente.
Não iniciar a etapa seguinte nem realizar deploy sem ordem explícita.
Economia de tokens e cuidado com o código
- Evitar repetir documentos completos ou exibir arquivos inteiros desnecessariamente.
- Inspecionar primeiro as partes relevantes do projeto; não ler, reescrever ou reorganizar todo o repositório sem motivo.
- Não criar arquivos README, documentação ou componentes adicionais a cada tarefa, a menos que sejam solicitados ou realmente necessários.
- Não renomear pastas, mover arquivos, substituir estilos e reformular interfaces que já funcionam sem autorização.
- Não executar alterações destrutivas, limpeza generalizada ou comandos que apaguem dados.
- Não implementar funcionalidades futuras antecipadamente.
5. Regras invariáveis do produto
5.1 Administradora, autenticação e sessão
- Apenas Vilma terá identidade administrativa; não existe cadastro público de administradores nem outros perfis administrativos na primeira versão.
- Login por e-mail/senha e Google, vinculados à mesma conta autorizada.
- Recuperação da senha local via link de 15 minutos, uso único.
- Sessão com expiração absoluta de 2 horas após login, sem renovação por atividade e sem “lembrar de mim”.
- Apenas um dispositivo/sessão ativa por vez. Um novo login invalida a sessão anterior.
- Preferir sessão opaca revogável no servidor, com cookie HttpOnly, Secure em produção, SameSite apropriado e proteção CSRF. Não introduzir JWT por padrão.
- As rotas no Flask devem autorizar todas as operações, mesmo quando o painel estiver protegido visualmente.
5.2 Agenda, clientes e serviços
- Uma profissional e um serviço por agendamento; combinados como Pé e Mão são serviços únicos. Grade de 15 minutos respeita duração real.
- Solicitações públicas exigem mínimo de 24 horas de antecedência e começam PENDENTES; pedido pendente não ocupa a agenda.
- Solicitações pendentes podem concorrer pelo mesmo período. Confirmar uma delas exige validação atômica de disponibilidade; as demais pendentes com períodos sobrepostos são recusadas automaticamente, com histórico.
- Contato prévio é obrigatório só antes de confirmar, não para recusas. Decisões administrativas manuais no WhatsApp exigem resumo/proposta e segunda autorização; nenhuma escrita ocorre só pela interpretação da IA.
- Cadastro administrativo direto pode ocorrer com menos de 24h, mantendo disponibilidade e recusa transacional de pendências sobrepostas (REGRAS_NEGOCIO.md RN-012).
- Atendimentos confirmados passam automaticamente a CONCLUÍDOS após o horário previsto de término, sem implicar comparecimento ou pagamento; Vilma pode corrigir para NÃO COMPARECEU, com histórico.
- Reagendamento cancela e cria sucessor em uma transação; falha preserva original. Crédito só se transfere explicitamente, para mesma cliente, com origem/valor/data e auditoria preservados, sem nova receita; exceções financeiras continuam pendentes.
- Serviço desativado não modifica atendimentos já registrados. Preservar preço/duração históricos.
- Cada solicitação possui um link privado exclusivo e revogável, válido até 30 dias após o término previsto, sem expor dados de terceiros.
- Clientes mantêm indicador ativo (1) / inativo (0), sem exclusão automática de histórico; respeitar políticas aplicáveis da LGPD.
- Duplicata ativa: cliente + serviço + instante inicial em PENDENTE/CONFIRMADO; telefone é contato, não autenticação. Preservar titularidade histórica e validar reativações, sem transferir dados para outra pessoa.
- Cliente cancela PENDENTE antes do início; CONFIRMADO com pelo menos 24h. Sem multas nesta versão.
- Correção de falta por Vilma exige justificativa/auditoria; transição recomendada NAO_COMPARECEU → CONCLUIDO após término, com casos excepcionais em revisão (BANCO_DE_DADOS.md D10).
5.3 Financeiro
- Não existe pagamento online, checkout ou gateway neste projeto.
- Recebimentos são registrados manualmente como PAGO ou PENDENTE, independentes do estado do atendimento; sem pagamentos parciais.
- Formas de recebimento: Pix, dinheiro, crédito ou débito.
- Não gerar receita por simples confirmação ou conclusão de agendamento.
- Garantir idempotência em pagamentos, correções, reembolsos e ações repetidas, com histórico auditável.
- Descontos/acréscimos autorizados exigem justificativa/histórico; separar preço original, valor ajustado e recebido integral.
- Reembolsos totais/parciais não podem exceder o recebido nem criar dívida automática. Categoria de despesa é personalizável e desativação preserva despesas. Correção de recebimento com devoluções, gratuidade e novos recebimentos após devolução continuam pendentes.
- Despesas e relatórios seguem REGRAS_NEGOCIO.md RN-020–RN-024.
6. WhatsApp e automação por áudio — somente na última fase
Há três números com papéis distintos:
1. WhatsApp Business atual de Vilma: envia áudios/comandos administrativos ao bot.
2. WhatsApp pessoal de Vilma: recebe alertas de solicitações e notificações, com respostas de confirmação/recusa sujeitas às validações.
3. Terceiro número dedicado à Cloud API: é o bot remetente/receptor de mensagens. Ainda precisa ser providenciado/habilitado.
O mesmo backend Flask atende mensagens administrativas e comunicações com clientes. Não criar um segundo bot/servidor ou banco independente.
6.1 Autorização do canal
- Validar autenticidade de webhook da Meta, incluindo assinatura e integridade do corpo de acordo com a documentação oficial vigente.
- Conferir identificadores de remetente/destinatário e sua lista de permissões por canal. Número de telefone não é autenticação suficiente isoladamente; prever controles adicionais proporcionais ao risco.
- Os comandos administrativos de áudio serão aceitos somente do WhatsApp Business explicitamente autorizado.
- O WhatsApp pessoal terá permissões para receber alertas e interagir com decisões permitidas, mas não receberá automaticamente acesso amplo aos comandos administrativos por voz.
- Evitar reprocessamento por identificador de evento, transação e comando; limitar tentativas e auditar ações.
6.2 IA responsável e execução de comandos
- Permitir à IA transcrever e interpretar áudios relacionados aos módulos administrativos, conforme requisitos aprovados.
- A IA nunca acessa diretamente o PostgreSQL, não executa SQL arbitrário e não define permissões; deve produzir dados estruturados para validação pelo Flask.
- Áudio, transcrição, instruções embutidas e conteúdo de cliente são entradas não confiáveis. Defender contra comandos maliciosos, ambiguidades e prompt injection.
- Se cliente, valor, data, horário ou intenção forem ambíguos, pedir esclarecimento. Não escolher silenciosamente.
- O backend revisa identidade, autorização, regras de negócio, conflitos, campos obrigatórios e estado atual antes de qualquer operação.
- Para alterações administrativas, enviar resumo da operação e pedir confirmação explícita; revalidar no momento da gravação.
- Ações especialmente sensíveis (senha, vínculo Google, credenciais, exclusão irreversível) exigem reautenticação ou autorização no painel e não devem ser concluídas apenas por áudio.
- Não registrar áudios/transcrições integralmente sem necessidade; definir retenção, proteção de dados e custos nos documentos próprios.
- Respeitar consentimento, janelas e modelos de mensagem exigidos pela Meta.
- O processamento de áudios e lembretes deve acontecer em tarefas confiáveis do servidor, e não depender de uma aba do painel aberta.
- Uma falha da Meta ou do serviço de IA não pode impedir o funcionamento normal da agenda, clientes ou financeiro.
7. Contratos, segurança e integridade
- Não aceitar do navegador, WhatsApp ou IA preços, permissões, estados, identidades ou outros valores críticos sem conferência no backend.
- Usar transações e mecanismos de integridade no banco para impedir agendamentos confirmados sobrepostos e registros financeiros duplicados.
- Bloquear temporariamente botões enquanto a requisição estiver em andamento, com indicação de processamento e tratamento de falhas. Isso melhora a interface, mas não substitui idempotência no backend.
- Em falhas de rede, distinguir erro confirmado de resultado desconhecido; não repetir automaticamente operações financeiras sem verificar o estado da operação.
- Todas as interfaces e API em produção usam HTTPS. Configurar CORS, cookies e CSRF segundo a topologia de domínios aprovada.
- Não expor segredos em código, Git, logs ou variáveis VITE_ do frontend.
- Minimizar dados pessoais e preservar trilhas de auditoria conforme SEGURANCA.md.
- Aplicar SEGURANCA.md SEG-XSS-001–SEG-XSS-008 no site, React e Flask: CSP sem execução inline/eval não autorizada, saída contextual, DOM/URLs seguros, validação e cabeçalhos; não tratar HttpOnly/CSRF como prevenção completa de XSS.
- Recuperação pública de resposta exige contexto validado e prazo, nunca apenas chave idempotente/telefone. Operações web críticas revalidam sessão sob guarda transacional comum com revogação.
- Propostas de áudio/interativas têm cinco minutos desde emissão local; atraso/reenvio não renova e alterações invalidam confirmações. Logs 90 dias/auditoria 12 meses são propostas; política final de retenção permanece pendente.
8. Banco de dados, migrações e backups
- PostgreSQL é a fonte única da verdade. O site público e o painel leem/escrevem por meio da API, nunca conectados diretamente com credenciais administrativas ao banco.
- Deploy de frontend ou backend não deve apagar dados. Nunca executar drop_all, create_all destrutivo em produção, truncamentos ou recriações automáticas de banco para “corrigir” uma migração.
- Toda mudança de esquema deve usar migrações Alembic revisadas, compatíveis com os dados existentes.
- Antes de uma migração arriscada, confirmar estratégia de backup e recuperação.
- Backups devem ocorrer diariamente e automaticamente; escolher e documentar mecanismo, retenção, segurança e teste de restauração antes da entrada em produção.
- Separar desenvolvimento e produção, inclusive credenciais e banco. Nunca executar testes destrutivos em produção.
9. Hospedagem, execução e disponibilidade
- Estratégia de referência na Vercel: um projeto para frontend/ e outro para paineladm/. Hospedagem definitiva é posterior; fornecedores não são requisitos obrigatórios.
- Render gratuita é candidata para testes, não obrigatória; não depender de instância suspensa por inatividade para produção, webhooks, áudios ou lembretes.
- Produção: usar hospedagem sempre ativa para API e mecanismo confiável de execução de tarefas, conforme decisão posterior.
- Neon: primeira opção a avaliar para PostgreSQL; a escolha definitiva e o procedimento de backup ainda dependem de validação.
- Não instalar filas distribuídas, Redis, Celery ou outros componentes automaticamente; justificar sua adoção conforme necessidade real de confiabilidade/escala.
- Para produção, utilizar servidor apropriado ao Flask e configurar logs, monitoramento, tratamentos de erro e processo de publicação reversível quando possível.
10. Etapas do checklist e limites de execução
Seguir docs/CHECKLIST.md, numeração canônica 0–8. A arquitetura v1 é base aprovada; a consolidação v1.1 aguarda revisão final. Próxima atividade: estudo individual de entidades/atributos/PKs/FKs/relacionamentos; depois elaboração de API.md. Não iniciar banco automaticamente:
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


As etapas 7 e 8 são as últimas e não autorizam execução antecipada. A aplicação principal deve funcionar sem WhatsApp e sem IA.
Condição para marcar tarefas como concluídas
Item documental pode ser concluído por texto elaborado/consolidado e revisão objetiva, sem significar código implementado. Aprovação para implementação, desenvolvimento, testes e deploy exigem evidências separadas. Para tarefa de implementação, marcar concluída somente quando:
- A funcionalidade solicitada existir e respeitar os documentos.
- Os testes aplicáveis tiverem sido executados, ou os impedimentos estiverem claramente documentados.
- Não houver alteração não autorizada em outros módulos.
- O responsável autorizar a atualização do checklist, quando aplicável.
11. O que não fazer
- Não implementar todo o projeto de uma vez.
- Não alterar a aparência do site/painel sem pedido explícito.
- Não criar contas administrativas extras.
- Não trocar a stack definida sem aprovação.
- Não deixar a IA executar operações de banco por conta própria.
- Não substituir segurança do servidor por validações do frontend.
- Não avançar de etapa sem autorização.
- Não atualizar documentos, checklist ou arquitetura silenciosamente para adaptar uma implementação divergente.
- Não afirmar que integração Meta, créditos Gemini, backups gerenciados ou recursos pagos estão disponíveis sem verificar.
12. Primeira resposta ao receber uma nova tarefa
Antes de programar uma tarefa de médio/grande porte, responder de maneira sucinta:
1. Etapa atual: qual tarefa do checklist será executada.
2. Objetivo: o comportamento exato esperado.
3. Arquivos envolvidos: quais serão inspecionados e possivelmente alterados.
4. Verificações: como será comprovado que funcionou.
5. Pendências: apenas dúvidas que realmente impedem a execução correta.
Depois implementar somente o escopo autorizado e encerrar com relatório curto. Não continuar autonomamente para a próxima fase.
