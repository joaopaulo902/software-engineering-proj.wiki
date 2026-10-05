### Exemplo: Diagrama de Classes UML em Mermaid

```mermaid
classDiagram
    class Usuario {
        +String nome
        +String email
        +autenticar()
    }
    class Pedido {
        +int id
        +float valorTotal
        +finalizar()
    }
    Usuario "1" --> "*" Pedido : realiza
```