authors: Kennedy Richard S. Guerra
author-urls: https://kennedyrichard.com/pt-br
translators: Kennedy Richard S. Guerra
translator-urls: https://kennedyrichard.com
keywords: GUI
          GUIFT
          stand-in widgets
          widgets substitutos
          widgets representantes
          abordagem
          estudo de caso
          shaders
          swshi
          p3dswshi
description: Ensaio sobre uma nova abordagem proposta para interfaces gráficas (sigla GUI em inglês) chamada GUIFT ou stand-in widgets (widgets substitutos/representantes)
publish-date: 2026-12-15
include-comment-section: True


# Propondo uma nova abordagem para interfaces gráficas (sigla GUI em inglês) chamada GUIFT ou stand-in widgets (widgets substitutos/representantes)

Acredito ser seguro supor que a maioria das pessoas que usam computadores hoje em dia interajam com suas máquinas por meio de interfaces gráficas (sigla GUI em inglês). Não surpreende, já que elas oferecem ao menos os benefícios listados abaixo (quando bem administradas, claro):

1. Bom e sensato layout dos elementos
1. Widgets que oferecem uma manipulação de valores eficiente e versátil por meio de teclado e mouse (às vezes outros periféricos)
1. Gráficos mais elaborados do que os normalmente oferecidos por terminais (linhas de comando) e outras interfaces baseadas em texto

Ainda que emulem interfaces gráficas utilizando recursos da linha de comando, outras interfaces como interfaces de terminal (sigla TUI em inglês) também oferecem benefícios similares, com exceção, é claro, de gráficos mais elaborados, já que dependem dos recursos gráficos do terminal.

Mesmo assim, os benefícios continuam mais ou menos os mesmos em graus diferentes que em última análise dependem de cada caso. Não obstante, o potencial existe para todas estas interfaces. Especialmente e mais importante ainda em se tratando dos dois primeiros benefícios listados: layout e widgets versáteis.

No entanto, para desenvolvedores de software, todos esses benefícios vêm com um custo crucial extra: desenvolver e manter uma interface gráfica (independente de utilizarmos interfaces gráficas em si, de terminal ou outras ferramentas similares) consome bastante tempo na melhor das hipóteses, mesmo quando quem desenvolve sabe o que está fazendo. Na pior das hipóteses, pode resultar numa bagunça de manutenção impossível. Código para interfaces gráficas não é exatemente conhecido por ter bom design e ser organizado.

É por isso que gostaria de propor uma nova abordagem alternativa à maneira como costumamos desenvolver e administrar interfaces gráficas (incluindo também interfaces de terminal e outras similares). Essa abordagem não é fundamentalmente melhor nem pior, mas em alguns casos pode oferecer benefícios muito melhores. Além do mais, sendo uma abordagem, não está ligada a nenhuma ferramenta/linguagem/paradigma/plataforma específica.

Nas próximas seções apresento esta nova abordagem alternativa seguida por um estudo de caso.


## Interfaces gráficas a partir de texto (GUIFT) ou Stand-in widgets (widgets substitutos/representantes)

### Apresentando o conceito

GUIFT (pronunciado em inglês assim como GUI, mas coma adição de "ft", pronunciado assim como na palavra "gift") significa interface gráfica a partir de texto (do inglês "graphical user interface from text"). Em outras palavras, esta abordagem consiste na construção de interfaces gráficas baseadas num texto. Pode ser prosa, código, dados, etc., contanto que seja texto.

Ainda que por baixo dos panos texto seja apenas um fluxo ou sequência unidimensional de caracteres, incluindo quebras de linha, que são utilizadas para dividir este fluxo em linhas, dependendo do texto em questão, considerando que as quebras de linha ajudam a distribuir esse fluxo em duas dimensões, já temos desde o início um layout 2D. Adicionalmento, dependendo da estrutura e conteúdo do texto, tal layout pode ser bem elegante.

Por exemplo, considere código Python que segue as convenções de formatação do documento PEP8. De acordo com tal documento,

> comandos de importação são sempre colocados no topo do arquivo, logo depois de quaisquer comentários e docstrings do módulo, e antes de values globais e constantes. ([PEP8](https://peps.python.org/pep-0008/#imports), tradução livre)

Assim como comandos de importação, muitos outros elementos têm seu lugar e formatação definidos naquele documento, resultando num documento de texto (o módulo Python) onde cada or ao menos a maioria dos elementos são bem posicionados e podem ser exibidos adequadamente num interface 2D, como em editores de texto e IDEs (ambientes de desenvolvimento integrado).

Há mais que se dizer sobre isso: editores de texto, IDEs e outras ferramentas como IMEs (editores de método de entrada, utilizado para inserir caracteres especiais como aqueles de idiomas como chinês, japonês e coreano) são capazes de oferecer funcionalidades extras por meio do posicionamento de elementos visuais extras próximo ao texto.

Por exemplo, editores de texto e IDEs podem oferecer diferentes alternativas para autocompletar próximo ao texto que você está digitando e IMEs oferecem diferentes alternativas baseado nas teclas que você pressionou até o momento no seu teclado.

Isto significa que, de certo modo, ainda que a área para digitar dos editores de texto e IDEs seja reservada para inserir e editar texto, o emprego de outros elementos visuais já é utilizado dentro desse próprio espaço para o texto.

Outros aplicativos oferecem funcionalidades similares, como planilhas. Elas também oferecem uma interface na qual usuários podem inserir texto, mas essa mesma interface é utilizada para transformar esse texto e gerar outros elementos visuais como gráficos (gráficos de pizza, histogramas, etc.). Adicionalmente, elas são feitas para a edição de dados numéricos e tabulares ao invés de texto por si mesmo.

GUIFT é apenas uma extensão e exploração mais intensa dessas capacidades para texto em geral, não importando se ele representa prosa, código, números, valores, etc. A maneira como essa capacidade é explorada se dá por meio do que eu chamo de stand-in widgets (widgets substitutos/representantes). Stand-in widgets são apenas widgets que representam trechos do texto ligado a eles, isto é, eles agem como substitutos ou representantes para aquela parte do texto, armazenando aquela parte do texto e oferecendo meios para sua edição. Como dissemos há pouco, tais trechos podem representar qualquer tipo de texto: prosa, valores numéricos, etc.

Adicionalmente, o stand-in widget não precisa aparecer no lugar do texto que representa. É também possível simplesmente posicionar o widget próximo dessa parte do texto, de maneira que seja fácil identificar que aquele widget representa aquela parte do texto.

É por isso que você pode chamar esta abordagem tanto GUIFT (seu nome) ou stand-in widgets/widgets substitutos/widgets representantes (o meio pelo qual ela alcança seu propósito).


### Explorando as possibilidades

Na abordagem GUIFT/stand-in widgets os conteúdos editados podem ser considerados tanto a entrada como a saída, como a própria interface de tais sistemas. Isso significa que cada texto (por exemplo um documento representado dados JSON) já representam sua própria interface gráfica. É como se cada documento de texto já fosse seu próprio aplicativo sem nenhum esforço extra feito pelo usuário ou desenvolvedor para projetar e manter um layout específico. Uma vez que uma desenvolvedora tenha criado os widgets e serviços para gerí-los, cada documento constrói sua própria interface utilizando os stand-in widgets como se fossem peças de [Lego](https://pt.wikipedia.org/wiki/Lego).

No caso de um arquivo JSON, independente de seu real conteúdo, ele pode ser formatado para ser mais legível, tornado ainda mais fácil visualizar seu conteúdo numa interface 2D baseada em texto com um layout legível e conveniente. Você poderia então substituir alguns de seus valores com widgets especializados para edição daquele tipo de valor. Por exemplo: um campo de entrada especializado para valores numéricos poderia substituir números e uma caixa de seleção poderia substituir valores booleanos (verdadeiro/falso).

E só com isso, por meio do emprego da abordagem GUIFT/stand-in widgets, cada arquivo JSON pode se tornar sua própria interface gráfica.

No entanto, há mais aspectos a serem considerados. Por exemplo, não é suficiente substituir os valores automaticamente. Alguns valores só têm sentido como elementos de um conjunto. Consideremos o formato JSON: a lista `[1.0, 1.0, 1.0]` poderia representar uma cor ou um ponto no espaço tridimensional e em ambos os casos pode ser que substituir os 03 números por 03 campos de entrada não fosse suficiente. Ao invés disso, por exemplo, se representasse uma cor, ele deveria ser substituído por um widget que permitisse ao usuário selecionar uma cor. Além disso, só porque todo valor ou conjunto de valores num arquivo JSON pode ser substituído não significa que é de interesse do usuário. Talvez o arquivo seja muito grande, com muitas linhas e valores e o usuário somente queira editar uma pequena parte daquele arquivo. Em tal caso, carregar todos os possíveis widgets seria um desperdício de memória e potencialmente tornaria a sessão de edição lenta a depender da complexidade e uso de recursos dos widgets.

Because of that, applications using the GUIFT/stand-in widgets approach must be more flexible by allowing users to provide hints regarding which widgets to use and which excerpts those widgets should stand-in for. It might even be possible to be more versatile by allowing multiple widgets to manage the same excerpt, for extra functionality. For instance, you could have an entry widget to edit numeric values and another button widget that generates a random numeric value, both managing the same value. This way when the user wants to type a value on purpose they could use the entry and when that same user wants to experiment with random values they could use the button to produce a random value instead.

Por causa disso, aplicações que utilizam a abordagem GUIFT/stand-in widgets devem ser mais flexíveis, permitindo que os usuários forneçam pistas de quais widgets usar e quais trechos tais widgets devem substituir. É até mesmo possível ser mais versátil ao permitir que múltiplos widgets administrem o mesmo trecho, a fim de oferencer funcionalidades extras. Por exemplo, você poderia ter um campo de entrada para editar valores numéricos e outro widget como um botão que gera valores numéricos aleatórios, ambos administrando o mesmo valor. Desse modo quando a usuária quer digitar um valor de propósito ela pode utilizar o campo de entrada e quando aquela mesma usuária quer experimentar com valores aleatórios ela pode ao invés usar o botão para produzir um valor aleatório.

Como GUIFT/stand-in widgets é apenas uma abordagem e não está ligada a linguagens, paradigmas, plataformas, ferramentas, etc., a maneira como isso é feito é decisão de quem desenvolve o software.


### Extra advice

Ainda que GUIFT/stand-in widgets não estejam ligados a quaisquer designs em particular, nesta breve seção apresentarei alguns conselhos que acredito que ajudariam implementações dessa abordagem.

Primeiro, para as pistas providas por usuários, faça que sejam tão simples quanto possível e tão não-disruptivas quanto possível para o conteúdo do texto em questão. Por exemplo, como veremos numa seção mais à frente, desenvolvi um software baseado na abordagem GUIFT/stand-in widget para editar código GLSL (código para shaders) e utilizo comentários como pistas/diretivas especificando quais widgets usar. Já que comentários em código GLSL são ignorados, tais diretivas são não-disruptivas ao uso normal daquele tipo de texto.

Para formatos de texto que não incluem comentários, como JSON, você tem de ser criativa e desenvolver maneiras alternativas de prover tais pistas. Por exemplo, você pode requerer do usuário que defina objetos JSON com campos `"widget-hint"` (diretiva de widget) e `"value"` (valor) onde quer que o usuário queira um widget representando um valor.

O segundo conselho é evitar adivinhar que widgets usar. É OK ter modo onde o app possa adivinhar, mas aconselho contra fazer isso o modo padrão. Ao invés disso, demando que usuários solicitem os widgets que querem e onde eles querem empregá-los no texto por meio de comentários, ou ao menos encoraje isso. O motivo para isso é que, como disse anteriormente, alguns valores/trechos só fazem sentido em conjunto com outros valures e substituir todos os possíveis trechos com widgets poderia fazer desnecessário uso intenso de recursos.

In programming, I believe it is best to avoid assuming you'll guess right. Instead, focus on providing what the user requests.

Em programação, acredito que é melhor quando evitamos presumir que adivinharemos corretamente. Ao invés disso, foque em prover o que os usuários solicitam.

Terminarei reiterando o que acabo de dizer na seção anterior: como GUIFT é apenas uma abordagem, use sua criatividade. Por exemplo, ainda que comentários em formatos de código sejam maneiras muito boas de recolher instruções de usuários acerca dos widgets a serem usados, você pode também recolher essas instruções em tempo real (por exemplo, ao permitir que usuários selecionem a parte do texto a ser substituída e fazendo que um menu de popup apareça mostrando uma lista de possíveis widgets para armazenar e editar aquele valor). É na verdade algo que penso em implementar um dia no editor de código GLSL e visualizador de shaders que mentionei alguns parágrafos atrás.


### Summary of GUIFT/stand-in widgets

Em resumo, a abordagem GUIFT/stand-in widgets permite a desenvolvedores oferecer interfaces gráficas a seus usuários sem a necessiade de gerir tanto código de interface gráfica.

Não há necessidade de projetar e gerir diferentes layouts para interfaces gráficas em constante evolução. Ao invés disso, GUIFT/stand-in widgets se diferencia de outras abordagem no fato de que a desenvolvedora somente se preocupa em construir 02 grupos de componentes/funcionalidades (e os subsistemas que lhes dão suporte, é claro):

- os próprios widgets
- posicionamento do texto e widgets do modo que os usuários pediram


## Use-case: swshi (sushi), a GLSL code/shader editor and viewer

Now let's explore a real published piece of software which employs the GUIFT/stand-in widgets approach, called swshi (sushi) which stands for **S**tand-in **W**idgets **SH**ader **I**nterface.

Agora vamos explorar um software real já publicado que emprega a abordagem GUIFT/stand-in widgets, chamado swshi (sushi) que é a sigla para **S**tand-in **W**idgets **SH**ader **I**nterface (isto é, interface de stand-in widgets para shaders).

Mais precisamente, chama-se p3dswshi (o "p3d" é abreviação de Panda3D, porque é implementado sobre o framework Panda3D, utilizado com a linguagem de programação Python).

Ele permite que usuários vejam e editem o código GLSL utilizando widgets, assim como também que visualizem os shaders correspondentes rodando em tempo real, tudo no framework Panda3D. No momento em que escrevo ele acaba de alcançar a versão 1.0 beta e já ter sido lançado ao público quase simultaneamente com o lançamento deste ensaio.


### Presenting the app

<!--
### TODO keep translating
-->


In the GIF below you can see the app in action. In it, the mouse pointer is used to drag on the widgets to change the values on the GLSL code for a fragment shader. The code updates instantly and the shader is also regenerated and reapplied to the visuals, showing the changes in real time.

<img class="mx-auto d-block" alt="Animated GIF showing usage of p3dswshi app (more specifically, the unit float slider widgets)." src="https://i.imgur.com/OYR8qf9.gif" />

<img class="mx-auto d-block" alt="Animated GIF showing usage of p3dswshi app (more specifically, the int float entry widget)." src="https://i.imgur.com/74yCmMf.gif" />

<img class="mx-auto d-block" alt="Animated GIF showing usage of p3dswshi app (more specifically, the color selector widget)." src="https://i.imgur.com/0nrVrsJ.gif" />

In order to edit their own shaders on the app the users need to follow 02 steps.

First, they need to provide their own vertex and fragment shader files and edit a very tiny script template that they use to set up their custom visualization (the script itself has 230 lines, of which only 30 are actual code and the rest is documentation surrounding and explaining those lines of code).

After that, all they need is to add comments to their shader files indicating where to put a widget and optional extra configurations for that widget.

For instance, this is an excerpt of the fragment shader file shown in the GIF:

```glsl
const float outerRadius = 0.65; // swshi: unit float slider
const float innerRadius = 0.3; // swshi: unit float slider; value_range=300
```

Those comments tell p3dswshi to put a "unit float slider" widget on the line with the `outerRadius` constant and another "unit float slider" on the line with the `innerRadius` constant. Unit float slider is a widget that allows the user to pick a floating value such that `0.0 <= value <= 1.0`.

Note that the comment on the line of the `innerRadius` constant also requests the value range of the widget to be 300, instead of the default one. This means the draggable area of the slide will be 300 pixels wide, providing a higher precision of the values provided in that `0.0 <= value <= 1.0` range.


### Analysis

Rather than dividing this section further into separate pros and cons subsections, I'll present the pros and cons together as I discuss each relevant detail of the analysis of this case study, specially since what is a pro and con in this case ultimately depends on your needs (I'll explain this in more detail as this discussion advances).

First of all the whole p3dswshi app consists of only roughly 250 Kb of code plus a bit more than 1Mb of data (the vast majority of which consists of font files). Of course it should increase more and more as time goes, but look at what can already be achieved with so little code. Also, the future increase in size expected is mostly due to the addition of new kinds of widgets. Not many complex subsystems need to be added, just modular widgets whose functionality consists of editing and holding specific kinds of values.

The reason for that is that there isn't actually much GUI code to manage. One immediate advantage of the GUIFT approach, as we already discussed, is that you only need to build a base on top of which the text and the widgets are displayed. All the rest is generated automatically for each file the user loads, according to the comments contained on the files.

This means that despite being a simple app, it can load and edit very complex GLSL code with complex configurations of widgets to edit the underlying values. All of that supported complexity comes at way less cost than we'd incur if we were to build a full-fledged shader editor app.

Let me give more useful context on this project to help our analysis: one of my goals in the future is to actually create a full-fleded node-based shader editor for Panda3D. I probably already have most of the skills needed to build all the GUI code such project would require, but because I lack in graphics programming knowledge, I can't do it right away. In other words, it doesn't matter that I have the skills to write complex GUI systems if I don't understand the underlying purpose they'd be serving.

That's why I set out to just keep studying shaders, their pipeline and also graphics programming in general, while gathering ideas and also studying existing solutions in order to learn from their success/failures/mistakes.

If I were to keep just studying I would probably attain the needed knowledge in a couple of years or more and need a few extra years to build it (all those years are needed because I also split my time between a few open-source projects I created and maintain, that is, I can't commit all my free time to this single project). However, with a fraction of that time one can understand just enough about...

- GLSL code (the shader language used here)
- the shader pipeline
- GUI coding in Panda3D (I actually spinned my own custom solution)

...in order to build a GUIFT interface to GLSL code that also doubles down as a real-time visualization of that code. In fact, it took me roughly 04 months to create swshi and reach version 1.0 beta.

And now, just like that, by employing the GUIFT/stand-in widgets approach, each GLSL vertex or fragment shader file can become is its own GUI. It is like for the price of creating a single interface I was reward with innumerable interfaces, each tailored to the specific GLSL file from which it is born (according to the user choices of widgets).

And for all that gain, I didn't have to write a very complex GUI. All I did was writing a GUI that loads the GLSL code and displays it interleaved with widgets that hold and controls parts of code. I didn't even need to write code to make sense of GLSL code, since there already existed a library to do that (Pygments with its GLSL lexer).

The users as well don't need to learn complex GUI APIs nor manage any GUI systems in order to edit and visualize their shaders in real-time using widgets. As explained previously, all they need is to add comments in specific parts of their code in order to tell `swshi` where to put the widgets and which extra configurations to use.

But are there drawbacks or things that this app lack as far as shader editing is concerned? Of course, but as I mentioned later, what is a pro or a con here depends on each specific case. In other words, for some people, swshi probably provides all they need for shader editing.

For instance, since in the future I also want to create a full-fledged node-based shader editor app for Panda3D (let's call it "node editor" for short, from now on), let's compare such solutions.

A node editor would allow people to not only use widgets to hold and edit values, but also change the whole algorithm at will by combining different nodes and changing how the data traves the node graph. In that sense, the node editor could be seen as a more complete solution, a superset of the features provided by swshi. However, that only applies if you don't have the algorithm figured out. In that case, you would indeed benefit from being able to combine different nodes until you achieve the result you needed.

However, if you have the algorithm already figured out, you would then mostly worry about changing the values in order to fine-tune your solution.

That is, for some people, a full-fledged node-based shader editor would be required. For others, swshi would probably be enough.

There are even cases where a combination of both would be desirable. Let's explore that.

From my studies of graphics programming and existing software for editing shaders, I've learned that a node editor is sometimes (don't know how often) used as a first step in a larger workflow, rather than the sole solution.

That is, you work on the node editor creating your shader (let's assume you are a designer), and once you are satisfied with your results you handle your work to a programmer that will refactor your solution so it is optimized for the corresponding project.

This is necessary because the nodes represent high-level operations that work independently of each other, and thus recreate and/or copy data needlessly amongst them, as well as repeat certain operations needlessly (possibly many times over). Because of all of that, there is a later stage in that workflow (or at least there should be!) where someone has to simplify/refactor all that mess, be it in the form of the final GLSL code refactored or the node graph itself refactored and reorganized to be more performant and easier to read and maintain.

For the cases where the final solution desired will be presented as refactored GLSL code that a programmer worked on, then swshi can be integrated into that workflow: with the code generated from the node graph at hand, the programmer could then begin refactoring the code in their preferred text editor or IDE, while at same time or at intervals load the code into swshi for experimentation with editing specific values to make sure the shader still works as expected or even to allow the shader to be improved in the process.

In other words, just because swshi is a project of smaller scope compared to a node editor, doesn't mean it is an inferior solution. Again, it all depends on each case.

All of this also means that even when I create a node-based shader editor, swshi will still be valuable on its own. There's another plus: by the time I get to a point where I'm able to create a full-fledged node-based shader editor, I'll already have created a lot of widgets from my work on swshi, widgets that I can use on the node editor as well.

Since by the time this essay is released swshi itself will have been release almost at the same time, there's still a lot of feedback from users and the Panda3D community that I have to gather in order to improve this analysis even more. Nonetheless, regardless of reception, adoption and feedback, I think this is a project that provides a lot considering its relative small size and small scope/complexity, being able to turn almost any GLSL file into a interface for its own edition, with accompanying real-time visualization and relative ease to place and configure widgets for the edition.

Morever, its also an important stepping stone in my journey towards grasping graphics programming and creating the full-fledged node-based shader editor for Panda3D.


## Final words

As explored here, once you develop a good base of widgets and the underlying services to manage them and lay them in a 2D interface according to hints provided by users, you'll have a powerful and flexible application that follows the GUIFT/stand-in widgets approach.

It will be as though every piece of text that your app can load and edit works as its own distinct application. Instead of delivering GUI software whose geometry/layout/GUI subsystems you'll have to maintain indefinitely, you'll only have to focus on working on the individual pieces (widgets) that make it up and let your users take advantage of your app to instantly lay out 2D interfaces to edit their text just as though they are putting Lego pieces together.

More importantly, there'll be no need for GUI programming for your users to be able to access a custom GUI built for their needs with the requested widgets.

I believe it is also both desirable and useful that an intermediary approach like GUIFT/stand-in widgets can be conceived, that is, something between fully text-based and fully graphics-based. This way, whenever appropriate, people can choose a middle ground instead of going all in in either direction (specially in the GUI direction which, as we discussed, is more time-consuming and prone to become unmaintainable).

Wouldn't it be great if people could come up with more approaches like that?

If you found this essay interesting and want to help support my work as an open-source maintainer, you can find me on [Patreon](https://patreon.com/KennedyRichard), GitHub [sponsors](https://github.com/sponsors/KennedyRichard) and other websites like those that you can find on [https://indiesmiths.com/donate](https://indiesmiths.com/donate).

