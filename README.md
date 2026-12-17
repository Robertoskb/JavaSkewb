# JavaSkewb

JavaSkewb é uma aplicação desktop para estudar e praticar resoluções do quebra-cabeça Skewb. Desenvolvida em Java com JavaFX, ela combina um modelo completo do cubo, catálogos de casos, geração de scrambles e cronometragem.

> Versão atual: 1.1

## Funcionalidades

- **Aprender:** navegue por casos dos métodos NS, EG2, FL e FF, visualize o Skewb e consulte o scramble correspondente.
- **Gerenciar algoritmos:** adicione soluções digitando manualmente ou usando os movimentos disponíveis, marque casos como favoritos e atribua status de aprendizado.
- **Praticar:** gere scrambles para NS ou EG2, visualize o cubo, acompanhe o tempo e use o modo de treino fixando um caso.
- **Consultar ID:** converta um ID de estado em um Skewb e obtenha um scramble de solução.
- **Ordenar e exportar:** organize casos por número ou estado e exporte ou importe algoritmos em arquivos JSON.

## Tecnologias

- Java 21
- JavaFX 22
- Maven
- Gson
- Arquitetura modular baseada em Java Platform Module System (JPMS)

## Pré-requisitos

- JDK 21 ou superior
- Maven 3.8 ou superior
- Git

## Executando o projeto

Clone o repositório e execute:

```powershell
git clone https://github.com/Robertoskb/JavaSkewb.git
cd JavaSkewb
mvn clean package
java -jar target\JavaSkewb-1.1-SNAPSHOT-jar-with-dependencies.jar
```

Também é possível abrir o projeto como projeto Maven em uma IDE como IntelliJ IDEA ou Eclipse.

## Desenvolvimento

Compilar o projeto diretamente com Maven:

```powershell
mvn clean compile
```

Caso a IDE não configure o JavaFX automaticamente, confirme que o JDK usado é o Java 21 e que o projeto Maven foi importado corretamente.

## Estrutura do projeto

```text
src/
├── main/
│   └── java/
│       └── br/com/javaskewb/
│           ├── core/       # Modelo do cubo, movimentos, estados e busca
│           ├── scrambles/  # Configurações e geração de scrambles
│           ├── Controller/ # Controladores JavaFX e componentes visuais
│           ├── DataManager/# Persistência de casos e IDs
│           └── ui/         # Entrada da aplicação e gerenciamento de telas
└── resources/
    └── br/com/javaskewb/ui/
        ├── *.fxml          # Telas JavaFX
        └── css/            # Estilos das telas
Core/
└── README.md               # Documentação detalhada do núcleo
```

O núcleo principal está em `src/main/java/br/com/javaskewb/core`. Ele representa centros e cantos, aplica notações WCA e avançadas, codifica estados e executa buscas BFS. A documentação técnica dessa camada está em [`Core/README.md`](Core/README.md).

## Dados locais

O JavaSkewb salva suas informações na pasta do usuário:

- `%USERPROFILE%\.javaskewb\data.json`: status, favoritos e algoritmos dos casos.
- `%USERPROFILE%\.javaskewb\idsWCA.bin`: lista opcional de IDs válidos usada pela consulta por ID.

O arquivo `idsWCA.bin` precisa conter IDs `long` ordenados em formato binário. Sem esse arquivo, a tela de consulta por ID não fica disponível.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
