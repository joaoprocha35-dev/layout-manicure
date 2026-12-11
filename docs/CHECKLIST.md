# Checklist — Sistema Manicure Vilma

Atualização: 11/12/2026. Numeração canônica 0–8 compartilhada com ARQUITETURA.md e CLAUDE.md. Marcas documentais não representam desenvolvimento, testes ou publicação.

## 0 — Documentação

- [x] Elaborar requisitos, regras de negócio, segurança e arquitetura.
- [x] Elaborar BANCO_DE_DADOS.md v1 com 26 entidades: 20 do núcleo e 6 futuras.
- [x] Registrar aprovação da v1 como base e de D01–D10 nos limites autorizados.
- [x] Consolidar os sete documentos autorizados, incluindo XSS e exceções ainda abertas.
- [x] Revisar textualmente dicionário, FKs, relacionamentos e diagramas da v1.1.
- [ ] Revisão final da consolidação v1.1 pelo responsável.
- [ ] **Próxima atividade:** estudar e validar individualmente entidades, atributos, PKs, FKs, cardinalidades e relacionamentos.
- [ ] Posteriormente elaborar API.md: contratos, CSRF, idempotência, erros e canais.
- [ ] Aprovar arquitetura e contratos para implementação, resolvendo exceções antes do módulo correspondente.

## 1 — Banco e infraestrutura local

- [ ] Configurar PostgreSQL, SQLAlchemy e migrações Alembic somente após autorização.
- [ ] Implementar e testar FKs, CHECKs, índices, exclusão temporal e integridade em ambiente separado.

## 2 — Autenticação

- [ ] Implementar login por e-mail/senha e Google para a mesma identidade.
- [ ] Implementar redefinição por e-mail de 15 minutos/uso único.
- [ ] Implementar sessões de 2h, cookies seguros, CSRF e autorização.
- [ ] Testar sessão única e concorrência entre operação crítica, login e revogação.

## 3 — Serviços e clientes

- [ ] Cadastrar serviços, preços, duração real, combinados e desativação.
- [ ] Implementar clientes, principal vigente e vínculos telefônicos históricos.
- [ ] Validar administrativamente titularidade/reativação sem liberar bloqueios automaticamente.
- [ ] Preservar snapshots/histórico e aplicar proteção XSS.

## 4 — Solicitações e agenda

- [ ] Configurar jornada, pausas, bloqueios e grade de 15 minutos.
- [ ] Implementar solicitações, links privados e recuperação segura de resposta pública.
- [ ] Impedir duplicatas ativas e sobreposição de confirmados.
- [ ] Aplicar recusas automáticas, inclusive cadastro direto, de forma transacional e auditável.
- [ ] Criar agenda, cadastros e histórico.
- [ ] Implementar cancelamentos por estado, conclusão automática, faltas e correção autorizada.
- [ ] Implementar reagendamento atômico; testar rollback preservando original e financeiro.

## 5 — Financeiro e relatórios

- [ ] Detalhar exceções D03/D05 antes de implementá-las.
- [ ] Registrar recebimentos integrais e despesas com categorias personalizáveis.
- [ ] Implementar descontos/acréscimos justificados, separando original, ajustado e recebido.
- [ ] Implementar reembolsos totais/parciais, teto e histórico de correções.
- [ ] Implementar crédito realocado explicitamente, sem duplicar receita.
- [ ] Criar dashboard e relatórios mensais.
- [ ] Testar cálculos, integridade, idempotência e ausência de dívida automática após devolução.

## 6 — Testes e deploy principal

- [ ] Testar permissões, concorrência, privacidade e regras de negócio.
- [ ] Executar checklist XSS de SEGURANCA.md: Stored, Reflected, DOM, CSP, cabeçalhos, cookies, PostgreSQL, URLs e conteúdo externo.
- [ ] Configurar hospedagem, executor ativo, HTTPS, domínios/cookies/CORS e monitoramento; fornecedores não são obrigatórios.
- [ ] Configurar backups diários, retenção e teste de restauração.
- [ ] Publicar site, painel, API e banco somente após autorização.
- [ ] Testar celular/computador e operação do núcleo sem WhatsApp/IA.

## 7 — WhatsApp operacional

- [ ] Providenciar e habilitar número dedicado e papéis dos três números.
- [ ] Configurar webhooks, consentimento e templates.
- [ ] Notificar Vilma com decisões em duas etapas; contato só para confirmar.
- [ ] Enviar confirmações, recusas, cancelamentos e lembretes de 24h.
- [ ] Implementar propostas interativas de 5min e invalidação por mudança de parâmetros.
- [ ] Definir botões iniciais, tarefas, retentativas/backoff e reconciliação.
- [ ] Testar falhas, duplicidades, atrasos, custos e resultados externos desconhecidos.

## 8 — IA por áudio

- [ ] Definir modelo Gemini, limites/custos de mídia e tratamento de dados.
- [ ] Implementar transcrição/interpretação pelo Google Gemini, sem acesso ao banco.
- [ ] Criar comandos dos módulos administrativos existentes, com validação Flask.
- [ ] Exigir resumo e autorização em 5min, invalidando confirmações anteriores se mudar parâmetros.
- [ ] Aplicar autorização por canal, deduplicação, auditoria e descarte de áudio.
- [ ] Testar ambiguidades, prompt injection, XSS nas exibições, falhas e limites.

Nada neste checklist autoriza iniciar automaticamente a próxima etapa. Desenvolvimento, testes e implantação continuam abertos; API.md será tratado após o estudo das entidades.
