⚒️ `/DataStructures/Optional`

Optional é um padrão de projeto que visa entender o comportamento dado o estado de um entidade. Quando dizemos que um valor é opicional, estamos explicitando que este valor pode existir ou não quando consultado. Isso ajuda a garantir que um determinado comportamento não seja executado caso o valor não exista.

Modo de uso

```csharp
var optionalValue = Optional<string>.Some("Manual do Mundo");
optionalValue.Some(value => Debug.Log(value));
// result: Manual do Mundo

var noneValue = Optional<string>.None();
string value = noneValue.OrElse("default value");
Debug.Log(value);
// result: default value
```