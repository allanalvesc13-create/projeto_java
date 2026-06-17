# Java-Unama-trabalho

Este repositório contém implementações em Java de listas encadeadas simples e duplas.

## Estrutura do projeto

- `ListaSimples.java` - implementa uma lista simplesmente encadeada com operações para inserir no início, inserir no fim, inserir em posição, remover em posição, remover do fim, exibir e obter tamanho.
- `ListaDupla.java` - implementa uma lista duplamente encadeada com operações para inserir no início, inserir no fim, inserir em posição, remover do início, remover do fim, remover em posição, exibir e exibir em ordem reversa.
- `No.java` - classe de nó usada pela lista simplesmente encadeada.
- `NoDuplo.java` - classe de nó usada pela lista duplamente encadeada.
- `Java-Unama-trabalho.code-workspace` - arquivo de workspace do VS Code.

## Como compilar

Abra um terminal na pasta `Java-Unama-trabalho` e execute:

```powershell
javac *.java
```

Isso compilará todas as classes Java presentes na pasta.

## Como executar

O projeto não possui uma classe `main` pronta. Para testar as listas, crie uma classe separada com um método `main` ou use um arquivo de teste.

Exemplo de classe de teste:

```java
public class TesteLista {
    public static void main(String[] args) {
        ListaSimples lista = new ListaSimples();
        lista.inserirNoInicio(10);
        lista.inserirNoFim(20);
        lista.inserirNaPosicao(15, 1);
        lista.exibir();

        ListaDupla listaDupla = new ListaDupla();
        listaDupla.inserirNoInicio(5);
        listaDupla.inserirNoFim(25);
        listaDupla.exibir();
        listaDupla.exibirReverso();
    }
}
```

Compile e execute o teste com:

```powershell
javac TesteLista.java
java TesteLista
```

## Observações

- Os métodos principais tratam validações básicas de posição e exibem mensagens no console.
- Para um uso mais avançado, você pode adaptar as classes para retornarem valores ou lançarem exceções em vez de apenas imprimir mensagens.
