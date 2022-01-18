Aqui descreveremos o funcionamento básico do aplicativo utilizando protótipos de tela desenvolvidos através de uma conta grátis no [Balsamiq Cloud](https://balsamiq.cloud).

## Tela de carregamento
Enquanto o aplicativo está carregando, é exibida uma tela com a logo do aplicativo para o usuário.
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaCarregamento.png" width="200px"/>

## Tela Inicial Vazia
Nessa tela, enquanto não temos nenhuma planta cadastrada, podemos apenas ver um botão central para adicionar um novo vaso.
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaInicialVazia.png" width="200px"/>

## Tela de Identificar Código
Após clicar no botão para adicionar um novo vaso, a câmera será aberta e o usuário poderá ler um QR Code que irá junto ao vaso, para conectá-lo ao servidor que o vaso envia os dados estatísticos da planta.
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaCodigo.png" width="200px"/>

## Tela de Sucesso da Conexão
Caso o vaso seja conectado com sucesso, aparecerá um modal notificando-o do ocorrido. Caso contrário, aparecerá um modal indicando o erro, e o usuário retornará para a tela inicial.
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaSucessoValidacao.png" width="200px"/>

## Tela de Selecionar Planta
No caso de sucesso da conexão do vaso, o usuário é levado à tela de selecionar qual o tipo da planta que está no vaso. À princípio, contaremos com um número limitado de plantas para teste.
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaSelecionarPlanta.png" width="200px"/>

## Tela Nomear Planta
Após selecionar qual a planta, um nome deve ser definido para ela.
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaNomear.png" width="200px"/>

## Tela inicial com Dados
Voltando à tela inicial, teremos a lista de plantas que foram cadastradas
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaInicialCheia.png" width="200px"/>

## Tela Planta
Nessa tela, podemos ver os dados da planta, assim como seu status, com dados vindos direto do vaso.
<br><br>
<img src="https://raw.githubusercontent.com/gardim/gardim-mvp/main/resources/screens/TelaPlanta.png" width="200px"/>