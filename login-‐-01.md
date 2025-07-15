# Fluxo de Login - Sistema Colmeia

## 1️⃣ Criação da prefeitura

O suporte Colmeia (Lorenzo) cria uma nova prefeitura, por exemplo `Sertão Santana`.

Endpoint usado:

```http
POST /prefeituras
{
  "nome": "Sertão Santana",
  "dominio": "sertao.colmeia.com"
}
```

Ao criar a prefeitura, o backend cria automaticamente:
- Um usuário `admin` com role `admin` e senha forte única, controlada pelo suporte.
- Nenhum e-mail é enviado para o Tom neste momento.

---

## 2️⃣ Acesso do Lorenzo como admin

Lorenzo acessa `sertao.colmeia.com`.

Faz login como:
- Username: `admin`
- Senha: senha forte gerada

O backend emite cookie HttpOnly com o JWT do `admin`.

---

## 3️⃣ Criação do funcionário Tom

Já logado como `admin`, Lorenzo cria o funcionário Tom.

Endpoint usado:

```http
POST /funcionarios
{
  "nome": "Tom",
  "username": "tom",
  "email": "tom@sertao.gov.br",
  "role": "admin"
}
```

O backend cria o Tom com status `pendente`, gera um token de ativação de uso único e validade curta (ex: 24h).

O sistema envia um e-mail de ativação para o Tom com link, por exemplo:

```
https://sertao.colmeia.com/ativar?token=XYZ
```

---

## 4️⃣ Primeiro acesso do Tom

Tom abre o link do e-mail de ativação.

A página de ativação valida o token.

Tom define sua senha forte.

A conta de Tom fica marcada como `ativa`.

---

## 5️⃣ Remoção do admin temporário

Assim que Tom confirma que consegue logar com seu usuário real, o `admin` temporário deve ser removido.

Endpoint usado:

```http
DELETE /funcionarios/{uuid-admin}
```

Assim não fica backdoor ativo.

---

## 🔐 Segurança do fluxo

- O `admin` existe apenas como fallback técnico, com senha única e validade curta.
- Tokens de ativação têm expiração e uso único.
- Rate limit para login, ativação e reset de senha.
- Auditoria: registrar quem cria, ativa, deleta e quem tenta acessar.
- JWT salvo em cookie HttpOnly. Nada de localStorage.
- Respostas genéricas em login/reset para evitar vazamento de informações.
- Recomenda-se 2FA opcional para `admin` e cargos sensíveis.

---

## Endpoints necessários

| Método | Endpoint | Descrição |
| ------ | -------- | --------- |
| POST | /prefeituras | Cria nova prefeitura, gera admin técnico |
| POST | /auth/login | Login do usuário (admin ou funcionário real) |
| POST | /funcionarios | Criação de funcionário (Tom) |
| POST | /auth/send-activation | Envia link de ativação |
| POST | /auth/activate | Ativa conta e define senha |
| POST | /auth/logout | Logout (opcional, invalida cookie) |
| DELETE | /funcionarios/{uuid} | Remove admin temporário |
| POST | /auth/password-reset-request | Solicita reset de senha |
| POST | /auth/password-reset | Troca senha com token de reset |

---

## Resumo de melhores práticas

- Senha do `admin` deve ser randômica, única e curta.
- `admin` deve ser removido assim que o usuário real estiver ativo.
- Tokens devem ter expiração curta.
- Auditoria para rastrear todas as ações críticas.
- Subdomínio identifica a prefeitura correta.
- Restringir auto-registro: somente usuários com permissão podem criar outros.
- Usar cookie HttpOnly para JWT, nunca localStorage.
