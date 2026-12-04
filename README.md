# Laboratório de Força Bruta com Medusa — Desafio DIO Cibersegurança

Repositório de portfólio para documentação e automação didática de cenários de força bruta com Kali Linux, Medusa e ambientes vulneráveis controlados.

> **Aviso ético e legal:** Este projeto é destinado **exclusivamente a uso educacional, em ambiente isolado, próprio e autorizado**. É **proibido** executar quaisquer técnicas aqui descritas contra sistemas de terceiros sem autorização formal e por escrito. **Nenhum ataque foi executado na criação deste repositório.** As capturas de tela e os resultados estão **pendentes** e devem ser inseridos pelo autor após a execução real no próprio laboratório.

## Sobre o desafio

Este repositório foi estruturado para atender ao desafio de cibersegurança da DIO, cujo objetivo é demonstrar compreensão prática sobre auditoria de força bruta em ambiente controlado.

**O que a DIO solicita:**

- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
- Utilizar Kali Linux e Medusa em ambiente controlado;
- Documentar processos técnicos de forma clara e estruturada;
- Reconhecer vulnerabilidades e propor medidas de mitigação;
- Utilizar o GitHub como portfólio técnico.

**O que este repositório entrega:**

- Documentação técnica em Português (Brasil), com passo a passo e comandos esperados;
- Scripts de apoio para execução controlada no laboratório do próprio aluno;
- Wordlists didáticas e simples para os cenários propostos;
- Estrutura de evidências com status **PENDENTE**, a ser preenchida pelo autor após execução real.

Este repositório **não** inclui resultados fabricados, capturas de tela reais ou saídas inventadas de ferramentas.

## Objetivos de aprendizagem

| Objetivo da DIO | Onde é demonstrado |
|---|---|
| Compreender ataques de força bruta em FTP, Web e SMB | [`docs/02-cenario-ftp.md`](docs/02-cenario-ftp.md), [`docs/03-cenario-web-dvwa.md`](docs/03-cenario-web-dvwa.md), [`docs/04-cenario-smb.md`](docs/04-cenario-smb.md) |
| Usar Kali Linux + Medusa em ambiente controlado | [`docs/01-ambiente.md`](docs/01-ambiente.md), [`scripts/`](scripts/) |
| Documentar processo técnico com clareza | Este `README.md` e arquivos em [`docs/`](docs/) |
| Reconhecer vulnerabilidades e propor mitigação | [`docs/05-mitigacoes.md`](docs/05-mitigacoes.md) |
| Utilizar GitHub como portfólio técnico | Estrutura do repositório, [`LICENSE`](LICENSE), `README.md` e histórico de commits do próprio autor |

## Sumário

- [Sobre o desafio](#sobre-o-desafio)
- [Objetivos de aprendizagem](#objetivos-de-aprendizagem)
- [Arquitetura do laboratório](#arquitetura-do-laboratório)
- [Pré-requisitos](#pré-requisitos)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Wordlists](#wordlists)
- [Como executar (visão geral)](#como-executar-visão-geral)
- [Cenários](#cenários)
  - [Cenário 1 — FTP](#cenário-1--ftp-força-bruta)
  - [Cenário 2 — DVWA](#cenário-2--dvwa-formulário-web)
  - [Cenário 3 — SMB](#cenário-3--smb-password-spraying)
- [Resultados e evidências](#resultados-e-evidências)
- [Mitigações (resumo)](#mitigações-resumo)
- [Aprendizados / conclusão](#aprendizados--conclusão)
- [Entrega na DIO](#entrega-na-dio)
- [Referências](#referências)
- [Licença](#licença)

## Arquitetura do laboratório

A topologia recomendada utiliza duas máquinas virtuais em rede **host-only**, mantendo o tráfego isolado do ambiente externo.

```text
┌─────────────────────────────────┐      Rede Host-only (vboxnet0)      ┌─────────────────────────────────┐
│           Kali Linux            │      192.168.56.0/24                │       Metasploitable 2          │
│           (Atacante)            │◄──────────────────────────────────►│           (Alvo)                │
│                                 │                                     │                                 │
│ IP: <IP_KALI>                   │                                     │ IP: <IP_ALVO>                   │
│ Ferramentas:                    │                                     │ Serviços alvo:                  │
│ - Medusa                        │                                     │ - FTP (21/tcp)                  │
│ - Nmap                          │                                     │ - DVWA/HTTP (80/tcp)            │
│ - Navegador                     │                                     │ - SMB/Samba (139, 445/tcp)      │
└─────────────────────────────────┘                                     └─────────────────────────────────┘
```

### Máquinas virtuais

| VM | Papel | Sistema | IP (placeholder) | Serviços/Ferramentas |
|---|---|---|---|---|
| VM 1 | Atacante | Kali Linux | `<IP_KALI>` | Medusa, Nmap, navegador |
| VM 2 | Alvo | Metasploitable 2 | `<IP_ALVO>` | FTP (21), Apache/DVWA (80), Samba (139/445) |

### Isolamento por host-only

A rede host-only do VirtualBox (`vboxnet0`) deve ser utilizada para restringir a comunicação ao host e às VMs participantes. Isso reduz o risco de tráfego de teste alcançar redes externas. Antes de iniciar, confirme que as VMs estão na mesma rede host-only e que não há roteamento acidental para sistemas de terceiros. Detalhes em [`docs/01-ambiente.md`](docs/01-ambiente.md).

## Pré-requisitos

- **VirtualBox** instalado no host.
- **Imagens/VMs**: Kali Linux e Metasploitable 2 configuradas.
- **Kali Linux** com ferramentas disponíveis:
  - `medusa` — verifique com `medusa -d` (módulos) e `medusa -V` (versão).
  - `nmap` — para enumeração e verificação de portas.
  - Navegador — para acesso ao DVWA.
- **Rede host-only** configurada no VirtualBox.

> **Observação:** Nenhuma dependência é instalada por este repositório. A preparação do ambiente é responsabilidade do aluno, em seu próprio laboratório.

## Estrutura do repositório

```text
project-cibersecurity-dio/
├── README.md
├── LICENSE
├── images/
│   ├── .gitkeep
│   └── README.md
├── docs/
│   ├── 01-ambiente.md
│   ├── 02-cenario-ftp.md
│   ├── 03-cenario-web-dvwa.md
│   ├── 04-cenario-smb.md
│   └── 05-mitigacoes.md
├── scripts/
│   ├── ataque_ftp.sh
│   ├── ataque_web_dvwa.sh
│   └── ataque_smb_spray.sh
└── wordlists/
    ├── usuarios_ftp.txt
    ├── senhas_ftp.txt
    ├── senhas_dvwa.txt
    ├── usuarios_smb.txt
    └── senhas_smb.txt
```

## Wordlists

As wordlists são pequenas, didáticas e contêm credenciais públicas de laboratório / listas didáticas. Elas **não** devem ser tratadas como listas de ataque para ambientes reais.

| Arquivo | Cenário | Uso no repositório | Origem |
|---|---|---|---|
| [`wordlists/usuarios_ftp.txt`](wordlists/usuarios_ftp.txt) | FTP | Variante opcional: múltiplos usuários com `-U` (força bruta cruzada usuários × senhas); o comando principal usa `-u msfadmin` | Lista didática / credenciais públicas de laboratório |
| [`wordlists/senhas_ftp.txt`](wordlists/senhas_ftp.txt) | FTP | Comando principal: lista de senhas com `-P` em força bruta contra usuário único | Lista didática / credenciais públicas de laboratório |
| [`wordlists/senhas_dvwa.txt`](wordlists/senhas_dvwa.txt) | DVWA | Comando principal: lista de senhas com `-P` no formulário web | Lista didática / credenciais públicas de laboratório |
| [`wordlists/usuarios_smb.txt`](wordlists/usuarios_smb.txt) | SMB | Comando principal: lista de usuários com `-U` no password spraying | Lista didática / credenciais públicas de laboratório |
| [`wordlists/senhas_smb.txt`](wordlists/senhas_smb.txt) | SMB | Variante opcional: lista de senhas com `-P` para força bruta por senha (distinta do spraying, que usa `-p` com senha única) | Lista didática / credenciais públicas de laboratório |

## Como executar (visão geral)

> **Importante:** Os comandos e scripts abaixo **não foram executados pelo autor deste repositório**. Execute-os somente no seu próprio laboratório, em ambiente isolado e autorizado.

1. Identifique o IP do alvo no laboratório e exporte a variável:

   ```bash
   export ALVO=<IP_ALVO>
   ```

2. Conceda permissão de execução aos scripts (se necessário):

   ```bash
   chmod +x scripts/*.sh
   ```

3. Execute **um cenário por vez**, validando as evidências antes de avançar:

   - FTP: `./scripts/ataque_ftp.sh`
   - DVWA: exporte `PHPSESSID` e execute `./scripts/ataque_web_dvwa.sh`
   - SMB: `./scripts/ataque_smb_spray.sh`

4. Capture as evidências (prints/saídas) e salve em `images/` seguindo a convenção definida em [`images/README.md`](images/README.md).

## Cenários

> **Compatibilidade de módulos (Medusa 2.3):** Alguns tutoriais antigos citam os módulos `http-form` ou `smb`. No Medusa 2.3 do Kali, verifique com `medusa -d`: os módulos corretos são `web-form` e `smbnt`.

### Cenário 1 — FTP (força bruta)

- **Porta/Serviço:** 21/tcp (FTP/vsftpd)
- **Módulo Medusa:** `ftp`
- **Wordlists:** `wordlists/senhas_ftp.txt` (principal) e `wordlists/usuarios_ftp.txt` (variante opcional)
- **Documentação detalhada:** [`docs/02-cenario-ftp.md`](docs/02-cenario-ftp.md)
- **Script:** [`scripts/ataque_ftp.sh`](scripts/ataque_ftp.sh)

**Comando esperado:**

```bash
medusa -h "$ALVO" -u msfadmin -P wordlists/senhas_ftp.txt -M ftp -t 4 -F
```

**Variante opcional (vários usuários × lista de senhas — força bruta cruzada):**

```bash
medusa -h "$ALVO" -U wordlists/usuarios_ftp.txt -P wordlists/senhas_ftp.txt -M ftp -t 4 -F
```

Nessa variante, o Medusa testa combinações de múltiplos usuários e senhas; remova `-F` se quiser observar todos os pares válidos encontrados.

**Validação esperada:** ao identificar uma credencial válida, conecte-se ao serviço FTP com `ftp <IP_ALVO>` e confirme o acesso com comandos como `pwd` e `ls`.

**Evidências:** PENDENTE — consulte a [tabela de evidências](#resultados-e-evidências).

### Cenário 2 — DVWA (formulário web)

- **Porta/Serviço:** 80/tcp (Apache/DVWA)
- **Módulo Medusa:** `web-form`
- **Wordlist:** `wordlists/senhas_dvwa.txt`
- **Documentação detalhada:** [`docs/03-cenario-web-dvwa.md`](docs/03-cenario-web-dvwa.md)
- **Script:** [`scripts/ataque_web_dvwa.sh`](scripts/ataque_web_dvwa.sh)

**Preparação da sessão:** faça login no DVWA (`admin`/`password`, credencial DEFAULT do laboratório), defina **DVWA Security = low** e obtenha o cookie `PHPSESSID`. Sem sessão válida e `security=low`, o DVWA pode redirecionar para `login.php` e gerar falsos positivos.

**Comando esperado:**

```bash
medusa -h "$ALVO_DVWA" -u admin -P wordlists/senhas_dvwa.txt -M web-form \
  -m FORM:dvwa/vulnerabilities/brute/ \
  -m 'FORM-DATA:get?username=&password=&Login=Login' \
  -m 'DENY-SIGNAL:Username and/or password incorrect.' \
  -m "CUSTOM-HEADER:Cookie: security=low; PHPSESSID=${PHPSESSID}" \
  -t 4 -F
```

**Validação esperada:** ao identificar uma credencial válida, valide manualmente o login no formulário de brute force do DVWA.

**Evidências:** PENDENTE — consulte a [tabela de evidências](#resultados-e-evidências).

### Cenário 3 — SMB (password spraying)

- **Portas/Serviço:** 139/tcp, 445/tcp (Samba/SMB)
- **Módulo Medusa:** `smbnt`
- **Wordlists:** `wordlists/usuarios_smb.txt`, `wordlists/senhas_smb.txt`
- **Documentação detalhada:** [`docs/04-cenario-smb.md`](docs/04-cenario-smb.md)
- **Script:** [`scripts/ataque_smb_spray.sh`](scripts/ataque_smb_spray.sh)

**Enumeração de usuários (antes do spraying):**

```bash
nmap -Pn -p 139,445 --script smb-enum-users <IP_ALVO>
```

**Comando esperado (spraying):**

```bash
medusa -h "$ALVO" -U wordlists/usuarios_smb.txt -p "$SENHA_SPRAY" -M smbnt -m GROUP:LOCAL -L -t 5 -F
```

**Variante opcional — força bruta por lista de senhas (diferente de spraying):**

```bash
medusa -h "$ALVO" -U wordlists/usuarios_smb.txt -P wordlists/senhas_smb.txt -M smbnt -m GROUP:LOCAL -t 5 -F
```

Nesta variante, `-P` substitui a senha única `-p` e testa múltiplas senhas; não se trata de password spraying e o risco de lockout por conta tende a ser maior.

**Validação esperada:** ao identificar uma credencial válida, valide com `smbclient -L //<IP_ALVO> -U <USUARIO>`.

**Evidências:** PENDENTE — consulte a [tabela de evidências](#resultados-e-evidências).

> **Atenção:** ataques de spraying podem causar bloqueio de contas (lockout). Ajuste volume, tempo e política conforme o laboratório.

## Resultados e evidências

Não há capturas ou saídas reais incluídas até o momento; este espaço será preenchido após a execução no laboratório.

| Cenário | Evidência | Status | Arquivo em `images/` |
|---|---|---|---|
| FTP | Scan Nmap confirmando porta 21 | PENDENTE | `images/01-ftp-nmap.png` |
| FTP | Execução do Medusa com credencial identificada | PENDENTE | `images/01-ftp-medusa.png` |
| FTP | Validação de acesso FTP | PENDENTE | `images/01-ftp-validacao.png` |
| DVWA | Preparação do DVWA (security=low, sessão) | PENDENTE | `images/02-dvwa-preparacao.png` |
| DVWA | Execução do Medusa (web-form) | PENDENTE | `images/02-dvwa-medusa.png` |
| DVWA | Validação de login no DVWA | PENDENTE | `images/02-dvwa-validacao.png` |
| SMB | Enumeração de usuários SMB | PENDENTE | `images/03-smb-enum.png` |
| SMB | Execução do Medusa (smbnt/spraying) | PENDENTE | `images/03-smb-medusa.png` |
| SMB | Validação com smbclient | PENDENTE | `images/03-smb-validacao.png` |

## Mitigações (resumo)

- **FTP (21/tcp):** migrar para SFTP/FTPS; desabilitar acesso anônimo; aplicar senhas fortes e rotação; usar `fail2ban`/`pam_faillock` com backoff; restringir origem por firewall; monitorar logs; considerar MFA.
- **Web/DVWA (80/tcp):** aplicar rate limit/WAF; usar CAPTCHA adaptativo; bloquear progressivamente por IP e conta; retornar mensagens genéricas; implementar token anti-CSRF; armazenar senhas com Argon2/bcrypt; habilitar MFA e alertas; nunca expor DVWA fora do laboratório.
- **SMB (139/445/tcp):** desabilitar SMBv1; exigir SMB signing; definir política de lockout; desabilitar/renomear contas padrão; adotar LAPS; restringir enumeração anônima; segmentar rede; monitorar eventos 4625/4740.

Detalhamento completo em [`docs/05-mitigacoes.md`](docs/05-mitigacoes.md).

## Aprendizados / conclusão

A documentação destes cenários reforça pontos técnicos que vão além da execução de comandos:

- **Isolamento por rede host-only:** a escolha por host-only mantém o tráfego restrito ao host e às VMs do laboratório. Isso reduz o risco de o alvo vulnerável ficar alcançável pela internet ou pela LAN real, o que é essencial quando se trabalha com serviços intencionalmente inseguros como Metasploitable 2 e DVWA.
- **Critério de sucesso no `web-form` (`DENY-SIGNAL`):** no módulo `web-form`, o Medusa não "reconhece" a senha correta por magia; ele interpreta a resposta HTTP com base na ausência do sinal de negação definido em `DENY-SIGNAL`. Por isso, uma sessão inválida, cookie ausente ou sinal mal configurado poderia gerar falso positivo ou falso negativo, tornando a preparação da sessão (`security=low` e `PHPSESSID` válido) parte do próprio controle de qualidade do teste.
- **`-L` não caracteriza password spraying:** a flag `-L` apenas distribui usuários entre threads, alterando a estratégia de paralelismo. O que caracteriza o spraying é a combinação de uma lista de usuários (`-U`) com uma única senha (`-p`); inverter essa lógica para múltiplas senhas por usuário muda a técnica para força bruta convencional e altera o perfil de risco.
- **Enumeração antes do spraying e risco de lockout:** no SMB, enumerar usuários antes do spraying ajuda a direcionar tentativas a contas existentes, reduzindo ruído. Ao mesmo tempo, essa etapa muda a leitura defensiva: políticas de bloqueio por conta (lockout) precisam considerar que poucas tentativas distribuídas por muitos usuários podem passar despercebidas se não houver correlação por origem, janela temporal e padrão de autenticação.
- **Controles que efetivamente fecham o vetor:** mensagens de erro genéricas reduzem enumeração; rate limit e CAPTCHA adaptativo elevam o custo da automação; políticas de bloqueio progressivo/backoff limitam tentativas; e MFA adiciona uma barreira independente da senha. Na prática, a defesa eficaz depende da combinação desses controles com monitoramento e resposta, não de uma única medida isolada.

A execução prática, a coleta de evidências e a validação dos resultados devem ser realizadas pelo autor em seu próprio laboratório, com registro responsável e ético.

## Entrega na DIO

- **Repositório:** [https://github.com/diegovieiradv/project-cibersecurity-dio](https://github.com/diegovieiradv/project-cibersecurity-dio)

**Descrição sugerida (pronta para colar na plataforma):**

> Laboratório documentado de auditoria de segurança em ambiente isolado, com cenários de força bruta em FTP, formulário web (DVWA) e SMB usando Kali Linux e Medusa. O repositório reúne documentação técnica em PT-BR, wordlists didáticas, scripts de apoio e recomendações de mitigação, com evidências marcadas como pendentes para execução responsável no próprio laboratório.

## Referências

- [Medusa — Documentação oficial (Foofus)](https://jmk-foofus.github.io/medusa/medusa.html)
- [Kali Linux Tools — medusa](https://www.kali.org/tools/medusa/)
- [Nmap — Manual Oficial](https://nmap.org/book/man.html)
- [DVWA — Damn Vulnerable Web Application (GitHub)](https://github.com/digininja/DVWA)
- [Rapid7 — Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [OWASP — Brute Force Attack](https://owasp.org/www-community/attacks/Brute_force_attack)
- [OWASP — Blocking Brute Force Attacks](https://owasp.org/www-community/controls/Blocking_Brute_Force_Attacks)
- [GitHub Quick Start](https://docs.github.com/pt/get-started/start-your-journey)
- [GitHub Docs — Sintaxe básica de escrita e formatação no Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- DIO — Slide do desafio: "Criando um Ataque Brute Force de senhas com Medusa e Kali Linux"
- [DIO — Digital Innovation One](https://www.dio.me/)

## Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo [`LICENSE`](LICENSE).

O titular dos direitos autorais indicado no arquivo [`LICENSE`](LICENSE) é Diego Vieira. Ao reutilizar este material, mantenha a atribuição conforme os termos da licença MIT.
