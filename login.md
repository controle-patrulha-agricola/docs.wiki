### Fluxo de Login
Dia 0 (preparação): 
- Lorenzo pergunta o email e username do primeiro funcionario da nova prefeitura: "Tom" no "Sertão Santana"
- suporte colmeia (Lorenzo) cria uma nova prefeitura para a cidade "Sertão"
  - quando cria a prefeitura, colmeia ja cria o primeiro funcionario  ***COLMEIA
  - nome "admin" role "admin" com password "admin" conhecida
- Lorenzo loga no sistema como "admin" "admin" na prefeitura "barra" ***COLMEIA API
- Lorenzo adiciona um novo funcionario com email e username informados por Tom
  - sistema colmeia envia email de welcome para Tom  *** COLMEIA
- novos funcionarios somente serão criados por um funcionario existente e com privilegios correspondente. 
- somente funcionarios podem logar. 
- colmeia garante que pelo meno 1 admin exista em cada prefeitura

 informar
  - quando 
- no setup com prefeirua cria-se um usuario real e deleta-se esse. 

Dia 1+ (liberado): 
- funcionario Tom acessa seu email de verificação e clica no link
  - abre uma pagina de welcome do colmeia (welcome ≠ resetPassword)  *** COLMEIA
  - Tom digita senha particular (somente Tom tem acesso, colmeia armazena salt + hash da senha)
  - quando confirma, colmeia muda status do funcionario Tom para verificado *** COLMEIA

- começa com somente um funcionario e papel (role) admin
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
