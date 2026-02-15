# Implementação de Monitoramento de Tráfego Web com Wazuh e Squid Proxy

###  Objetivo do Projeto
Estabelecer uma camada de segurança e monitoramento de rede utilizando um servidor Proxy para controle de navegação e um SIEM (Wazuh) para análise de logs e detecção de incidentes em um ambiente simulado corporativo..

##  Tecnologias Utilizadas
* **SIEM:** Wazuh (XDR/SIEM)
* **Proxy:** Squid Proxy
* **Ambiente:** Linux (Servidor) e Windows (Cliente)

##  Cenários de Detecção Implementados
1. **Violação de Política:** Detecção automática de violações de política
2. **Tráfego Anômalo:** Identificação de comportamentos anômalos (Múltiplas tentativas de acesso a sites bloqueados).
3. **Integração SIEM:** Monitoramento dos logs do Squid via Wazuh Agent.

## 🛠 Passo 1- Adicionando regras no squid
### Foi criada uma regra utilizando ACL no Squid para bloquear domínios de redes sociais ao utilizar o proxy corporativo.
![Texto alternativo](img/regras-squid.png)

## Passo 2- Adicionando alertas do wazuh 
![Texto alternativo](img/regras-wazuh.png)

## Passo 3- Configuração do proxy no Cliente Windows
![Texto alternativo](img/proxy.png)

## Passo 4- Squid mostrando em tempo real o bloqueio dos sites
### Após ativar o proxy no Windows, colei no terminal o comando para gerar os logs em tempo real, em seguida acessei os sites que bloqueamos nas regras e o mesmo mostrou "TCP_ DENIED" (tentativa bloqueada de acesso):
sudo tail -f /var/log/squid/access.log

![Texto alternativo](img/alerta-squid.png)

## Passo 5- Wazuh detectou o alerta criado do passo 2
sudo systemctl restart wazuh-manager  (reinicia o programa)

![Texto alternativo](img/alerta-wazuh.png)




