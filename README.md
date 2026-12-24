# Desafio · Contatos em CSV e TOON

Gerenciador de contatos em Java que importa contatos de um arquivo CSV, salva a lista em um arquivo `.toon` (blocos `chave: valor`) e lê esse arquivo de volta.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Desafio da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul) sobre leitura e escrita de arquivos em formatos diferentes. O projeto do IntelliJ se chama `Desafio2511`.

## Funcionalidades

- Lê `contatos.csv` (separador `;`, primeira linha é o cabeçalho) com id, nome, e-mail, telefone e data de nascimento
- Grava a lista em `contatos.toon`, um bloco por contato:

  ```
  {
   id: 1
   nome: ...
   email: ...
   telefone: ...
   nascimento: ...
  }
  ```

- Lê o `contatos.toon` de volta e imprime os contatos dos dois formatos
- `ContatoService` já prevê salvar em CSV e manter os outros formatos atualizados a cada contato adicionado (JSON, YAML e XML estão comentados)

## Estrutura

| Classe (pacote `service`) | Responsabilidade |
|---|---|
| `Contato` | Modelo do contato |
| `CarregarCSV` | Lê o CSV usado pelo `Main` |
| `CsvService` | Grava e lê `contatos.csv` |
| `ToonService` | Grava e lê `contatos.toon` |
| `ContatoService` | Adiciona contato e atualiza os arquivos |
| `Main` | Ponto de entrada: CSV → TOON → leitura do TOON |

```
.
├── contatos.csv
├── contatos.toon
└── src/service/   Main, Contato, CarregarCSV, CsvService, ToonService, ContatoService
```

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

Os arquivos de dados são lidos da **raiz do repositório**, então rode a partir dela:

```bash
javac -encoding UTF-8 -d out src/service/*.java
java -cp out service.Main
```

Atenção: o programa sobrescreve `contatos.toon`.

## Problemas conhecidos

- O `contatos.csv` do repositório só tem o cabeçalho, e com vírgulas (`ID,Nome,Email,...`), enquanto o código espera `;`. Do jeito que está, o programa roda mas mostra listas vazias. Para testar, adicione linhas como `1;Fulano;fulano@exemplo.com;0000-0000;01/01/2000`.
- `Contato` tem um construtor `Contato(String, String, String)` vazio que não é usado.

## Status e próximos passos

Concluído. Ideias:

- Corrigir o CSV de exemplo com dados fictícios no formato `;`
- Juntar `CarregarCSV` e `CsvService.carregarCSV()`, que fazem a mesma coisa
- Testes JUnit de ida e volta (CSV → TOON → lista igual à original)

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
