|  | **CSU001 - Buscar páginas** |
| -------- | ------- |
| Atores | Usuário, Host(s) da(s) página(s), Banco de Dados. |
| Sumário | Buscar e armazenar pagina(s) da web. |
| Pré-condições | O Sistema deve ter acesso à internet e ao Banco de Dados. |
| Pós-condições  | As paginas estarão salvas no Banco de Dados. |


---
## CSU001 - Fluxo Principal
* 1 - O Usuário insere uma lista de urls e um filtro de urls e inicia a busca.
* 2 - O Sistema requisita o download de uma pagina ao Host.
* 3 - O Host retorna a página requisitada.
* 4 - O Sistema não encontra a página no Banco de Dados.
* 5 - O Sistema salva a página no Banco de Dados.
* 6 - O Sistema retorna para o passo 2 para cada url da lista atual.
* 7 - O Sistema retorna para o passo 2 com uma nova lista de urls adquiridas das paginas recebidas.
* 8 - O Sistema notifica Usuário sobre o fim da operação.


---
## CSU002 - Fluxo Alternativo
* 3.1 - O Host não retorna a página/recusa a requisição.
* * 3.1.1 - Pula para o passo 5.

* 3.2 - O Sistema não encontra o Host.
* * 3.2.1 - Pula para o passo 5.

* 4.1 - O Sistema encontra a página no Banco de Dados (página já salva)
* * 4.1.1 - Pula para o passo 5.


---
## CSU001 - Fluxo de exceção
* 1.1 - O Usuário fornece uma lista de urls vazia.
* * 3.1.1 - O Sistema notifica o Usuário sobre a lista vazia.
* * 3.1.2 - Fim do caso de uso.