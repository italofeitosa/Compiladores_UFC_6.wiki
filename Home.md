# **Projeto de Construção de Compiladores**

### Membros da Equipe 06
* Gustavo da Silva Monteiro 0322848
* Francisco Ítalo Aurélio Feitosa 0315110
* Kevin Barros Cavalcante 0322838
* Mario Sofrônio Moreira 0300136

###  Professor
* Francisco Heron de Carvalho Junior

### Objetivo do Projeto

O projeto tem como objetivo por em pratica os conceitos teóricos das disciplina de Construções de Compiladores, ministrada pelo professor Heron de Carvalho pela Universidade Federal do Ceará. Como a disciplina possui duas abordagem a teórica e a prática, então como parte prática da disciplina temos a implementação de um compilador para a linguagem MiniJava, conforme as orientações e metodologia proposta no livro-texto.

### Forma de Acompanhamento do Projeto

O projeto será composto por 5 entregas  periódicas, no caso serão entregues 5 módulos de forma incremental. As entregas serão acompanhadas pelo professor. Durante as entregas serão questionados dificuldades, avanços no projeto e são dadas orientações. As etapas de acompanhamento são:

1. Análise Léxica, Sintática e Análise Semântica do Compilador. 
1. Árvore Sintática Abstrata, Tabela de Símbolos e Verificação de Tipos.
1. Registros de ativação e Tradução para o código intermediário1. 
1. Blocos Básicos e Traços e Seleção de Instruções.
1. Análise de Longevidade e Alocação de Registradores.

### Acompanhamentos

* **A equipe optou por utilizar a IDE Eclipse, o pluguin do JavaCC(MiniJava) e como repositório o GitHub.**

**1. Análise Léxica, Sintática e Análise Semântica do Compilador** 

Data: 23/03/2015

A equipe não entregou o modulo da primeira entrega, sendo principal motivo a configuração de ambiente, então resultou em um atraso.

* **Principais Dificuldades**

A equipe encontrou dificuldades nos aspectos técnicos da linguagem MiniJava, assim como a configuração do ambiente para o desenvolvimento do projeto. As principais dificuldades encontradas pela equipe foram a ambientação com a linguagem e erros após a configuração do ambiente de desenvolvimento. 

**2. Árvore Sintática Abstrata, Tabela de Símbolos e Verificação de Tipos.**

Data: 15/04/2015
 
A equipe entregou o modulo da segunda entrega completa e recuperou o atraso gerado da primeira entrega, tornando o acompanhamento das entregas na data correta.

* **Principais Avanços**

A equipe conseguiu se ambientar com a linguagem MiniJava e configurar o Ambiente de envolvimento retirando todos os erros. Após a ambientação da equipe, as entregas atrasadas foram implementadas e integradas com a segunda entrega, assim todas as entregas estão no acompanhamento correto.

* **Contribuição dos Membros**


Gustavo Monteiro

     Criação do main e goal.
     Criação da tabela de simbolos
     Correção de Bugs

Ítalo Feitosa

     Criação do Projeto no GitHub
     Criação do Analisador Lexico do minijava.
     Criação dos Visitors
     Correção de Bugs

Kevin Barros

     Criação de Classe de teste, para executar o teste de analise lexica, sintatica e semantica. Chamada do viisitor para testar a tabela de simbolos e arvore sintatica.
     Correção de Bugs

Mário Moreira

     Criação dos Tokens Minijava.
     Extensão do MiniJavaLexer para criar o Parser.
     Correção de Bugs



* **Principais Dificuldades**
     * Corrigir erros do Ambiente de desenvolvimento, no caso Eclipse com plugin do JavaCC.
     * Implementação da árvore sintática abstrata.(Sendo implementa com sucesso) 
     * Implementação dos Visitors. (Forma de compatibilidade com as classes abstratas na hora de implementar os métodos)
     * Quantidade de código a ser implementados, pois precisava de bastante percepção.
     * Por ser bastante complexa a entrega o tempo não ajudou muito. 


**3. Registros de ativação e Tradução para o código intermediário1.** 

Data 06/05/2015

A equipe está implementando o módulo da terceira entrega, assim integrando com módulos jé implementados anteriormente. A equipe implementou os Frames, mas o código intermediário possui erros.

* **Principais Avanços**

Como principal avanço temos a implementação dos registros de ativação e na geração de código intermediário. Com isso efetuamos mais uma integração de modulo para o compilador.

* **Contribuição dos Membros**


Gustavo Monteiro

     Inicio da tradução do código intermediário.
     Correção de Bugs

Ítalo Feitosa

     Criação da Wiki do Projeto
     Criação do Relatorio de Atividades, Procedimentos e Acompanhamento do Projeto.
     Correção de Bugs

Kevin Barros

     Organização das Classes do livro.
     Remoção das partes desnecessárias.
     Correção de Bugs

Mário Moreira

     Criação dos Registros de Ativação.
     Correção de Bugs


* **Principais Dificuldades**

     * Problemas com permissões com sistemas de arquivos. Dificuldades na escrita de arquivos criados por membros da equipe.
     * Problemas com o git no caso um revert ocorrido de um commit.
     * Ambientação com a wiki do GitHub
     * Tivemos problemas na implementação do código intermediário. 


**4. Blocos Básicos e Traços e Seleção de Instruções.**

Data 25/05/2015

A equipe começou a implementar o módulo da quarta entrega, conseguindo remover alguns erros da entrega passada, assim corrigindo o código intermediário. Inicio da implementação das árvores canônicas, mas não conseguimos finalizar a Seleção de Instruções.

* **Principais Avanços**


Corrigir bugs da entrega passada como do código intermediário, Conseguimos avançar e ficar condizente a 3° entrega. Iniciamos a implementação dos Blocos Básicos.

* **Contribuição dos Membros**

Gustavo Monteiro

     * Correção de bugs nas entregas anteriores.


Ítalo Feitosa

     * Criação do Relatório de atividades da 4° Entrega
     * Classes de selecao de instrução adicionadas.

Kevin Barros

     * Classes de selecao de instrução adicionadas.
     * Correção de bugs nas entregas anteriores.


Mário Moreira

     * Correção de bugs do código intermediário e adição das classes da árvore canônica.
     * Correção das classes com erros.

    


* **Principais Dificuldades**


O código é bastante complexo, no que demandou bastante tempo, assim como a compreenção para implementação. Problemas com a internet no que dificultou a comunicação da equipe e atrasando o desemvolvimento do trabalho.



**5. Análise de Longevidade e Alocação de Registradores.**

Data 17/06/2015

A equipe começou a implementar o módulo da quinta entrega com as classes do livro, como a entrega passada ocorreram muito bugs, então cocamos em corrgir erros da entrega passada, assim conseguindo consertar o código. 

* **Principais Avanços**

Corrigir bugs da entrega passada como do código Blocos Básicos e Traços e Seleção de Instruções, Conseguimos avançar e ficar condizente a 4° entrega. Iniciamos a implementação dos Análise de Longevidade.



* **Contribuição dos Membros**

Gustavo Monteiro



     * Criação e Revisão do Relatŕio  de Atividades da  5° entrega.
     * Revisaõ de código



Ítalo Feitosa


     * Commit inicial da parte 5 (Alocação de Registradores)
     * Criação do Relatório de atividades da 5° Entrega



Kevin Barros



     * Correção de bug das classes Translate
     * Correção de bugfix do Mipsframe


Mário Moreira



     * Correção de bugs
     * Commits da parte Inicial de Alocação de Registro
    


* **Principais Dificuldades**

Como principal dificuldade  foi a integração com os módulos anteriores, por um problema na parte anterior, assim não conseguimos testar.


**6. Análise Final do Trabalho.**

* **Relatório**

Conseguimos implementar quatro módulos e iniciamos o último, mas com alguns erros. A integração de todos os módulos não foi realizada com sucesso, pois o módulo que contém o Type Checking existem alguns erros que a equipe não conseguiu localizar e corrigir a tempo.
Os módulos de Análise Léxica, Sintática, Análise Semântica, Árvore Sintática Abstrata e Tabela de Símbolos do compilador estão completamente integradas sem nenhum bug encontrado. Os demais módulos estão implementados, mas não estão totalmente integrados, e, por isso, não está buildando corretamente. 


* **Testes Realizado no Código**


     * Análise Léxica, Sintática e Análise Semântica do Compilador. (Testes realizados, estão tudo ok)

     * Árvore Sintática Abstrata, Tabela de Símbolos e Verificação de Tipos. (Testes realizados, estão tudo ok, exceto pela Verificação de Tipos)

     * Registros de ativação e Tradução para o código intermediário. (Testes realizados, mas apresenta erros pela falta de integração dos módulos)

     * Blocos Básicos e Traços e Seleção de Instruções. (Testes realizados, mas apresenta erros pela falta de integração dos módulos)

     * Análise de Longevidade e Alocação de Registradores. (Testes não realizados)


* **Principais Dificuldades**

Como principal dificuldade encontrada pela equipe em geral, foi a integração de todos os módulos, devida a grande complexidade de implementação do compilador. As informações na literatura são escassas, pois há pouco material abordando a implementação do compilador, assim a equipe sentiu falta de suporte de implementação(como fórum).
