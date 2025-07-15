# Fluxo de Login
### Dia 0 (preparação): 
- Lorenzo pergunta o email e username do primeiro funcionario da nova prefeitura: "Tom" no "Sertão Santana"
- suporte colmeia (Lorenzo) cria uma nova prefeitura para a cidade "Sertão"
  - quando cria a prefeitura, colmeia ja cria um funcionario temporatio "admin" ***COLMEIA
  - username "admin" email fake role "admin" com password "admin" conhecida
- Lorenzo loga no sistema como "admin" "admin" na prefeitura "barra" ***COLMEIA API
- Lorenzo adiciona um novo funcionario com email e username informados por Tom
  - sistema colmeia envia email de welcome para Tom  *** COLMEIA
- Lorenzo avisa Tom para acessar seu email e confirmar seu cadastro (somente precisa disto porque é o 1o usuario)
- no dia 1, Lorenzo confirma que Tom conseguiu acesso e então remove usuario "admin" "admin"

observações: 
- novos funcionarios somente serão criados por um funcionario existente e com privilegios correspondente. 
- somente funcionarios podem logar. 
- colmeia garante que pelo meno 1 admin exista em cada prefeitura

Dia 1+ (liberado): 
- funcionario Tom acessa seu email de verificação e clica no link
  - abre uma pagina de welcome do colmeia (welcome ≠ resetPassword)  *** COLMEIA
  - Tom digita senha particular (somente Tom tem acesso, colmeia armazena salt + hash da senha)
  - quando confirma, colmeia muda status do funcionario Tom para verificado *** COLMEIA
  - Tom é redirecionado para a pagina de login
- Tom acessa a pagina de login do sistema colmeia e digita username e senha
  - https://sertaosantana.colmeia.com/prefeitura/login 
- pagina de login no browser chama backend colmeia passando username, senha e prefeitura   *** COLMEIA /login
  - Backend
    - autentica usuario Tom. é funcionario da barra ?  credenciais (senha) corretas ? 
    - cria uma nova sessão para Tom que vale por 2h
    - retorna o cookie associado com a sessão
  - Frontend
    - browser armazena o cookie e o utiliza nas proximas chamadas de API
- Tom esta logado e consegue navegar nas paginas do sistema (para sua prefeitura apenas) 
- funcionario tem email de verificação email (email pessoal ou da prefeitura) 
- funcionario deve clicar e informar sua senha colmeia/resetsenha
- funcionario entra na pagina de login do sistema colmeia/login e informa username e senha
- somente funcionarios podem logar. 



Duvidas
- o sistema vai ser aberto para qualquer um acessar ? Não. 
- pode logar com "google" ? Ainda não. NO futuro sim, com OAuth/OIDC. 
- como alguem experimenta o sistema ? vamos ter uma prefeitura fake pra visitas de usuarios fakes.
- podemos "criar prefeitura" e fornecer credenciais para login para visitantes. 


TODO: 
status - email verificado no usuario
