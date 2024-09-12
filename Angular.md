# Componentes

* eu crio o componente no terminal
* páginas também podem ser consideradas componentes

* criando o componente chamado home dentro da página pages




* é necessári oimporta os módulos e componentes dentro do componentes que iremos utilizar

* criando arquivo de service para se comunicar com a api
* ai nós injetamos esse serviço nos serviços que precisam da comunicação




* criando o environments



* o environment segura a variável que possui a URL de API
* é a varíavel de ambiente

* quando a vários serviços a gente usa a variável de ambiente para não ficar instanciando ela toda hora, porém nesse caso a apenas um serviço
* poderia haver variáveis de ambiente dierentes para acessar diferentes ambientes como o  de homologação , desenvolvimento e etc
* a url que é gerada na web api nós usamos ela e colocamos no enviroment

* precisamos trabalhar com HTTP CLIENT , para isso temos que prover ele no app.config.ts


# Services

* é aqui de fato que se tem o contato com a web api
* cada método aqui chama um método da webAPI

## usuario.service

![image](https://github.com/user-attachments/assets/d7c1bcd0-6ec1-45d5-abb1-cfa20ec55219)

![image](https://github.com/user-attachments/assets/98d101a0-3c24-46f7-94f1-1f8c706bf619)



# Models

* ambos são objetos

## Responsets

* recebe os dados dando um "filtramento" neles

![image](https://github.com/user-attachments/assets/7e3b77aa-3596-4e87-a5bc-d937d3101492)

## Usuariots

* recebe os dados do Usuário e filtra eles

![image](https://github.com/user-attachments/assets/fce73c94-89fe-4e8e-9909-cad7bc9d6c04)


# Componente Home

## home.components.ts

* ele tem que receber o service

![image](https://github.com/user-attachments/assets/8b95e51e-7ad0-4abd-b912-bc2cdd1802e0)

![image](https://github.com/user-attachments/assets/ef955808-857a-4b58-8d85-c2f31d9a37c4)

## home.componentes.html

* as variáveis criadas na lógica do componente podem ser usadas no html do componente

![image](https://github.com/user-attachments/assets/8e4d5c48-6ce3-4a0d-af4f-7d2ea442971e)

![image](https://github.com/user-attachments/assets/dadb1f39-c93d-42ab-8f40-61dccfafade5)

![image](https://github.com/user-attachments/assets/5d61ef2a-73cf-4188-b279-54ae073628dc)


# Componente Cadastro

* essa é a página que vai chamar o componente de formulário

## cadastro.component.html

![image](https://github.com/user-attachments/assets/3dfce376-10bd-4c58-ad79-75acc36d5d8a)

## cadastro.component.ts

![image](https://github.com/user-attachments/assets/172fc362-b352-4a10-acee-6e5f9ea30adf)


# Componente formulario

* ele vai estar dentro da pasta componentes

## formulario.component.html

![image](https://github.com/user-attachments/assets/561a380d-f58d-4e36-ba41-38ca9742fb77)

![image](https://github.com/user-attachments/assets/3f1b47fe-0463-4d45-8990-31688c5401ff)

## formulario.component.ts

![image](https://github.com/user-attachments/assets/d63d6e11-4d02-4c10-9842-4359d0fda346)

![image](https://github.com/user-attachments/assets/587eaecc-4964-4b26-adec-ae2bad2d32e2)


# app.routes.ts

* é o arquivo de rotas
* cada objeto significa uma rota
* path é o caminho para acessar a rota
* component é o componente onde o path nós leva

![image](https://github.com/user-attachments/assets/97fb6a30-d417-4b42-9230-354d25e09867)

# app.componente.html

* html mãe, todas as pages passam nela
* colocamos nela o router para podermos acessar as  páginas

![image](https://github.com/user-attachments/assets/a4ee60c2-b3f0-4738-aa59-d98ebcc5d123)

# componente Editar

* ele vai ser uma página de edição

![image](https://github.com/user-attachments/assets/7ceaa3db-562c-47e4-962a-60d5852b40fc)

## editar.component.ts

![image](https://github.com/user-attachments/assets/2c9732f0-502e-458d-84b0-7bcd40ae81ce)

![image](https://github.com/user-attachments/assets/61200a0c-6b78-4f81-96d0-14f14f5eff3d)

## editar.component.html

![image](https://github.com/user-attachments/assets/17e5c349-a371-4f5b-bac0-8064ea78e59f)

# componente detalhes

## detalhes.component.html

![image](https://github.com/user-attachments/assets/09d86014-c9d2-4889-8897-d7757ba2ee79)

![image](https://github.com/user-attachments/assets/daa4bb6d-dcff-4ed6-ab38-bd01f9654a0b)

## detalhes.component.ts

![image](https://github.com/user-attachments/assets/8ec5820e-6c43-4d01-a8ad-79745ace7da3)

