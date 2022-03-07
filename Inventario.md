funções exportáveis:

`takePlayerItem(itemID, amount)`

Esta função remove um item do inventário do jogador.

Parâmetros:
itemID: index do item registrado em cfg/inventory_cfg.lua.
amount: quantidade de items que você deseja remover.

**Retornos: sem retornos.**

`givePlayerItem(itemID, amount)`

Esta função adiciona um item ao inventário do jogador.

Parâmetros:
itemID: index do item registrado em cfg/inventory_cfg.lua.
amount: quantidade de items que você deseja adicionar.

**Retornos: sem retornos.**

`getPlayerWeight()`

Esta função retorna o peso do inventário.

Parâmetros: sem parâmetros.

**Retornos: retorna o peso do inventário.**

`getPlayerMaxWeight()`

Esta função retorna o peso máximo do inventário.

Parâmetros: sem parâmetros.

**Retorna: retorna o peso máximo do inventário.**

`getInventoryItems()`

Esta função retorna todos os items do inventário do jogador.

Parâmetros: sem parâmetros.

**Retornos: retorna um tabela em JSON, você deve usar fromJSON para converte-lá para LUA.**

`setPlayerWeight(w)`

Esta função seta o peso do inventário do jogador.

Parâmetros:
w: peso que você quer setar.

**Retornos: sem retornos.**

`addPlayerMaxWeight(mw)`

Esta função aumenta o peso máximo do inventário do jogador.

Parâmetros:
mw: Peso que você deseja adicionar.

**Retornos: sem retornos.**

`setPlayerMaxWeight(mw)`

Esta função seta o peso máximo do inventário do jogador.

Parâmetros:
mw: peso que você deseja setar.

**Retornos: sem retornos.**

`setTable(JSONtable)`

Esta função substitui a tabela dos items do inventário do jogador.

Parâmetros:
JSONtable: tabela JSON que você quer usar.

**Retornos: sem retornos.**