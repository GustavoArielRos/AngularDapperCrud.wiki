# Componentes

* eu crio o componente no terminal
* páginas também podem ser consideradas componentes

* criando o componente chamado home dentro da página pages

![image](https://github.com/user-attachments/assets/51fa8304-ccb2-43f1-9531-c187a6c9417c)

![image](https://github.com/user-attachments/assets/b832b47b-0bf2-49f7-81fe-7ab499fe2948)

* é necessári oimporta os módulos e componentes dentro do componentes que iremos utilizar

* criando arquivo de service para se comunicar com a api
* ai nós injetamos esse serviço nos serviços que precisam da comunicação

![image](https://github.com/user-attachments/assets/99996980-49ca-4d1d-92b7-c1b69602c77f)

![image](https://github.com/user-attachments/assets/acc37aaf-7d7d-4f85-8fb2-1e045f237665)


* criando o environments

![image](https://github.com/user-attachments/assets/6dde8a0b-9733-49d5-bcf0-3f45f10fa384)

* o environment segura a variável que possui a URL de API
* é a varíavel de ambiente

* quando a vários serviços a gente usa a variável de ambiente para não ficar instanciando ela toda hora, porém nesse caso a apenas um serviço
* poderia haver variáveis de ambiente dierentes para acessar diferentes ambientes como o  de homologação , desenvolvimento e etc
* a url que é gerada na web api nós usamos ela e colocamos no enviroment

* precisamos trabalhar com HTTP CLIENT , para isso temos que prover ele no app.config.ts


## usuarioservicets

# Models

* ambos são objetos

## Responsets

* recebe os dados dando um "filtramento" neles

## Usuariots

* recebe os dados do Usuário e filtra eles

# Componente Home

## home.components.ts

* ele tem que receber o service

## home.componentes.html

* as variáveis criadas na lógica do componente podem ser usadas no html do componente

# Componente Cadastro

* essa é a página que vai chamar o componente de formulário

## cadastro.component.html

## cadastro.component.ts

# Componente formulario

* ele vai estar dentro da pasta componentes

## formulario.component.html

## formulario.component.ts



# app.routes.ts

* é o arquivo de rotas
* cada objeto significa uma rota
* path é o caminho para acessar a rota
* component é o componente onde o path nós leva

# app.componente.html

* html mãe, todas as pages passam nela
* colocamos nela o router para podermos acessar as  páginas

# componente Editar

* ele vai ser uma página de edição

## editar.component.ts

## editar.component.html

# componente detalhes


