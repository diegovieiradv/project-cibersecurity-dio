# 05 — Mitigações e Recomendações

> **Contexto:** Este documento consolida vulnerabilidades observadas no laboratório e riscos teóricos relacionados, com recomendações de mitigação. As medidas devem ser avaliadas conforme o ambiente, política de segurança e requisitos de negócio.

## Legenda

- **Observado (comprovado):** evidenciado por captura/imagem do laboratório.
- **Risco teórico:** cenário plausível no contexto do serviço/configuração, sem execução ou comprovação de exploração neste laboratório.

## Resumo — vulnerabilidade/risco × mitigação

| Item | Tipo | Evidência / base | Mitigação principal |
|---|---|---|---|
| Autenticação FTP com credenciais fracas/padrão e serviço sem criptografia | Observado + teórico | [FTP login válido manual](../images/02-ftp/ftp-autenticacao-valida.png), [FTP rejeitado](../images/02-ftp/ftp-autenticacao-rejeitada.png), [logs FTP](../images/02-ftp/evidencia-ftp-logs.png) | Substituir FTP por SFTP/FTPS; senhas fortes; MFA; rate limit/lockout |
| Falhas de autenticação registradas em log | Observado | [evidencia-ftp-logs.png](../images/02-ftp/evidencia-ftp-logs.png), [ftp-logs-autenticacao.png](../images/02-ftp/ftp-logs-autenticacao.png) | Centralizar logs, alertar padrões de falha, correlacionar origem/tempo |
| DVWA aceita autenticação em mecanismo fraco (MD5) e expõe atraso por `sleep(3)` | Observado | [DVWA código-fonte](../images/03-dvwa/dvwa-high-codigo-fonte.png) | Migrar para Argon2/bcrypt/scrypt; proteção anti-automação; MFA |
| PHPIDS detectou simulação nativa de atividade suspeita | Observado | [PHPIDS detecção](../images/03-dvwa/dvwa-phpids-deteccao.png), [PHPIDS log](../images/03-dvwa/dvwa-phpids-log-confirmado.png) | WAF/IDS ajustado, monitoramento contínuo, resposta a incidentes |
| Compartilhamento SMB com `guest ok = Yes` e `read only = No` | Observado | [configuração SMB](../images/04-smb/smb-configuracao-compartilhamentos.png) | Restringir compartilhamentos, desabilitar guest/anônimo, menor privilégio |
| Serviço Samba legado (3.0.20-Debian) | Observado | [log.nmbd](../images/04-smb/smb-analise-log-nmbd.png) | Atualizar/patch, desabilitar SMBv1, hardening |
| Permissões amplas com sticky bit em diretório compartilhado | Observado | [permissões /tmp](../images/04-smb/smb-permissoes-diretorio-tmp.png) | Revisar permissões, segregar dados, princípio do menor privilégio |
| Enumeração/password spraying SMB | Risco teórico (não executado) | Base conceitual (sem evidência de execução) | Bloqueio inteligente, MFA, auditoria, restrição de enumeração |
| Exposição de ambientes vulneráveis fora do laboratório | Risco teórico | Boa prática obrigatória | Isolamento de rede, uso exclusivo para treinamento autorizado |

## 1) Senhas fortes e exclusivas

- **Risco observado:** o laboratório utiliza credenciais padrão conhecidas (ex.: contexto `msfadmin`/DVWA) para fins didáticos; isso evidencia o impacto de senhas previsíveis.
- **Mitigação:** exigir senhas longas, únicas por serviço/conta, com política de rotação quando aplicável e bloqueio de credenciais padrão.
- **Aplicação:** FTP, DVWA, SMB e contas administrativas.

## 2) MFA (autenticação multifator) quando suportada

- **Risco teórico/geral:** senha única é fator frágil diante de vazamentos e tentativas automatizadas.
- **Mitigação:** habilitar MFA para acessos administrativos, VPN, painéis web e serviços que suportem segundo fator.
- **Observação:** em serviços legados sem MFA nativa, compensar com controles de rede, jump host e hardening.

## 3) Limitação de tentativas (rate limit / lockout / backoff)

- **Base observada:** falhas de autenticação FTP registradas em log ([evidência](../images/02-ftp/evidencia-ftp-logs.png)).
- **Mitigação:** aplicar `fail2ban`/`pam_faillock`, rate limit em formulários web, CAPTCHA adaptativo e bloqueio progressivo por conta/origem.
- **Cuidado:** calibrar para evitar DoS por lockout (especialmente em cenários de spraying, tratado aqui como risco teórico).

## 4) Monitoramento de eventos e registros

- **Observado:** logs de autenticação FTP ([auth/logs](../images/02-ftp/ftp-logs-autenticacao.png)) e logs Samba (`log.smbd`/`log.nmbd`) analisados ([nmbd](../images/04-smb/smb-analise-log-nmbd.png), [smbd](../images/04-smb/smb-analise-log-smbd.png)); PHPIDS registrou evento de simulação ([log](../images/03-dvwa/dvwa-phpids-log-confirmado.png)).
- **Mitigação:** centralizar logs (SIEM), criar alertas para falhas repetidas, acessos anômalos e eventos IDS/WAF; preservar trilha de auditoria.

## 5) Substituição de FTP por alternativas seguras

- **Base observada:** autenticação FTP em texto claro no protocolo legado (validação manual observada; [login válido](../images/02-ftp/ftp-autenticacao-valida.png)).
- **Mitigação:** migrar para **SFTP** (SSH) ou **FTPS** (TLS), desabilitar FTP simples e acesso anônimo.

## 6) Armazenamento moderno de senhas (Argon2/bcrypt) vs. MD5 observado

- **Observado:** o código-fonte do DVWA (High) evidenciou uso de `md5()` para senha ([View Source](../images/03-dvwa/dvwa-high-codigo-fonte.png)).
- **Risco:** MD5 é rápido e inadequado para armazenamento seguro de senhas (facilita ataques offline quando há vazamento de hashes).
- **Mitigação:** usar Argon2id (preferencial), bcrypt ou scrypt com salt único e parâmetros fortes; políticas de rehash.

## 7) Atualização de serviços (Samba 3.0.20 legado)

- **Observado:** Samba 3.0.20-Debian identificado no `log.nmbd` ([evidência](../images/04-smb/smb-analise-log-nmbd.png)).
- **Mitigação:** atualizar para versões suportadas, aplicar patches, desabilitar SMBv1, exigir signing quando aplicável e remover configurações padrão inseguras.

## 8) Restrição de compartilhamentos SMB

- **Observado:** compartilhamento `tmp` exposto com `guest ok = Yes` e `read only = No` ([configuração](../images/04-smb/smb-configuracao-compartilhamentos.png)).
- **Mitigação:** expor apenas compartilhamentos necessários, restringir por usuário/grupo, remover escrita anônima e revisar caminhos sensíveis.

## 9) Desativação de acesso anônimo/guest desnecessário

- **Observado:** `guest ok = Yes` no compartilhamento analisado ([configuração](../images/04-smb/smb-configuracao-compartilhamentos.png)).
- **Mitigação:** desabilitar guest/anonymous em SMB e FTP; exigir autenticação nominativa e auditoria.

## 10) Menor privilégio

- **Base observada:** permissões amplas `drwxrwxrwt` e compartilhamento gravável ([permissões](../images/04-smb/smb-permissoes-diretorio-tmp.png), [configuração](../images/04-smb/smb-configuracao-compartilhamentos.png)).
- **Mitigação:** conceder apenas permissões mínimas necessárias, separar contas de serviço, restringir grupos administrativos e revisar ACLs periodicamente.

## 11) Segmentação de rede

- **Base do laboratório:** rede host-only `vboxnet0` (192.168.56.0/24) usada para isolamento ([ambiente](../images/01-ambiente/rede-kali.png), [conectividade](../images/01-ambiente/conectividade.png)).
- **Mitigação:** segmentar redes de usuários/servidores/laboratório, restringir portas (21/80/139/445) por firewall e evitar exposição direta de serviços legados.

## 12) Uso exclusivo de ambientes vulneráveis para treinamento autorizado

- **Risco teórico/legal:** execução de técnicas contra terceiros sem autorização pode ser ilícita e causar danos.
- **Mitigação:** usar apenas laboratórios próprios/autorizados, com escopo definido, snapshots e registro de evidências; nunca expor DVWA/Metasploitable 2 à internet ou redes não controladas.

## Observações finais

- Este laboratório documenta evidências pontuais (FTP, DVWA, SMB) e não deve ser usado como base para afirmar exploração não comprovada.
- A defesa eficaz combina hardening, identidade (MFA/senhas), monitoramento, atualização de serviços e isolamento de rede.
