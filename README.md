# semana_02
continuação desse repositório https://github.com/luizoliveira-art/semana-01

# Nome completo do estudante: 
LUIZ FELIPE LANDIM MACEDO OLIVEIRA

# Objetivo do projeto: 
Evoluir a API Flask desenvolvida na atividade anterior, implementando o cadastro, a listagem e a consulta de chamados por identificador. Os dados deverão permanecer em memória, utilizando estruturas Python.

O desenvolvimento deve acompanhar as videoaulas da semana. Não é necessário utilizar banco de dados nesta etapa.

# Como instalar as dependências com uv sync --locked:
Digitar no terminal: 
pip install Flask e
pip install uv

# Como executar a aplicação:
Digitar no terminal: 
uv run flask --app app run --host=0.0.0.0 --port=5000

# Testees
Abra um segundo terminal, clicando no ícone +, e então execute o seguinte código:
curl -i -X POST http://127.0.0.1:5000/chamados \
  -H "Content-Type: application/json" \
  -d '{
    "titulo": "Impressora sem conexão",
    "descricao": "A impressora do laboratório não aparece na rede.\nJá verifiquei o cabo de rede.",
    "solicitante": "Ana",
    "prioridade": "media"
  }'

--Listar todos os chamados (deve retornar status 200 com o chamado cadastrado)
curl -i http://127.0.0.1:5000/chamados

--Buscar pelo ID 1 (deve retornar status 200 com o chamado)
curl -i http://127.0.0.1:5000/chamados/1

--Buscar por um ID inexistente (deve retornar status 404)
curl -i http://127.0.0.1:5000/chamados/99

# Resposta esperada
Na rota cadastrar chamados
Status HTTP: 201 
e o chamado criado

Na rota Listar chamados
status HTTP: 200
Um array JSON com todos os chamados cadastrados.
Se não tiver nenhum chamado, deverá retornar []

Na rota Consultar por Id
status HTTP: 200
Os dados do chamado correspondente.
Se não existir, deverá retornar status HTTP 404
E "mensagem": "Chamado não encontrado"
