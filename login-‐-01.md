luxo de Login - Sistema Colmeia

## 1️⃣ Criação da prefeitura

- O suporte Colmeia (Lorenzo) cria uma prefeitura, por exemplo `Sertão Santana`:
  ```http
  POST /prefeituras
  {
    "nome": "Sertão Santana",
    "dominio": "sertao.colmeia.com"
  }
Neste momento, o backend Colmeia cria automaticamente:

Um usuário admin com role: admin e uma senha forte, única e temporária.

Nenhum e-mail é enviado para o Tom ainda.

2️⃣ Acesso do Lorenzo como admin
Lorenzo acessa sertao.colmeia.com.

Faz login com:

username: admin

senha: (a senha forte gerada)

O backend emite um cookie HttpOnly com o JWT do admin.
