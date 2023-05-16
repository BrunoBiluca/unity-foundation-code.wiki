O UnityFoundation.Code foi feito para agrupar várias funcionalidades a fim de auxiliar no desenvolvimento de games utilizando a Unity. Esse pacote contém códigos auxiliares, estruturas de dados e adaptadores da Unity.

Principais funcionalidades:

- Código auxiliar para programação assíncrona na Unity
- Container de Injeção de Dependências
- Controlador de carregamento de cenas
- Variadas estruturas de dados para auxiliar na organização do código
- Principais operações matemáticas
- Adaptação da Unity a fim de proporcionar interfaces genéricas e auxiliar na criaçaõ de testes automatizados.

## Importação e uso da biblioteca

### Importação pelo GitHub

A forma mais simples de importar o pacote e garantir sempre ter uma versão atualizada é por meio da importação pela url do github.

Para isso abra o *Package Manager* e na opção de *Add package from git URL* adicione a seguinte url:

```
https://github.com/BrunoBiluca/unity-foundation-code.git?path=/Assets/UnityFoundation.Code
```

Por meio desse link o Package Manager da Unity irá baixar o a pasta selecionada na raiz do projeto.

### Importação por .unitypackage

O pacote `unityfoundation-code.unitypackage` pode ser baixado e importado no Editor da Unity.

Depois de importado alguns pacotes devem ser adicionados ao `manisfest.json` por serem dependências desses pacote.

```json
{
    "com.unity.inputsystem": "1.4.4",
    "com.unity.textmeshpro": "3.0.6"
}
```

### Importação do pacote TestUtility

Durante o desenvolvimento dos testes automatizados do UnityFoundation.Code foi criado também o pacote TestUtility.

Esse pacote disponibiliza várias estruturas para ajudar na criação de testes automatizados no ambiente da Unity.

Para utilizá-lo basta abrir o *Package Manager* e na opção de *Add package from git URL* adicionar a seguinte url:

```
https://github.com/BrunoBiluca/unity-foundation-code.git?path=/Assets/UnityFoundation.TestUtility
```