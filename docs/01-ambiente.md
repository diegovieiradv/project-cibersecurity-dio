# 01 — Ambiente de Laboratório

> **Aviso:** Este documento descreve a montagem de um laboratório **isolado, próprio e autorizado** para fins educacionais. Não execute testes contra sistemas de terceiros.

## Objetivo

Preparar um ambiente controlado com duas máquinas virtuais em rede host-only, permitindo a prática segura dos cenários documentados neste repositório.

## Topologia

- **Rede VirtualBox Host-only:** `vboxnet0`
- **Sub-rede:** `192.168.56.0/24`
- **Isolamento:** o modo host-only mantém o tráfego restrito ao host e às VMs conectadas à mesma rede. A rede host-only permite comunicação com o hospedeiro, embora as VMs não tenham internet direta na configuração testada (relatado pelo autor).

```text
┌──────────────────────────────┐        Host-only (vboxnet0)        ┌──────────────────────────────┐
│        Kali Linux             │        192.168.56.0/24             │      Metasploitable 2        │
│        (atacante)             │◄──────────────────────────────────►│          (alvo)              │
│  IP: 192.168.56.102           │                                    │  IP: 192.168.56.101          │
│  Ferramentas: Medusa, Nmap    │                                    │  FTP (21) / DVWA (80)        │
│               navegador       │                                    │  SMB (139/445)               │
└──────────────────────────────┘                                    └──────────────────────────────┘
```

## Máquinas virtuais

| Papel | Sistema | IP | Observações |
|---|---|---|---|
| Atacante | Kali Linux | `192.168.56.102` | Ferramentas observadas: Medusa 2.3, Nmap 7.99, navegador. |
| Alvo | Metasploitable 2 | `192.168.56.101` | VM vulnerável intencionalmente; uso exclusivo em laboratório isolado. |

## Configuração no VirtualBox

1. Criar/confirmar a rede host-only `vboxnet0` com faixa `192.168.56.0/24`.
2. Configurar a interface de rede de **ambas** as VMs para **Host-only Adapter** apontando para `vboxnet0`.
3. Iniciar as duas VMs no mesmo host.
4. Evitar adaptadores NAT/Bridge durante os testes quando o objetivo for isolamento estrito.

## Evidências do ambiente

| Evidência | Arquivo | Observação |
|---|---|---|
| VMs no VirtualBox | ![VirtualBox - VMs do laboratório](../images/01-ambiente/virtual-box.png) | Tela do VirtualBox com as VMs do laboratório. |
| Rede da VM Kali | ![Configuração de rede - Kali](../images/01-ambiente/rede-kali.png) | Configuração host-only/vboxnet0 na VM Kali. |
| Rede da VM Metasploitable 2 | ![Configuração de rede - Metasploitable 2](../images/01-ambiente/rede-mestasploitable.png) | Configuração host-only/vboxnet0 na VM Metasploitable 2. |
| Conectividade (ping) | ![Teste de conectividade entre VMs](../images/01-ambiente/conectividade.png) | Ping validado entre as VMs (4 pacotes enviados/recebidos, 0% de perda — relatado pelo autor). |
| Ferramentas/versões | ![Ferramentas e versões no Kali](../images/01-ambiente/ferramentas.png) | Verificação de ferramentas no Kali (Medusa 2.3, Nmap 7.99 observados). |

## Verificação de conectividade e isolamento

Comandos de referência utilizados no laboratório (documentação):

```bash
ip -br addr
# ou
hostname -I

ping -c 4 192.168.56.101
```

Resultado real (relatado pelo autor, com captura de conectividade associada): o ping entre as VMs foi validado com **4 pacotes enviados e 4 recebidos, sem perdas**.

Ausência de rota externa/internet direta durante a configuração testada: **relatado pelo autor** (sem captura identificada dedicada a esse ponto). A configuração host-only permite comunicação com o hospedeiro.

## Verificação de serviços no alvo (referência)

Comando de referência para enumeração de serviços:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

Serviços relevantes no Metasploitable 2 para este laboratório:

| Porta | Serviço | Uso no laboratório |
|---|---|---|
| 21/tcp | FTP (vsftpd 2.3.4) | Cenário 01 — autenticação FTP e análise de logs |
| 80/tcp | HTTP (Apache/DVWA 1.0.7) | Cenário 02 — autenticação web no DVWA (nível High) |
| 139/tcp, 445/tcp | Samba (3.0.20-Debian) | Cenário 03 — análise de configuração/logs SMB |

## Resultados reais do ambiente

- VirtualBox utilizado com duas VMs: Kali Linux (`192.168.56.102`) e Metasploitable 2 (`192.168.56.101`) — **comprovado por imagens do ambiente**.
- Rede host-only `vboxnet0` (`192.168.56.0/24`) — **comprovado por imagens de configuração de rede**.
- Ping validado (4 pacotes transmitidos/recebidos, 0% de perda) — **relatado pelo autor; captura de conectividade presente**.
- Ausência de rota externa/internet direta na configuração testada — **relatado pelo autor (sem captura identificada)**.
- Snapshots criados para ambas as VMs — **relatado pelo autor**.
- Versões observadas: Medusa 2.3, Nmap 7.99, vsftpd 2.3.4, Samba 3.0.20-Debian, DVWA 1.0.7 — **relatado pelo autor; ferramentas parcialmente evidenciadas pela captura de ferramentas**.

## Checklist de autorização do laboratório

Antes de executar qualquer teste, confirme:

- [x] As VMs pertencem a você e estão sob seu controle.
- [x] A rede está em modo host-only (ou equivalente isolado).
- [x] O alvo é o Metasploitable 2 do seu próprio laboratório.
- [x] Não há testes direcionados a sistemas de terceiros.
- [x] O uso fora de ambiente autorizado pode ser ilegal.
- [x] Evidências registradas referem-se apenas ao próprio ambiente.

## Observação

Este documento reflete o laboratório executado pelo autor em 09 e 11/12/2026. Itens sem captura identificada estão explicitamente marcados como relatados.
