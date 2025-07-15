# Fluxo de Login - Sistema Colmeia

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

3️⃣ Criação do usuário real (Tom)
Já logado como admin, Lorenzo cria o funcionário Tom:

http
Copy
Edit
POST /funcionarios
{
  "nome": "Tom",
  "username": "tom",
  "email": "tom@sertao.gov.br",
  "role": "admin"
}
O backend cria o Tom com status pendente, gera um token de ativação com expiração (ex: 24h) e envia um e-mail de boas-vindas:

bash
Copy
Edit
Bem-vindo Tom! Para ativar sua conta, clique aqui:
https://sertao.colmeia.com/ativar?token=XYZ

Esse link expira em 24 horas.
4️⃣ Primeiro acesso do Tom
Tom abre o link de ativação do e-mail.

Na página de ativação:

O token é validado.

Tom define uma senha forte.

A conta é marcada como ativa.

5️⃣ Remoção do admin temporário
Assim que o Tom estiver ativo e testado o login, o admin temporário é removido:

http
Copy
Edit
DELETE /funcionarios/{uuid-admin}
Assim não fica nenhum backdoor.

🔐 Segurança
O usuário admin é apenas um fallback técnico, controlado pelo suporte, com senha forte e expiração curta.

Tokens de ativação têm validade curta e são de uso único.

Rate limit para login, ativação e reset de senha.

Auditoria: registrar quem cria, ativa e deleta.

JWT salvo em cookie HttpOnly (não usar localStorage).

Endpoints necessários
Método	Endpoint	Descrição
POST	/prefeituras	Criar prefeitura (admin nasce automaticamente).
POST	/auth/login	Login como admin ou usuário real.
POST	/funcionarios	Criar funcionário (Tom).
POST	/auth/send-activation	Gerar e-mail de ativação.
POST	/auth/activate	Ativar conta e definir senha.
POST	/auth/logout	Logout.
DELETE	/funcionarios/{uuid}	Remover admin temporário.
POST	/auth/password-reset-request	Solicitar reset de senha.
POST	/auth/password-reset	Trocar senha com token.

Possíveis melhorias de segurança
Senha do admin sempre única e complexa.

Expiração automática do admin se não for removido manualmente.

Bloquear brute-force no endpoint de ativação e reset.

Sempre retornar mensagens de erro genéricas em login/reset.

Implementar auditoria para logins, resets e ativações.

Fim do fluxo.

yaml
Copy
Edit
