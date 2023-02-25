# Bem vindo à wiki do repositório dio-desafio-microservicos!

## Introdução
Para simular o cenário proposto neste desafio, foram implementados 3 VMs no VirtualBox com SO Ubuntu Server 22.04.1 LTS (instalação mínima). As VMs foram chamadas de `ubuntu1`, `ubuntu2` e `ubuntu3` respectivamente, e suas placas de redes foram configuradas em modo brigde para entrarem na mesma rede da máquina hospedeira (Windows 10 Pro).

![VBox](https://images2.imgbox.com/78/1a/jIy1u5Qg_o.png)

## Pré-configuração das VMs
Após concluir a instalação do SO no `ubuntu1` foi criado um snapshot com a instalação limpa e posteriormente foram feitos os clones das VMs `ubuntu2` e `ubuntu3`. Os clones foram feitos com opção de geração de novos MACs para as interfaces de rede habilitada. Também foi necessário atualizar o hostname das VMs clonadas usando o seguinte procedimento:
1. Atualizar com o novo hostname:
```bash
sudo nano /etc/hostname
```
2. Atualizar onde aparece o hostname antigo:
```bash
sudo nano /etc/hosts
```
3. Reiniciar a VM

## Scripts IaC

Foram criados 4 scripts Iac para automatização do deploy da aplicação:
1. iac-install-docker.sh -> Contém instruções para instalação do Docker no Ubuntu;
2. iac-alone.sh -> Deploy da aplicação em modo stand-alone, ou seja, apenas 1 container executando o web server, cluster desativado;
3. iac-manager.sh -> Configuração do Manager Node e inicialização do Cluster Docker Swarm; e
4. iac-workers.sh -> Configuração dos Workers Nodes.  
  
Veja o [passo a passo](https://github.com/jpmjunior/dio-desafio-microservicos/wiki/Passo-a-passo) de como executá-los!