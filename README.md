# Super Tech | Rede empresarial no Cisco Packet Tracer

**96 equipamentos finais · 80 computadores · 8 servidores · 8 impressoras**

Neste laboratório, planeei uma rede em estrela para ligar os quatro departamentos da Super Tech. Cada departamento tem 24 equipamentos, distribuídos por duas VLANs. O objetivo é praticar o cálculo de sub-redes, configurar as portas dos switches e comparar a atribuição manual de endereços com o DHCP.

As duas primeiras secções descrevem o plano pedido no enunciado. A terceira mostra como adaptar a cablagem e os identificadores das VLANs para interligar os switches.

## 1. Plano de endereçamento IPv4

Escolhi a rede privada `192.168.10.0/24`, da antiga classe C. Cada departamento recebe um bloco `/27` com a máscara `255.255.255.224`.

| Departamento | Sub-rede | Primeiro IP válido | Último IP válido | Broadcast | PCs e impressoras |
| --- | --- | --- | --- | --- | --- |
| Engenharia | `192.168.10.0/27` | `192.168.10.1` | `192.168.10.30` | `192.168.10.31` | Estático |
| Compras | `192.168.10.32/27` | `192.168.10.33` | `192.168.10.62` | `192.168.10.63` | DHCP |
| TI Interno | `192.168.10.64/27` | `192.168.10.65` | `192.168.10.94` | `192.168.10.95` | Estático |
| Infraestrutura | `192.168.10.96/27` | `192.168.10.97` | `192.168.10.126` | `192.168.10.127` | DHCP |

### Como se chega ao /27?

O último octeto da máscara, `224`, corresponde a `11100000` em binário. Os primeiros três octetos têm 24 bits de rede. Os três bits a 1 do último octeto completam os **27 bits de rede**.

- Sobram 5 bits para os hosts. Cada bloco tem `2⁵ = 32` endereços.
- O primeiro endereço identifica a rede e o último é o broadcast. Sobram **30 endereços utilizáveis**, dos quais 24 ficam ocupados.
- O salto entre sub-redes é `256 − 224 = 32`. Por isso, os blocos começam em `.0`, `.32`, `.64` e `.96`.

Em Compras, por exemplo, `.32` identifica a rede, `.33` pertence ao primeiro servidor e `.63` é o broadcast. O departamento seguinte começa em `.64`.

## 2. Distribuição das portas e das VLANs

O enunciado prevê um Cisco Catalyst **2950-24** por departamento. A distribuição pedida repete-se nos quatro switches.

| Grupo no enunciado | Portas dos 10 PCs | Impressora | Servidor | Total |
| --- | --- | --- | --- | ---: |
| VLAN 1 (grupo A) | `Fa0/1` a `Fa0/10` | `Fa0/11` | `Fa0/12` | 12 |
| VLAN 2 (grupo B) | `Fa0/13` a `Fa0/22` | `Fa0/23` | `Fa0/24` | 12 |

**O que acontece se um PC da Engenharia tentar contactar o outro grupo?** O PC `.2` considera que o servidor `.17` pertence à sua rede `/27` e envia um pedido ARP para descobrir o endereço MAC do servidor. Como o pedido fica na VLAN de origem, o servidor da outra VLAN não o recebe. Neste cenário, a comunicação fica limitada a cada grupo.

## 3. Montagem em estrela com o 2950-24

As 24 portas do 2950-24 ficam ocupadas na distribuição original. Para interligar os quatro switches, proponho acrescentar um quinto 2950-24 no centro da estrela e ligar-lhe o **servidor B de cada departamento**. Assim, a porta `Fa0/24` de cada switch departamental fica disponível para a ligação ao centro. Cada grupo mantém 12 equipamentos.

```mermaid
flowchart TB
    C["SW-CENTRAL"]
    C ---|"Fa0/1"| E["Engenharia"]
    C ---|"Fa0/2"| P["Compras"]
    C ---|"Fa0/3"| T["TI Interno"]
    C ---|"Fa0/4"| I["Infraestrutura"]
    C ---|"Fa0/5 a Fa0/8"| S["4 servidores B"]
    E --- EA["VLANs 11 e 12"]
    P --- PA["VLANs 21 e 22"]
    T --- TA["VLANs 31 e 32"]
    I --- IA["VLANs 41 e 42"]
```

Na montagem interligada, cada grupo recebe um identificador de VLAN próprio. Se todos os switches transportassem as VLANs 1 e 2 pelas ligações ao centro, um PC de Compras poderia receber um IP do servidor DHCP de Infraestrutura.

| Switch | VLAN A | VLAN B | Destino de `Fa0/24` | Servidor B no switch central |
| --- | ---: | ---: | --- | --- |
| `SW-ENG` | 11 | 12 | `SW-CENTRAL Fa0/1` | `Fa0/5` na VLAN 12 |
| `SW-COM` | 21 | 22 | `SW-CENTRAL Fa0/2` | `Fa0/6` na VLAN 22 |
| `SW-TI` | 31 | 32 | `SW-CENTRAL Fa0/3` | `Fa0/7` na VLAN 32 |
| `SW-INF` | 41 | 42 | `SW-CENTRAL Fa0/4` | `Fa0/8` na VLAN 42 |

1. No Packet Tracer, coloca os cinco switches e liga cada departamento ao central conforme a tabela. Usa a seleção automática de cabos.
2. Em cada switch departamental, cria as duas VLANs. Configura `Fa0/1–12` em modo de acesso na VLAN A e `Fa0/13–23` na VLAN B.
3. No switch central, cria as oito VLANs. Configura as portas `Fa0/5–8` em modo de acesso, cada uma na VLAN B indicada.
4. Configura as duas extremidades de cada ligação entre switches em modo *trunk*. Permite apenas o par de VLANs do respetivo departamento.

Se for obrigatório manter os 24 equipamentos ligados diretamente ao switch do departamento, uma alternativa é usar o **2950T-24**, caso esteja disponível e seja permitida a troca de modelo. As duas portas Gigabit adicionais permitem ligar o switch ao centro sem ocupar a `Fa0/24`.

<details>
<summary><strong>Exemplo de configuração no IOS para Compras</strong></summary>

No `SW-COM`, configura os dois grupos de portas e a ligação ao centro.

```text
enable
configure terminal
vlan 21
exit
vlan 22
exit
interface range fastEthernet 0/1 - 12
 switchport mode access
 switchport access vlan 21
exit
interface range fastEthernet 0/13 - 23
 switchport mode access
 switchport access vlan 22
exit
interface fastEthernet 0/24
 switchport mode trunk
 switchport trunk allowed vlan 21,22
end
copy running-config startup-config
```

No `SW-CENTRAL`, configura a outra ponta do enlace e a porta do servidor B de Compras.

```text
enable
configure terminal
vlan 21
exit
vlan 22
exit
interface fastEthernet 0/2
 switchport mode trunk
 switchport trunk allowed vlan 21,22
exit
interface fastEthernet 0/6
 switchport mode access
 switchport access vlan 22
end
copy running-config startup-config
```

| Comando | Função e resultado |
| --- | --- |
| `enable` e `configure terminal` | Entram no modo privilegiado e depois na configuração global do switch. |
| `vlan 21` ou `vlan 22` | Cria a VLAN indicada ou abre a sua configuração se já existir. |
| `interface range fastEthernet 0/1 - 12` | Seleciona as portas 1 a 12 para receberem a mesma configuração. O segundo intervalo seleciona as portas 13 a 23. |
| `interface fastEthernet 0/24` | Seleciona uma única porta. No central, `0/2` liga a Compras e `0/6` liga ao servidor B. |
| `switchport mode access` e `switchport access vlan 22` | Configuram uma porta para um equipamento final e associam-na à VLAN indicada, neste caso a 22. |
| `switchport mode trunk` e `switchport trunk allowed vlan 21,22` | Ativam o transporte de várias VLANs entre switches e limitam o tráfego de utilizadores às VLANs 21 e 22. |
| `exit` e `end` | O primeiro recua um nível de configuração. O segundo regressa ao modo privilegiado. |
| `copy running-config startup-config` | Guarda a configuração ativa para o próximo arranque. Carrega em Enter para aceitar o nome de destino sugerido. |

Repete o exemplo para os restantes departamentos, substituindo os IDs das VLANs e as portas do switch central pelos valores da tabela.

</details>

## 4. Configuração dos equipamentos

Cada servidor tem um IP fixo. O servidor A recebe o primeiro endereço utilizável de cada `/27`. Reservei a segunda metade do bloco para o grupo B, o que facilita uma futura divisão em duas sub-redes. A tabela mostra apenas o último octeto. Por exemplo, `.17` significa `192.168.10.17`.

| Departamento | Grupo | Servidor | 10 PCs | Impressora |
| --- | :---: | --- | --- | --- |
| Engenharia | A | `.1` | `.2–.11` | `.12` |
| Engenharia | B | `.17` | `.18–.27` | `.28` |
| Compras | A | `.33` | DHCP | DHCP |
| Compras | B | `.49` | DHCP | DHCP |
| TI Interno | A | `.65` | `.66–.75` | `.76` |
| TI Interno | B | `.81` | `.82–.91` | `.92` |
| Infraestrutura | A | `.97` | DHCP | DHCP |
| Infraestrutura | B | `.113` | DHCP | DHCP |

**Endereços estáticos.** Nos PCs e servidores, abre **Desktop → IP Configuration → Static**. Nas impressoras, abre **Config → FastEthernet0**. Introduz o IP e a máscara `255.255.255.224`. Deixa o gateway por configurar, pois os testes são locais.

**Endereços dinâmicos.** Em Compras e Infraestrutura, cada VLAN tem um servidor DHCP próprio. O pedido inicial de um cliente fica dentro da respetiva VLAN. Cada servidor distribui 11 endereços, um para cada PC e um para a impressora.

| Servidor DHCP | VLAN | IP inicial | IP final | Máximo de clientes |
| --- | ---: | --- | --- | ---: |
| Compras A | 21 | `192.168.10.34` | `192.168.10.44` | 11 |
| Compras B | 22 | `192.168.10.50` | `192.168.10.60` | 11 |
| Infraestrutura A | 41 | `192.168.10.98` | `192.168.10.108` | 11 |
| Infraestrutura B | 42 | `192.168.10.114` | `192.168.10.124` | 11 |

1. Em cada um dos quatro servidores, abre **Services → DHCP** e seleciona **On**.
2. Configura um único intervalo por servidor. Preenche **Start IP Address**, **Subnet Mask** e **Maximum Number of Users** com o IP inicial da tabela, `255.255.255.224` e `11`. Guarda a configuração.
3. Seleciona **DHCP** nos PCs e nas impressoras destes dois departamentos. A ordem dos pedidos determina o IP que cada cliente recebe.

## 5. Testes no Packet Tracer

Executa os comandos dos switches em modo privilegiado. Nos PCs, abre **Desktop → Command Prompt**. O comando `ipconfig` mostra a configuração IPv4 e o `ping` envia pedidos de eco ao IP indicado para testar a comunicação.

| Onde testar | Comando | Resultado esperado |
| --- | --- | --- |
| `SW-COM` | `show vlan brief` | Lista as VLANs de acesso. As portas 1 a 12 pertencem à VLAN 21 e as portas 13 a 23 à VLAN 22. |
| `SW-CENTRAL` | `show interfaces trunk` | Mostra as ligações em modo trunk e as VLANs permitidas. A porta `Fa0/2` deve transportar as VLANs 21 e 22. |
| PC de Engenharia `.2` | `ping 192.168.10.1` | O servidor A responde na mesma VLAN. |
| PC de TI Interno `.82` | `ping 192.168.10.92` | A impressora B responde na VLAN 32. |
| PC de Compras B | `ipconfig` | O cliente recebe um IP entre `.50` e `.60` com a máscara `/27`. |
| Mesmo PC de Compras B | `ping 192.168.10.49` | O servidor B responde através da ligação ao switch central. |
| PC de Infraestrutura A | `ipconfig` | O endereço fica entre `.98` e `.108`, fora dos intervalos de Compras. |
| PC de Engenharia `.2` | `ping 192.168.10.17` | Não há resposta. O destino pertence à outra VLAN do departamento. |

Para observar o isolamento, muda para **Simulation**, filtra por **ARP** e repete o último teste. Acompanha o pedido enviado pelo PC `.2` e verifica se chega ao servidor `.17`.

### Se for necessário comunicar entre VLANs

É possível dividir cada bloco `/27` em duas sub-redes `/28`, uma por VLAN, com a máscara `255.255.255.240`. Cada uma oferece 14 IPs utilizáveis para 12 equipamentos, um gateway e uma reserva. Em Engenharia, seriam `192.168.10.0/28` e `192.168.10.16/28`. A escolha de `.1` e `.17` para os servidores permite conservar os IPs da tabela.

Essa alteração exige atualizar as máscaras nos equipamentos e nos serviços DHCP, configurar os gateways e acrescentar um router ou switch de camada 3. O plano principal mantém o `/27` pedido no enunciado.

## Referências

- [Cisco Catalyst 2950 — modelos e portas disponíveis](https://www.cisco.com/web/ANZ/cpp/refguide/hview/switch/2950.html)
- [Cisco — segmentação e encaminhamento entre VLANs](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/lanswitch/configuration/15-s/lsw-15-s-book/lsw-vlan-cfg-rtg.pdf)
- [Cisco Networking Academy — criar uma rede simples no Packet Tracer](https://contenthub.netacad.com/legacy/I2IoT/2.0/pt/course/files/1.1.2.5%20Packet%20Tracer%20-%20Create%20a%20Simple%20%20Network%20Using%20Packet%20Tracer.pdf)
