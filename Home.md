TAREFAS


P0


P1
- logs com context do GIN. 
- user log com Info, Debug e Error(). usar a) Zerolog ou b) github.com/sirupsen/logrus
- todo debugID retornado na API deve aparecer no log
- o nome do serviço tambem deve estar no log (porque iremos ler uma unica pagina de logs saidas de todos os serviços)
- incluir validacao de JWT token nas APIs

P2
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

