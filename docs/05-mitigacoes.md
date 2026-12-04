# 05 — Mitigações e Recomendações

> **Contexto:** Este documento consolida vulnerabilidades demonstradas nos cenários do laboratório e recomendações de mitigação. As medidas devem ser avaliadas conforme o ambiente, política de segurança e requisitos de negócio.

## Tabela resumo — Vulnerabilidade × Mitigação

| Vulnerabilidade demonstrada | Serviço | Mitigação recomendada |
|---|---|---|
| Autenticação por senha fraca/passível de brute force | FTP (21/tcp) | SFTP/FTPS, senhas fortes, `fail2ban`/`pam_faillock`, MFA |
| Ausência de rate limiting e bloqueio progressivo em formulário | Web/DVWA (80/tcp) | Rate limit/WAF, CAPTCHA, lockout progressivo, MFA, hashes fortes |
| Enumeração de usuários e spraying em SMB | SMB (139/445/tcp) | Desabilitar SMBv1, signing, lockout, LAPS, restringir enumeração |
| Credenciais padrão em serviços expostos | Todos | Inventário de contas, troca de credenciais padrão, menor privilégio |
| Ausência de monitoramento e alerta | Todos | Logs centralizados, alertas para falhas de autenticação, SIEM |

## 1. FTP (21/tcp)

| Risco | Mitigação | Observação |
|---|---|---|
| Credenciais em texto claro | Migrar para **SFTP** (SSH) ou **FTPS** (TLS) | Desabilitar FTP simples quando possível. |
| Acesso anônimo | Desabilitar `anonymous` | Revisar configuração do `vsftpd`/serviço FTP. |
| Senhas fracas | Política de senhas fortes e rotação | Exigir comprimento, complexidade e expiração conforme política. |
| Brute force automatizado | `fail2ban` / `pam_faillock` com backoff | Bloquear IP ou conta após N tentativas; aplicar atraso progressivo. |
| Exposição desnecessária | Firewall por origem (allowlist) | Restringir porta 21 a IPs/redes autorizados. |
| Falta de visibilidade | Monitorar `/var/log/vsftpd.log` e alertar | Integrar com SIEM; alertar picos de falhas de login. |
| Fator único | MFA onde aplicável | Especialmente para contas privilegiadas e acessos administrativos. |

## 2. Web/DVWA (80/tcp)

| Risco | Mitigação | Observação |
|---|---|---|
| Automação de tentativas de login | Rate limit no proxy/WAF | Limitar requisições por IP, sessão e endpoint. |
| Ataques automatizados | CAPTCHA adaptativo | Acionar após falhas consecutivas ou comportamento suspeito. |
| Força bruta distribuída | Bloqueio progressivo por IP + conta | Combinar estratégia por origem e por identidade. |
| Enumeração por mensagens | Mensagens de erro genéricas | Evitar diferenciar "usuário inexistente" de "senha incorreta". |
| Ausência de proteção de formulário | Token anti-CSRF | Validar token por sessão/requisição. |
| Armazenamento inseguro de senhas | Hash com Argon2/bcrypt (com salt) | Nunca armazenar senhas em texto claro ou hash fraco. |
| Comprometimento de conta | MFA | Adicionar segundo fator para contas sensíveis. |
| Falta de detecção | Logs e alertas de autenticação | Registrar tentativas, origem, timestamp e resultado. |
| Exposição de app vulnerável | **Nunca expor DVWA fora do lab** | DVWA é propositalmente vulnerável; uso exclusivo em ambiente isolado. |

## 3. SMB (139/445/tcp)

| Risco | Mitigação | Observação |
|---|---|---|
| Protocolos legados | Desabilitar SMBv1 | Usar SMBv2/SMBv3 com configurações seguras. |
| Relay/tampering | Exigir SMB signing | Reduz risco de ataques de relay e adulteração. |
| Password spraying | Política de lockout (ex.: 5 tentativas/15 min) | Ajustar conforme política para evitar DoS por lockout. |
| Contas padrão/previsíveis | Desabilitar/renomear contas padrão | Remover ou restringir contas não utilizadas. |
| Senhas locais frágeis | LAPS (Local Administrator Password Solution) | Gerenciar senhas locais com rotação automática. |
| Enumeração anônima | Restringir enumeração anônima | Configurar Samba/Windows para limitar informações sem autenticação. |
| Movimento lateral | Segmentar rede | Isolar servidores de arquivos e limitar acesso lateral. |
| Falta de auditoria | Monitorar eventos 4625/4740 (Windows) | 4625 = falha de logon; 4740 = conta bloqueada. Correlacionar no SIEM. |

## 4. Recomendações gerais

- **Menor privilégio:** conceder apenas as permissões necessárias para cada conta/serviço.
- **Inventário de contas:** manter cadastro atualizado de usuários, serviços e credenciais.
- **Testes autorizados:** realizar testes de segurança somente com autorização escrita, escopo definido e janela acordada.
- **Registro de escopo:** documentar datas, IPs, sistemas, responsáveis e limites do teste.
- **Gestão de vulnerabilidades:** corrigir serviços obsoletos, aplicar patches e revisar configurações.
- **Educação:** treinar equipes para reconhecer senhas fracas, phishing e más práticas operacionais.

## Observação final

As técnicas documentadas neste repositório têm finalidade educacional. A defesa efetiva combina controles técnicos, processos e monitoramento contínuo.
