# 01 — Ambiente de Laboratório

> **Aviso:** Este documento descreve a montagem de um laboratório **isolado, próprio e autorizado** para fins educacionais. Não execute testes contra sistemas de terceiros.

## Objetivo

Preparar um ambiente controlado com duas máquinas virtuais em rede host-only, permitindo a prática segura dos cenários de força bruta documentados neste repositório.

## Topologia

- **Rede VirtualBox Host-only:** `vboxnet0`
- **Sub-rede:** `192.168.56.0/24`
- **Isolamento:** o modo host-only mantém o tráfego restrito ao host e às VMs conectadas à mesma rede, reduzindo risco de exposição acidental à rede externa.

```text
┌──────────────────────────────┐        Host-only (vboxnet0)        ┌──────────────────────────────┐
│        Kali Linux             │        192.168.56.0/24             │      Metasploitable 2        │
│        (atacante)             │◄──────────────────────────────────►│          (alvo)              │
│  IP: <IP_KALI>                │                                    │  IP: <IP_ALVO>               │
│  Ferramentas: Medusa, Nmap    │                                    │  FTP (21) / DVWA (80)        │
│               navegador       │                                    │  SMB (139/445)               │
└──────────────────────────────┘                                    └──────────────────────────────┘
```

## Máquinas virtuais

| Papel | Sistema | IP (placeholder) | Observações |
|---|---|---|---|
| Atacante | Kali Linux | `<IP_KALI>` | Deve conter `medusa`, `nmap` e navegador. Não instale dependências por este repositório. |
| Alvo | Metasploitable 2 | `<IP_ALVO>` | VM vulnerável intencionalmente; usar apenas em laboratório isolado. |

## Configuração no VirtualBox

1. Crie ou confirme a rede host-only `vboxnet0` com faixa `192.168.56.0/24`.
2. Configure a interface de rede de **ambas** as VMs para **Host-only Adapter** apontando para `vboxnet0`.
3. Inicie as duas VMs no mesmo host.
4. Evite adicionar adaptadores em modo NAT/Bridge durante os testes, caso deseje isolamento estrito.

## Descoberta de IP

No Kali (ou na VM alvo), identifique o endereço IP atribuído:

```bash
ip -br addr
# ou
hostname -I
```

Substitua `<IP_KALI>` e `<IP_ALVO>` pelos valores reais obtidos no seu laboratório. Nos scripts deste repositório, utilize a variável `ALVO` (padrão: `192.168.56.101`).

## Verificação de serviços no alvo

A partir do Kali, execute um scan direcionado às portas dos cenários:

```bash
nmap -sV -p 21,80,139,445 <IP_ALVO>
```

Serviços esperados no Metasploitable 2:

| Porta | Serviço | Uso no laboratório |
|---|---|---|
| 21/tcp | FTP (vsftpd) | Cenário 01 — força bruta em FTP |
| 80/tcp | HTTP (Apache/DVWA) | Cenário 02 — força bruta em formulário web |
| 139/tcp, 445/tcp | Samba/SMB | Cenário 03 — password spraying em SMB |

<!-- CAPTURA: saída do comando nmap mostrando portas 21, 80, 139 e 445 abertas -->
<!-- CAPTURA: tela do VirtualBox/Configuração de rede evidenciando host-only vboxnet0 -->

## Checklist de autorização do laboratório

Antes de executar qualquer teste, confirme:

- [ ] As VMs pertencem a você e estão sob seu controle.
- [ ] A rede está em modo host-only (ou equivalente isolado).
- [ ] O alvo é o Metasploitable 2 do seu próprio laboratório.
- [ ] Não há conectividade de teste direcionada a sistemas de terceiros.
- [ ] Você compreende que o uso fora de ambiente autorizado pode ser ilegal.
- [ ] Você registrará data, escopo e evidências apenas do seu próprio ambiente.

## Observação

Nenhum comando de ataque foi executado na criação deste repositório. Os resultados e evidências devem ser preenchidos pelo autor após a execução real no laboratório.
