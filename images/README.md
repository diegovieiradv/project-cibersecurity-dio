# Evidências (Imagens)

Este diretório armazena as capturas de tela reais adicionadas pelo autor após a execução do laboratório em ambiente isolado e autorizado (09 e 11/12/2026).

> **Aviso de proveniência:** as imagens são evidências visuais do laboratório do autor. A classificação abaixo foi organizada com base no mapeamento fornecido no planejamento e nos nomes descritivos dos arquivos; **a confirmação visual automatizada não foi possível nesta etapa** porque a ferramenta de leitura retornou que o modelo não suporta entrada de imagem. Quando uma imagem não puder ser interpretada pelo revisor, isso deve ser registrado — nenhuma conclusão foi inferida por suposição.

## Estrutura

```text
images/
├── 01-ambiente/   (5 imagens)
├── 02-ftp/        (8 imagens)
├── 03-dvwa/       (6 imagens)
├── 04-smb/        (5 imagens)
└── README.md
```

## Legenda de classificação

- **Comprovado por imagem**: fato observável/registrado na captura (conforme descrição e contexto fornecido pelo autor).
- **Relatado pelo autor**: fato declarado pelo autor, sem captura identificada como prova direta.
- **Estudo conceitual / não executado**: comando/procedimento mantido apenas como referência didática, sem evidência de execução neste laboratório.

## Catálogo de evidências

### 01 — Ambiente (`images/01-ambiente/`)

| Arquivo | Descrição visual (conforme nome/mapeamento) | Resultado relacionado | Classificação |
|---|---|---|---|
| [`virtual-box.png`](01-ambiente/virtual-box.png) | Tela do VirtualBox com as VMs do laboratório. | Ambiente de laboratório montado no VirtualBox (Kali + Metasploitable 2). | Relatado/comprovado por contexto do laboratório (confirmação visual automatizada indisponível) |
| [`rede-kali.png`](01-ambiente/rede-kali.png) | Configuração de rede da VM Kali no VirtualBox (host-only/vboxnet0). | Kali configurado em rede host-only (`vboxnet0`, 192.168.56.0/24). | Relatado/comprovado por contexto do laboratório (confirmação visual automatizada indisponível) |
| [`rede-mestasploitable.png`](01-ambiente/rede-mestasploitable.png) | Configuração de rede da VM Metasploitable 2 no VirtualBox (host-only/vboxnet0). | Metasploitable 2 configurado em rede host-only (`vboxnet0`, 192.168.56.0/24). | Relatado/comprovado por contexto do laboratório (confirmação visual automatizada indisponível) |
| [`conectividade.png`](01-ambiente/conectividade.png) | Teste de conectividade (ping) entre as VMs na rede host-only. | Ping validado: 4 pacotes enviados/recebidos, 0% de perda (relatado pelo autor; captura associada à validação). | Comprovado por imagem (validação de ping) / detalhes numéricos relatados pelo autor |
| [`ferramentas.png`](01-ambiente/ferramentas.png) | Verificação de ferramentas/versões no Kali (ex.: Medusa/Nmap). | Versões observadas no laboratório: Medusa 2.3, Nmap 7.99. | Comprovado por imagem (presença/versões exibidas) |

### 02 — FTP (`images/02-ftp/`)

| Arquivo | Descrição visual (conforme nome/mapeamento) | Resultado relacionado | Classificação |
|---|---|---|---|
| [`criacao-wordlists.png`](02-ftp/criacao-wordlists.png) | Criação/exibição de wordlists em terminal. | Wordlists preparadas para o cenário FTP. **Divergência registrada:** as wordlists exibidas na captura podem diferir das wordlists didáticas mantidas localmente pelo autor (não publicadas neste repositório). | Comprovado por imagem (existência de wordlists no laboratório) / conteúdo exato divergente do material local |
| [`identificacao-ftp.png`](02-ftp/identificacao-ftp.png) | Identificação do serviço FTP no alvo (ex.: varredura/enumeração de serviço). | Serviço FTP identificado no alvo (vsftpd). | Comprovado por imagem |
| [`modulo-ftp-medusa.png`](02-ftp/modulo-ftp-medusa.png) | Referência ao módulo FTP do Medusa / uso do Medusa no contexto FTP. | Medusa 2.3 utilizado como ferramenta de referência no cenário FTP (sem comprovação de descoberta de credencial). | Comprovado por imagem (contexto da ferramenta) / execução de ataque bem-sucedida NÃO comprovada |
| [`conexao-ftp.png`](02-ftp/conexao-ftp.png) | Tentativa/conexão FTP no terminal (nome do arquivo preservado como fornecido). | Conexão ao serviço FTP realizada para validação manual. | Comprovado por imagem |
| [`ftp-autenticacao-valida.png`](02-ftp/ftp-autenticacao-valida.png) | Login FTP manual com credencial conhecida resultando em sucesso. | Login manual com credencial padrão de laboratório conhecida → `230 Login successful`. | Comprovado por imagem |
| [`ftp-autenticacao-rejeitada.png`](02-ftp/ftp-autenticacao-rejeitada.png) | Tentativa de autenticação FTP rejeitada. | Tentativa rejeitada → `530 Login incorrect`. | Comprovado por imagem |
| [`evidencia-ftp-logs.png`](02-ftp/evidencia-ftp-logs.png) | Evidência de registros/logs do serviço FTP (vsftpd/auth). | Falhas de autenticação registradas pelo vsftpd em `/var/log/auth.log`, com origem no Kali. | Comprovado por imagem |
| [`ftp-logs-autenticacao.png`](02-ftp/ftp-logs-autenticacao.png) | Logs de autenticação FTP exibindo falhas/tentativas. | Falhas de autenticação FTP registradas (origem Kali) — reforço da evidência de log. | Comprovado por imagem |

### 03 — DVWA (`images/03-dvwa/`)

| Arquivo | Descrição visual (conforme nome/mapeamento) | Resultado relacionado | Classificação |
|---|---|---|---|
| [`dvwa.png`](03-dvwa/dvwa.png) | Tela do DVWA (painel/módulo) no navegador. | DVWA acessado no ambiente de laboratório (Metasploitable 2/DVWA 1.0.7). | Comprovado por imagem |
| [`dvwa-high-falha-autenticacao.png`](03-dvwa/dvwa-high-falha-autenticacao.png) | Tentativa de login manual no DVWA com senha incorreta (captura sem indicador visual explícito do nível). | Login manual com senha incorreta → rejeitado. O nível **High** não é visível diretamente nesta captura; foi confirmado por evidências complementares (View Source em `dvwa-high-codigo-fonte.png`, com `sleep(3)`/`md5`) e pelo relato do autor. | Comprovado por imagem (rejeição) / nível High confirmado por evidência complementar e relato |
| [`dvwa-high-autenticacao-sucesso.png`](03-dvwa/dvwa-high-autenticacao-sucesso.png) | Login manual no DVWA com credencial conhecida (captura sem indicador visual explícito do nível). | Login manual com credencial conhecida → autorizado. O nível **High** não é visível diretamente nesta captura; foi confirmado por evidências complementares (View Source em `dvwa-high-codigo-fonte.png`, com `sleep(3)`/`md5`) e pelo relato do autor. | Comprovado por imagem (autorização) / nível High confirmado por evidência complementar e relato |
| [`dvwa-high-codigo-fonte.png`](03-dvwa/dvwa-high-codigo-fonte.png) | Visualização do código-fonte (View Source) do DVWA no nível High. | Código-fonte analisado: uso de `md5()`, `sleep(3)` e `mysql_real_escape_string()` (comportamento observado/relatado). | Comprovado por imagem |
| [`dvwa-phpids-deteccao.png`](03-dvwa/dvwa-phpids-deteccao.png) | Mensagem de detecção do PHPIDS no DVWA. | Simulação nativa de atividade suspeita → mensagem "Hacking attempt detected and logged". | Comprovado por imagem |
| [`dvwa-phpids-log-confirmado.png`](03-dvwa/dvwa-phpids-log-confirmado.png) | Log do PHPIDS exibindo evento registrado. | Novo evento no PHPIDS Log datado de **2026-12-11**. **Observação:** o log também contém evento de 2010 pré-existente, que **não** pertence ao teste do autor. | Comprovado por imagem |

### 04 — SMB (`images/04-smb/`)

| Arquivo | Descrição visual (conforme nome/mapeamento) | Resultado relacionado | Classificação |
|---|---|---|---|
| [`smb-configuracao-compartilhamentos.png`](04-smb/smb-configuracao-compartilhamentos.png) | Saída/análise de configuração de compartilhamentos Samba (ex.: `testparm`/smb.conf). | Compartilhamento `tmp` → `/tmp`, `guest ok = Yes`, `read only = No` (comprovado). **Possível duplicidade visual** com `smb-permissoes-diretorio-tmp.png` (ambas mantidas). | Comprovado por imagem |
| [`smb-arquivos-de-log.png`](04-smb/smb-arquivos-de-log.png) | Listagem de arquivos de log do Samba no sistema alvo. | Arquivos de log do Samba identificados para análise. | Comprovado por imagem |
| [`smb-analise-log-nmbd.png`](04-smb/smb-analise-log-nmbd.png) | Análise do `log.nmbd`. | Samba 3.0.20-Debian observado; WORKGROUP e servidor METASPLOITABLE identificados. | Comprovado por imagem |
| [`smb-analise-log-smbd.png`](04-smb/smb-analise-log-smbd.png) | Análise do `log.smbd`. | Registros do serviço `smbd` analisados no contexto do laboratório. | Comprovado por imagem |
| [`smb-permissoes-diretorio-tmp.png`](04-smb/smb-permissoes-diretorio-tmp.png) | Permissões do diretório `/tmp`/compartilhamento. | Permissões `drwxrwxrwt` com sticky bit observadas. **Possível duplicidade visual** com `smb-configuracao-compartilhamentos.png` (ambas mantidas). | Comprovado por imagem |

## Observações de integridade

- **Nenhuma imagem foi excluída.** Houve uma única renomeação corretiva: `conexap-ftp.png` → `conexao-ftp.png` (typo corrigido a pedido do autor). Demais nomes originais (inclusive o typo `mestasploitable`) permanecem preservados.
- **Duplicidade potencial (SMB):** `smb-configuracao-compartilhamentos.png` e `smb-permissoes-diretorio-tmp.png` podem representar a mesma tela/captura; ambas foram mantidas por segurança.
- **Evento pré-existente no PHPIDS:** o log exibido em `dvwa-phpids-log-confirmado.png` contém um evento de 2010 que não pertence ao teste realizado em 2026.
- **Divergência de wordlists:** a captura `criacao-wordlists.png` pode mostrar listas diferentes das wordlists didáticas mantidas localmente pelo autor (não publicadas neste repositório).
- **Limitação de confirmação visual:** a classificação acima não substitui inspeção visual humana; o revisor deve abrir as imagens para confirmar o conteúdo dominante.
