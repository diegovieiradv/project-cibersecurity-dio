# Laboratório de Cibersegurança — Força Bruta, Análise de Autenticação e Hardening (DIO)

Repositório de portfólio documentando um laboratório prático de cibersegurança executado pelo autor em ambiente isolado, com foco em autenticação insegura, análise de evidências e recomendações de mitigação.

> **Aviso ético e legal:** projeto destinado **exclusivamente a uso educacional, em ambiente isolado, próprio e autorizado**. É **proibido** executar quaisquer técnicas aqui descritas contra sistemas de terceiros sem autorização formal e por escrito. O laboratório foi executado pelo autor em **09 e 11/12/2026** apenas no próprio ambiente.

## Objetivos de aprendizagem

| Objetivo | Onde é demonstrado |
|---|---|
| Compreender riscos de força bruta/autenticação fraca em FTP, Web e SMB | [`docs/02-cenario-ftp.md`](docs/02-cenario-ftp.md), [`docs/03-cenario-web-dvwa.md`](docs/03-cenario-web-dvwa.md), [`docs/04-cenario-smb.md`](docs/04-cenario-smb.md) |
| Utilizar Kali Linux e ferramentas de auditoria em ambiente controlado | [`docs/01-ambiente.md`](docs/01-ambiente.md), [`images/01-ambiente/`](images/01-ambiente/) |
| Documentar processo técnico com clareza e rastreabilidade | Este `README.md`, [`docs/`](docs/) e [`images/README.md`](images/README.md) |
| Reconhecer vulnerabilidades e propor medidas de mitigação | [`docs/05-mitigacoes.md`](docs/05-mitigacoes.md) |
| Utilizar GitHub como portfólio técnico | Estrutura do repositório, documentação, evidências e histórico do autor |

## Sumário

- [Objetivos de aprendizagem](#objetivos-de-aprendizagem)
- [Aviso ético e escopo autorizado](#aviso-ético-e-escopo-autorizado)
- [Arquitetura do laboratório](#arquitetura-do-laboratório)
- [Tecnologias e ferramentas](#tecnologias-e-ferramentas)
- [Metodologia](#metodologia)
- [Cenários e resumo dos resultados](#cenários-e-resumo-dos-resultados)
- [Resultados comprovados](#resultados-comprovados)
- [Evidências organizadas](#evidências-organizadas)
- [Limitações dos testes](#limitações-dos-testes)
- [Recomendações de segurança](#recomendações-de-segurança)
- [Aprendizados e conclusão](#aprendizados-e-conclusão)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Entrega na DIO](#entrega-na-dio)
- [Referências](#referências)
- [Autor e licença](#autor-e-licença)

## Aviso ético e escopo autorizado

- Laboratório executado pelo autor em **09 e 11/12/2026**.
- Ambiente isolado e próprio, sem testes contra terceiros.
- Rede host-only (VirtualBox `vboxnet0`) utilizada para restringir a comunicação ao host e às VMs do laboratório; na configuração testada, as VMs não tiveram internet direta (relatado pelo autor).
- As evidências e resultados são apresentados com distinção entre: **comprovado por imagem**, **relatado pelo autor** e **estudo conceitual/não executado**.

## Arquitetura do laboratório

```text
┌─────────────────────────────────┐      Rede Host-only (vboxnet0)      ┌─────────────────────────────────┐
│           Kali Linux            │      192.168.56.0/24                │       Metasploitable 2          │
│           (Atacante)            │◄──────────────────────────────────►│           (Alvo)                │
│                                 │                                     │                                 │
│ IP: 192.168.56.102              │                                     │ IP: 192.168.56.101              │
│ Ferramentas:                    │                                     │ Serviços observados:            │
│ - Medusa 2.3                    │                                     │ - FTP / vsftpd 2.3.4 (21/tcp)   │
│ - Nmap 7.99                     │                                     │ - DVWA 1.0.7 / Apache (80/tcp)  │
│ - Navegador                     │                                     │ - Samba 3.0.20-Debian (139/445) │
└─────────────────────────────────┘                                     └─────────────────────────────────┘
```

| VM | Papel | Sistema | IP | Função no laboratório |
|---|---|---|---|---|
| VM 1 | Atacante | Kali Linux | `192.168.56.102` | Análise, testes manuais controlados e ferramentas de auditoria |
| VM 2 | Alvo | Metasploitable 2 | `192.168.56.101` | Serviços vulneráveis intencionalmente para prática |

Detalhes: [`docs/01-ambiente.md`](docs/01-ambiente.md).

## Tecnologias e ferramentas

- **VirtualBox** (rede host-only `vboxnet0`, 192.168.56.0/24)
- **Kali Linux** (192.168.56.102)
- **Metasploitable 2** (192.168.56.101)
- **Medusa 2.3** (ferramenta de referência)
- **Nmap 7.99**
- **DVWA 1.0.7** (nível High)
- **vsftpd 2.3.4** (FTP)
- **Samba 3.0.20-Debian** (SMB)

## Metodologia

1. Montagem do ambiente isolado (host-only) e validação de conectividade.
2. Coleta de evidências por capturas de tela no próprio laboratório.
3. Análise por cenário (FTP, DVWA, SMB) com separação entre evidência visual, relato do autor e estudo conceitual.
4. Registro de limitações (o que não foi executado/comprovado).
5. Consolidação de recomendações de mitigação e hardening.

## Cenários e resumo dos resultados

### Cenário 1 — FTP (vsftpd)

- **Comprovado por imagem:** falhas de autenticação registradas pelo vsftpd em `/var/log/auth.log` com origem no Kali; tentativa rejeitada (`530 Login incorrect`); login manual com credencial padrão de laboratório conhecida (`230 Login successful`).
- **Relatado pelo autor:** testes de autenticação com Medusa foram realizados.
- **Não comprovado:** descoberta de credencial por força bruta, acesso obtido via Medusa, execução dos scripts.
- Documentação: [`docs/02-cenario-ftp.md`](docs/02-cenario-ftp.md)

### Cenário 2 — DVWA (nível High)

- **Comprovado por imagem:** DVWA acessado; login manual com senha incorreta rejeitado; login manual com credencial conhecida autorizado; View Source evidenciando `md5()`, `sleep(3)` e `mysql_real_escape_string()`; PHPIDS detectou simulação nativa ("Hacking attempt detected and logged"); evento no log datado de 2026-12-11 (há evento pré-existente de 2010 não relacionado).
- **Relatado pelo autor:** View Help consultado; PHPIDS inicialmente desativado e depois ativado.
- **Não comprovado:** descoberta de senha por força bruta, automação web com Medusa, detecção de força bruta pelo PHPIDS.
- Documentação: [`docs/03-cenario-web-dvwa.md`](docs/03-cenario-web-dvwa.md)

### Cenário 3 — SMB (Samba)

- **Comprovado por imagem:** Samba 3.0.20-Debian identificado; `testparm` analisado; compartilhamento `tmp` (`/tmp`, `guest ok = Yes`, `read only = No`); permissões `drwxrwxrwt` com sticky bit; logs `smbd/nmbd` analisados; WORKGROUP/METASPLOITABLE identificados.
- **Relatado pelo autor (sem captura identificada):** porta 445 em estado LISTEN.
- **Não comprovado:** enumeração remota de usuários, password spraying, descoberta de credenciais, acesso remoto bem-sucedido.
- Documentação: [`docs/04-cenario-smb.md`](docs/04-cenario-smb.md)

## Resultados comprovados

- Ambiente isolado host-only configurado (Kali 192.168.56.102 + Metasploitable 2 192.168.56.101).
- Conectividade entre VMs validada por ping (4 pacotes, 0% de perda — relatado pelo autor, com captura).
- FTP: autenticação manual bem-sucedida com credencial conhecida e rejeição para credencial incorreta; falhas registradas em logs.
- DVWA (High): comportamento de autenticação manual validado; mecanismos fracos observados no código (`md5`, `sleep(3)`); PHPIDS registrou simulação nativa.
- SMB: configuração insegura observada (guest habilitado, compartilhamento gravável, serviço legado).

## Evidências organizadas

- Catálogo completo: [`images/README.md`](images/README.md)
- Árvore das evidências:

```text
images/
├── 01-ambiente/
│   ├── conectividade.png
│   ├── ferramentas.png
│   ├── rede-kali.png
│   ├── rede-mestasploitable.png
│   └── virtual-box.png
├── 02-ftp/
│   ├── conexao-ftp.png
│   ├── criacao-wordlists.png
│   ├── evidencia-ftp-logs.png
│   ├── ftp-autenticacao-rejeitada.png
│   ├── ftp-autenticacao-valida.png
│   ├── ftp-logs-autenticacao.png
│   ├── identificacao-ftp.png
│   └── modulo-ftp-medusa.png
├── 03-dvwa/
│   ├── dvwa-high-autenticacao-sucesso.png
│   ├── dvwa-high-codigo-fonte.png
│   ├── dvwa-high-falha-autenticacao.png
│   ├── dvwa-phpids-deteccao.png
│   ├── dvwa-phpids-log-confirmado.png
│   └── dvwa.png
└── 04-smb/
    ├── smb-analise-log-nmbd.png
    ├── smb-analise-log-smbd.png
    ├── smb-arquivos-de-log.png
    ├── smb-configuracao-compartilhamentos.png
    └── smb-permissoes-diretorio-tmp.png
```

## Limitações dos testes

- Os scripts de apoio (`ataque_*.sh`), mantidos apenas no ambiente local do autor e não publicados neste repositório, **não foram executados** e não são evidência de ataque realizado.
- Não houve **descoberta de credencial por força bruta** comprovada em FTP ou SMB.
- Não houve **automação web com Medusa** comprovada no DVWA.
- Não houve **enumeração remota de usuários SMB** ou **password spraying SMB** executados/comprovados.
- A ausência de rota externa durante a configuração foi **relatada pelo autor** (sem captura identificada).
- A captura `criacao-wordlists.png` pode divergir das wordlists didáticas mantidas localmente pelo autor (não publicadas neste repositório).
- O log do PHPIDS contém evento de 2010 pré-existente, não relacionado ao teste.
- A confirmação visual automatizada das imagens não foi possível nesta etapa (limitação da ferramenta/modelo); a classificação baseou-se no mapeamento fornecido e nos nomes dos arquivos.

## Recomendações de segurança

Resumo das medidas prioritárias (detalhes em [`docs/05-mitigacoes.md`](docs/05-mitigacoes.md)):

- Senhas fortes e exclusivas; desabilitar credenciais padrão.
- MFA quando suportada.
- Limitação de tentativas (rate limit, lockout progressivo, backoff, fail2ban).
- Monitoramento e correlação de logs/eventos (FTP, web, SMB, IDS).
- Substituir FTP por SFTP/FTPS.
- Armazenamento moderno de senhas (Argon2/bcrypt/scrypt) em vez de MD5.
- Atualizar serviços legados (ex.: Samba 3.0.20) e desabilitar SMBv1.
- Restringir compartilhamentos SMB e desabilitar acesso guest/anônimo desnecessário.
- Princípio do menor privilégio e revisão de permissões.
- Segmentação de rede e exposição zero de ambientes vulneráveis fora de laboratório autorizado.

## Aprendizados e conclusão

- **Isolamento importa:** a rede host-only reduz risco de exposição acidental, mas ainda permite comunicação com o hospedeiro; a configuração deve ser validada.
- **Evidência > suposição:** diferenciar o que foi comprovado por imagem do que foi apenas relatado evita conclusões incorretas.
- **Autenticação fraca é multifatorial:** credenciais padrão, protocolo sem criptografia, hash fraco (MD5) e compartilhamentos mal configurados se combinam para elevar risco.
- **Defesa em camadas:** hardening, MFA, monitoramento, atualização e segmentação são mais eficazes do que uma única medida.
- **Ética profissional:** testes de segurança só devem ocorrer com autorização explícita e escopo controlado.

## Estrutura do repositório

```text
project-cibersecurity-dio/
├── README.md
├── LICENSE
├── images/
│   ├── .gitkeep
│   ├── README.md
│   ├── 01-ambiente/ (5 PNGs)
│   ├── 02-ftp/ (8 PNGs)
│   ├── 03-dvwa/ (6 PNGs)
│   └── 04-smb/ (5 PNGs)
└── docs/
    ├── 01-ambiente.md
    ├── 02-cenario-ftp.md
    ├── 03-cenario-web-dvwa.md
    ├── 04-cenario-smb.md
    └── 05-mitigacoes.md
```

> **Nota sobre material operacional:** os scripts e wordlists didáticas utilizados localmente pelo autor durante o laboratório são mantidos apenas no ambiente local e **não integram a versão pública** deste repositório. A documentação preserva o valor conceitual dessas referências.

## Entrega na DIO

- **Repositório:** [https://github.com/diegovieiradv/project-cibersecurity-dio](https://github.com/diegovieiradv/project-cibersecurity-dio)

**Descrição sugerida (pronta para colar na plataforma):**

> Laboratório de cibersegurança executado em ambiente isolado (Kali Linux + Metasploitable 2), com documentação em PT-BR dos cenários de FTP, DVWA (High) e SMB. O repositório organiza 24 evidências reais distribuídas entre os quatro grupos de documentação, diferencia resultados comprovados de itens não executados e consolida recomendações práticas de mitigação (MFA, hardening, logs, SFTP/FTPS, menor privilégio e segmentação).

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

## Autor e licença

- **Autor:** Diego Vieira de Souza
- **Licença:** MIT — veja [`LICENSE`](LICENSE).
- O titular dos direitos autorais indicado no arquivo [`LICENSE`](LICENSE) é Diego Vieira. Ao reutilizar este material, mantenha a atribuição conforme os termos da licença MIT.
