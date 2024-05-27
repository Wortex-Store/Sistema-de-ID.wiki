# Sistema de ID

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de id!**

### wortex_systemid

```lua 
-- Pegar o nome da conta atraves do id
exports['wortex_systemid']:getAccByID ( id ) -- (Server-Side) [ id= numero do id a ser consultado ] { Será retornado o nome da conta, ou valor booleano false }

-- Pegar o id atraves do nome da conta
exports['wortex_systemid']:getIDbyAcc ( acc ) -- (Server-Side) [ acc = nome da conta a ser consultado ] { Será retornado o id da conta, ou valor booleano false }

```
