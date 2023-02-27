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

## Teste do serviço clusterizado
Agora que você conluiu toda a configuração dos servidores, é hora de testar, para isso, precisaremos acessar o web-server através do proxy configurado. Portanto abra seu browser e digite o IP do servidor principal, onde está hospedado o proxy, seguido da porta 4500, configurada lá no arquivo nginx, estão lembrados? Segue um print de exemplo:  

![App clusterizado](https://images2.imgbox.com/53/6b/wQk2YbvO_o.png)  

E para confirmar que realmente o cluster está funcionando podemos acessar o banco de dados para confirmar. Existem várias formas de fazer isso inclusive com ferramentas gráficas como a demostrada pelo professor na video-aula, mas aqui no meu caso estou usando o MySQL por linha de comando que precisa estar instala previamente na sua máquina, seguem os passos:
1. Acesse o banco de dados com o seguinte comando, lebre que o MySQL ficou hospedado no servidor pricipal e você precisará do IP dele, no meu caso é o 192.168.0.11 e o nome do banco que foi defido como `meubanco` pelo professor:
```bash
mysql -u root -p -h 192.168.0.11 meubanco
```
2. Digite a senha do banco de dados, no meu caso mantive como `Senha123`.
3. Já logado dentro do banco, digite:
```sql
select * from dados;
```
Você deverá ter uma saída semelhante como a minha mostrada a seguir:  

![BD](https://images2.imgbox.com/e4/11/2Fd3KD52_o.png)  

Observe na última coluna, os 5 primeiros registros foram feitos com a aplicação em modo stand-alone, por isso o nome do host se repete. Já nos registros seguintes as inserções foram feitas com a aplicação em modo clusterizado, o proxy distribuiu as requisições entre os 3 servidores, e o Docker Swarm distribuiu ainda mais, entre os 10 containers criados.  
Então é isso pessoal, aprendi muito com este desafio prático do Bootcamp Linux do Zero da [DIO](https:dio.me) e agradeço a oportunidade a toda a equipe da DIO e principalmente ao professor Denilson Bonatti que nos conduziu nessa jornada.


