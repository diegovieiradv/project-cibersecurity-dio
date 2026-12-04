# Evidências (Imagens)

Este diretório destina-se a armazenar capturas de tela obtidas **pelo autor** durante a execução real do laboratório, em ambiente isolado e autorizado.

> **Aviso:** Nenhuma imagem está inclusa ainda. Todas as evidências estão pendentes e devem ser adicionadas após a execução controlada dos cenários.

## Convenção de nomes

- `01-ftp-*.png` — evidências do cenário FTP (porta 21)
- `02-dvwa-*.png` — evidências do cenário Web/DVWA (porta 80)
- `03-smb-*.png` — evidências do cenário SMB (portas 139/445)

## Tabela de evidências esperadas

| Nome do arquivo | Cenário | Descrição esperada | Status |
|---|---|---|---|
| `01-ftp-nmap.png` | FTP | Saída do `nmap` identificando a porta 21/FTP | PENDENTE |
| `01-ftp-medusa.png` | FTP | Execução do Medusa com resultado de credencial encontrada | PENDENTE |
| `01-ftp-validacao.png` | FTP | Validação de acesso FTP com a credencial identificada | PENDENTE |
| `02-dvwa-preparacao.png` | DVWA | Configuração do DVWA em `security=low` e sessão autenticada | PENDENTE |
| `02-dvwa-medusa.png` | DVWA | Execução do Medusa (módulo `web-form`) contra o formulário | PENDENTE |
| `02-dvwa-validacao.png` | DVWA | Validação de login no DVWA com a credencial identificada | PENDENTE |
| `03-smb-enum.png` | SMB | Enumeração de usuários com `nmap smb-enum-users` | PENDENTE |
| `03-smb-medusa.png` | SMB | Execução do password spraying com Medusa (`smbnt`) | PENDENTE |
| `03-smb-validacao.png` | SMB | Validação de acesso com `smbclient` | PENDENTE |
