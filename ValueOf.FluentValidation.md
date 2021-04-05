# ValueOf.FluentValidation
Este pacote usa como base o [ValueOf](https://github.com/ThiagoAcam/ValueOf/wiki/ValueOf), e especializa a forma de validar os ValueObjecs usando Fluent Validation. Nas implementações que você verá abaixo as classes recebem os tipos genéricos _TThis_ e _TValue_, para entender para que servem, por gentileza, acesse a Wiki do [ValueOf](https://github.com/ThiagoAcam/ValueOf/wiki/ValueOf) onde já está explicada essa parte. Como este projeto é apenas uma especialização, acredito que seja importante ler o projeto que é usado como base.

## Classe ValueOfWithFluentValidation.WithNotifications
Esta classe serve para fazer a validação com Fluent Validation e **disponibilizar os resultados dessa validação** para quem herda dela.<br/><br/>

**TValidator** - Esse tipo genérico garante que a classe informada deve herdar de _AbstractValidator_ usando o _TThis_ e possuir um construtor vazio (_new()_), para que possa ser usada para validar validar a própria classe _TThis_ no método _Validate_.

### Propriedades
**ValidationResult** - Essa propriedade guarda o resultado do método _Validate_ do validation result, para que seja disponibilizado para quem está criando o objeto.

### Métodos
**protected override sealed bool Validate()** - Este método foi sobrescrito com _sealed_ pois ele não deve ser implementado por quem herda desta classe, uma vez que a validação será feita através do _TValidator_ informado. 

### Exemplos
Para ver como criar alguns ValueObjects usando este projeto [clique aqui](https://github.com/ThiagoAcam/ValueOf/tree/main/sample/ValueOf.Demo/ValueObjectsWithFluentValidation).

## Classe ValueOfWithFluentValidation.WithExceptions
Esta classe serve para fazer a validação com Fluent Validation e caso a validação falhe **é lançada uma exceção**.<br/><br/>

**TValidator** - Esse tipo genérico garante que a classe informada deve herdar de _AbstractValidator_ usando o _TThis_ e possuir um construtor vazio (_new()_), para que possa ser usada para validar validar a própria classe _TThis_ no método _Validate_.

### Métodos
**protected override sealed bool Validate()** - Este método foi sobrescrito com _sealed_ pois ele não deve ser implementado por quem herda desta classe, uma vez que a validação será feita através do _TValidator_ informado. 

### Exemplos
Para ver como criar alguns ValueObjects usando este projeto [clique aqui](https://github.com/ThiagoAcam/ValueOf/tree/main/sample/ValueOf.Demo/ValueObjectsWithFluentValidationWithExceptions).