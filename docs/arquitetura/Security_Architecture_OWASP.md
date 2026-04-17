# Segurança do ERP: Arquitetura, Threat Modeling e OWASP Top 10

Este documento define a estratégia de segurança do ERP desde o design até a operação. A proposta é tratar segurança como parte estrutural do sistema, não como correção tardia.

## 1. Objetivos de Segurança

- Proteger dados financeiros, pessoais, fiscais, trabalhistas e estratégicos.
- Reduzir risco de acesso indevido entre empresas do grupo.
- Garantir rastreabilidade de ações críticas.
- Preservar disponibilidade operacional do ERP.
- Atender princípios de privacidade e conformidade, incluindo LGPD.

## 2. Threat Modeling: pensar como atacante

## 2.1 Ativos mais sensíveis

- Dados financeiros: contas a pagar/receber, saldos, fluxo de caixa, aprovação de pagamentos.
- Dados pessoais: colaboradores, salários, documentos, endereços, contatos, dependentes.
- Dados fiscais: XML, certificados, impostos, SPED, parâmetros tributários.
- Dados estratégicos: margens, carteira de clientes, fornecedores, custos industriais, relatórios consolidados.
- Credenciais e segredos: senhas, tokens, chaves de API, certificados digitais.

## 2.2 Perfis de ataque mais prováveis

- Usuário interno abusando do próprio acesso.
- Funcionário desligado com sessão ainda válida.
- Terceiro explorando falha em autenticação, autorização ou API.
- Malware/ransomware afetando estação ou servidor.
- Fornecedor externo comprometendo integrações.
- Atacante explorando bibliotecas vulneráveis ou má configuração do ambiente.

## 2.3 Superfícies de ataque

- Frontend web e APIs REST.
- Autenticação, sessão, recuperação de senha e MFA.
- Integrações com bancos, SEFAZ, prefeitura, e-mail, WhatsApp e storage.
- Upload e processamento de XML, planilhas, PDFs e anexos.
- Painel administrativo e rotinas de suporte.
- Jobs assíncronos, filas, webhooks e importações.

## 2.4 Principais cenários de risco

| Risco | Exemplo no ERP | Impacto |
|:---|:---|:---|
| Vazamento lateral entre empresas | Usuário da filial A acessa dados da filial B por falha de filtro server-side | Quebra de sigilo e incidente grave |
| Elevação de privilégio | Usuário comum altera papel ou chama endpoint administrativo | Fraude e sabotagem |
| Fraude financeira | Mesmo usuário solicita, aprova e paga um título | Perda financeira direta |
| Exposição de dados sensíveis | Logs contendo CPF, salário, token ou XML completo | Incidente LGPD |
| Indisponibilidade | Ransomware, DDoS, falha em banco, fila travada | Parada operacional |
| Comprometimento de integrações | SSRF, webhook falso, API key vazada | Movimento indevido ou exfiltração |

## 2.5 Ambientes

### Cloud
- Exige hardening de IAM, storage, VPC, secrets manager, WAF e observabilidade.

### On-premise
- Exige atenção extra a patching, backup offline, segmentação de rede, VPN e acesso remoto.

### Híbrido
- Soma os riscos dos dois modelos e precisa de controle claro de fronteiras, segredos e rotas de integração.

## 3. Autenticação e Autorização

## 3.1 Autenticação

- MFA obrigatório para administradores, financeiro, fiscal, RH e perfis globais.
- Política forte de senha com bloqueio de senhas fracas e comprometidas.
- Proibir senhas hardcoded, credenciais padrão e compartilhamento de contas.
- Sessões com expiração, revogação, rotação de token e invalidação em logout e desligamento.
- Recuperação de senha com token curto, uso único e antifraude.
- Suporte futuro a SSO/SAML/OIDC para grupos empresariais maiores.

## 3.2 Autorização

- RBAC com escopo por empresa, módulo, ação e contexto.
- Validação sempre no servidor; nunca confiar apenas na UI.
- Menor privilégio por padrão.
- Separação entre acesso global de leitura e acesso global de escrita.
- Segregação de funções para compras, financeiro, RH, fiscal e administração.
- Controles adicionais para ações críticas: step-up auth, MFA transacional ou aprovação em dupla.

## 4. Proteção de Dados

## 4.1 Criptografia

- TLS 1.2+ em trânsito, preferencialmente TLS 1.3.
- Banco, backups e storage criptografados em repouso.
- Senhas com `argon2id` ou `bcrypt` com parâmetros modernos.
- Chaves e segredos em cofre seguro, nunca em repositório ou `.env` exposto.
- Certificados digitais fiscais armazenados com proteção forte e acesso minimizado.

## 4.2 Privacidade e LGPD

- Minimização de dados: coletar só o necessário.
- Classificação de dados por criticidade.
- Controle de retenção, descarte e anonimização quando aplicável.
- Base legal, finalidade, consentimento quando necessário e trilha de atendimento a titulares.
- Proteção especial para dados de RH e documentos pessoais.

## 4.3 Logs e exposição indevida

- Não logar senha, token, segredo, sessão, salário, CPF completo, XML completo ou dados bancários completos.
- Aplicar mascaramento e redaction.
- Separar logs técnicos, logs funcionais e trilha de auditoria.

## 5. DevSecOps e Desenvolvimento Seguro

## 5.1 Práticas obrigatórias

- Validação de entrada em todas as fronteiras: API, importação, webhook, upload e integrações.
- Queries parametrizadas e ORM para evitar injeção.
- Escapar saída e tratar conteúdo rico para reduzir XSS.
- Revisão de código com foco em segurança para módulos críticos.
- Ameaças e requisitos de segurança definidos antes da implementação.

## 5.2 Pipeline recomendado

- SAST no CI para detectar padrões inseguros.
- SCA para dependências vulneráveis.
- Secret scanning para impedir vazamento de chaves.
- Container/image scanning se houver Docker.
- IaC scanning se houver infraestrutura como código.
- Assinatura e controle de integridade de artefatos.

## 5.3 Ferramentas sugeridas

| Categoria | Sugestões |
|:---|:---|
| SAST | SonarQube, Semgrep, CodeQL |
| SCA | Snyk, Dependabot, Renovate |
| Secret Scanning | Gitleaks, TruffleHog |
| DAST | OWASP ZAP |
| Container Security | Trivy, Grype |
| SIEM/Logs | ELK, Grafana Loki, Wazuh, Splunk |
| Secrets | Vault, AWS Secrets Manager, Doppler |

## 6. Logs, Auditoria e Monitoramento

## 6.1 Eventos mínimos obrigatórios

- Login, logout, falha de login, reset de senha e alteração de MFA.
- Troca de empresa ativa.
- Criação, alteração, exclusão e aprovação de registros críticos.
- Mudanças de papel, permissão e configuração global.
- Exportação de relatórios sensíveis.
- Ações fiscais, financeiras e de RH com alto impacto.

## 6.2 Integridade e rastreabilidade

- Logs append-only ou protegidos contra alteração.
- Envio centralizado para storage imutável quando possível.
- Correlação por `request_id`, `user_id`, `company_id`, IP, device e timestamp.
- Alertas para comportamento anômalo, falhas repetidas e ações fora do padrão.

## 7. Backup, Continuidade e Recuperação

- Backups automáticos com criptografia.
- Cópia offline/imutável contra ransomware.
- Teste regular de restauração, não apenas geração de backup.
- Definição de RTO e RPO por módulo crítico.
- Plano de desastre com papéis, responsáveis e ordem de recuperação.

## 8. OWASP Top 10 aplicado ao ERP

## 8.1 Broken Access Control
- Risco: acesso entre filiais, bypass de `company_id`, alteração indevida de permissões.
- Mitigação: RBAC server-side, filtros obrigatórios, testes de isolamento, revisão de endpoints administrativos.

## 8.2 Cryptographic Failures
- Risco: senha fraca, segredo exposto, storage sem criptografia.
- Mitigação: `argon2id`/`bcrypt`, TLS, KMS/Secrets Manager, política de chaves e redaction de logs.

## 8.3 Injection
- Risco: SQL/NoSQL injection em filtros, relatórios, importações e buscas.
- Mitigação: ORM, queries parametrizadas, allowlist para ordenação/campos dinâmicos, validação forte de entrada.

## 8.4 Insecure Design
- Risco: fluxo sem segregação de função, sem trilha de auditoria, sem fechamentos.
- Mitigação: threat modeling, aprovação por alçada, fechamentos por competência, abuso cases desde o design.

## 8.5 Security Misconfiguration
- Risco: debug aberto, CORS frouxo, bucket público, senha padrão, banco exposto.
- Mitigação: hardening por ambiente, baseline de configuração, revisão automatizada e checklist de deploy.

## 8.6 Vulnerable and Outdated Components
- Risco: bibliotecas do backend/frontend ou imagens com CVEs conhecidas.
- Mitigação: SCA contínuo, política de atualização, SBOM, janela de patching definida.

## 8.7 Identification and Authentication Failures
- Risco: sessão longa demais, MFA ausente, reset fraco, brute force.
- Mitigação: MFA, rate limiting, lockout inteligente, expiração e revogação de sessão.

## 8.8 Software and Data Integrity Failures
- Risco: pipeline comprometido, pacote malicioso, webhook falso, update sem validação.
- Mitigação: CI assinado, proteção de branch, validação de assinatura, pinning/review de dependências e verificação de webhook.

## 8.9 Security Logging and Monitoring Failures
- Risco: fraude sem detecção, ausência de evidência forense, alerta tardio.
- Mitigação: logs estruturados, SIEM, alertas, retenção definida, playbooks de incidente.

## 8.10 Server-Side Request Forgery (SSRF)
- Risco: integração permitindo acesso a endpoints internos via URL controlada pelo usuário.
- Mitigação: allowlist de destinos, bloqueio de IPs internos, proxy controlado, timeout, validação de DNS/IP.

## 9. Melhorias recomendadas na arquitetura

1. Criar um `Security Core` no backend com autenticação, autorização, rate limiting, auditoria, gerenciamento de segredos e políticas de sessão.
2. Usar middleware de tenant + enforcement de escopo no service layer e não apenas nos endpoints.
3. Centralizar logs e auditoria no Admin Central com alertas de risco e trilha por empresa.
4. Classificar dados por sensibilidade para aplicar masking, retenção e políticas diferentes.
5. Separar storage de anexos e XML com antivírus, validação de tipo e controle de acesso assinado.
6. Adotar fila assíncrona segura para integrações externas, com retry, assinatura e idempotência.
7. Incluir testes automatizados de autorização, isolamento entre empresas e abuso de fluxo.

## 10. Checklist final de segurança

- [ ] MFA habilitado para perfis críticos.
- [ ] RBAC server-side com escopo por empresa, módulo e ação.
- [ ] Menor privilégio aplicado por padrão.
- [ ] Senhas com `argon2id` ou `bcrypt`.
- [ ] TLS e criptografia em repouso ativos.
- [ ] Segredos fora do código e do repositório.
- [ ] Logs com mascaramento de dados sensíveis.
- [ ] Auditoria para login, permissões e operações críticas.
- [ ] Backups automáticos, criptografados e testados.
- [ ] RTO/RPO definidos e documentados.
- [ ] SAST, SCA e secret scanning no CI/CD.
- [ ] Dependências monitoradas e atualizadas.
- [ ] Hardening por ambiente e revisão de configuração.
- [ ] Proteção contra injeção, SSRF, brute force e abuso de sessão.
- [ ] Testes de isolamento entre matriz e filiais.
- [ ] Plano de resposta a incidente e playbooks operacionais.

---
*Se segurança não entra no design, ela vira incidente em produção.*
