# OLT ZTE C300 / C320: guia de comandos (tradução PT-BR)

Tradução e organização dos documentos do repositório
[denniseptian/ZTE-C300](https://github.com/denniseptian/ZTE-C300), originalmente em indonésio
(com partes em inglês). Os comandos foram mantidos como no original; os comentários foram acrescentados
para explicar o que cada um faz.

> **Sobre os comentários nos blocos de código**
> - Nos blocos da OLT ZTE, os comentários estão em linhas que começam com `!`.
>   A CLI da ZTE costuma ignorar essas linhas, mas **ao colar na OLT, prefira remover os comentários**.
> - Nos blocos do MikroTik, os comentários começam com `#`, que é comentário válido no RouterOS.
> - Linhas com `OLT#`, `OL01#`, `(config)#` etc. são o *prompt* do equipamento: digite só o que vem depois do `#`.
> - Saídas de exemplo (o que a OLT responde) aparecem em blocos separados, marcados como **Saída**.

---

## Sumário

1. [Conceitos e nomenclatura](#1-conceitos-e-nomenclatura)
2. [Configuração inicial da OLT](#2-configuração-inicial-da-olt)
3. [Configuração após reset de fábrica](#3-configuração-após-reset-de-fábrica)
4. [Consultar rack, placas e configuração](#4-consultar-rack-placas-e-configuração)
5. [Registrar (provisionar) uma ONU nova](#5-registrar-provisionar-uma-onu-nova)
6. [Comandos de diagnóstico da ONU/ONT](#6-comandos-de-diagnóstico-da-onuont)
7. [Ações na ONU/ONT (reboot, reset, portas, DHCP)](#7-ações-na-onuont-reboot-reset-portas-dhcp)
8. [Diagnóstico da OLT (uptime, placas, CPU, temperatura, uplink, VLAN)](#8-diagnóstico-da-olt)
9. [Trocar o SN de uma ONU](#9-trocar-o-sn-de-uma-onu)
10. [Liberar acesso web da ONU pela WAN](#10-liberar-acesso-web-da-onu-pela-wan)
11. [Modelo de configuração PPPoE (pon-onu-mng)](#11-modelo-de-configuração-pppoe-pon-onu-mng)
12. [Modelo de perfil GPON (bridge/rota com PPPoE na ONU)](#12-modelo-de-perfil-gpon)
13. [Cadastro de tipos de ONU (onu-type)](#13-cadastro-de-tipos-de-onu-onu-type)
14. [MikroTik: Load Balance (PCC) + Failover](#14-mikrotik-load-balance-pcc--failover)
15. [Glossário](#15-glossário)
16. [Observações e cuidados](#16-observações-e-cuidados)
17. [Mapa dos arquivos originais](#17-mapa-dos-arquivos-originais)

---

## 1. Conceitos e nomenclatura

| Termo | Significado |
|---|---|
| **OLT** | Equipamento central da rede GPON (aqui, ZTE C300/C320). |
| **ONU / ONT** | Equipamento do cliente (modem/roteador óptico). Os textos usam os dois nomes como sinônimos. |
| `gpon-olt_R/S/P` | Porta PON da OLT. `R` = rack, `S` = slot (placa), `P` = porta. Ex.: `gpon-olt_1/2/5` = rack 1, slot 2, porta PON 5. |
| `gpon-onu_R/S/P:N` | ONU número `N` dentro da porta PON. Ex.: `gpon-onu_1/2/5:4` = ONU 4 da porta 1/2/5. |
| `interface gpon-onu_...` | Configuração **do lado da OLT** para aquela ONU (T-CONT, GEM port, VLAN, banda). |
| `pon-onu-mng gpon-onu_...` | Configuração **dentro da ONU**, enviada pela OLT via OMCI (WAN, PPPoE, Wi-Fi, portas LAN). |
| **T-CONT** | "Contêiner" de banda de subida (upstream) da ONU; usa um perfil de banda (DBA). |
| **GEM port** | Canal lógico de tráfego dentro da PON; fica associado a um T-CONT. |
| **vport / service-port** | Ligação entre a GEM port e a VLAN da rede. |

---

## 2. Configuração inicial da OLT

*Original: `00. Config Awal OLT` ("Configuração inicial da OLT").*

**Tradução do texto:**
Conecte o MikroTik na porta de gerência 10/100 da OLT para acessá-la remotamente.
No MikroTik, a interface ligada a essa porta 10/100 recebe o IP `136.1.1.1/24`; em seguida teste com
`ping 136.1.1.100` (IP da OLT).

Para a OLT se conectar ao **NetNumen** (software de gerência da ZTE), configure-a assim
(acesse via telnet em `136.1.1.100` e cole a configuração abaixo).

```text
! Entra no modo de configuração global
conf t
! Tempo de inatividade da sessão telnet antes de desconectar (em minutos)
line telnet idle-timeout 1000
! Cria a comunidade SNMP "public" com leitura e escrita (rw) em todas as views
! ATENÇÃO: "public" com rw é inseguro; em produção use outro nome de comunidade
snmp-server community public view allview rw
! Envia traps SNMP v2c para o servidor de gerência (NetNumen), porta UDP 162
snmp-server host 136.1.1.100 trap version 2c public enable NOTIFICATIONS server-index 1 udp-port 162
! Liga o envio de traps SNMP
snmp-server enable trap
! Rota padrão da OLT apontando para o MikroTik
ip route 0.0.0.0 0.0.0.0 136.1.1.1
! Sai do modo de configuração
end
! Grava a configuração na memória (sem isso, perde ao reiniciar)
write
```

> Observação: o original configura o *trap host* com o próprio IP da OLT (`136.1.1.100`).
> Normalmente o *trap host* é o IP do servidor NetNumen. Ajuste conforme sua rede.

---

## 3. Configuração após reset de fábrica

*Original: seção "Dijalankan jika habis direset" ("Executar se a OLT acabou de ser resetada").*

Depois de um reset, a OLT perde o cadastro de rack, placas e perfis. Este bloco recria tudo.

```text
conf t

! --- Acesso remoto e SNMP (mesmo bloco da seção 2) ---
line telnet idle-timeout 1000
snmp-server community public view allview rw
snmp-server host 136.1.1.100 trap version 2c public enable NOTIFICATIONS server-index 1 udp-port 162
snmp-server enable trap
ip route 0.0.0.0 0.0.0.0 136.1.1.1

! --- Cadastro do hardware ---
! Cadastra o rack 1 do tipo C320
add-rack rackno 1 racktype C320Rack
! Cadastra o shelf (chassi) 1 do tipo C320
add-shelf shelfno 1 shelftype C320_SHELF
! Cadastra a placa de alimentação (PRAM) no slot 3
add-card slotno 3 PRAM
! Cadastra a placa GPON GTGO (8 portas PON) no slot 1
add-card slotno 1 GTGO
! Cadastra a subplaca de uplink/controle UCDC no slot 4
add-subcard slotno 4 subcardno 1 UCDC/1
! Liga o plug-and-play (reconhecimento automático de placas)
set-pnp enable

! --- Ventilação ---
! Faixas de temperatura (°C) que mudam a velocidade dos ventiladores
fan control temp_level 30 35 40 50
! Temperatura (°C) a partir da qual o ventilador vai para velocidade máxima
fan high-threshold 65

! --- Perfis de banda GPON ---
gpon
  ! Perfil de T-CONT "100M": tipo 1 (banda fixa) de 100.000 kbps = 100 Mbps
  profile tcont 100M type 1 fixed 100000
  ! Perfil de tráfego de subida: SIR (garantido) 100 Mbps, PIR (máximo) 120 Mbps
  profile traffic UP100M sir 100000 pir 120000
  ! Perfil de tráfego de descida: SIR 100 Mbps, PIR 120 Mbps
  profile traffic DW100M sir 100000 pir 120000
exit

! --- Perfis de VLAN usados na WAN da ONU ---
gpon
  ! Perfil "PPPoE": WAN com tag na VLAN 600
  onu profile vlan PPPoE tag-mode tag cvlan 600
  ! Perfil "HOTSPOT": WAN com tag na VLAN 500
  onu profile vlan HOTSPOT tag-mode tag cvlan 500
exit

! --- Cadastro dos modelos de ONU ---
pon
! Modelo ZTE-F660: 4 portas Ethernet, 2 portas de telefone (POTS), Wi-Fi;
! permite gerenciar o Wi-Fi por fora do OMCI
onu-type ZTE-F660 gpon description 4ETH,2POTS,WIFI service-mgmt-via-non-omci wifi enable
! Limites do modelo: T-CONTs, GEM ports, switches, flows e ip-hosts
onu-type ZTE-F660 gpon max-tcont 7 max-gemport 32 max-switch-perslot 8 max-flow-perswitch 32 max-iphost 5
! Interfaces físicas do modelo
onu-type-if ZTE-F660 eth_0/1-4
onu-type-if ZTE-F660 pots_0/1-2
onu-type-if ZTE-F660 wifi_0/1-4
! Mesmo cadastro para o modelo ZTE-F609
onu-type ZTE-F609 gpon description 4ETH,2POTS,WIFI service-mgmt-via-non-omci wifi enable
onu-type ZTE-F609 gpon max-tcont 7 max-gemport 32 max-switch-perslot 8 max-flow-perswitch 32 max-iphost 5
onu-type-if ZTE-F609 eth_0/1-4
onu-type-if ZTE-F609 pots_0/1-2
onu-type-if ZTE-F609 wifi_0/1-4
exit

! --- Uplink ---
! Porta de uplink gigabit (slot 4, porta 3)
interface gei_1/4/3
! Modo trunk (passa várias VLANs com tag)
switchport mode trunk
! Libera a VLAN 600 com tag nesse uplink
switchport vlan 600 tag
exit
```

> Lembre-se de executar `write` no final para gravar.

---

## 4. Consultar rack, placas e configuração

*Original: "Untuk melihat rack" ("Para ver o rack").*

```text
! Mostra o rack cadastrado
show rack
! Mostra o shelf (chassi)
show shelf
! Mostra as placas e o status de cada slot
show card
! Mostra as subplacas
show subcard
! Mostra toda a configuração em uso
show running-config
! Lista ONUs conectadas mas ainda não cadastradas (uncfg = unconfigured)
show gpon onu uncfg
! Mostra o estado de todas as ONUs
show gpon onu state
```

---

## 5. Registrar (provisionar) uma ONU nova

*Originais: "Untuk mengadopsi / meregister modem yg baru dipasang" ("Para adotar/registrar o modem
recém-instalado"), `12. Cek Onu Baru atau Belum Terdaftar` ("Ver ONU nova ou ainda não registrada") e
`Daftar ONU Baru (UNCFG)` ("Registrar ONU nova").*

### 5.1 Ver ONUs ainda não registradas

```text
! Lista ONUs ligadas na fibra mas sem cadastro; mostra a porta PON e o número de série (SN)
show gpon onu uncfg
```

### 5.2 Cadastrar a ONU na porta PON

```text
! Entra na porta PON onde a ONU apareceu
interface gpon-olt_1/1/1
  ! Cadastra a ONU número 1 (1 a 128), modelo ZTE-F609, autenticada pelo número de série
  onu 1 type ZTE-F609 sn ZTEGC86CCB88
exit
```

Forma genérica:

```text
interface gpon-olt_1/9/1
  ! ONU_NUMBER = número livre na porta (1-128); ONU_SERIAL = SN visto no "show gpon onu uncfg"
  onu ONU_NUMBER type ZTE-F609 sn ONU_SERIAL
exit
```

### 5.3 Configurar a ONU do lado da OLT (banda e VLAN)

Exemplo com dois serviços: internet (HSI, VLAN 600) e hotspot (HOT, VLAN 500).

```text
interface gpon-onu_1/1/1:1
  ! Nome curto da ONU (aparece nas consultas)
  name PEMDA
  ! Descrição livre
  description 1$$PEMDA$$
  ! Amarra a ONU ao SN cadastrado (outra ONU não assume essa posição)
  sn-bind enable sn
  ! T-CONT 1 (internet) usando o perfil de banda "100M"
  tcont 1 name HSI profile 100M
  ! T-CONT 2 (hotspot) usando o perfil "100M"
  tcont 2 name HOT profile 100M
  ! GEM port 1 ligada ao T-CONT 1, tráfego nos dois sentidos
  gemport 1 name HSI unicast tcont 1 dir both
  ! Limita a GEM port 1: subida UP100M, descida DW100M
  gemport 1 traffic-limit upstream UP100M downstream DW100M
  ! GEM port 2 ligada ao T-CONT 2
  gemport 2 name HOT unicast tcont 2 dir both
  gemport 2 traffic-limit upstream UP100M downstream DW100M
  ! Cria as vports 1 e 2 em modo híbrido
  switchport mode hybrid vport 1
  switchport mode hybrid vport 2
  ! Liga a vport 1 à VLAN 600 (VLAN do cliente 600 -> VLAN da rede 600)
  service-port 1 vport 1 user-vlan 600 vlan 600
  ! Liga a vport 2 à VLAN 500
  service-port 2 vport 2 user-vlan 500 vlan 500
  ! Liga o PPPoE+ (insere informações da porta no PPPoE, útil para identificar o cliente no BRAS)
  pppoe-plus enable sport 1
  ! Confia no PPPoE+ e substitui a informação recebida
  pppoe-plus trust true replace sport 1
exit
```

### 5.4 Configurar a ONU por dentro (WAN PPPoE, Wi-Fi, LAN)

```text
pon-onu-mng gpon-onu_1/1/1:1
  ! Serviço de internet na GEM port 1, prioridade (CoS) 0, VLAN 600
  service HSI type internet gemport 1 cos 0 vlan 600
  ! Serviço de hotspot na GEM port 2, VLAN 500
  service HOT type internet gemport 2 cos 0 vlan 500
  ! WAN 1 da ONU em modo PPPoE, com usuário/senha e perfil de VLAN "PPPoE"
  wan-ip 1 mode pppoe username testing123@babel password 123456 vlan-profile PPPoE host 1
  ! Permite que a WAN responda a ping e traceroute
  wan-ip 1 ping-response enable traceroute-response enable
  ! Desliga os SSIDs 1 e 4
  interface wifi wifi_0/1 state lock
  interface wifi wifi_0/4 state lock
  ! Liga o Wi-Fi no canal 1
  wifi enable channel 1
  ! Autenticação "open-system" nos SSIDs 1 a 4 (sem senha)
  ! ATENÇÃO: Wi-Fi aberto; em produção configure WPA2
  ssid auth wep wifi_0/1 open-system
  ssid auth wep wifi_0/2 open-system
  ssid auth wep wifi_0/3 open-system
  ssid auth wep wifi_0/4 open-system
  ! Nomes (SSID) das redes
  ssid ctrl wifi_0/1 name 1
  ssid ctrl wifi_0/2 name My-WIFI
  ssid ctrl wifi_0/3 name HOTSPOTKU
  ssid ctrl wifi_0/4 name 2
  ! Vincula a WAN 1 (internet) às portas LAN 1, 2, 3 e ao SSID 2
  wan 1 ethuni 1,2,3 ssid 2 service internet host 1
  ! Porta LAN 4 e SSID 3 em bridge na VLAN 500 (hotspot)
  vlan port eth_0/4 mode tag vlan 500
  vlan port wifi_0/3 mode tag vlan 500
  ! Na porta LAN 4 o IP vem da rede (DHCP do provedor), não da ONU
  dhcp-ip ethuni eth_0/4 from-internet
exit
```

---

## 6. Comandos de diagnóstico da ONU/ONT

*Originais: `00. Perintah Dasar OLT` ("Comandos básicos da OLT") e arquivos `01` a `08`, `11`.*

### 6.1 Ver a configuração da ONU do lado da OLT

*`01. Cek Detail Config di Interface ke arah ONT` ("Ver detalhes da configuração da interface em direção à ONT").*

```text
! Mostra a configuração da ONU 4 da porta 1/2/5
show run interface gpon-onu_1/2/5:4
```

**Saída:**

```text
interface gpon-onu_1/2/5:4
  name Customer-1
  description Internet-Customer-1
  tcont 1 name acsata profile UP-50M
  gemport 1 name Internet unicast tcont 1 dir both
  gemport 1 traffic-limit upstream DOWN-50M downstream DOWN-50M
  switchport mode hybrid vport 1
  service-port 1 vport 1 user-vlan 1247 vlan 1247 svlan 1402
!
end
```

> `svlan 1402` indica QinQ: a VLAN do cliente (1247) é encapsulada dentro da VLAN 1402.
> `tcont 1 gap mode2` (aparece em outro exemplo) ajusta o modo de intervalo do T-CONT.

### 6.2 Ver o estado da ONU (online/offline)

*`02. Cek Status Interface ONT` ("Ver status da interface da ONT").*

```text
! Sintaxe: show gpon onu state <porta PON> <número da ONU>
show gpon onu state gpon-olt_1/2/5 4
show gpon onu state gpon-olt_1/2/5 5
! Forma abreviada usada em outro exemplo
sho gpon onu sta gpon-olt_1/4/1 2
```

**Saída:**

```text
OnuIndex               Admin State  OMCC State   O7 State     Phase State
gpon-onu_1/2/5:4       enable       disable      unknown      LOS       <- link caído
gpon-onu_1/2/5:5       enable       enable       operation    working   <- link ativo (normal)
```

- `working` = ONU funcionando normalmente.
- `LOS` (Loss Of Signal) = sem sinal óptico: fibra rompida, conector, ONU sem fibra.
- `DyingGasp` (no histórico) = a ONU perdeu energia (foi desligada da tomada).

### 6.3 Ver o nível de sinal óptico

*`03. Cek Nilai Optik ONT` ("Ver valores ópticos da ONT").*

```text
! Mostra potência de transmissão/recepção da OLT e da ONU e a atenuação da fibra
show pon power attenuation gpon-onu_1/2/5:5
```

**Saída:**

```text
           OLT                  ONU              Attenuation
 up      Rx :-20.850(dbm)      Tx:2.868(dbm)        23.718(dB)
 down    Tx :4.230(dbm)        Rx:-18.210(dbm)      22.440(dB)
```

- `up` = sentido ONU -> OLT; `down` = sentido OLT -> ONU.
- `Rx` da ONU é o sinal que chega no cliente. Em geral, entre -8 e -27 dBm é aceitável
  (quanto mais perto de -27, pior).
- `Rx :no signal` = a OLT não recebe nada da ONU (ONU desligada ou fibra com problema).

### 6.4 Ver o tráfego da ONU em tempo real

*`04. Cek Utilisasi Bandwith Link ONT Real Time` ("Ver utilização de banda do link da ONT em tempo real").*

```text
! Mostra taxa de entrada/saída (Bps e pacotes por segundo) e % de uso da banda
show interface gpon-onu_1/2/5:5
```

**Saída:**

```text
ONU statistic:
   Input rate :               1411 Bps                9 pps
   Output rate:               1423 Bps                9 pps
   Input bandwidth throughput :0.0%
   Output bandwidth throughput: N/A
```

### 6.5 Ver detalhes, tempo online e histórico de quedas

*`05. Cek ONT Uptime dan History` ("Ver uptime e histórico da ONT").*

```text
! Mostra modelo, SN, distância, tempo online e as últimas 10 quedas com o motivo
show gpon onu detail-info gpon-onu_1/2/5:5
```

**Saída (resumida):**

```text
  Type:                ZTEG-F660
  Serial number:       ZTEGC1192DD7
  ONU Distance:        3540m            <- distância da ONU até a OLT
  Online Duration:     10h 42m 07s      <- tempo online desde a última conexão
------------------------------------------
       Authpass Time          OfflineTime             Cause
   1   2016-12-31 16:16:25    2017-01-04 03:34:37     DyingGasp   <- ONU desligada (falta de energia)
   5   2017-01-08 08:13:39    2017-01-10 10:42:57     LOS         <- problema físico (fibra)
  10   2017-03-29 01:30:18    0000-00-00 00:00:00                 <- conexão atual (ainda online)
```

### 6.6 Ver os MACs dos aparelhos ligados na ONU

*`06. Cek Mac Address Perangkat yang terkoneksi ke ONT` ("Ver MAC dos aparelhos conectados à ONT").*

```text
! Lista os endereços MAC aprendidos atrás da ONU, com VLAN e vport
show mac gpon onu gpon-onu_1/2/5:5
```

**Saída:**

```text
Mac address      Vlan   Type      Port                         Vc
6c3b.6b51.cc09   1402   Dynamic   gpon-onu_1/2/5:5          vport 1
```

### 6.7 Ver modelo e versão da ONU

*`07. Cek ONT Version` ("Ver versão da ONT").*

```text
! Mostra fabricante, versão de hardware, SN, modelo e capacidades da ONU
show gpon remote-onu equip gpon-onu_1/2/5:5
```

Campos úteis da saída: `Vendor ID` (fabricante), `Version` (versão), `EquipID` / `Model` (modelo, ex.: F620V5.0).

### 6.8 Ver o estado das portas LAN da ONU

*`08. Cek Status Port di ONT` ("Ver status das portas da ONT").*

```text
! Mostra cada porta Ethernet da ONU: velocidade, se está ativa e se está liberada
show gpon remote-onu interface eth gpon-onu_1/2/5:5
```

**Saída (resumida):**

```text
Interface:     eth_0/1
Speed status:  full-100     <- negociou 100 Mbps full-duplex (cabo conectado)
Operate status:enable       <- porta ativa; "disable" = sem cabo/sem link
Admin status:  unlock       <- deve estar "unlock" (liberada); "lock" = bloqueada
```

### 6.9 Ver a configuração interna da ONU

*`11. Cek Konfigurasi PON ONU` ("Ver configuração PON da ONU").*

```text
! Mostra a configuração enviada para dentro da ONU (seção pon-onu-mng)
show onu running config gpon-onu_1/2/11:8
! Forma abreviada
sho onu run con gpon-onu_1/4/1:2
```

**Saída:**

```text
pon-onu-mng gpon-onu_1/2/11:8
  service Internet-Customer1 gemport 1 vlan 671
  service OAM gemport 2 vlan 1450
  service Internet-Customer2 gemport 3 vlan 1490
  vlan port eth_0/1 mode tag vlan 671     <- porta LAN 1 em bridge na VLAN 671
  vlan port eth_0/3 mode tag vlan 1490    <- porta LAN 3 em bridge na VLAN 1490
```

### 6.10 Encontrar uma ONU pelo número de série

```text
! Procura em toda a OLT a posição da ONU com esse SN
sho gpon onu by sn ABCDEFGHIJ
```

**Saída:** `gpon-onu_1/4/1:2`

### 6.11 Ver o IP de gerência da ONU (modo roteador)

O exemplo usa o `ip-host 1`. Cada ONU pode ter até 4 IP-HOSTs de gerência.

```text
! Mostra IP, máscara, gateway, DNS e MAC obtidos pela ONU via DHCP
sho gpon remote-onu ip-host gpon-onu_1/4/1:2
```

Campos `CurIP`, `CurMask`, `CurGateway` = valores atuais recebidos por DHCP.

### 6.12 Exemplo completo de configuração (3 serviços em bridge)

```text
! Lado da OLT
sho run int gpon-onu_1/4/1:2
```

```text
interface gpon-onu_1/4/1:2
description IRONMAN
! Um único T-CONT compartilhado pelos 3 serviços
tcont 1 profile share
! 3 GEM ports (internet, vídeo, telefone), todas limitadas a 300m na descida
gemport 1 name ngenet unicast tcont 1 dir both
gemport 1 traffic-limit downstream 300m
gemport 2 name nontonfelm unicast tcont 1 dir both
gemport 2 traffic-limit downstream 300m
gemport 3 name tilpun unicast tcont 1 dir both
gemport 3 traffic-limit downstream 300m
! Cada vport leva uma VLAN: 212, 121 e 122
switchport mode hybrid vport 1
switchport vlan 212  tag vport 1
switchport mode hybrid vport 2
switchport vlan 121  tag vport 2
switchport mode hybrid vport 3
switchport vlan 122  tag vport 3
```

```text
! Lado da ONU
sho onu run con gpon-onu_1/4/1:2
```

```text
pon-onu-mng gpon-onu_1/4/1:2
! Flows 2 e 3 ligados ao switch interno da ONU
flow 2 switch switch_0/1
flow 3 switch switch_0/1
! Cada flow só aceita tráfego com a VLAN certa; descarta sem tag
flow mode 1 tag-filter vid-filter untag-filter discard
flow mode 2 tag-filter vid-filter untag-filter discard
flow mode 3 tag-filter vid-filter untag-filter discard
! VLAN de cada flow
flow 1 priority 0 vid 212
flow 2 priority 0 vid 121
flow 3 priority 0 vid 122
! Liga cada GEM port ao seu flow
gemport 1 flow 1
gemport 2 flow 2
gemport 3 flow 3
! Liga o switch interno ao ip-host 1 (gerência/roteamento)
switchport-bind switch_0/1 iphost 1
! ip-host 1 pega IP por DHCP e responde a ping/traceroute
ip-host 1 dhcp-enable true ping-response true traceroute-response true
! ip-host 1 só aceita a VLAN 212
vlan-filter-mode iphost 1 tag-filter vid-filter untag-filter discard
vlan-filter iphost 1 priority 0 vid 212
! LAN 2 na VLAN 121 e LAN 3 na VLAN 122
vlan port eth_0/2 mode tag vlan 121
vlan port eth_0/3 mode tag vlan 122
! LAN 2 e 3 em modo bridge: IP vem da rede, não da ONU
dhcp-ip ethuni eth_0/2 from-internet
dhcp-ip ethuni eth_0/3 from-internet
```

---

## 7. Ações na ONU/ONT (reboot, reset, portas, DHCP)

Todas começam igual: entrar no modo de configuração e depois no gerenciamento da ONU.

### 7.1 Reiniciar a ONU

*`09. Restart ONT`.*

```text
config t
! Entra no modo PON-ONU
pon-onu
! Seleciona a ONU
pon-onu-mng gpon-onu_1/2/5:5
! Reinicia a ONU (o cliente fica offline por alguns minutos)
reboot
```

### 7.2 Restaurar a ONU para o padrão de fábrica

```text
config t
pon-onu
pon-onu-mng gpon-onu_1/4/1:2
! Apaga as configurações internas da ONU (a OLT reenvia o que estiver em pon-onu-mng)
restore factory
```

### 7.3 Bloquear (desligar) uma porta LAN da ONU

*`10. Shutdown Port 1 di ONT` ("Desligar a porta 1 da ONT").*

```text
config t
pon-onu
pon-onu-mng gpon-onu_1/2/5:5
! Bloqueia a porta LAN 1
interface eth eth_0/1 state lock
```

Para a porta 3: `interface eth eth_0/3 state lock`.

### 7.4 Desbloquear uma porta LAN da ONU

```text
config t
pon-onu
pon-onu-mng gpon-onu_1/4/1:2
! Libera a porta LAN 3
interface eth eth_0/3 state unlock
```

### 7.5 Renovar o IP da ONU (release/renew DHCP)

```text
config t
pon-onu
pon-onu-mng gpon-onu_1/4/1:2
! Desliga o DHCP do ip-host 1 (libera o IP)
ip-host 1 dhcp-enable false ping-response false traceroute-response false
! Liga de novo (pede um IP novo)
ip-host 1 dhcp-enable true ping-response true traceroute-response true
```

---

## 8. Diagnóstico da OLT

### 8.1 Uptime e versão da OLT

```text
! Mostra a versão do sistema e há quanto tempo a OLT está ligada
show system-group
```

### 8.2 Placas instaladas

- **GTGO / GTGOE** = placa GPON de 8 portas (O = *octal*).
- **GTGH / GTGHG** = placa GPON de 16 portas (H = *hexa*).
- **SCXN** = placa de controle (uma `INSERVICE` ativa e outra `STANDBY` reserva).
- **HUTQ** = placa de uplink (4 portas).
- **PRWG** = placa de alimentação.

```text
! Lista todas as placas: tipo configurado, tipo real, nº de portas, versões e status
sho card
! Detalhes de uma placa específica (CPU, memória, versão, uptime da placa)
show card slotno 12
```

O status deve ser `INSERVICE` (em serviço).

### 8.3 CPU e memória

```text
! Uso de CPU (5 s, 1 min, 5 min) e memória de cada placa
show processor
```

### 8.4 Temperatura

```text
! Temperatura (°C) de cada slot
show temperature
```

### 8.5 Sinal óptico do uplink da OLT

Confira também se não há erros de CRC contando na interface de uplink.

```text
! Mostra o módulo óptico (SFP/XFP) do uplink 10G: fabricante, tipo, RxPower/TxPower e limites de alarme
sho int optical-module-info xgei_1/21/1
```

Compare `RxPower` com `RxPower-Upper` / `RxPower-Lower`: o valor precisa estar entre os dois.

### 8.6 Reiniciar uma placa

```text
! Reinicia a placa do slot 12 (todas as ONUs dessa placa caem até ela voltar)
reset-card slotno 12
```

### 8.7 Trocar a placa de controle ativa (swap)

Use como primeira tentativa quando a OLT apresentar comportamento anormal. Às vezes resolve, às vezes não.

```text
! Alterna a placa de controle ativa para a reserva (SCXN standby assume)
swap
```

### 8.8 VLANs

```text
! Resumo: quantas VLANs existem e quais são
sho vlan sum
! Detalhes de uma VLAN: nome e portas com/sem tag
sho vlan 111
```

> Dica do autor: para explorar outros comandos, digite `?` na CLI da OLT para ver as opções disponíveis.

---

## 9. Trocar o SN de uma ONU

*Original: `Change GPON ONU SN`. Útil quando o cliente troca de modem e você quer manter a mesma posição e configuração.*

```text
! Entra na ONU que vai receber o novo modem
interface gpon-onu_0/10/4:1
! Troca o número de série autorizado nessa posição
registration-method sn ZTEGXxXxX
```

---

## 10. Liberar acesso web da ONU pela WAN

*Original: `Enable Web WAN remote`.*

```text
conf t
! Substitua pelo nome da ONU, ex.: gpon-onu_1/1/1:1
pon-onu-mng gpon-onu_"INTERFACE_ALVO"

! Liga: permite acessar a página web da ONU pela WAN (regra 2)
security-mng 2 ingress-type wan mode permit state enable protocol web
! Desliga: bloqueia de novo o acesso web pela WAN
security-mng 2 ingress-type wan mode permit state disable protocol web
```

> **Atenção:** deixar a página da ONU aberta para a WAN expõe o equipamento. Prefira restringir por IP
> de origem (veja `start-src-ip` / `end-src-ip` na seção 12).

---

## 11. Modelo de configuração PPPoE (pon-onu-mng)

*Original: `Config PON-ONU Global PPPoE`.*

```text
! Configuração da ONU
pon-onu-mng gpon-onu_INTERFACE_ONU
  ! Serviço de internet na GEM port 1, VLAN 1200
  service HSI type internet gemport 1 cos 0 vlan 1200
  ! WAN 1 em PPPoE: a própria ONU faz a discagem com usuário e senha do cliente
  wan-ip 1 mode pppoe username USUARIO_PPPOE password SENHA_PPPOE vlan-profile PPPoE host 1
  ! Responde a ping e traceroute na WAN
  wan-ip 1 ping-response enable traceroute-response enable
  ! Entrega a internet para as LANs 1, 2, 3 e o SSID 1
  wan 1 ethuni 1,2,3 ssid 1 service internet host 1
exit
```

---

## 12. Modelo de perfil GPON

*Original: `GPON PROFILE`.*

**Tradução dos comentários originais:**
- Registro de ONU com relação de banda subida/descida 1:1.
- Perfil de T-CONT para todos (misto).
- Perfil de banda 10:X Mbps.
- Atualizado em 09/06/2021.

### 12.1 Lado da OLT

```text
interface gpon-onu_INTERFACE_GPON_ONU
  ! Padrão de nome: <código>_<ID do cliente>_<nome do cliente>
  name JDN_[IDCLIENTE]_[NOMECLIENTE]
  ! Descrição com zona, endereço, telefone, SN e data de autorização
  description zone_..._descr_..._[TELEFONE]_extid_[GPONSN]_authd_20210605
  ! T-CONT com perfil de subida de 10 Mbps
  tcont 1 profile SMARTOLT-10M-UP
  ! GEM port 1 no T-CONT 1
  gemport 1 unicast tcont 1 dir both
  ! Limite de descida de 10 Mbps
  gemport 1 traffic-limit downstream SMARTOLT-10M-DOWN
  ! vport 1 com tag na VLAN 1200
  switchport mode hybrid vport 1
  switchport vlan 1200  tag vport 1
!
```

### 12.2 Lado da ONU (ONU roteando com PPPoE)

```text
pon-onu-mng gpon-onu_INTERFACE_ONU
  ! Flow 1: só aceita a VLAN 1200, descarta tráfego sem tag
  flow mode 1 tag-filter vid-filter untag-filter discard
  flow 1 priority 0 vid 1200
  ! Liga a GEM port 1 ao flow 1
  gemport 1 flow 1
  ! Liga o switch interno ao ip-host 1 e à VEIP 1 (interface virtual da parte roteador)
  switchport-bind switch_0/1 iphost 1
  switchport-bind switch_0/1 veip 1
  ! PPPoE com NAT na própria ONU (modo roteador)
  pppoe 1 nat enable user [USUARIOPPPOE] password [SENHAPPPOE]
  ! ip-host 1 só aceita a VLAN 1200
  vlan-filter-mode iphost 1 tag-filter vid-filter untag-filter discard
  vlan-filter iphost 1 priority 0 vid 1200
  ! LANs 1 a 4 recebem IP do DHCP da própria ONU
  dhcp-ip ethuni eth_0/1 from-onu
  dhcp-ip ethuni eth_0/2 from-onu
  dhcp-ip ethuni eth_0/3 from-onu
  dhcp-ip ethuni eth_0/4 from-onu
  ! Regra 1: libera web/https vindo da faixa de gerência 10.115.0.1 a 10.115.0.255
  security-mng 1 state enable mode permit protocol web https
  security-mng 1 start-src-ip 10.115.0.1 end-src-ip 10.115.0.255
  ! Regra 998: libera web/https vindo da LAN (cliente acessa a página do modem)
  security-mng 998 state enable mode permit ingress-type lan protocol web https
  ! Regra 999: trata FTP, Telnet, SSH, SNMP e TR-069 vindos da LAN
  ! (sem "mode permit", a intenção é restringir esses protocolos pela LAN)
  security-mng 999 state enable ingress-type lan protocol ftp telnet ssh snmp tr069
!
```

---

## 13. Cadastro de tipos de ONU (onu-type)

*Original: `PON Config ONU-TYPE`.* Executar dentro de `conf t` -> `pon`.

O cadastro tem duas partes:

1. `onu-type <MODELO> gpon ...`: define o modelo e seus limites.
2. `onu-type-if <MODELO> <interface>`: declara cada porta física do modelo.

### 13.1 O que cada parâmetro faz

| Parâmetro | Significado |
|---|---|
| `description 4ETH,2POTS,WIFI` | Descrição livre do modelo (aqui: 4 portas Ethernet, 2 de telefone, Wi-Fi). |
| `max-tcont N` | Máximo de T-CONTs que a ONU suporta. |
| `max-gemport N` | Máximo de GEM ports. |
| `max-switch-perslot N` | Máximo de switches internos por slot. |
| `max-flow-perswitch N` | Máximo de flows por switch. |
| `max-iphost N` | Máximo de ip-hosts (WANs/IPs de gerência). |
| `service-mgmt-via-non-omci wifi enable` | Permite configurar o Wi-Fi por fora do OMCI. |
| `eth_0/N` | Porta Ethernet N. |
| `pots_0/N` | Porta de telefone N. |
| `wifi_0/N` | SSID N. |
| `rf_0/1` | Saída de TV a cabo (CATV). |

### 13.2 Exemplo comentado (um modelo)

```text
pon
  ! Cadastra o modelo "ZTE-F609"
  onu-type ZTE-F609 gpon description 4ETH,2POTS,WIFI
  onu-type ZTE-F609 gpon max-tcont 7
  onu-type ZTE-F609 gpon max-gemport 32
  onu-type ZTE-F609 gpon max-switch-perslot 8
  onu-type ZTE-F609 gpon max-flow-perswitch 32
  onu-type ZTE-F609 gpon max-iphost 5
  onu-type ZTE-F609 gpon service-mgmt-via-non-omci wifi enable
  ! Portas do modelo
  onu-type-if ZTE-F609 eth_0/1
  onu-type-if ZTE-F609 eth_0/2
  onu-type-if ZTE-F609 eth_0/3
  onu-type-if ZTE-F609 eth_0/4
  onu-type-if ZTE-F609 pots_0/1
  onu-type-if ZTE-F609 pots_0/2
  onu-type-if ZTE-F609 wifi_0/1
  onu-type-if ZTE-F609 wifi_0/2
  onu-type-if ZTE-F609 wifi_0/3
  onu-type-if ZTE-F609 wifi_0/4
exit
```

> Os modelos `OPEN_FIBERHOME`, `OPEN_HUAWEI`, `OPEN_NOKIA` e `OPEN_ZTE` são cadastros genéricos
> para ONUs de outros fabricantes (interoperabilidade).

### 13.3 Resumo dos modelos cadastrados

| Modelo | Descrição | max-tcont | max-gemport | switch/slot | flow/switch | max-iphost | Interfaces |
|---|---|---|---|---|---|---|---|
| HUAWEI-HG8245A | 4ETH,2POTS,WIFI | 40 | - | 32 | 200 | 5 | eth 1-4, pots 1-2, wifi 1-4 |
| HUAWEI-HG8245H | 4ETH,2POTS,WIFI | 40 | - | 32 | 200 | 5 | eth 1-4, pots 1-2, wifi 1-4 |
| HUAWEI-HG8245U | 4ETH,2POTS,WIFI | 40 | - | 32 | 200 | 5 | eth 1-4, pots 1-2, wifi 1-4 |
| OPEN_FIBERHOME | - | 40 | - | 32 | 200 | 5 | - |
| OPEN_HUAWEI | - | 40 | - | 32 | 200 | 5 | - |
| OPEN_NOKIA | - | 40 | - | 32 | 200 | 5 | - |
| OPEN_ZTE | - | 40 | - | 32 | 200 | 5 | eth 1-4, pots 1-2 |
| ZTE-F609 | 4ETH,2POTS,WIFI (Wi-Fi fora do OMCI) | 7 | 32 | 8 | 32 | 5 | eth 1-4, pots 1-2, wifi 1-4 |
| ZTE-F660 | 4ETH,2POTS,WIFI (Wi-Fi fora do OMCI) | 7 | 32 | 8 | 32 | 5 | eth 1-4, pots 1-2, wifi 1-4 |
| ZTEG-9806H | 1ETH | 40 | - | 32 | 200 | - | - |
| ZTEG-F600 | 4ETH | 40 | - | 32 | 200 | - | eth 1-4 |
| ZTEG-F609 | 4eth,2pots,4wifi | 40 | - | 32 | 200 | 5 | eth 1-4, pots 1-2, wifi 1-4 |
| ZTEG-F620 | 4ETH,2POTS | 40 | - | 32 | 200 | - | eth 1-4, pots 1-2 |
| ZTEG-F625 | 4ETH,2POTS,1CATV | 40 | - | 32 | 200 | - | eth 1-4, pots 1-2, rf 1 |
| ZTEG-F627 | 4ETH,2POTS | 40 | - | 32 | 200 | - | eth 1-4, pots 1-2 |
| ZTEG-F660 | 4ETH,2POTS,4WIFI | 40 | - | 32 | 200 | 5 | eth 1-4, pots 1-2, wifi 1-4 |
| ZTEG-F670 | 4ETH,2POTS,WIFI | - | - | 32 | 200 | 5 | eth 1-4, pots 1-2, wifi 1-8 |
| ZTEG-F820 | 24ETH,32POTS | 40 | - | 32 | 200 | 3 | eth 1-4 (no original só 4 listadas) |
| ZTEG-MSAG | 1ETH | 40 | - | 32 | 200 | - | - |
| ZXA10-F660 | 4ETH,2POTS,WIFI (Wi-Fi fora do OMCI) | 7 | 32 | 8 | 32 | 5 | (não listadas no original) |

### 13.4 Lista completa de comandos (como no original)

```text
pon
  onu-type HUAWEI-HG8245A gpon description 4ETH,2POTS,WIFI
  onu-type HUAWEI-HG8245A gpon max-tcont 40
  onu-type HUAWEI-HG8245A gpon max-switch-perslot 32
  onu-type HUAWEI-HG8245A gpon max-flow-perswitch 200
  onu-type HUAWEI-HG8245A gpon max-iphost 5
  onu-type HUAWEI-HG8245H gpon description 4ETH,2POTS,WIFI
  onu-type HUAWEI-HG8245H gpon max-tcont 40
  onu-type HUAWEI-HG8245H gpon max-switch-perslot 32
  onu-type HUAWEI-HG8245H gpon max-flow-perswitch 200
  onu-type HUAWEI-HG8245H gpon max-iphost 5
  onu-type HUAWEI-HG8245U gpon description 4ETH,2POTS,WIFI
  onu-type HUAWEI-HG8245U gpon max-tcont 40
  onu-type HUAWEI-HG8245U gpon max-switch-perslot 32
  onu-type HUAWEI-HG8245U gpon max-flow-perswitch 200
  onu-type HUAWEI-HG8245U gpon max-iphost 5
  onu-type OPEN_FIBERHOME gpon
  onu-type OPEN_FIBERHOME gpon max-tcont 40
  onu-type OPEN_FIBERHOME gpon max-switch-perslot 32
  onu-type OPEN_FIBERHOME gpon max-flow-perswitch 200
  onu-type OPEN_FIBERHOME gpon max-iphost 5
  onu-type OPEN_HUAWEI gpon
  onu-type OPEN_HUAWEI gpon max-tcont 40
  onu-type OPEN_HUAWEI gpon max-switch-perslot 32
  onu-type OPEN_HUAWEI gpon max-flow-perswitch 200
  onu-type OPEN_HUAWEI gpon max-iphost 5
  onu-type OPEN_NOKIA gpon
  onu-type OPEN_NOKIA gpon max-tcont 40
  onu-type OPEN_NOKIA gpon max-switch-perslot 32
  onu-type OPEN_NOKIA gpon max-flow-perswitch 200
  onu-type OPEN_NOKIA gpon max-iphost 5
  onu-type OPEN_ZTE gpon
  onu-type OPEN_ZTE gpon max-tcont 40
  onu-type OPEN_ZTE gpon max-switch-perslot 32
  onu-type OPEN_ZTE gpon max-flow-perswitch 200
  onu-type OPEN_ZTE gpon max-iphost 5
  onu-type ZTE-F609 gpon description 4ETH,2POTS,WIFI
  onu-type ZTE-F609 gpon max-tcont 7
  onu-type ZTE-F609 gpon max-gemport 32
  onu-type ZTE-F609 gpon max-switch-perslot 8
  onu-type ZTE-F609 gpon max-flow-perswitch 32
  onu-type ZTE-F609 gpon max-iphost 5
  onu-type ZTE-F609 gpon service-mgmt-via-non-omci wifi enable
  onu-type ZTE-F660 gpon description 4ETH,2POTS,WIFI
  onu-type ZTE-F660 gpon max-tcont 7
  onu-type ZTE-F660 gpon max-gemport 32
  onu-type ZTE-F660 gpon max-switch-perslot 8
  onu-type ZTE-F660 gpon max-flow-perswitch 32
  onu-type ZTE-F660 gpon max-iphost 5
  onu-type ZTE-F660 gpon service-mgmt-via-non-omci wifi enable
  onu-type ZTEG-9806H gpon description 1ETH
  onu-type ZTEG-9806H gpon max-tcont 40
  onu-type ZTEG-9806H gpon max-switch-perslot 32
  onu-type ZTEG-9806H gpon max-flow-perswitch 200
  onu-type ZTEG-F600 gpon description 4ETH
  onu-type ZTEG-F600 gpon max-tcont 40
  onu-type ZTEG-F600 gpon max-switch-perslot 32
  onu-type ZTEG-F600 gpon max-flow-perswitch 200
  onu-type ZTEG-F609 gpon description 4eth,2pots,4wifi
  onu-type ZTEG-F609 gpon max-tcont 40
  onu-type ZTEG-F609 gpon max-switch-perslot 32
  onu-type ZTEG-F609 gpon max-flow-perswitch 200
  onu-type ZTEG-F609 gpon max-iphost 5
  onu-type ZTEG-F620 gpon description 4ETH,2POTS
  onu-type ZTEG-F620 gpon max-tcont 40
  onu-type ZTEG-F620 gpon max-switch-perslot 32
  onu-type ZTEG-F620 gpon max-flow-perswitch 200
  onu-type ZTEG-F625 gpon description 4ETH,2POTS,1CATV
  onu-type ZTEG-F625 gpon max-tcont 40
  onu-type ZTEG-F625 gpon max-switch-perslot 32
  onu-type ZTEG-F625 gpon max-flow-perswitch 200
  onu-type ZTEG-F627 gpon description 4ETH,2POTS
  onu-type ZTEG-F627 gpon max-tcont 40
  onu-type ZTEG-F627 gpon max-switch-perslot 32
  onu-type ZTEG-F627 gpon max-flow-perswitch 200
  onu-type ZTEG-F660 gpon description 4ETH,2POTS,4WIFI
  onu-type ZTEG-F660 gpon max-tcont 40
  onu-type ZTEG-F660 gpon max-switch-perslot 32
  onu-type ZTEG-F660 gpon max-flow-perswitch 200
  onu-type ZTEG-F660 gpon max-iphost 5
  onu-type ZTEG-F670 gpon description 4ETH,2POTS,WIFI
  onu-type ZTEG-F670 gpon max-switch-perslot 32
  onu-type ZTEG-F670 gpon max-flow-perswitch 200
  onu-type ZTEG-F670 gpon max-iphost 5
  onu-type ZTEG-F820 gpon description 24ETH,32POTS
  onu-type ZTEG-F820 gpon max-tcont 40
  onu-type ZTEG-F820 gpon max-switch-perslot 32
  onu-type ZTEG-F820 gpon max-flow-perswitch 200
  onu-type ZTEG-F820 gpon max-iphost 3
  onu-type ZTEG-MSAG gpon description 1ETH
  onu-type ZTEG-MSAG gpon max-tcont 40
  onu-type ZTEG-MSAG gpon max-switch-perslot 32
  onu-type ZTEG-MSAG gpon max-flow-perswitch 200
  onu-type ZXA10-F660 gpon description 4ETH,2POTS,WIFI
  onu-type ZXA10-F660 gpon max-tcont 7
  onu-type ZXA10-F660 gpon max-gemport 32
  onu-type ZXA10-F660 gpon max-switch-perslot 8
  onu-type ZXA10-F660 gpon max-flow-perswitch 32
  onu-type ZXA10-F660 gpon max-iphost 5
  onu-type ZXA10-F660 gpon service-mgmt-via-non-omci wifi enable
  onu-type-if HUAWEI-HG8245A eth_0/1
  onu-type-if HUAWEI-HG8245A eth_0/2
  onu-type-if HUAWEI-HG8245A eth_0/3
  onu-type-if HUAWEI-HG8245A eth_0/4
  onu-type-if HUAWEI-HG8245A pots_0/1
  onu-type-if HUAWEI-HG8245A pots_0/2
  onu-type-if HUAWEI-HG8245A wifi_0/1
  onu-type-if HUAWEI-HG8245A wifi_0/2
  onu-type-if HUAWEI-HG8245A wifi_0/3
  onu-type-if HUAWEI-HG8245A wifi_0/4
  onu-type-if HUAWEI-HG8245H eth_0/1
  onu-type-if HUAWEI-HG8245H eth_0/2
  onu-type-if HUAWEI-HG8245H eth_0/3
  onu-type-if HUAWEI-HG8245H eth_0/4
  onu-type-if HUAWEI-HG8245H pots_0/1
  onu-type-if HUAWEI-HG8245H pots_0/2
  onu-type-if HUAWEI-HG8245H wifi_0/1
  onu-type-if HUAWEI-HG8245H wifi_0/2
  onu-type-if HUAWEI-HG8245H wifi_0/3
  onu-type-if HUAWEI-HG8245H wifi_0/4
  onu-type-if HUAWEI-HG8245U eth_0/1
  onu-type-if HUAWEI-HG8245U eth_0/2
  onu-type-if HUAWEI-HG8245U eth_0/3
  onu-type-if HUAWEI-HG8245U eth_0/4
  onu-type-if HUAWEI-HG8245U pots_0/1
  onu-type-if HUAWEI-HG8245U pots_0/2
  onu-type-if HUAWEI-HG8245U wifi_0/1
  onu-type-if HUAWEI-HG8245U wifi_0/2
  onu-type-if HUAWEI-HG8245U wifi_0/3
  onu-type-if HUAWEI-HG8245U wifi_0/4
  onu-type-if OPEN_ZTE eth_0/1
  onu-type-if OPEN_ZTE eth_0/2
  onu-type-if OPEN_ZTE eth_0/3
  onu-type-if OPEN_ZTE eth_0/4
  onu-type-if OPEN_ZTE pots_0/1
  onu-type-if OPEN_ZTE pots_0/2
  onu-type-if ZTE-F609 eth_0/1
  onu-type-if ZTE-F609 eth_0/2
  onu-type-if ZTE-F609 eth_0/3
  onu-type-if ZTE-F609 eth_0/4
  onu-type-if ZTE-F609 pots_0/1
  onu-type-if ZTE-F609 pots_0/2
  onu-type-if ZTE-F609 wifi_0/1
  onu-type-if ZTE-F609 wifi_0/2
  onu-type-if ZTE-F609 wifi_0/3
  onu-type-if ZTE-F609 wifi_0/4
  onu-type-if ZTE-F660 eth_0/1
  onu-type-if ZTE-F660 eth_0/2
  onu-type-if ZTE-F660 eth_0/3
  onu-type-if ZTE-F660 eth_0/4
  onu-type-if ZTE-F660 pots_0/1
  onu-type-if ZTE-F660 pots_0/2
  onu-type-if ZTE-F660 wifi_0/1
  onu-type-if ZTE-F660 wifi_0/2
  onu-type-if ZTE-F660 wifi_0/3
  onu-type-if ZTE-F660 wifi_0/4
  onu-type-if ZTEG-F600 eth_0/1
  onu-type-if ZTEG-F600 eth_0/2
  onu-type-if ZTEG-F600 eth_0/3
  onu-type-if ZTEG-F600 eth_0/4
  onu-type-if ZTEG-F609 eth_0/1
  onu-type-if ZTEG-F609 eth_0/2
  onu-type-if ZTEG-F609 eth_0/3
  onu-type-if ZTEG-F609 eth_0/4
  onu-type-if ZTEG-F609 pots_0/1
  onu-type-if ZTEG-F609 pots_0/2
  onu-type-if ZTEG-F609 wifi_0/1
  onu-type-if ZTEG-F609 wifi_0/2
  onu-type-if ZTEG-F609 wifi_0/3
  onu-type-if ZTEG-F609 wifi_0/4
  onu-type-if ZTEG-F620 eth_0/1
  onu-type-if ZTEG-F620 eth_0/2
  onu-type-if ZTEG-F620 eth_0/3
  onu-type-if ZTEG-F620 eth_0/4
  onu-type-if ZTEG-F620 pots_0/1
  onu-type-if ZTEG-F620 pots_0/2
  onu-type-if ZTEG-F625 eth_0/1
  onu-type-if ZTEG-F625 eth_0/2
  onu-type-if ZTEG-F625 eth_0/3
  onu-type-if ZTEG-F625 eth_0/4
  onu-type-if ZTEG-F625 pots_0/1
  onu-type-if ZTEG-F625 pots_0/2
  onu-type-if ZTEG-F625 rf_0/1
  onu-type-if ZTEG-F627 eth_0/1
  onu-type-if ZTEG-F627 eth_0/2
  onu-type-if ZTEG-F627 eth_0/3
  onu-type-if ZTEG-F627 eth_0/4
  onu-type-if ZTEG-F627 pots_0/1
  onu-type-if ZTEG-F627 pots_0/2
  onu-type-if ZTEG-F660 eth_0/1
  onu-type-if ZTEG-F660 eth_0/2
  onu-type-if ZTEG-F660 eth_0/3
  onu-type-if ZTEG-F660 eth_0/4
  onu-type-if ZTEG-F660 pots_0/1
  onu-type-if ZTEG-F660 pots_0/2
  onu-type-if ZTEG-F660 wifi_0/1
  onu-type-if ZTEG-F660 wifi_0/2
  onu-type-if ZTEG-F660 wifi_0/3
  onu-type-if ZTEG-F660 wifi_0/4
  onu-type-if ZTEG-F670 eth_0/1
  onu-type-if ZTEG-F670 eth_0/2
  onu-type-if ZTEG-F670 eth_0/3
  onu-type-if ZTEG-F670 eth_0/4
  onu-type-if ZTEG-F670 pots_0/1
  onu-type-if ZTEG-F670 pots_0/2
  onu-type-if ZTEG-F670 wifi_0/1
  onu-type-if ZTEG-F670 wifi_0/2
  onu-type-if ZTEG-F670 wifi_0/3
  onu-type-if ZTEG-F670 wifi_0/4
  onu-type-if ZTEG-F670 wifi_0/5
  onu-type-if ZTEG-F670 wifi_0/6
  onu-type-if ZTEG-F670 wifi_0/7
  onu-type-if ZTEG-F670 wifi_0/8
  onu-type-if ZTEG-F820 eth_0/1
  onu-type-if ZTEG-F820 eth_0/2
  onu-type-if ZTEG-F820 eth_0/3
  onu-type-if ZTEG-F820 eth_0/4
exit
```

---

## 14. MikroTik: Load Balance (PCC) + Failover

*Original: `Mikrotik LoadBalance FailOver`.*

**Cenário:** MikroTik com pelo menos 3 interfaces:

| Interface | Ligada a | IP | Gateway |
|---|---|---|---|
| `ether1-wan1` | Provedor A | 192.168.102.2/24 | 192.168.102.1 |
| `ether2-wan2` | Provedor B | 192.168.230.2/24 | 192.168.230.1 |
| `ether3-lan` | Rede local | 172.16.2.1/24 | - |

```bash
# 1) Define os IPs de todas as interfaces
/ip address
add address=192.168.102.2/24 interface=ether1-wan1 comment="WAN ISP A"
add address=192.168.230.2/24 interface=ether2-wan2 comment="WAN ISP B"
add address=172.16.2.1/24 interface=ether3-lan comment="LAN"

# 2) Marca as conexões que ENTRAM por cada provedor
#    (para que a resposta saia pelo mesmo provedor por onde chegou)
/ip firewall mangle
add chain=input in-interface=ether1-wan1 action=mark-connection new-connection-mark=traffic-wan1
add chain=input in-interface=ether2-wan2 action=mark-connection new-connection-mark=traffic-wan2

# 3) Tráfego gerado pelo próprio roteador: manda pelo mesmo provedor da conexão
add chain=output connection-mark=traffic-wan1 action=mark-routing new-routing-mark=to-wan1
add chain=output connection-mark=traffic-wan2 action=mark-routing new-routing-mark=to-wan2

# 4) Tráfego da LAN destinado às redes diretamente conectadas das WANs:
#    aceita sem marcar (não entra no balanceamento)
add chain=prerouting dst-address=192.168.102.0/24 action=accept in-interface=ether3-lan
add chain=prerouting dst-address=192.168.230.0/24 action=accept in-interface=ether3-lan

# 5) PCC: divide as conexões da LAN em 2 grupos pelo hash de
#    IP de origem/destino + portas. "dst-address-type=!local" ignora o tráfego
#    que vai para o próprio roteador.
#    Grupo 0 -> provedor A; grupo 1 -> provedor B
add chain=prerouting dst-address-type=!local in-interface=ether3-lan per-connection-classifier=both-addresses-and-ports:2/0 action=mark-connection new-connection-mark=traffic-wan1 passthrough=yes
add chain=prerouting dst-address-type=!local in-interface=ether3-lan per-connection-classifier=both-addresses-and-ports:2/1 action=mark-connection new-connection-mark=traffic-wan2 passthrough=yes

# 6) Converte a marca de conexão em marca de rota (define o gateway de saída)
add chain=prerouting connection-mark=traffic-wan1 in-interface=ether3-lan action=mark-routing new-routing-mark=to-wan1
add chain=prerouting connection-mark=traffic-wan2 in-interface=ether3-lan action=mark-routing new-routing-mark=to-wan2

# 7) Rotas para cada provedor, usadas pelas marcas de rota.
#    check-gateway=ping desativa a rota se o gateway parar de responder
/ip route
add dst-address=0.0.0.0/0 gateway=192.168.102.1 routing-mark=to-wan1 check-gateway=ping
add dst-address=0.0.0.0/0 gateway=192.168.230.1 routing-mark=to-wan2 check-gateway=ping

# 8) Failover: rotas padrão sem marca. A de menor distance (provedor A) é a principal;
#    se cair, a de distance 2 (provedor B) assume
add dst-address=0.0.0.0/0 gateway=192.168.102.1 distance=1 check-gateway=ping
add dst-address=0.0.0.0/0 gateway=192.168.230.1 distance=2 check-gateway=ping

# 9) NAT (masquerade): troca o IP da LAN pelo IP da WAN por onde o tráfego sai
/ip firewall nat
add chain=srcnat out-interface=ether1-wan1 action=masquerade
add chain=srcnat out-interface=ether2-wan2 action=masquerade
```

**Tradução da conclusão:** com essa configuração funcionando, se um dos provedores cair (o ping para o
gateway dele não responder), a internet não para, porque o tráfego passa pelo outro link. Os downloads
também podem terminar mais rápido, porque todos os links são usados ao mesmo tempo.

> **Correções em relação ao original:**
> - No original, `both-addresses-and-ports` tinha um caractere invisível (hífen suave) que faz o
>   comando falhar ao colar. Aqui foi corrigido.
> - No original, as regras de PCC estavam quebradas em duas linhas (`new-` / `connection-mark`).
>   Aqui estão em uma linha só.
> - Em RouterOS v7, `routing-mark` nas rotas foi substituído por tabelas de roteamento
>   (`/routing table add name=to-wan1 fib` e `routing-table=to-wan1` na rota). O exemplo acima é de RouterOS v6.

---

## 15. Glossário

| Termo | Significado |
|---|---|
| **LOS** | *Loss Of Signal*: a OLT não recebe sinal da ONU (problema físico: fibra, conector). |
| **LOSi** | LOS de uma ONU específica (*LOS of ONU i*). |
| **DyingGasp** | Aviso enviado pela ONU ao perder energia (desligada da tomada). |
| **OMCI** | Canal de gerência entre OLT e ONU. `OMCC State: enable` = gerência funcionando. |
| **SIR / PIR** | Banda garantida (*Sustained*) / banda máxima (*Peak*). |
| **DBA** | Alocação dinâmica de banda de subida. |
| **Bridge** (`from-internet`) | A ONU só repassa; o IP do aparelho vem da rede do provedor. |
| **Router** (`from-onu`) | A ONU faz NAT/DHCP e entrega IP para a LAN. |
| **VEIP** | Interface virtual que liga o lado GPON à parte roteador da ONU. |
| **NetNumen** | Software de gerência de rede da ZTE. |
| **PCC** | *Per Connection Classifier* do MikroTik: divide conexões entre links. |

---

## 16. Observações e cuidados

- **Sempre grave** a configuração com `write` depois de alterar a OLT.
- **SNMP `public` com `rw`** permite alterar a OLT por SNMP; troque a comunidade e restrinja por IP.
- **Wi-Fi `open-system`** deixa a rede sem senha; use WPA2 em produção.
- **`reset-card` e `swap`** derrubam clientes; use em janela de manutenção.
- **`restore factory`** apaga a configuração interna da ONU.
- Os nomes, SNs, MACs, IPs e senhas dos exemplos são fictícios ou do autor original; troque pelos da sua rede.
- Alguns comandos variam conforme a versão de firmware da OLT (C300 x C320, V1.x x V2.x).
  Em caso de erro, use `?` para ver a sintaxe aceita.

---

## 17. Mapa dos arquivos originais

| Arquivo original (indonésio) | Tradução | Seção |
|---|---|---|
| `00. Config Awal OLT` | Configuração inicial da OLT | 2, 3, 4, 5 |
| `00. Perintah Dasar OLT` | Comandos básicos da OLT | 6, 7, 8 |
| `01. Cek Detail Config di Interface ke arah ONT` | Ver configuração da interface em direção à ONT | 6.1 |
| `02. Cek Status Interface ONT` | Ver status da interface da ONT | 6.2 |
| `03. Cek Nilai Optik ONT` | Ver valores ópticos da ONT | 6.3 |
| `04. Cek Utilisasi Bandwith Link ONT Real Time` | Ver uso de banda da ONT em tempo real | 6.4 |
| `05. Cek ONT Uptime dan History` | Ver uptime e histórico da ONT | 6.5 |
| `06. Cek Mac Address Perangkat yang terkoneksi ke ONT` | Ver MAC dos aparelhos conectados à ONT | 6.6 |
| `07. Cek ONT Version` | Ver versão da ONT | 6.7 |
| `08. Cek Status Port di ONT` | Ver status das portas da ONT | 6.8 |
| `09. Restart ONT` | Reiniciar a ONT | 7.1 |
| `10. Shutdown Port 1 di ONT` | Desligar a porta 1 da ONT | 7.3 |
| `11. Cek Konfigurasi PON ONU` | Ver configuração PON da ONU | 6.9 |
| `12. Cek Onu Baru atau Belum Terdaftar` | Ver ONU nova ou não registrada | 5.1 |
| `Change GPON ONU SN` | Trocar SN da ONU | 9 |
| `Config PON-ONU Global PPPoE` | Configuração PPPoE da ONU | 11 |
| `Daftar ONU Baru (UNCFG)` | Registrar ONU nova | 5.2 |
| `Enable Web WAN remote` | Liberar acesso web pela WAN | 10 |
| `GPON PROFILE` | Perfil GPON | 12 |
| `Mikrotik LoadBalance FailOver` | MikroTik balanceamento + failover | 14 |
| `PON Config ONU-TYPE` | Cadastro de tipos de ONU | 13 |
| `README.md` | Título do repositório | - |
