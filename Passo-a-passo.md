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
2. Configuração dos IPs no arquivo de configuração do proxy Nginx, comando para editar:
```bash
nano /var/lib/docker/volumes/app/_data/nginx.conf
```
3. Edite com os IPs correspondentes aos seus servidores, no meu caso estou usando 192.168.0.11, 192.168.0.12 e 192.168.0.13:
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
4. Baixe o script:
```bash
wget https://github.com/jpmjunior/dio-desafio-microservicos/raw/main/iac-manager.sh
```
5. Dê permissão de execução:
```bash
chmod +x iac-manager.sh
```
6. Execute o script:
```bash
./iac-manager.sh
```