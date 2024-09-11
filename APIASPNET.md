# CORS

* temos que resolver essa questão, para a api poder receber requisições de fora

# Program.cs

* aqui vamos criar a politicagem para permitir o que queremos

# UsuarioService

* Alterei essa parte onde estava UsuarioListarDto para Usuario
* agora ao invés de pegar o usuario mapeado eu pego o usuário do banco mesmo

# IUsuarioInterface

* no método de BuscarUsuarioPorId eu troco de retorna UsuarioListarDto para retorna Usuario
