TAREFAS


P0: fazer funcao para gerar um JWT token em lib-token
  - só gera o token, não usa ainda. https://pt.wikipedia.org/wiki/JSON_Web_Token
  - parametros: prefeiturauuid e username
  - token gerado com os claims "colmeia_prefeitura_id" e "colmeia_token_type" (e "sub" que é padrão do jwt)
  - testar raw token gerado no site jwt.io, tem que aparecer os claims la
  - fazer UT para testar token gerado com ParseToken() ja existente
  - no futuro adicionar garantias para 1) somente usuarios autorizados emitam tokens, 2) somente para prefeituras existentes

P0: colmeia visualiza bearer JWT token em todos os handlers
  - inicialmente opcional
  - valida token em middleware se informado no header
  - usar ParseToken() de lib-token que recebe um []byte JWT e retorna um struct Token com prefeituraUUID
  - imprime prefeitura_uuid so para depurar
  - fazer postman passando jwt

P0: multi-prefeitura
  - nome do banco é o nome ou uuid da prefeitura (não mais banco fixo)
  - em vez de openDB unico no inicio do serviço, vai precisar openDB conforme a prefeitura
  - então openDB volta para os handlers ... (é refactoring não fique bravo !)
  - e ainda precisa considerar sqlMock 
  - sugestao é user um pool de conexoes sql.DB 
  - por exemplo map[string prefeitura]*sql.DB
  - veja https://chatgpt.com/share/687a742f-65b4-8013-bc3a-65e23309a50a ver itens 1..6 no final da conversa
  - veja https://github.com/controle-patrulha-agricola/svc-teste/pull/3/files
  - deixar uma prefeitura default caso nao tenha token (para nao quebrar UTs e FTs de hoje)

P0 Lovavle: 
1) pequena foto ou icone de cada trator. faltando "marca" e "ID"
2) em terras use "apelido" em vez de "nome"
3) inclua "criado em" e "atualizado em" nos agricultores, terras, motoristas, tratores, ferramentas e gps. em funcionarios ja tinha esta ok. 
4) GPS, trocar "numero" por "nome". incluir "ID"

api: 
deixar so nome em funcionario. remover lastName. renomear firstName
- idem para agricultor
- agricultor: renomear address para endereço, incluir status. (ativo, ...)
- motoristas: incluir cnh, categoria e status
- ferramentas: trocar descricao por nome. incluir tipo, modelo, Nserie e status
- gps: trocar descricao por nome. incluir modelo, IMEI e status



P1
- melhoria: codigo de validação (campos required e texto) esta duplicado em post e patch. refactoring para unificar
- logs com context do GIN. 
- user log com Info, Debug e Error(). usar a) Zerolog ou b) github.com/sirupsen/logrus
- todo debugID retornado na API deve aparecer no log
- o nome do serviço tambem deve estar no log (porque iremos ler uma unica pagina de logs saidas de todos os serviços)

P2
- incluir validacao de JWT token nas APIs
- incluir autorizacao de JWT token nas APIs
- migrar para svc-tratores


DONE: 
- inserir trator com GPS invalido deve retornar 400 e nao 500. Melhorar resposta explicando o problema que gerou o 400 (TestFT01_PostTratoresComGPSInvalido deve passar).
- itens vazios deve ser uma lista vazia [] em vez de null. curl localhost:8080/cadastros/v1/tratores {"total":0,"count":0,"items":null} TestFT03_ListarTratores_ItemsVazioDeveSerLista
- novo TestFT03_GetUnicoTratorNaoEncontrado esta falhando com unknown
- melhorar mensagem "erro campo required vazio", dizer qual campo esta faltando. UT
- Patch nao pode aceitar campos com tamanho alem do definido na spec (== POST). UT
- Não usar "map[string]interface{}" no listar tratores para evitar ordem aleatora campos json (tava ok, so usava nos testes)

- resolver o relacionamento tabelas tratores x gps. tem FK ? cascade delete ?. FT
- Patch precisa alterar updatedAT e generation. FT
- incluir "total" e "count" em listar tratores. FT
- misterio no "id": pelo curl pula de 2 em 2. pelo TestFT006_PostGetAndVerify pula de 1 em 1. Pq ??? foi alarme falso 
- colocar DB constraint garantir que "id" seja unique. id já era do tipo SERIAL
- melhorar o "id", evitar os pulos de 2 em 2
- Erro ao fazer scan: , corrigir UT
- completar Handler h1 h2 h3 h4. 
- unificar ler Trator unico
- criar tabelas do banco ao abrir DB, se nao existirem. 
- completar UT no svc-teste
- PATCH tratores

===================
Welcome to the docs wiki!

Introdução

Descrição

APIs

Frontend

Backend/Serviços

Arduino

