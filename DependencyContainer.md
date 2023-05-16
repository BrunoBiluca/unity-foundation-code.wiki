⚒️ `/DataStructures/DependencyContainer`

Inversão de controle é um padrão de projetos que visa modularizar os componentes do projeto onde cada componente passa a receber suas dependências necessárias para a execução, assim cada compomente passa a ser tratado como uma entidade isolada e assim simplesmente testada de forma independente.

O sistema de IoC container implementado separada o container em duas classes:

- DependencyBinder
  - Responsável por registrar os tipos no container
- DependencyContainer
  - Responsável por resolver as instâncias requisitadas pelo cliente

Exemplo de uso

```csharp

class CustomClass {
    public string Field = "campo da classe";
}

DependencyBinder binder = new();
binder.Register("a");
binder.Register(1);
binder.Register<CustomClass>();

IDependencyContainer container = binder.Build();
var customClassInstance = container.Resolve<CustomClass>();

Debug.Log(customClassInstance.Field);
// result: campo da classe
```

Outras funcionalidades

- IDependencySetup, classes que implementam o IDependencySetup recebem a passagem de parâmetros pelo método implementado. Muito utilizado para classes `MonoBehaviour` que sua instanciação é contralada pela Unity.

```csharp
public class CustomClass : MonoBehaviour, IDependencySetup<string, int> {
    public string field1;
    public int field2;

    public void Setup(string param1, int param2) {
        field1 = param1;
        field2 = param2;
    }
}

DependencyBinder binder = new();
binder.Register("passado por parametro");
binder.Register(123456);
binder.Register<CustomClass>();

IDependencyContainer container = binder.Build();
var customClassInstance = container.Resolve<CustomClass>();
Debug.Log(customClassInstance.field1);
Debug.Log(customClassInstance.field2);
// result: passado por parametro
// result: 123456
```

- IContainerProvide, classes que implementam o IContainerProvide recebem a instância do `IDependencyContainer` e podem utilizar esse container para resolver outras instâncias.
