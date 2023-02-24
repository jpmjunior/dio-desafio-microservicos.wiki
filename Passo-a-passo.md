## Instalação do Docker
Instale o Docker nas 3 VMs usando o script `iac-install-docker.sh`
1. Baixe o script:
```bash
wget https://github.com/jpmjunior/dio-desafio-microservicos/raw/main/iac-install-docker.sh
```
2. Dê permissão de execução:
```bash
chmod +x iac-install-docker.sh
```
3. Execute o script:
```bash
./iac-install-docker.sh
```

## Execução em modo stand-alone (centralizado)
Execute os passo a seguir somente no servidor principal, que posteriomente será transformado em Manager Node no Cluster Docker Swarm
1. Baixe o script:
```bash
wget https://github.com/jpmjunior/dio-desafio-microservicos/raw/main/iac-alone.sh
```
2. Dê permissão de execução:
```bash
chmod +x iac-alone.sh
```
3. Execute o script:
```bash
./iac-alone.sh
```
4. Insira o IP do seu servidor principal no arquivo `index.php`, comando para editar:
```bash
nano /var/lib/docker/volumes/app/_data/index.php
```
5. Atualize o IP na linha 16 conforme o exemplo abaixo:
```php
$servername = "192.168.0.11";
```
Neste momento vc já deve ser capaz de testar a aplicação, acesse o IP do seu servidor principal no browser, no meu caso, o servidor `ubuntu1` com IP 192.168.0.11. Você deverá ver a seguinte tela:  
![App stand-alone](https://images2.imgbox.com/1b/81/PyM2KV5c_o.png)  

## Execução modo cluster
1. Para continuar precisamos checar algumas informações:
    - Três servidores ubuntu ligados;
    - Docker instalado em todas as máquinas;
    - Servidores na mesma rede local com IPs anotados (você pode checar com `ip a`).
2. Certifique-se de estar conectado na máquina principal, no meu caso: `ubuntu1`.
3. Configure os IPs no arquivo de configuração do proxy Nginx, comando para editar:
```bash
nano /var/lib/docker/volumes/app/_data/nginx.conf
```
4. Edite com os IPs correspondentes aos seus servidores, no meu caso estou usando 192.168.0.11, 192.168.0.12 e 192.168.0.13. Observe que o proxy irá "escutar" na porta 4500, quando formos acessar através do cluster precisaremos lembras disto.
```text
http {
   
    upstream all {
        server 192.168.0.11:80;
        server 192.168.0.12:80;
        server 192.168.0.13:80;
    }

    server {
         listen 4500;
         location / {
              proxy_pass http://all/;
         }
    }

}
```
5. Baixe o script:
```bash
wget https://github.com/jpmjunior/dio-desafio-microservicos/raw/main/iac-manager.sh
```
6. Dê permissão de execução:
```bash
chmod +x iac-manager.sh
```
7. Execute o script:
```bash
./iac-manager.sh
```
8. No meio da execução do script você será alertado que precisa executar um comando nas outras máquinas do cluster (Workers Nodes). O comando será sugerido pelo próprio Docker e inicia com `docker swarm join ...`. Execute este comando nos outros dois servidores para incluí-los no cluster.
9. Volte para o servidor principal e continue a execução do script digitando qualquer tecla. A final um serviço clusterizado será iniciado com 10 container distribuídos entre as máquinas do cluster, espere alguns minutos até que tudo fique pronto.
10. Por fim você deve executar o script `iac-workers.sh` somente nas máquinas definidas como Workers Nodes, no meu caso `ubuntu2`e `ubuntu3`. Para isso execute os seguintes passos.
11. Baixe o script:
```bash
wget https://github.com/jpmjunior/dio-desafio-microservicos/raw/main/iac-workers.sh
```
12. Atualize o IP do servidor principal (Manager Node). Comando para editar:
```bash
nano iac-workers.sh
```
13. Edite com o IP correspondente do seu Manager Node, no meu caso é o 192.168.0.11:
```bash
mount -o v3 192.168.0.11:/var/lib/docker/volumes/app/_data /var/lib/docker/volumes/app/_data
```
12. Dê permissão de execução:
```bash
chmod +x iac-workers.sh
```
13. Execute o script:
```bash
./iac-workers.sh
```