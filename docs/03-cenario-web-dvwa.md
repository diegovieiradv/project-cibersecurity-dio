# 03 — Cenário 2: Autenticação Web no DVWA (nível High)

> **Aviso:** Execute testes apenas em ambiente isolado, próprio e autorizado. Não execute contra sistemas de terceiros. O DVWA é propositalmente vulnerável e **nunca deve ser exposto fora do laboratório**.

## Objetivo

Documentar a análise controlada do formulário de autenticação/brute force do DVWA em nível de segurança **High**, com evidências de tentativas manuais, inspeção de código-fonte e observação do comportamento do PHPIDS.

## Contexto

- **Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Atacante:** Kali Linux (`192.168.56.102`)
- **Serviço:** Apache/DVWA 1.0.7 — porta 80/tcp
- **Módulo de referência (não executado):** `web-form` (Medusa 2.3)
- **Nível de segurança do DVWA:** **High** (corrigido em relação a rascunhos anteriores que mencionavam `low`)
- **Credencial de laboratório (contexto didático):** `admin` (credencial DEFAULT do DVWA em laboratório)

## Preparação observada (laboratório)

- DVWA acessado no navegador do laboratório.
- Nível de segurança configurado como **High** (não `low`).
- Login manual testado com senha incorreta e com credencial conhecida.
- Funcionalidade "View Source" analisada.
- "View Help" consultado (relatado pelo autor).
- PHPIDS inicialmente desativado e depois ativado (relatado pelo autor; detecção/log comprovados por imagens).

## Evidências reais

| Evidência | Arquivo | Resultado observado | Classificação |
|---|---|---|---|
| Tela do DVWA | ![Tela do DVWA](../images/03-dvwa/dvwa.png) | DVWA acessado no ambiente de laboratório. | Comprovado por imagem |
| Falha de autenticação (High) | ![DVWA High - falha de autenticação](../images/03-dvwa/dvwa-high-falha-autenticacao.png) | Login manual com senha incorreta → rejeitado. O nível **High** não é visível diretamente nesta captura; foi confirmado por evidências complementares (View Source em `dvwa-high-codigo-fonte.png`, com `sleep(3)`/`md5`) e pelo relato do autor. | Comprovado por imagem (rejeição) / nível High confirmado por evidência complementar e relato |
| Autenticação bem-sucedida (High) | ![DVWA High - autenticação bem-sucedida](../images/03-dvwa/dvwa-high-autenticacao-sucesso.png) | Login manual com credencial conhecida → autorizado. O nível **High** não é visível diretamente nesta captura; foi confirmado por evidências complementares (View Source em `dvwa-high-codigo-fonte.png`, com `sleep(3)`/`md5`) e pelo relato do autor. | Comprovado por imagem (autorização) / nível High confirmado por evidência complementar e relato |
| Código-fonte (View Source) | ![DVWA High - View Source](../images/03-dvwa/dvwa-high-codigo-fonte.png) | Código analisado: uso de `md5()`, `sleep(3)` e `mysql_real_escape_string()` (mecanismos observados na análise). | Comprovado por imagem |
| Detecção pelo PHPIDS | ![DVWA - detecção PHPIDS](../images/03-dvwa/dvwa-phpids-deteccao.png) | Simulação nativa de atividade suspeita → mensagem "Hacking attempt detected and logged". | Comprovado por imagem |
| Log do PHPIDS confirmado | ![DVWA - log PHPIDS confirmado](../images/03-dvwa/dvwa-phpids-log-confirmado.png) | Novo evento no PHPIDS Log datado de **2026-12-11**. **Observação:** o log também contém evento de 2010 pré-existente, que **não** pertence ao teste do autor. | Comprovado por imagem |

## Resultado real do cenário

- **Comprovado por imagem:** login manual com senha incorreta no DVWA foi rejeitado. O nível **High** não é visível diretamente nas capturas de autenticação; foi confirmado por evidências complementares (View Source com `sleep(3)`/`md5` em `dvwa-high-codigo-fonte.png`) e pelo relato do autor.
- **Comprovado por imagem:** login manual com credencial conhecida no DVWA foi autorizado. O nível **High** não é visível diretamente nas capturas de autenticação; foi confirmado por evidências complementares (View Source com `sleep(3)`/`md5` em `dvwa-high-codigo-fonte.png`) e pelo relato do autor.
- **Comprovado por imagem:** View Source analisado, evidenciando `md5()`, `sleep(3)` e `mysql_real_escape_string()`.
- **Relatado pelo autor:** View Help foi consultado.
- **Comprovado por análise relatada/imagem:** mecanismo `sleep(3)` identificado (atraso após falhas); MD5 identificado como algoritmo inadequado para armazenamento seguro de senhas.
- **Relatado pelo autor / parcialmente comprovado:** PHPIDS inicialmente desativado e depois ativado.
- **Comprovado por imagem:** simulação nativa de atividade suspeita gerou a mensagem "Hacking attempt detected and logged".
- **Comprovado por imagem:** novo evento no PHPIDS Log datado de 2026-12-11 (há também evento de 2010 pré-existente, não relacionado ao teste).

> **Limites explícitos:** não houve descoberta de senha por força bruta no DVWA. Não houve automação web com Medusa neste cenário. Não se afirma que o PHPIDS detectou força bruta; a detecção comprovada refere-se à **simulação nativa** de atividade suspeita realizada no laboratório.

## Comando de estudo conceitual — não executado

O comando abaixo é mantido apenas como referência didática para ilustrar como o módulo `web-form` do Medusa seria estruturado. As wordlists e scripts citados foram mantidos apenas no ambiente local do autor e não integram a versão pública deste repositório. **Não foi executado neste laboratório** e **não representa evidência**.

```bash
# ESTUDO CONCEITUAL — NÃO EXECUTADO NESTE LABORATÓRIO
# Exemplo de referência (ajustaria cookies/nível conforme a sessão real)
medusa -h 192.168.56.101 -u admin -P wordlists/senhas_dvwa.txt -M web-form \
  -m FORM:dvwa/vulnerabilities/brute/ \
  -m 'FORM-DATA:get?username=&password=&Login=Login' \
  -m 'DENY-SIGNAL:Username and/or password incorrect.' \
  -m "CUSTOM-HEADER:Cookie: security=high; PHPSESSID=${PHPSESSID}" \
  -t 4 -F
```

Notas de referência:

| Parâmetro | Observação conceitual |
|---|---|
| `FORM` | Caminho do formulário de brute force do DVWA. |
| `FORM-DATA` | Estrutura de campos `username`, `password` e `Login`. |
| `DENY-SIGNAL` | Texto usado para identificar tentativa inválida (depende da resposta da aplicação). |
| `CUSTOM-HEADER` | Cookie de sessão e nível de segurança; neste laboratório o nível observado foi **High**. |

> **Compatibilidade:** em tutoriais antigos aparece `http-form`; no Medusa 2.3, o módulo correto é `web-form` (`medusa -d`).

## Validação manual (comprovada)

A validação documentada foi manual no navegador, no nível **High**:

- tentativa com senha incorreta: rejeitada (comprovado por imagem);
- tentativa com credencial conhecida: autorizada (comprovado por imagem).

## Script de apoio (mantido localmente)

Um script de apoio didático para o cenário web/DVWA (`scripts/ataque_web_dvwa.sh`) foi mantido apenas no ambiente local do autor e **não integra a versão pública** deste repositório. Ele **não foi executado** neste laboratório e **não deve ser tratado como evidência**; a descrição abaixo preserva apenas seu valor conceitual.

> **Divergência sinalizada:** esse script de apoio local foi criado anteriormente com exemplo `security=low` (linhas 21, 30 e 38 do script), divergindo do nível **High** utilizado neste laboratório. Ele **não foi executado** e deve ser ajustado pelo leitor (nível, cookie de sessão e demais parâmetros) antes de qualquer uso autorizado em ambiente próprio.

## Observações

- As credenciais `admin`/`password` são DEFAULT do DVWA em laboratório e devem ser tratadas apenas como contexto didático.
- MD5 é inadequado para proteção moderna de senhas; recomenda-se Argon2/bcrypt/scrypt com salt e parâmetros adequados.
- O evento de 2010 no log do PHPIDS é pré-existente e não pertence ao teste do autor.
- Consulte [`05-mitigacoes.md`](05-mitigacoes.md) para contramedidas.
