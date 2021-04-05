# ValueOf

Este pacote tem como objetivo padronizar a criação de ValueObjects respeitando seus princípios de se imutável, impedir instâncias inválidas e prover uma forma de igualdade através de valores.

## Classe ValueOfBase
Esta [classe](https://github.com/ThiagoAcam/ValueOf/blob/main/src/ValueOf/ValueOfBase.cs) provê a parte principal, ela foi construída para fornecer o molde e as formas de implementar os princípios supracitados. Ela é considerada _base_ pois caso você queria, você pode construir um ValueOf com suas próprias especificações, como por exemplo a versão [ValueOf.FluentValidation](https://github.com/ThiagoAcam/ValueOf/wiki/ValueOf.FluentValidation) que herda da _ValueOfBase_ para ter as mesmas características, mas implementa uma forma de validar os ValueObjects através do Fluent Validation.

Nesta classe recebemos 2 tipos genéricos:<br/>
**TValue** - É o valor do ValueObject, pode ser uma _string_ para representar um CPF ou uma _Tuple (string logradouro, string numero, string bairro, string cidade, string uf)_ para representar um enedeço;<br/>
**TThis** - É a própria classe que está implementando o ValueOf, esse tipo é utilizado para gerar o método abstrato _Equals_ que deverá ser implementado para garantir a igualdade, por exemplo.<br/>

### Propriedades
Temos uma variável privada, uma pública e um getter público:<br/>
**_value** - É uma propriedade readonly privada que receberá o valor informado no momento de construção do objeto, após receber um valor ela não será mais alterada;<br/>
**IsValid** - É uma propriedade readonly pública que guardará a informação se o ValueObject é válido ou não, ela recebe o retorno da função _Validate_ no momento de construção do objeto;<br/>
**Value** - Esse é o getter público que garantirá acesso ao valor informado no momento de construção do objeto. Caso a propriedade _IsValid_ estiver com valor _false_ este getter lançará a exceção _ValueObjectInvalidException_.<br/>

### Construtor
Temos apenas 1 construtor nessa classe, e ele sempre deverá ser evocado palas classes que herdam desta. Este construtor garante a imutabilidade e validade do ValueObject uma vez que é ele responsável por guardar o valor e validar o ValueObject.

### Métodos Abstract
**protected abstract bool Validate()** - Este método deve ser implementado por quem está criando o ValueObject para validar seu valor. Ele retorna um _bool_ que será guardado na propriedade _IsValid_;<br/>
**protected abstract bool Equals(TThis obj)** - Este método deve ser implementado por quem está criando o ValueObject para prover uma forma de igualdade para os ValueObjects através de seus valores.<br/>

### Métodos de instância
**public override bool Equals(object obj)** - Este método válida se o objeto é do mesmo tipo _TThis_, verifica se é de mesma referência e chama o _protected abstract bool Equals(TThis obj)_ específico do ValueObject;<br/>
**public override int GetHashCode()** - Método sobrescrito para fornecer uma forma padrão de gerar o HashCode;<br/>
**public static bool operator ==(ValueOfBase<TValue, TThis> a, ValueOfBase<TValue, TThis> b)** - Aqui estamos sobrescrevendo o operador de igualdade para que ele tenha o mesmo comportamento do _Equals_;<br/>
**public static bool operator !=(ValueOfBase<TValue, TThis> a, ValueOfBase<TValue, TThis> b)** - Aqui estamos sobrescrevendo o operador de diferença para ele ser uma negação da igualdade;<br/>
**public static implicit operator TValue(ValueOfBase<TValue, TThis> a)** - Aqui estamos criando um conversor para o tipo _TValue_, por exemplo, caso criemos uma classe _Temperatura_ que faz herença de _ValueOf<double, Temperatura>_, ao fazer o parse para _double_ chamando _double.Parse(temperatura)_ obteremos o valor _double_ do getter _Value_.<br/>
**public override string ToString()** - Provemos um _ToString_ padrão que evoca o _ToString_ do _TValue_.

## Classe ValueOf
Enquanto a classe _ValueOfBase_ serve como molde, a classe [ValueOf](https://github.com/ThiagoAcam/ValueOf/blob/main/src/ValueOf/ValueOf.cs) é a que deve ser usada para criar seus ValueObjects pois é a especialização. Neste momento ela apenas tem um construtor que evoca o construtor de _ValueOfBase_, mas futuramente poderemos trazer outras especializações para esta classe.

### Exemplos
Para ver como criar alguns ValueObjects usando este projeto [clique aqui](https://github.com/ThiagoAcam/ValueOf/tree/main/sample/ValueOf.Demo/ValueObjects) para acessar os exemplos da demo.
