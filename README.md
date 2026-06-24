# ☕Guia de Estudos Java para Iniciantes  #

## <a href="https://notebooklm.google.com/notebook/e50b4377-0c10-43d6-81ce-bed3c2620ad3">NotebookLM - Guia de Estudos Java</a> <br>

A criação desse repositório foi feita com intuito de ajudar e facilitar a vida de quem deseja aprender a **linguagem Java** totalmente do zero de forma altamente didática e direta ao ponto.

Se você deseja iniciar os seus primeiros passos no Java ou deseja revisar os conceitos que estudou na faculdade, saiba que esse repositório foi feito pra ajudar você.
<br>

## Resumo da história do Java ##
*O Java é uma linguagem de programação orientada a objetos criada em 1991 por James Gosling na Sun Microsystems. Inicialmente chamada de Oak, foi projetada para conectar eletrodomésticos e dispositivos inteligentes. Seu grande diferencial foi a máquina virtual (JVM), permitindo o lema: "escreva uma vez, rode em qualquer lugar".*

### Fontes utilizadas - Textos ###
* <a href="https://www.devmedia.com.br/guia/linguagem-java/38169" target="_blank">Guia de Estudos Java para Iniciantes - DevMedia</a> <br>
* <a href="https://www.rocketseat.com.br/blog/artigos/post/como-comecar-aprender-java-guia-iniciantes" target="_blank">Guia para iniciantes com Java - RocketSeat</a> <br>
* <a href="https://www.alura.com.br/artigos/java" target="_blank">Java: o que é, linguagem e um Guia para iniciar na tecnologia - Alura</a> <br>
* <a href= "https://dev.java/learn/language-basics/" target="_blank">Documentação - Conceitos Básicos em Java</a> <br>

### Fontes utilizadas - Vídeos ###
* <a href="https://www.youtube.com/watch?v=OIYWA1GwCEs" target="_blank">Se não aprender JAVA com esse video. - ̗̀ DESISTE ̖́- - Curso de programacao iniciante - Créditos: Fiasco</a> <br>
* <a href="https://www.youtube.com/watch?v=nODe5lFcGpg" target="_blank"> Curso de PROGRAMAÇÃO JAVA para INICIANTES | Fundamentos + Programação Orientada Objetos - Créditos: Fernanda Kipper</a> <br>


## Prompts utilizados no NotebookLM
**Importante:** Para cada prompt, o NotebookLM gerou respostas detalhadas e estruturadas, que podem ser encontradas nos arquivos correspondentes, isso também irá depender diretamente do prompt usado. 

### Prompt 1
"Guie-me totalmente do zero de como posso aprender Java, preciso que me  ajude a como configurar a IDE e qual é o plano de estudos.

Para cada Módulo, coloque quais serão as seções de cada módulo <br>

Exemplo:<br>
&nbsp;&nbsp;Aprender a Base
    <br>&nbsp;&nbsp;- Tipos de dados
    <br>&nbsp;&nbsp;- Seu primeiro programa em Java"

### Resposta do NotebookLM
Com certeza! Aqui está o seu plano de estudos detalhado, estruturado por módulos e seções, começando pela preparação do seu computador.
- Configurando o Ambiente e a Base

    Instalação da IDE (Recomendo o IntelliJ IDEA Community, que é gratuito) e do Java Development Kit (JDK).
    Entendendo a Máquina Virtual Java (JVM).
    Criando o seu primeiro programa: "Olá, Mundo!".
    Variáveis e Tipos Primitivos (números inteiros, decimais, textos e booleanos).

- Lógica de Programação

    Estruturas Condicionais para tomada de decisão (if e else).
    Estruturas de Repetição para repetir tarefas (for e while).
    Trabalhando com listas de dados: Vetores (Arrays) e ArrayLists.

- Programação Orientada a Objetos (O coração do Java)

    O que são Classes (o molde) e Objetos (a criação a partir do molde).
    Atributos, Construtores e Métodos.
    Modificadores de Acesso (public, private, protected).
    Os 4 pilares: Abstração, Encapsulamento, Herança e Polimorfismo.

- Tópicos Essenciais Avançados

    Tratamento de Exceções (como lidar com erros no código usando try/catch).

O IntelliJ IDEA é uma excelente escolha de IDE para iniciantes porque, além de ser moderno, ele permite baixar e instalar o JDK automaticamente no momento em que você cria o seu primeiro projeto.
Podemos começar agora com o passo a passo para você baixar e instalar o IntelliJ no seu computador.

<br>

### Prompt 2 ###
"Estou praticando bastante Java, porém queria entender qual a diferença entre getters e setters, e em que casos ele são usados, cite exemplos visando a boas práticas de programação."

### Resposta do NotebookLM ###
Getters e setters são métodos usados para proteger os dados da sua classe, aplicando um conceito muito importante chamado de Encapsulamento.
A ideia principal é que você nunca deve deixar outras partes do código mexerem diretamente nas suas variáveis, pois isso pode causar erros. Para resolver isso, nós deixamos a variável restrita (usando a palavra private) e criamos duas "portas" de acesso:

    Getter (Pegar): É o método usado apenas para ler e mostrar o valor da variável para o usuário.
    Setter (Configurar): É o método usado para alterar o valor da variável de forma segura.

Exemplo de Boas Práticas: Imagine que você tem uma variável idade. Se ela fosse pública, qualquer pessoa poderia colocar uma idade impossível, como -5. Usando o encapsulamento, você a torna private e usa o setter para criar uma regra de validação:

<pre>private int idade; // Variável protegida

public int getIdade() {
    return this.idade; // Getter só mostra o valor
}

public void setIdade(int idade) {
    if (idade >= 0) { // O Setter permite criar regras antes de salvar o dado
        this.idade = idade; 
    }
}
</pre>
Dessa forma, você garante a integridade dos dados da sua aplicação.
Ficou clara a utilidade deles? Se quiser, podemos avançar para o próximo passo da Orientação a Objetos: os Construtores, que servem para inicializar esses dados quando criamos algo novo


## Importante!
Seja claro no prompt que você enviar para o NotebookLM, pois quanto mais detalhado for o prompt, mais clareza será a resposta. Isso vai te ajudar a entender melhor os conceitos e a aplicá-los de forma correta.

### Resumo 
- Java e JVM: O Java é uma linguagem portátil, o que significa que você escreve o código uma vez e ele roda em qualquer lugar. Isso acontece graças à JVM (Máquina Virtual Java), que traduz e executa o seu programa no computador. <br>
- Variáveis e Tipos: São espaços na memória para guardar informações. Como o Java é fortemente tipado, você precisa dizer o que está guardando, usando tipos como int (números inteiros), double (decimais), boolean (verdadeiro/falso) e String (textos). <br>
- Tomada de Decisão (if/else): Estruturas que fazem o programa tomar decisões com base em condições. Por exemplo: se (if) for verdadeiro, faça isso; senão (else), faça aquilo. <br>
- Laços de Repetição (for e while): Usados para automatizar e repetir um bloco de código várias vezes até que uma condição seja atingida, poupando trabalho manual. <br>
- Listas de Dados: Se precisar guardar vários valores juntos, você pode usar Vetores (Arrays), que têm um tamanho fixo, ou ArrayLists, que são listas dinâmicas e permitem adicionar ou remover itens livremente.


#### Prompts Reutilizáveis
1- "Explique detalhadamente o conceito de [ASSUNTO] em Java, forneça exemplos práticos e boas práticas de programação." <br>
2- "Crie um plano de estudos completo para aprender [ASSUNTO] em Java, incluindo tópicos, sub-tópicos e exercícios." <br>
3 - "Explique a diferença entre [conceito1] e [conceito2] em Java, fornecendo exemplos práticos e boas práticas de programação." <br>
4 - "Quero revisar o conceito de [ASSUNTO] em Java, seja direto e objetivo, antecipe possíveis dúvidas sobre o assunto." <br>