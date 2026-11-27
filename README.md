# AVALIAÇÃO 07 – Configurações de VLANs tipo TRUNK

## 1. Identificação

- **Curso:** Curso Superior de Tecnologia em Redes de Computadores
- **Disciplina:** Comutação de Redes Locais
- **Atividade:** Avaliação 07 – Configurações de VLANs tipo TRUNK
- **Ferramenta utilizada:** Cisco Packet Tracer

## 2. Objetivo da atividade

A atividade tem como objetivo configurar enlaces do tipo TRUNK entre os switches da rede hierárquica, permitindo a comunicação e a passagem de diferentes VLANs pelo mesmo enlace.

Foi utilizada a topologia desenvolvida na avaliação anterior, aproveitando os equipamentos e as conexões já existentes.

## 3. Configuração do switch ACESSO1

Inicialmente, foi realizada a identificação das interfaces conectadas ao switch ACESSO1 por meio do comando:

```bash
enable
show cdp neighbors
```

O resultado permitiu identificar a conexão entre o switch ACESSO1 e o switch DIST0.

### 3.1 Identificação da conexão

| Equipamento | Interface |
|---|---|
| ACESSO1 | FastEthernet 0/1 |
| DIST0 | GigabitEthernet 1/0/1 |

A interface FastEthernet 0/1 do ACESSO1 foi identificada como a porta utilizada para a comunicação com o switch de distribuição DIST0.

### 3.2 Configuração do modo TRUNK

Após identificar a interface de interligação, foram executados os seguintes comandos no ACESSO1:

```bash
enable
configure terminal
interface fastEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20
no shutdown
exit
end
```

A configuração foi realizada para permitir o tráfego das VLANs 10 e 20 pelo enlace entre os switches.

### 3.3 Verificação da configuração

Para verificar se a configuração foi aplicada corretamente, foi utilizado o comando:

```bash
show interfaces trunk
```

O resultado apresentou as seguintes informações:

| Parâmetro | Resultado |
|---|---|
| Porta | Fa0/1 |
| Modo | Trunk |
| Encapsulamento | IEEE 802.1Q |
| Status | Trunking |
| VLAN nativa | 1 |
| VLANs permitidas | 10 e 20 |
| VLANs ativas | 10 e 20 |

A verificação confirmou que a interface Fa0/1 está operando em modo TRUNK, permitindo a passagem das VLANs 10 e 20.

A VLAN nativa permaneceu configurada como VLAN 1, sem alterações.

## 4. Resultado obtido

A configuração do switch ACESSO1 foi realizada com sucesso. O enlace entre o ACESSO1 e o DIST0 está configurado no modo TRUNK, utilizando o padrão IEEE 802.1Q e permitindo o tráfego das VLANs 10 e 20.

As portas destinadas aos dispositivos finais permaneceram configuradas como ACCESS, sem alterações.

## 5. Etapas seguintes

As próximas etapas da atividade consistem em:

- Identificar as interfaces de interligação dos demais switches.
- Configurar os enlaces TRUNK nos outros switches de acesso.
- Configurar os enlaces TRUNK nos switches de distribuição.
- Configurar os enlaces TRUNK nos switches Core.
- Verificar o funcionamento dos enlaces.
- Salvar as configurações realizadas.
