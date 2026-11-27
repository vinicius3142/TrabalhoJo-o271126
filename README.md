Descrição
A aplicação permite cadastrar veículos informando:

Categoria
Marca
Modelo
Placa
Cor
Ano
Valor da diária
O sistema realiza validações básicas dos campos obrigatórios e exibe uma mensagem de confirmação após o cadastro.
Requisitos de Ambiente
Para executar o projeto é necessário possuir:

Java JDK 8 ou superior
Eclipse IDE (ou outra IDE compatível com Java)
Sistema Operacional Windows, Linux ou macOS
Para verificar se o Java está instalado, execute:
Estrutura do Projeto
src/
└── locadoraCarrinhos/
    └── view/
        └── LocadoraCarrinhos.java
Compilação
Pelo terminal, acesse a pasta do projeto e execute:

javac -d bin src/locadoraCarrinhos/view/LocadoraCarrinhos.java
Se não ocorrer nenhum erro, os arquivos compilados serão gerados na pasta bin.
Execução
Após a compilação, execute o comando:

java -cp bin locadoraCarrinhos.view.LocadoraCarrinhos
A janela da aplicação será exibida na tela.
Execução pelo Eclipse
Abra o Eclipse.
Selecione File → Open Projects from File System.
Importe o projeto.
Localize a classe:
LocadoraCarrinhos.java
Clique com o botão direito sobre a classe.
Selecione Run As → Java Application.
Funcionalidades Implementadas
Cadastro de veículos.
Seleção de categoria.
Validação de campos obrigatórios.
Validação de valores numéricos.
Exibição dos dados cadastrados.
Limpeza automática dos campos após o cadastro.
Tecnologias Utilizadas
Java
Java Swing
Eclipse IDE
Git
GitHub
