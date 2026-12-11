ARQUITETURA — Sistema Manicure Vilma
Documento de destino: docs/ARQUITETURA.md
Versão: 1.0 — 04/12/2026
Situação: base arquitetural v1 aprovada; decisões D01–D10 e XSS consolidadas para revisão final, sem implementação. Estudo das entidades e API.md precedem autorização para desenvolver.
Objetivo: documentar as escolhas arquiteturais, explicar por que foram feitas e orientar a implementação em etapas, sem antecipar detalhes que pertencem ao modelo de dados ou aos contratos da API.
Diretriz de organização: este documento define responsabilidades, componentes e fluxos. Não estabelece nomes de arquivos internos nem uma árvore detalhada de código, porque as estruturas ainda podem evoluir. As pastas principais do projeto já existem e devem ser preservadas.
Diretriz de processo: não iniciar novas funcionalidades automaticamente pela simples leitura deste documento.

1. Contexto e objetivos do sistema
O sistema foi planejado para a profissional Manicure Vilma, que precisa organizar o recebimento de solicitações, confirmar horários, acompanhar clientes, registrar recebimentos e despesas e consultar relatórios em uma única plataforma.

A solução possui três interfaces ou canais de utilização:
1. Site público: utilizado pelas clientes para consultar serviços, selecionar datas e horários e solicitar atendimentos.
2. Painel administrativo: acesso exclusivo da Vilma, utilizado para administrar agenda, solicitações, clientes, serviços, finanças e configurações.
3. WhatsApp: canal complementar, implementado na última etapa, para alertas, confirmações, lembretes às clientes e comandos administrativos por áudio.
Os três acessam as mesmas regras de negócio, executadas por um backend Python/Flask, que utiliza PostgreSQL como fonte única de dados.
Objetivos arquiteturais
- Manter o sistema simples o suficiente para ser compreendido, testado e mantido por um desenvolvedor responsável pelo projeto.
- Separar apresentação, regras de negócio e persistência de dados.
- Não duplicar informações nem regras entre site, painel e WhatsApp.
- Preservar os dados durante atualizações do frontend e backend.
- Impedir conflito de horários e duplicidade de lançamentos financeiros.
- Proteger o acesso administrativo e os dados das clientes.
- Minimizar despesas de infraestrutura durante os testes, sem sacrificar requisitos de produção.
- Integrar IA de forma controlada: a IA interpreta; o Flask valida e executa somente operações autorizadas.
- Permitir evolução incremental, com testes e aprovação de cada etapa.
2. Estilo arquitetural e justificativa
2.1 Escolha: monólito modular com interfaces separadas
Será utilizado um único backend Flask, organizado internamente por domínios funcionais. O site público e o painel React serão aplicações de frontend separadas, mas consumirão a mesma API.

Por que esta escolha é adequada:
- O sistema possui uma única profissional e um escopo operacional relativamente bem definido.
- Agenda, clientes, serviços e financeiro compartilham regras e dados; centralizá-los reduz divergências.
- A solução pode crescer sem exigir microsserviços desde o início.
- Facilita desenvolvimento local, depuração, testes, implantação e manutenção.
- Preserva a experiência já adquirida com React, Python e bancos relacionais.
- Favorece o uso responsável de assistentes de programação: mudanças pequenas, verificáveis e sem arquitetura artificialmente complexa.
O que esta escolha não significa: misturar todas as regras em rotas HTTP ou concentrar toda a aplicação em uma função. O backend continua dividido por responsabilidades, mas não em serviços de rede independentes.
2.2 Alternativas não adotadas inicialmente
Alternativa	Motivo para não adotar agora
Microsserviços	Aumentariam deploys, custos, autenticação entre serviços, observabilidade e duplicação de contratos, sem benefício proporcional ao escopo.
Segundo backend para WhatsApp	Duplicaria regras de agenda, clientes e financeiro. O WhatsApp será uma integração do Flask existente.
Banco separado por interface	Criaria risco de inconsistência; todas as interfaces devem utilizar o mesmo banco lógico.
Banco acessado diretamente pelo navegador	Exporia credenciais e contornaria autorização e regras de negócio.
IA executando comandos SQL	Não fornece validação determinística, controle de permissões nem proteção suficiente contra instruções incorretas/maliciosas.
WebSockets desde o início	Adicionariam infraestrutura e complexidade sem necessidade comprovada; o painel poderá atualizar dados por consultas controladas.


Uma futura evolução arquitetural dependerá de necessidades demonstradas por métricas, custos ou limitações reais, e deverá ser aprovada antes de ser implementada.
3. Visão geral dos componentes
                      CLIENTES                          VILMA
                         |                               |
                         v                               v
                  SITE PÚBLICO                    PAINEL ADMINISTRATIVO
                 (Vercel, projeto 1)               (Vercel, projeto 2)
                         |                               |
                         +---------------+---------------+
                                         |
                               HTTPS / API REST
                                         |
                                         v
                               BACKEND ÚNICO FLASK
                              (hospedagem a definir)
                         +-------------------------------+
                         | Autenticação e autorização    |
                         | Clientes e serviços           |
                         | Solicitações e agenda         |
                         | Financeiro e relatórios       |
                         | Validações e auditoria        |
                         | Integrações e tarefas         |
                         +-------------------------------+
                              |                  |
                              v                  v
                         POSTGRESQL      WHATSAPP CLOUD API
                         (Neon: avaliar)        |
                                               +------------------+
                                               | Notificações     |
                                               | Lembretes        |
                                               | Comandos de voz  |
                                               +------------------+
                                                        |
                                                        v
                                             TRANSCRIÇÃO + IA
                                            (Google Gemini API)
Leitura do diagrama: o WhatsApp e a IA são recursos externos coordenados pelo backend. A IA não se conecta diretamente ao banco e não substitui as regras de negócio. O diagrama é lógico: não implica que tarefas longas sejam executadas dentro da requisição HTTP.
3.1 Responsabilidades por componente
Componente	Responsabilidade	Não deve fazer
Site público	Exibir serviços e disponibilidade, receber solicitações e permitir consulta limitada por link privado	Autorizar operações administrativas ou calcular disponibilidade definitiva somente no navegador
Painel administrativo	Apresentar dados, capturar ações da Vilma, mostrar erros, carregamentos e confirmações	Substituir autenticação, autorização ou validações do backend
API Flask	Autenticar, autorizar, validar, aplicar regras, registrar eventos, coordenar integrações e consultar/gravar dados	Confiar em preço, status, permissões ou comandos apenas porque vieram de uma interface conhecida
PostgreSQL	Persistir dados e aplicar restrições de integridade	Ser acessado diretamente por navegador ou receber comandos produzidos livremente pela IA
WhatsApp Cloud API	Entregar mensagens, receber eventos, permitir interações suportadas pelo provedor	Ser considerado prova suficiente de autorização pelo número exibido
Serviço de IA	Transcrever áudio e sugerir intenção/dados estruturados	Executar SQL, criar sessões administrativas ou modificar informações sem revisão do Flask e autorização


4. Organização do projeto
Permanecem as áreas já existentes:
- frontend/ — site público existente, com HTML, SCSS, JavaScript e GSAP.
- paineladm/ — aplicação administrativa React, Vite e SCSS Modules.
- backend/ — API Flask, regras, integração com banco, tarefas e integrações externas.
- docs/ — especificações, justificativas e critérios de aceitação que orientam a implementação.
A organização interna do backend seguirá responsabilidades, sem fixar nomes de arquivos ou exigir que toda pasta ilustrada seja criada antecipadamente:
Responsabilidade	Conteúdo
Rotas/controladores	Recebem requisições, interpretam parâmetros e devolvem respostas HTTP
Esquemas/validação	Validam estrutura, tipos, limites e formatos de entrada/saída
Serviços de negócio	Aplicam regras para clientes, agenda, solicitações, financeiro e autenticação
Modelos de persistência	Representam entidades e relacionamentos armazenados
Repositórios/acesso a dados	Encapsulam operações de banco quando agregarem clareza; não devem virar abstração obrigatória sem utilidade
Utilitários	Funções pequenas e reutilizáveis, sem acumular regras de negócio
Migrações	Evolução controlada do esquema do PostgreSQL
Testes	Validam regras críticas, autenticação, integridade, endpoints e integrações simuladas


Regra: antes de criar qualquer módulo, componente ou diretório, o Claude deverá examinar o que já existe e encaixar a nova responsabilidade na estrutura atual. Não recriar funcionalidades nem reorganizar pastas sem necessidade demonstrada.
5. Comunicação entre site, painel, API e banco
5.1 Fluxo principal
Os frontends não precisam se comunicar diretamente entre si. Ambos consultam a mesma API Flask por HTTPS, com dados em JSON, e o backend utiliza o mesmo PostgreSQL.

Exemplo de solicitação:
1. Cliente escolhe serviço, data e horário no site.
2. O site envia a solicitação à API.
3. O Flask valida campos, duração, jornada, antecedência e regras de disponibilidade.
4. O backend localiza ou cadastra a cliente e grava uma solicitação PENDENTE.
5. O painel consulta a API e apresenta o pedido.
6. Vilma contata a cliente e confirma ou recusa pelo painel, respeitando as regras.
7. O Flask executa a decisão de forma consistente e atualiza o banco.
8. O link privado da cliente consulta o estado atualizado; quando WhatsApp estiver ativo, as mensagens correspondentes serão disparadas.
Fonte única da verdade: a API lê e grava no PostgreSQL. O navegador pode mostrar dados em memória temporariamente, mas esses dados não substituem o estado oficial.
5.2 Atualização da interface
- Após uma ação bem-sucedida, atualizar imediatamente os dados relevantes na interface.
- Para novas solicitações, utilizar consultas periódicas controladas enquanto a tela correspondente estiver ativa, caso se deseje atualização quase em tempo real.
- Evitar consultas contínuas e múltiplas requisições desnecessárias.
- Caso a atualização automática se torne insuficiente, avaliar outra forma de sincronização posteriormente; não adotar WebSockets sem necessidade comprovada.
5.3 Endereços e comunicação segura
- Dois projetos Vercel independentes, um para o site público e outro para o painel, cada qual com sua pasta de origem.
- Durante a etapa inicial, utilizar endereços fornecidos pelos provedores. Domínio próprio/subdomínios podem ser definidos depois.
- A API terá um endereço HTTPS próprio, configurado nas interfaces por ambiente.
- Configurar CORS com origens explicitamente autorizadas e suporte a credenciais quando necessário.
- Como o painel e a API poderão estar em domínios de provedores diferentes, a estratégia de cookies, SameSite, CSRF e eventual proxy de mesma origem deve ser testada de ponta a ponta. Não presumir que cookies SameSite=Lax funcionam para chamadas XHR entre sites diferentes.
- Decisão pendente de implantação: antes da produção, definir como colocar painel e API em contextos compatíveis com cookies seguros, preferindo domínios próprios relacionados ou um proxy adequado; não liberar cookies entre sites de maneira genérica.
O detalhamento de endpoints, cabeçalhos, códigos de erro e contratos pertence à especificação de API, não a este documento.

6. Banco de dados, persistência e migrações
6.1 Tecnologias
- PostgreSQL: banco de dados relacional principal.
- Neon: primeira opção a ser avaliada para PostgreSQL gerenciado, ainda não confirmada como provedor definitivo.
- SQLAlchemy: organização das operações de persistência no backend Python.
- Alembic: migrações versionadas do esquema.
6.2 Por que PostgreSQL?
- Atende relacionamentos entre clientes, solicitações, atendimentos, pagamentos e auditoria.
- Permite transações e restrições para evitar estados inválidos.
- Ajuda a manter consistência de operações concorrentes, como confirmações de horários.
- É independente do ciclo de publicação da Vercel ou do backend.
A escolha do banco não elimina a necessidade de validar disponibilidade e usar transações corretamente.
6.3 Atualizações sem perda de dados
- Publicar nova versão da API não deve recriar o banco nem limpar tabelas.
- Alterações estruturais deverão ocorrer por migrações versionadas, revistas e testadas.
- Não usar operações destrutivas automáticas de inicialização do esquema em produção.
- Antes de mudanças arriscadas, verificar backup recente e estratégia de restauração.
- Dados de produção jamais deverão ser usados como ambiente de testes destrutivos.
Limitação importante: deploy independente do banco não é garantia absoluta de preservação; scripts ou migrações incorretas ainda podem modificar/apagar dados. A proteção exige procedimento e backups.
6.4 Concorrência e integridade
- Apenas agendamentos CONFIRMADOS bloqueiam intervalos.
- Confirmações concorrentes devem ser serializadas/controladas e verificadas no banco, considerando sobreposição por duração.
- Ao confirmar uma solicitação, recusar de forma consistente outras pendentes com intervalos sobrepostos.
- Pagamentos devem ser idempotentes: reprocessamento da mesma ação não cria nova entrada.
- Histórico de nome, preço, duração e estados permanece preservado. Ajustes autorizados ficam separados do preço histórico e do recebido.
- Duplicata ativa é cliente + serviço + instante inicial em PENDENTE/CONFIRMADO, protegida por UNIQUE parcial. EXCLUDE GiST impede confirmados sobrepostos; confirmação, inclusive direta, e recusas automáticas compartilham transação.
- Reagendamento cria sucessor atômico; falha mantém original. Crédito pode ser realocado por decisão explícita de Vilma, mesma cliente, origem/valor/data preservados e sem nova receita; exceções financeiras continuam pendentes.
- Grade de 15 minutos respeita duração real. Mudança de jornada apenas sinaliza conflitos; pendência de serviço desativado requer revisão.
- Cliente tem identidade interna e telefone principal com titularidade histórica; reativação/troca exige validação administrativa.
Esquema, índices, restrições e transações estão documentados em BANCO_DE_DADOS.md v1.1 para revisão final e estudo; ainda não foram implementados/testados.
7. Autenticação e segurança
Este documento descreve responsabilidades; as regras completas de segurança pertencem à especificação de segurança.

Decisões obrigatórias já aprovadas:
- Apenas Vilma possui identidade administrativa.
- Login por e-mail/senha e Google convergem para a mesma conta previamente autorizada.
- Sessão administrativa web expira de forma absoluta após 2 horas.
- Apenas uma sessão/dispositivo web ativo por vez; novo login invalida a sessão anterior.
- Preferir sessão opaca revogável pelo Flask; não criar JWT sem necessidade.
- Cookies HttpOnly, Secure em produção e política SameSite compatível com a implantação; proteção CSRF para alterações.
- Recuperação de senha local por token único com validade de 15 minutos.
- Permissões, validações e auditoria são impostas no backend, nunca apenas na interface.
- Links privados de solicitações utilizam tokens não previsíveis, revogáveis e válidos até 30 dias após o término previsto do atendimento, segundo as regras aprovadas.
- Dados pessoais de clientes precisam de proteção e tratamento compatível com a LGPD.
7.1 Sessões web e comandos WhatsApp não são a mesma autenticação
A sessão de duas horas e o limite de um dispositivo dizem respeito ao acesso ao painel web. O canal WhatsApp terá fluxo próprio de identificação de remetente, validação de webhook, restrição de operações e confirmação.

Isso não cria uma segunda conta administrativa: a identidade da responsável continua sendo Vilma, e os eventos precisam indicar corretamente a origem.
7.2 Proteções transversais consolidadas
- Operação web crítica segura a identidade com lock compartilhado e revalida sessão; novo login/revogação usa lock incompatível. Commit anterior pode concluir antes da revogação; não prometer abortar efeitos já concluídos (SEGURANCA.md SEG-SES-002).
- Recuperação pública de resposta exige contexto opaco validado, hash compatível e prazo; chave idempotente ou telefone sozinhos não expõem links (SEGURANCA.md SEG-API-004).
- Proteção XSS é obrigatória: saída contextual, React/DOM seguro, validação no Flask, CSP e cabeçalhos. Vercel entrega cabeçalhos dos documentos estáticos; Flask os de suas respostas. CSP da API não protege automaticamente o HTML hospedado na Vercel (SEGURANCA.md SEG-XSS-001–008).
- Validades: sessão 2h, recuperação 15min, link 30 dias após término, proposta administrativa 5min. Logs 90 dias/auditoria geral 12 meses são propostas de retenção; privacidade/backups/conservação final permanecem pendentes.
- Proposta pronta tem prazo fixo desde emissão local do resumo; filas, entrega/leitura tardia e reenvios não renovam. Expirada exige novo resumo/proposta explícitos, invalidando anteriores (SEGURANCA.md SEG-WA-005).

8. Experiência de uso e controle de requisições
O painel será responsivo para computador e celular, com comportamento claro nos estados de carregamento, sucesso e falha.
8.1 Regras para botões e operações
1. Ao iniciar uma operação, desabilitar o botão responsável e apresentar estado de carregamento.
2. Impedir que cliques repetidos da mesma tela disparem operações duplicadas enquanto a resposta está pendente.
3. Se a API confirmar o sucesso, mostrar feedback e atualizar os dados relevantes.
4. Se a API informar falha conhecida, mostrar mensagem compreensível e permitir correção.
5. Se houver perda de conexão ou tempo esgotado, não assumir automaticamente que a operação falhou: o servidor pode ter concluído a ação.
6. Para operações sensíveis, consultar o estado ou utilizar chave de idempotência antes de tentar novamente.
7. Evitar múltiplos pedidos de dados equivalentes ao carregar uma página.
O botão desabilitado não substitui idempotência, transações e validação no Flask.
8.2 Sem internet ou API indisponível
- O sistema precisa de conexão para consultar e modificar dados.
- Não prometer funcionamento administrativo offline na primeira versão.
- Exibir estados de erro, indisponibilidade e opção segura de tentar novamente.
- Registrar falhas técnicas de comunicação para análise.
- A ausência do WhatsApp ou da IA não pode impedir o funcionamento normal do painel.
9. WhatsApp Cloud API — última fase
A integração será implementada depois do núcleo funcional e dos testes, utilizando a API oficial da Meta.
9.1 Três números e responsabilidades
Número	Papel	Operações
WhatsApp Business atual de Vilma	Origem dos comandos de áudio administrativos	Envia áudios/textos de comando ao bot e recebe pedidos de esclarecimento e confirmação desses comandos
WhatsApp pessoal de Vilma	Destino de alertas e decisões sobre solicitações	Recebe notificações, novas solicitações, cancelamentos e botões de confirmar/recusar
Terceiro número dedicado	Identidade do bot na WhatsApp Cloud API	Recebe mensagens dos dois números autorizados e envia comunicações automáticas às clientes e à Vilma


O número dedicado ainda será providenciado. Os dois fluxos administrativos podem coexistir com as mensagens enviadas às clientes no mesmo backend Flask, respeitando as regras e limites da Meta.
9.2 Mensagens operacionais
- Avisos de novas solicitações à Vilma, contendo os dados necessários.
- Confirmar/recusar manualmente em duas etapas (resumo e autorização). Contato prévio obrigatório só para confirmar; recusas manuais/automáticas dispensam contato. Revalidar autorização, estado e disponibilidade.
- Confirmações e recusas enviadas às clientes.
- Lembretes de atendimento 24 horas antes, ou após confirmação feita quando faltarem menos de 24 horas, uma única vez.
- Avisos de cancelamento e possibilidade de solicitação de cancelamento, respeitando antecedência de 24 horas.
- Eventos e resultados registrados para impedir processamento duplicado.
Mensagens iniciadas pela empresa dependem de regras aplicáveis da Meta, templates quando exigidos e condições de consentimento. Se a integração estiver indisponível, o painel continua operacional e a comunicação pode ser manual.
9.3 Validação de origem e permissões
- Validar autenticidade dos webhooks recebidos segundo o procedimento oficial do provedor.
- Reconhecer os identificadores de remetentes previamente autorizados e vinculá-los à identidade administrativa configurada.
- O número Business é autorizado para iniciar comandos por áudio; o número pessoal é autorizado para interações de notificação/decisão previstas.
- Não confiar apenas em telefone escrito no corpo de uma mensagem, nome exibido ou transcrição.
- Conferir mensagem, evento, operação, prazo e situação atual antes de executar ações.
- Operações de alto risco exigem validação/confirmação adicional; mudanças de credenciais e outras funções especialmente sensíveis dependem de aprovação no painel.
- Tratar webhooks repetidos, atrasados e fora de ordem de maneira idempotente.
10. Inteligência artificial para comandos de áudio
10.1 Princípio de IA responsável
A IA será uma camada de interpretação de linguagem, não uma administradora independente do sistema.

A API do Google Gemini é o provedor escolhido para a futura integração. Modelo específico, limites, custos e condições de tratamento de dados serão definidos antes da integração; não presumir gratuidade.
10.2 Fluxo arquitetural
1. Vilma envia áudio do WhatsApp Business autorizado ao bot.
2. A Meta entrega o evento ao webhook do Flask.
3. O backend verifica autenticidade e permissões do remetente, registra o identificador do evento e encaminha o processamento.
4. O serviço responsável obtém o áudio autorizado e envia ao serviço de transcrição.
5. A IA interpreta o texto e propõe intenção + campos estruturados (por exemplo, cliente, serviço, horário, valor e tipo de operação).
6. O Flask valida os campos, identifica ambiguidades, consulta dados oficiais e aplica regras de negócio.
7. Se houver campos ausentes ou mais de uma pessoa/serviço possível, o bot faz uma pergunta objetiva; não inventa o dado.
8. O bot apresenta um resumo da operação proposta e solicita confirmação.
9. Após confirmação válida, o Flask revalida identidade, autorização, estado, conflitos, limites e idempotência e só então executa a operação.
10. O PostgreSQL registra a alteração e a auditoria; o bot informa o resultado, sem afirmar sucesso antes da gravação.
10.3 Escopo dos comandos
O canal por áudio deverá cobrir os módulos administrativos previstos: agenda, solicitações, clientes, serviços, finanças, relatórios e configurações operacionais.

Exceção de segurança: alterar senha, vínculo Google, credenciais, segredos ou executar exclusões irreversíveis não será feito exclusivamente por comando de voz; poderá iniciar solicitação de ação que exija autenticação forte no painel.
10.4 Medidas de proteção
- Permitir apenas um conjunto explícito de intenções e ações suportadas.
- Validar respostas estruturadas da IA por esquema antes de transformá-las em operações.
- Não permitir SQL livre, chamada arbitrária de endpoints ou execução de código gerada pelo modelo.
- Tratar transcrições, áudios e texto interpretado como dados não confiáveis; prevenir instruções maliciosas (prompt injection).
- Exigir confirmação explícita para ações de escrita; utilizar verificações adicionais para operações sensíveis.
- Para consultas administrativas, minimizar dados retornados e evitar listar informações pessoais excessivas pelo WhatsApp.
- Proteger áudios e transcrições, restringir retenção e não registrar mídia integral em logs operacionais.
- Estabelecer limites de tamanho/duração, requisições e consumo de IA quando o provedor for selecionado.
- Caso a interpretação falhe, informar Vilma e oferecer uso normal do painel, sem executar ações parcialmente.
11. Processamento de tarefas e notificações
Algumas operações não podem depender do navegador aberto, nem devem bloquear requisições HTTP:
- Envio de lembretes no horário correto.
- Processamento de webhooks e áudios.
- Retentativa controlada de mensagens que falharam.
- Conclusão automática de atendimentos após o término previsto, mantendo a possibilidade de correção para falta.
- Registro de falhas e eventos para auditoria.
11.1 Abordagem inicial
Recomenda-se um mecanismo de tarefas persistentes, com registros e estados no banco e execução por processo/serviço que permaneça disponível em produção.

Não instalar Redis ou Celery preventivamente. Avaliar mecanismos simples compatíveis com o ambiente e migrar apenas se as limitações técnicas justificarem.
11.2 Garantias exigidas
- Uma tarefa deve persistir além do reinício da aplicação.
- A execução deve validar o estado atual antes de enviar mensagem ou modificar registros.
- Tarefas devem tolerar reexecução sem efeitos duplicados.
- Registrar falhas, tentativas e resultado; prever recuperação de trabalhos pendentes.
- Lembretes não devem ser enviados para agendamentos cancelados, recusados, concluídos, faltantes ou que já passaram.
- O horário de operação do salão é America/Sao_Paulo; armazenar instantes de forma consistente, preferencialmente em UTC, convertendo para apresentação e interpretação.
- Um serviço web que adormece não é suficiente como executor único de tarefas com prazo. Em produção, deverá haver mecanismo ativo e confiável para dispará-las.
12. Hospedagem, ambientes e publicação
12.1 Estratégia aprovada e fornecedores de referência
A separação dos frontends e a necessidade de infraestrutura ativa/persistente estão aprovadas. Vercel permanece referência para os dois frontends; Render e Neon são candidatos. A hospedagem definitiva será escolhida depois: nenhum desses fornecedores é obrigatório para a arquitetura.
Camada	Ambiente inicial	Produção
Site público	Vercel	Vercel
Painel administrativo	Vercel, em projeto independente	Vercel
Flask	Provedor a definir; Render gratuita é opção de testes	Serviço sempre ativo, fornecedor a definir antes do uso real
PostgreSQL	Fornecedor a definir; Neon é candidato	PostgreSQL gerenciado com persistência, backups e restauração verificáveis
Processador de tarefas	Ambiente de testes controlado	Executor confiável e disponível, independente do navegador
IA	API do Google Gemini escolhida; testes e custos a definir	Modelo/plano conforme custo, qualidade e tratamento de dados
WhatsApp	Testar após núcleo do sistema	Meta Cloud API habilitada com número dedicado


Atenção: a modalidade gratuita da Render pode suspender o serviço sem tráfego. Portanto, não a utilizar como única base de lembretes e automação em produção.
12.2 Ambientes
Desenvolvimento
- Código e serviços de teste, sem dados reais sempre que possível.
- Segredos locais separados.
- Banco de testes próprio.
- Experimentos de API/IA sem afetar a agenda da Vilma.
Produção
- Credenciais e banco independentes do ambiente de desenvolvimento.
- HTTPS, restrição de acesso ao banco e autenticação das integrações.
- Rotinas de backup, restauração e monitoramento.
- Controle da versão publicada e migrações planejadas.
12.3 Política de deploy
1. Revisar o impacto da alteração.
2. Executar testes pertinentes.
3. Verificar backup antes de migrações relevantes.
4. Aplicar migrações compatíveis e acompanhadas.
5. Publicar a versão.
6. Verificar saúde da API e os fluxos principais.
7. Se houver erro, recuperar serviço com procedimento conhecido; não assumir que voltar o código sempre desfaz mudanças no esquema.
13. Backups, retenção e continuidade operacional
Decisão aprovada: backups automáticos diários do PostgreSQL.
13.1 Requisitos de backup
- Manter cópia periódica suficiente para recuperar o estado do banco.
- Preferir cópias fora do ambiente operacional principal e protegidas por acesso restrito.
- Proteger credenciais, criptografar transporte e armazenamento quando disponível.
- Definir e documentar retenção, destino, monitoramento e responsabilidade por falhas de backup antes da produção.
- Testar a restauração periodicamente em ambiente separado; backup não testado não é garantia de recuperação.
- Antes de migrações de alto risco, realizar backup extraordinário.
- Evitar armazenamento de backups somente no disco efêmero de um serviço web.
13.2 Pendência do Neon gratuito
A escolha de avaliar Neon primeiro não significa que o plano gratuito ofereça cópias diárias automáticas com retenção suficiente. Antes da produção, verificar as funcionalidades vigentes e definir uma rotina externa ou plano apropriado que cumpra o requisito de backup diário.
13.3 Falhas operacionais
- Se a API estiver indisponível: exibir erro claro no site/painel, sem confirmar operações não gravadas.
- Se o WhatsApp falhar: manter o sistema central acessível e identificar mensagens não enviadas.
- Se a IA falhar: não executar o comando, solicitar nova tentativa ou orientar a usar o painel.
- Se um backup falhar: registrar e sinalizar a ocorrência para manutenção.
- Se um worker reiniciar: retomar de maneira segura tarefas pendentes e evitar duplicidade.
14. Observabilidade, auditoria e privacidade
- Registrar erros de backend, ações administrativas relevantes, falhas de mensagens, processamento de tarefas e uso operacional da IA.
- Diferenciar origem das ações: painel web, cliente/link privado, tarefa automática, WhatsApp interativo ou WhatsApp por áudio.
- Não registrar senhas, tokens, transcrições integrais desnecessárias, áudios completos ou dados pessoais excessivos nos logs.
- Manter histórico de alterações para agendamentos, serviços, clientes, recebimentos, despesas e correções.
- Adotar controle de acesso aos registros e política de retenção compatível com as obrigações aplicáveis.
- O conteúdo de áudios poderá envolver nomes, telefones e pagamentos; avaliar condições de uso do provedor de IA e comunicar o tratamento de dados de forma adequada.
- Para operações financeiras, registrar quem autorizou, o que foi alterado e quando, sem confundir auditoria com exposição de dados no painel.
15. Testes arquiteturais e critérios de aceite
ID	Cenário	Resultado esperado
ARQ-001	Cliente envia solicitação no site público	API valida e grava pedido pendente; painel pode consultá-lo
ARQ-002	Painel e site estão em projetos Vercel distintos	Ambos acessam a API autorizada sem conexão direta entre frontends
ARQ-003	Visitante tenta executar operação administrativa	Flask nega acesso, mesmo que a interface seja contornada
ARQ-004	Sessão web chega ao prazo absoluto de duas horas	O backend rejeita a sessão expirada
ARQ-005	Vilma autentica em outro dispositivo	A sessão web anterior é invalidada
ARQ-006	Dois canais tentam confirmar intervalos sobrepostos	Apenas uma confirmação válida é persistida
ARQ-007	Duas requisições registram o mesmo recebimento	Somente uma entrada financeira é criada
ARQ-008	Botão é acionado repetidamente	Interface sinaliza processamento; backend impede duplicação
ARQ-009	Navegador perde conexão depois do envio	O estado é verificado antes de repetir operação sensível
ARQ-010	Nova versão do frontend é publicada	Dados do PostgreSQL permanecem preservados
ARQ-011	Backend sofre redeploy	Dados e tarefas persistentes não dependem do disco local efêmero
ARQ-012	Migração do banco é necessária	Processo versionado e validado, com backup adequado
ARQ-013	Rotina diária de backup é executada	Backup concluído, monitorado e restaurável em teste
ARQ-014	Solicitação chega com painel fechado	Pedido é persistido; a administradora visualiza ao acessar
ARQ-015	Lembrete vence com navegador fechado	Executor de produção processa a tarefa conforme regras
ARQ-016	Webhook Meta é repetido	Evento é deduplicado sem novo agendamento/mensagem indevida
ARQ-017	Áudio é enviado por número não autorizado	Nenhuma operação administrativa é iniciada
ARQ-018	Comando de áudio apresenta cliente ambígua	Sistema pede esclarecimento; não escolhe por suposição
ARQ-019	IA interpreta operação financeira	Flask valida dados e exige confirmação; não há escrita direta pela IA
ARQ-020	Áudio tenta alterar credencial administrativa	Bot não executa; encaminha a ação para autenticação apropriada no painel
ARQ-021	Falha na Meta ou no serviço de IA	Site, painel, agenda e financeiro continuam operacionais
ARQ-022	Domínios Vercel e API são diferentes	Estratégia escolhida de autenticação, cookies e CSRF funciona nos navegadores-alvo


16. Sequência de implementação e relação com o checklist
Numeração canônica 0–8, compartilhada com CHECKLIST.md e CLAUDE.md. Nesta etapa documental, v1 foi aprovada como base; v1.1 aguarda revisão final. Próximo: estudo individual de entidades, atributos, PKs/FKs e relacionamentos; depois API.md. Aprovação para implementar, desenvolvimento, testes e implantação são estados distintos; não concluir tarefas por diretórios vazios.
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


Não avançar automaticamente: cada etapa depende de autorização explícita do responsável pelo projeto e deve apresentar evidências dos testes realizados.
17. Decisões registradas e pendências
17.1 Definido
- Monólito modular Flask; frontends independentes.
- Site público e painel administrativo na Vercel.
- Hospedagem não definida; Render gratuita é candidata de testes, sem compromisso de produção. Produção exige infraestrutura adequada e sempre ativa.
- PostgreSQL independente do fornecedor; Neon é candidato de avaliação, não requisito de hospedagem.
- SQLAlchemy e Alembic para persistência e migrações.
- Backups automáticos diários.
- Painel online, com bloqueio de botão, feedback e retentativas seguras.
- Uma administradora, sessões web de duas horas e um dispositivo ativo.
- WhatsApp como última integração, com três números e permissões distintas.
- IA apenas para interpretar comandos, com confirmação humana e execução no Flask.
17.2 Ainda a especificar antes das respectivas implantações
1. Domínios e cookies: endereços definitivos e solução segura para autenticação entre painel Vercel e API externa, compatível com CSRF.
2. Hospedagem de produção: provedor, preço e capacidade de executar API e tarefas de forma confiável.
3. Neon e backups: plano escolhido, destino externo de cópias, retenção, agendamento, alertas e teste de restauração.
4. Executor de tarefas: processo/serviço de produção, regras de reexecução e monitoramento.
5. Banco: estudar individualmente as 26 entidades e validar os ajustes de BANCO_DE_DADOS.md v1.1; migrações e testes só após aprovação explícita. Modelo já elaborado não significa implementado.
6. API: endpoints, payloads, erros e autenticação de cada tipo de cliente/canal.
7. IA: modelo específico do Google Gemini já escolhido como provedor, custos, limites e retenção de mídia/transcrições.
8. Meta: terceiro número, configuração da conta, disponibilidade de botões, templates e custos reais.
Regra de gestão de pendências: não interpretar uma escolha “a avaliar” como decisão já homologada. O Claude deve sinalizar a decisão e não inventá-la.
18. Instruções finais de implementação
- Preservar a organização existente do repositório e não antecipar nomes de arquivos internos.
- Respeitar os documentos de requisitos, regras de negócio e segurança antes de implementar.
- Manter rotas HTTP simples e serviços de negócio reutilizáveis por painel e WhatsApp.
- Não colocar lógica financeira ou de concorrência apenas no React.
- Não permitir acesso direto da IA ou do navegador ao banco.
- Não adicionar microsserviços, Redis, Celery, WebSockets ou novas bibliotecas sem necessidade demonstrada.
- Priorizar alterações pequenas, legíveis, documentadas e testáveis.
- Evitar reescrever código funcional sem justificativa.
- Trabalhar em uma etapa autorizada por vez; apresentar resultado, testes e pendências antes de avançar.
- Se uma decisão arquitetural depender do orçamento, disponibilidade de serviços ou regras de plataforma, verificar informações atuais e obter validação antes de contratar/migrar.
- Não modificar outros documentos automaticamente quando este for adicionado.

Resultado esperado: uma plataforma cuja operação central permaneça confiável mesmo sem WhatsApp ou IA inicialmente, com canais de acesso independentes, dados persistentes, segurança centralizada no Flask e implantação viável para um projeto de baixo custo e manutenção individual.
