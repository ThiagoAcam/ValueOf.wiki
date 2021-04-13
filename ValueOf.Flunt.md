# ValueOf.Flunt
Este pacote usa como base o [ValueOf](https://github.com/ThiagoAcam/ValueOf/wiki/ValueOf), e especializa a forma de validar os ValueObjecs usando [Flunt](https://github.com/andrebaltieri/Flunt). Nas implementações que você verá abaixo as classes recebem os tipos genéricos _TThis_ e _TValue_, para entender para que servem, por gentileza, acesse a Wiki do [ValueOf](https://github.com/ThiagoAcam/ValueOf/wiki/ValueOf) onde já está explicada essa parte. Como este projeto é apenas uma especialização, acredito que seja importante ler o projeto que é usado como base.

## Classe ValueOfWithFlunt
Esta classe serve para fazer a validação com Flunt e **disponibilizar os resultados dessa validação** para quem herda dela.<br/><br/>

### Propriedades
**Notifications** - Essa propriedade guarda as notificações do Flunt.<br/>

**HasNotifications** - Essa propriedade informa se há notificações na propriedade Notifications.<br/>

### Métodos
**protected override sealed bool Validate()** - Este método foi sobrescrito com _sealed_ pois ele não deve ser implementado por quem herda desta classe, uma vez que a validação será feita através do método _Validations_ que deve ser implementado por quem herda desta classe. <br/>

**protected abstract void Validations()** - Este método deve ser implementado para adicionar as regras que validão o Value Object e usar os métodos _AddNotificios(s)_ para informar as notificações para o Flunt.<br/>

**protected abstract void AddNotification(T)** - Este método deve ser chamado apenas dentro do método _Validations()_ para adicionar as notificações para o Flunt.<br/>

### Exemplos
Para ver como criar alguns ValueObjects usando este projeto [clique aqui]
(https://github.com/ThiagoAcam/ValueOf/tree/main/sample/ValueOf.Demo/ValueObjectsWithFlunt).<br/><br/>

Para ver como criar alguns ValueObjects usando este projeto e validações usando Contracs [clique aqui](https://github.com/ThiagoAcam/ValueOf/tree/main/sample/ValueOf.Demo/ValueObjectsWithFluntContract).
