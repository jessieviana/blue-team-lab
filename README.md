# Lab Blue Team: rede segmentada, serviços Linux e logs centralizados

Estudo de caso prático de Blue Team, feito em ambiente de laboratório (domínio `wheels.intnet`).

## O que o lab cobre
| Etapa | Tecnologias |
|---|---|
| Segmentação de rede | VLANs, DMZ, topologia lógica |
| DNS | NSD (autoritativo) e Unbound (recursivo) |
| Identidade | LDAP, nslcd, ldapscripts |
| Automação | Ansible (distribuição do sudoers) |
| Logs | Graylog |

## 1. Segmentação de rede
![Topologia lógica](img/topologia.png)

| VLAN | Uso |
|---|---|
| 1 | Padrão (não tagueada) |
| 100 | Reservados |
| 110 | Financeiro |
| 120 | Manutenção |
| 130 | Administrativo |
| 140 | Logística |
| 150 | Pessoal |
| 160 | Servidores / DMZ |
| 200 | Telefones IP |
| 210 | Wi-Fi corporativo |
| 220 | Wi-Fi BYOD |
| 230 | Wi-Fi visitante |
| 240 | Impressoras |

## 2. DNS
O NSD responde pela zona `wheels.intnet` na porta 8053, e o Unbound encaminha as consultas dessa zona para ele. Arquivos em [`configs/dns`](configs/dns).

## 3. LDAP
Base `dc=wheels,dc=intnet`. Arquivos em [`configs/ldap`](configs/ldap).

## 4. Ansible
Role que distribui o `sudoers` para o servidor e o cliente Linux. O grupo `ldapadm` recebe apenas os comandos de administração do LDAP. Arquivos em [`configs/ansible`](configs/ansible).

## 5. Logs centralizados com Graylog
Busca geral nas mensagens recebidas:

![Busca no Graylog](img/graylog-busca.png)

Volume de mensagens ao longo do tempo:

![Dashboard Blue Team](img/graylog-dashboard.png)

Últimas mensagens recebidas do cliente Linux:

![Mensagens](img/graylog-mensagens.png)

## Pontos de melhoria
- Restringir o `NOPASSWD: ALL` do usuário `ansible` aos comandos necessários.
- Validar o `sudoers` antes de copiar (`validate: /usr/sbin/visudo -cf %s`).
- Criar busca e alerta específicos para falhas de login no Graylog.
