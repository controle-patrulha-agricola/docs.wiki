TAREFAS


P0
- (SMALL) erros devem retornar o errorCode como "erro campo required vazio" PATRULHAAGRICOLA_CADASTROS_ERROR_BAD_REQUEST e demais valores 
- (SMALL-) UT pro errorCode acima
- melhorar mensagem "erro campo required vazio", dizer qual campo esta faltando. UT
- Patch nao pode aceitar campos com tamanho alem do definido na spec (== POST). UT
- Não usar "map[string]interface{}" no listar tratores para evitar ordem aleatora campos json (GET tratores ta ok)


P1
- logs com context do GIN. 
- user log com Info, Debug e Error(). Zerolog ou github.com/sirupsen/logrus
- todo debugID retornado na API deve aparecer no log
-  

P2
- migrar para svc-tratores
- incluir validacao de JWT token nas APIs
- incluir autorizacao de JWT token nas APIs

DONE: 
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

