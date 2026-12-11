# 02 — Cenário 1: Autenticação FTP (análise controlada)

> **Aviso:** Execute testes apenas em ambiente isolado, próprio e autorizado. Não execute contra sistemas de terceiros.

## Objetivo

Documentar a análise controlada do serviço FTP (porta 21/tcp) no laboratório, incluindo evidências de autenticação manual, registros de falha em log e uso do Medusa como ferramenta de referência — sem afirmar descoberta de credenciais por força bruta.

## Contexto

- **Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Atacante:** Kali Linux (`192.168.56.102`)
- **Serviço:** FTP (vsftpd 2.3.4) — porta 21/tcp
- **Ferramenta de referência:** Medusa 2.3 (módulo `ftp`)
- **Credencial de laboratório (contexto didático):** `msfadmin` (credencial DEFAULT do Metasploitable 2)

## Evidências reais

| Evidência | Arquivo | Resultado observado | Classificação |
|---|---|---|---|
| Criação/exibição de wordlists | ![Criação de wordlists](../images/02-ftp/criacao-wordlists.png) | Wordlists preparadas no laboratório. **Divergência:** as wordlists exibidas na captura podem diferir das wordlists didáticas mantidas localmente pelo autor (não publicadas neste repositório). | Comprovado por imagem (preparação) / conteúdo divergente do material local |
| Identificação do serviço FTP | ![Identificação do serviço FTP](../images/02-ftp/identificacao-ftp.png) | Serviço FTP identificado no alvo (vsftpd). | Comprovado por imagem |
| Módulo FTP no Medusa | ![Módulo FTP no Medusa](../images/02-ftp/modulo-ftp-medusa.png) | Medusa 2.3 exibido no contexto do módulo FTP. | Comprovado por imagem (ferramenta) |
| Conexão/sessão FTP | ![Conexão FTP](../images/02-ftp/conexao-ftp.png) | Conexão ao serviço FTP realizada para validação manual (nome do arquivo preservado). | Comprovado por imagem |
| Autenticação válida (manual) | ![Autenticação FTP válida](../images/02-ftp/ftp-autenticacao-valida.png) | Login **manual** com credencial padrão de laboratório conhecida → `230 Login successful`. | Comprovado por imagem |
| Autenticação rejeitada | ![Autenticação FTP rejeitada](../images/02-ftp/ftp-autenticacao-rejeitada.png) | Tentativa rejeitada → `530 Login incorrect`. | Comprovado por imagem |
| Evidência em logs | ![Evidência de logs FTP](../images/02-ftp/evidencia-ftp-logs.png) | Falhas de autenticação registradas pelo vsftpd em `/var/log/auth.log`, com origem no Kali. | Comprovado por imagem |
| Logs de autenticação | ![Logs de autenticação FTP](../images/02-ftp/ftp-logs-autenticacao.png) | Registros de falhas de autenticação FTP (origem Kali). | Comprovado por imagem |

## Resultado real do cenário

- **Comprovado por imagem:** falhas de autenticação FTP registradas pelo vsftpd em `/var/log/auth.log`, com origem no Kali (`192.168.56.102`).
- **Comprovado por imagem:** login manual com credencial padrão de laboratório conhecida resultou em `230 Login successful`.
- **Comprovado por imagem:** tentativa com credencial incorreta resultou em `530 Login incorrect`.
- **Relatado pelo autor:** testes de autenticação com Medusa foram realizados no laboratório.
- **Não comprovado / não afirmado:** nenhuma credencial foi descoberta por força bruta; nenhum acesso foi obtido via Medusa. Não há evidência de que os scripts `ataque_*.sh` tenham sido executados.

> **Decisão de documentação:** o acesso FTP bem-sucedido registrado foi um **login manual com credencial conhecida** do laboratório (credencial padrão), não uma descoberta por força bruta.

## Comandos de estudo (não executados neste laboratório como automação comprovada)

Os comandos abaixo são mantidos como referência conceitual/didática. As wordlists e scripts citados foram mantidos apenas no ambiente local do autor e não integram a versão pública deste repositório. **Não** foram validados como executados com sucesso neste laboratório e **não** devem ser interpretados como evidência de descoberta de credencial.

```bash
# Referência conceitual (não executado/comprovado neste laboratório)
export ALVO=192.168.56.101
medusa -h "$ALVO" -u msfadmin -P wordlists/senhas_ftp.txt -M ftp -t 4 -F
```

Variante conceitual (múltiplos usuários × lista de senhas):

```bash
# Referência conceitual (não executado/comprovado neste laboratório)
medusa -h "$ALVO" -U wordlists/usuarios_ftp.txt -P wordlists/senhas_ftp.txt -M ftp -t 4 -F
```

Parâmetros relevantes (referência):

| Parâmetro | Função |
|---|---|
| `-h` | Host alvo |
| `-u` / `-U` | Usuário único / lista de usuários |
| `-P` | Wordlist de senhas |
| `-M ftp` | Módulo FTP |
| `-t 4` | 4 threads paralelas |
| `-F` | Interrompe ao encontrar a primeira credencial válida |

## Validação manual (comprovada)

A validação de acesso documentada foi manual, com credencial padrão de laboratório conhecida:

```bash
ftp 192.168.56.101
# usuário/senha: credencial padrão do laboratório (contexto didático)
# comandos de validação: pwd, ls, quit
```

## Script de apoio (mantido localmente)

Um script de apoio didático para o cenário FTP (`scripts/ataque_ftp.sh`) foi mantido apenas no ambiente local do autor e **não integra a versão pública** deste repositório. Ele **não foi executado** neste laboratório e **não deve ser tratado como evidência**; a descrição acima preserva apenas seu valor conceitual.

## Divergência registrada

- A captura `criacao-wordlists.png` mostra wordlists no ambiente do laboratório que podem ser diferentes das wordlists didáticas mantidas localmente pelo autor (não publicadas neste repositório). Essas wordlists permanecem como artefatos didáticos locais.

## Observações

- O usuário `msfadmin` é credencial **DEFAULT** do Metasploitable 2, usada aqui apenas como contexto de laboratório controlado.
- Em ambientes reais, serviços FTP sem criptografia expõem credenciais em trânsito; prefira SFTP/FTPS.
- Consulte [`05-mitigacoes.md`](05-mitigacoes.md) para contramedidas.
