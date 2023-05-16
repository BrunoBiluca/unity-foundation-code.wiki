> ⚒️ `/DataStructures/BinaryDecisionTree`

Estrutura de dados utilizada para organizar comportamentos de forma hierárquica binariamente.

Cada nodo da árvore é executado, caso o resultado da execução seja verdadeiro o próximo nodo registro será executado, caso falso será executado o nodo de falha.

### Exemplo de uso

```csharp
var decisionTree = new BinaryDecisionTree(
    new BinaryDecision(
        () => {
            Debug.Log("first");
            return true;
        })
        .SetNext(new BinaryDecision(() => {
            Debug.Log("success");
            return true;
        }))
        .SetFailed(new BinaryDecision(() => {
            Debug.Log("failed");
            return true;
        }))
);

decisionTree.Execute();
// result: first
// result: success
```