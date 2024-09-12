# CORS

* temos que resolver essa questão, para a api poder receber requisições de fora

# Program.cs

* aqui vamos criar a politicagem para permitir o que queremos

![image](https://github.com/user-attachments/assets/2da43fe0-e02a-4656-85ef-e7ba937dc261)

![image](https://github.com/user-attachments/assets/12e52ac7-3d11-4465-82ce-0af051915a27)

# UsuarioService

* Alterei essa parte onde estava UsuarioListarDto para Usuario
* agora ao invés de pegar o usuario mapeado eu pego o usuário do banco mesmo

![image](https://github.com/user-attachments/assets/63e8ac34-761f-4a72-91a8-31a28874eb94)


# IUsuarioInterface

* no método de BuscarUsuarioPorId eu troco de retorna UsuarioListarDto para retorna Usuario

![image](https://github.com/user-attachments/assets/fd2f3a04-b732-4019-8a03-cc2e9a7ffdd5)

