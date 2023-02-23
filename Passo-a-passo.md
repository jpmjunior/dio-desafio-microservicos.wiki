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
Neste momento vc já deve ser capaz de testar a aplicação, acesse o IP do seu servidor principal no browser, no meu caso, o servidor `ubuntu1` com IP 192.168.0.11.  
Você deverá ver a seguinte tela:  
![App stand-alone](https://images2.imgbox.com/1b/81/PyM2KV5c_o.png)  

