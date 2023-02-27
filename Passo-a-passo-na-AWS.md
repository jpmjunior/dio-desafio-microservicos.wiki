## Implemantação na AWS

Segue a implentação do projeto na AWS em modo stand-alone, ou seja, rodando a aplicação em apenas um servidor (antes de inciar o Docker Swarm).  

O projeto completo fiz usando 3 VMs no VirtualBox por receio de gerar custo na AWS, pois o próprio professor faz esse alerta na video-aula. O passo a passo completo do projeto está no meu [GitHub](https://github.com/jpmjunior/dio-desafio-microservicos/wiki/Passo-a-passo).  

Bem, o código que fiz para executar no VirtualBox continua valendo para a AWS, só precisamos ter alguns cuidados no uso dos IPs, pois quando estamos rodando tudo na nossa máquina local, usamos apenas os IPs privados da nossa rede local, já na AWS em alguns casos usaremos o IP privado e em outros o IP público, explicarei melhor do decorrer deste artigo.  

Para começar precisamos criar nossa instância do Ubuntu na AWS, e aqui temos que ter o cuidado de liberar a porta do HTTP na parte do Firewall (grupos de segurança), por padrão somente a porta do SSH é liberada, veja na imagem:  

![aws13](https://user-images.githubusercontent.com/15961779/221665850-d9b45c47-1f9c-4f5a-8657-88f6a1dfebba.png)  

Caso você já tenha criado sua instâcia e não tenha marcado o HTTP, você pode adicionar manualmente nas configurações dos grupos de segurança, você só precisa identificar qual grupo está ativo na sua intância e clicar em Editar regras de entrada, após adicionar sua configuração deve ficar desta forma:

![aws12](https://user-images.githubusercontent.com/15961779/221666254-bc4b2920-e520-430a-a99a-8cec1815ef7a.png)

Observe que no meu caso adicionei também uma entrada para o MySQL, mas isso é só caso queira acessar diretamente o banco de dados através de um cliente externo, tipo o software gráfico que o professor usou na video-aula.

Certo, após criarmos a instância na AWS, acesse-a através do PuTTy ou seu terminal de preferência e execute os seguintes passos para instação da aplicação.

## Instalação do Docker
Baixe o script:
```bash
wget https://github.com/jpmjunior/dio-desafio-microservicos/raw/main/iac-install-docker.sh
```
Dê permissão de execução:
```bash
chmod +x iac-install-docker.sh
```
Execute o script:
```bash
./iac-install-docker.sh
```
## Execução em modo stand-alone (centralizado)
Baixe o script:
```bash
wget https://github.com/jpmjunior/dio-desafio-microservicos/raw/main/iac-alone.sh
```
Dê permissão de execução:
```bash
chmod +x iac-alone.sh
```
Execute o script:
```bash
./iac-alone.sh
```
Insira o IP privado da sua instância AWS no arquivo index.php, comando para editar:
```bash
nano /var/lib/docker/volumes/app/_data/index.php
```
Atualize o IP na linha 16 conforme o exemplo abaixo:

![aws11](https://user-images.githubusercontent.com/15961779/221666796-81a5e386-d8e5-4bcd-9b48-5e9b08abba2b.png)

Você pode consultar o IP privado da sua instância na página da AWS:

![aws2](https://user-images.githubusercontent.com/15961779/221666870-66544974-1fd6-4e30-9eae-f1332209d16f.png)

Neste momento vc já deve ser capaz de testar a aplicação, acesse agora o IP público da sua instância no browser, no meu caso, o IP 54.232.57.138. Você deverá ver a seguinte tela:

![aws3](https://user-images.githubusercontent.com/15961779/221667093-93b89bfd-07b3-42fc-ada8-84425d049976.png)

Para testar se realmente os dados estam sendo inseridos no banco, usei um cliente MySQL de linha de comando, mas você pode usar um cliente gráfico também, conforme demonstrou o professor. No meu caso usei os seguintes comandos para acessar e consultar o banco:

![aws1](https://user-images.githubusercontent.com/15961779/221667290-0e53e4df-a9e6-41a5-935c-d4245ba6371b.png)
