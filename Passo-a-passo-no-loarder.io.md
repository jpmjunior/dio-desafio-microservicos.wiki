Segue o tutorial para executar um teste de sobrecarga na aplicação web usando o loader.io.

Antes de começar, é necessário que a aplicação já esteja rodando na AWS, caso ainda não tenha feito, veja a página Passo a passo na AWS:

Com o projeto rodando na AWS, você está apto a realizar o teste no loader.io.

Passo a passo:

- Crie uma conta no site [https://loader.io](https://loader.io), caso ainda não possua;
- Após logar no sistema, clique na aba Target Hosts, em seguida em New Host;
- Digite o IP público da sua instância, e clique em Next:

![download](https://user-images.githubusercontent.com/15961779/221669376-7a48b215-4bfa-4a93-9ec6-fdf9348e853e.png)

Copie o código fornecido e crie um arquivo na pasta na aplicação web com o código no nome do arquivo e também no seu conteúdo, no nome do arquivo você deve acrescentar a extensão .txt. No nosso caso a pasta é /var/lib/docker/volumes/app/_data/ (veja as imagens abaixo)

![download](https://user-images.githubusercontent.com/15961779/221669526-c6fa4dd3-c247-4ca4-88ca-ea8186e4c633.png)
![download](https://user-images.githubusercontent.com/15961779/221669576-e00c2a70-f52b-4d40-8e75-2b838c741011.png)

- Você deverá obter a seguinte tela:

![download](https://user-images.githubusercontent.com/15961779/221669654-0b7d3cae-e2c5-45d2-b520-065fbbe9c800.png)

- Após cadastrar o Host, clique na aba Tests, e depois em New Test;
- Na tela seguinte dê um nome para o teste, configure o número de clientes e o tempo, e clique em Run test (veja a imagem de exemplo):

![download](https://user-images.githubusercontent.com/15961779/221669759-a002e763-8211-4d06-96f6-dd49185a6a44.png)

- Aguarde a conclusão do teste, ao final você deverá ver uma tela semelhante a esta:

![download](https://user-images.githubusercontent.com/15961779/221669953-30c13ad3-8fc7-47dd-a605-5d40ebf4b796.png)

- Para ter certeza que os dados foram inseridos no banco de dados, faça uma consulta com seu cliente MySQL de preferência:

![download](https://user-images.githubusercontent.com/15961779/221670123-744f679f-0291-44ef-9d00-d0245f36c527.png)

