O UnityAdapter foi desenvolvido com a intensão de separar a lógica do código do jogo de elementos da Unity.

Vários dos componentes da Unity não implementam interface e não são possíveis instanciar, dificultando bastante na criação de testes unitários para esses códigos.

Além disso podemos utilizar o UnityAdapter para extender as principais funcionalidades dos componentes da Unity e criar o nosso próprio comportamento.

```
📦 UnityAdapter
 ┣ 📂 _Interface
 ┣ 📂 Components
 ┣ 📂 Debugging
 ┣ 📂 Extensions
 ┣ 📂 Handlers
 ┣ 📂 Inspector
 ┗ 📜readme.md
```