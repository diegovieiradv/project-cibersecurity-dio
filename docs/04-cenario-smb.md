# 04 — Cenário 3: SMB — Análise de Configuração e Logs

> **Aviso:** Execute testes apenas em ambiente isolado, próprio e autorizado. Não execute contra sistemas de terceiros. Configurações inseguras de SMB (como acesso guest e compartilhamentos permissivos) devem ser tratadas apenas em laboratório.

## Objetivo

Documentar a análise controlada do serviço SMB/Samba no laboratório, com foco em configuração, compartilhamentos, permissões e registros de log. Conceitos de enumeração e password spraying são registrados apenas como estudo teórico complementar.

## Contexto

- **Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Atacante (contexto do laboratório):** Kali Linux (`192.168.56.102`)
- **Serviço:** Samba 3.0.20-Debian — portas 139/tcp e 445/tcp
- **Ferramenta de referência (não executada):** Medusa 2.3 (módulo `smbnt`)

## Evidências reais

| Evidência | Arquivo | Resultado observado | Classificação |
|---|---|---|---|
| Configuração de compartilhamentos | ![Configuração de compartilhamentos SMB](../images/04-smb/smb-configuracao-compartilhamentos.png) | `testparm`/configuração analisada; compartilhamento `tmp` → `/tmp`, `guest ok = Yes`, `read only = No`. **Possível duplicidade visual** com a captura de permissões (ambas mantidas). | Comprovado por imagem |
| Arquivos de log do Samba | ![Arquivos de log do Samba](../images/04-smb/smb-arquivos-de-log.png) | Arquivos de log do Samba identificados no sistema alvo. | Comprovado por imagem |
| Análise do log.nmbd | ![Análise do log.nmbd](../images/04-smb/smb-analise-log-nmbd.png) | Samba **3.0.20-Debian** observado; WORKGROUP e servidor **METASPLOITABLE** identificados. | Comprovado por imagem |
| Análise do log.smbd | ![Análise do log.smbd](../images/04-smb/smb-analise-log-smbd.png) | Registros do `smbd` analisados no contexto do laboratório. | Comprovado por imagem |
| Permissões do diretório /tmp | ![Permissões do diretório tmp](../images/04-smb/smb-permissoes-diretorio-tmp.png) | Permissões `drwxrwxrwt` com **sticky bit** observadas. **Possível duplicidade visual** com a captura de configuração (ambas mantidas). | Comprovado por imagem |

## Resultado real do cenário

- **Comprovado por imagem:** Samba identificado no alvo; versão **Samba 3.0.20-Debian** observada no `log.nmbd`.
- **Relatado pelo autor (sem captura identificada):** porta 445 em estado LISTEN.
- **Comprovado por imagem:** `testparm` analisado.
- **Comprovado por imagem:** compartilhamento `tmp` mapeado para `/tmp`, com `guest ok = Yes` e `read only = No`.
- **Comprovado por imagem:** permissões `drwxrwxrwt` com sticky bit em diretório/compartilhamento analisado.
- **Comprovado por imagem:** `log.smbd` e `log.nmbd` analisados.
- **Comprovado por imagem:** WORKGROUP e servidor METASPLOITABLE identificados.

> **Limites explícitos:** não se afirma enumeração remota de usuários executada, password spraying executado, descoberta de credenciais ou acesso remoto bem-sucedido. Não há evidência de execução de scripts ou de uso das wordlists SMB (materiais de apoio mantidos apenas localmente pelo autor, não publicados neste repositório).

## Estudo teórico complementar (não executado neste laboratório)

Os itens abaixo são **conceitos** mantidos para fins didáticos e de defesa. Eles **não** foram executados neste laboratório e **não** devem ser lidos como procedimento realizado. As wordlists e scripts citados nos exemplos são materiais locais não publicados.

- **Enumeração de usuários SMB:** conceito usado para identificar contas expostas por serviços SMB mal configurados. Em termos defensivos, a mitigação envolve restringir enumeração anônima, endurecer configuração do Samba e monitorar consultas anômalas. Risco: exposição de superfície de autenticação e apoio a tentativas de password spraying.
- **Password spraying:** técnica conceitual que testa uma senha comum contra vários usuários para reduzir lockout por conta. Em defesa, exige correlação de falhas por origem/janela temporal, políticas de bloqueio inteligentes, MFA e alertas. Risco: comprometimento de contas com senhas fracas e baixo ruído por conta.
- **Validação de acesso com cliente SMB:** conceito de verificação pós-autenticação para confirmar permissões efetivas. Em defesa, serve para auditoria autorizada de exposição de compartilhamentos. Risco quando mal controlado: acesso indevido a dados e movimento lateral.

### Comandos de estudo conceitual — não executado neste laboratório

```bash
# ESTUDO CONCEITUAL — NÃO EXECUTADO NESTE LABORATÓRIO
nmap -Pn -p 139,445 --script smb-enum-users 192.168.56.101

# ESTUDO CONCEITUAL — NÃO EXECUTADO NESTE LABORATÓRIO
medusa -h 192.168.56.101 -U wordlists/usuarios_smb.txt -p msfadmin -M smbnt -m GROUP:LOCAL -L -t 5 -F

# ESTUDO CONCEITUAL — NÃO EXECUTADO NESTE LABORATÓRIO (variante de força bruta, não spraying)
medusa -h 192.168.56.101 -U wordlists/usuarios_smb.txt -P wordlists/senhas_smb.txt -M smbnt -m GROUP:LOCAL -t 5 -F

# ESTUDO CONCEITUAL — NÃO EXECUTADO NESTE LABORATÓRIO
smbclient -L //192.168.56.101 -U <USUARIO>
```

> **Compatibilidade (referência):** no Medusa 2.3 o módulo correto é `smbnt` (não `smb`). Verifique com `medusa -d`.

## Script de apoio e wordlists (mantidos localmente)

Um script de apoio didático para o cenário SMB (`scripts/ataque_smb_spray.sh`) e wordlists SMB didáticas foram mantidos apenas no ambiente local do autor e **não integram a versão pública** deste repositório. Não há evidência de execução desses materiais neste laboratório e **não devem ser tratados como evidência**; a documentação preserva apenas seu valor conceitual.

## Observações

- **Lockout:** políticas de bloqueio podem ser acionadas por tentativas repetidas; em ambientes reais isso exige coordenação e autorização formal.
- **SMBv1/serviços legados:** o Metasploitable 2 utiliza implementações antigas; não replique essa configuração fora do laboratório.
- O compartilhamento `tmp` com `guest ok = Yes` e `read only = No` representa risco de exposição indevida em ambientes reais.
- Consulte [`05-mitigacoes.md`](05-mitigacoes.md) para contramedidas.
