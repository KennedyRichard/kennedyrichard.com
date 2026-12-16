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
publish-date: 2026-12-16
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

Nos GIFs abaixo você pode ver o app em ação. Neles, o ponteiro do mouse é utilizado para clicar e arrastar sobre os widgets a fim de mudar os valores no código GLSL para um fragment shader (shader de fragmentos). O código se atualiza instantaneamente e o shader é também gerado novamente e reaplicado aos visuais, mostrando as mudanças em tempo real.

<img class="mx-auto d-block" alt="GIF animado mostrando o uso do app p3dswshi (mais especificamente, os widgets do tipo unit float slider)." src="https://i.imgur.com/OYR8qf9.gif" />

<img class="mx-auto d-block" alt="GIF animado mostrando o uso do app p3dswshi (mais especificamente, o widget de campo de entrada para inteiros e números de ponto flutuante/floats)." src="https://i.imgur.com/74yCmMf.gif" />

<img class="mx-auto d-block" alt="GIF animado mostrando o uso do app p3dswshi (mais especificamente, o widget de seleção de cor)." src="https://i.imgur.com/0nrVrsJ.gif" />

Para editar seus próprios shaders no app usuárias precisam seguir 02 passos.

Primeiro, precisam fornecer seus próprios arquivos de shaders do tipo vertex e fragment e editar um modelo pronto de script bem curto que utilizam para configurar suas própria visualização customizada (o script em si tem 230 linhas, das quais somente 30 são código de fato e o resto é documentação ao circumdando e explicando essas linhas de código).

Depois disso, tudo que precisam é adicionar comentários aos seus arquivos de shaders indicando onde colocar um widget e configurações extra opcionais para aquele widget.

Por exemplo, este é um trecho do shader do tipo fragment mostrado nos GIFs:

```glsl
const float outerRadius = 0.65; // swshi: unit float slider
const float innerRadius = 0.3; // swshi: unit float slider; value_range=300
```

Esses comentários dizem ao p3dswshi para colocar um widget do tipo "unit float slider" (slider de floating no intervalo de unidade) na linha com a constante `outerRadius` e outro "unit float slider" na linha com a constante `innerRadius`. Slider de floating no intervalo de unidade é um widget que permite ao usuário selecionar um valor de ponto flutuante de maneira que o valor se encontre no intervalo `0.0 <= valor <= 1.0`.

Note que o comentário na linha da constante `innerRadius` também solicita que o intervalo de valor seja 300, ao invés do intervalo padrão. Isso significa que a área arrastável do slider será de 300 pixels de comprimento, oferecendo uma maior precisão pros valores disponibilizados no intervalo `0.0 <= valor <= 1.0`.


### Análise

Ao invés de dividir esta seção em subseções listando as vantagens e desvantagens separadamente, apresentarei os "prós" e os "contras" juntos à medida em que discuto cada detalhe relevante da análise deste estudo de caso, especialmente já que o que é uma vantagem ou uma desvantagem neste caso depende em última análise de suas necessidades (explicarei isso em mais detalhes à medida que esta discussão avança).

Antes de tudo todo o app p3dswshi consiste em apenas mais ou menos 250 Kb de código mais um pouco mais de 1Mb de dados (a grande maioria dos quais consiste em arquivos de fontes de texto). É claro que deve aumentar mais e mais à medida que o tempo avança, mas veja o que já pode ser alcançado com tão pouco código. Adicionalmente, o aumento futuro no tamanho esperado é em sua maior parte devido à adição de novos tipos de widgets. Não será preciso adicionar muitos subsistemas complexos, apenas widgets modulares cuja funcionalidade consiste em editar e armazenar tipos de valores específicos.

A razão para isto é que não há na verdade muito código de interface gráfica para administrar. Uma vantagem imediata da abordagem GUIFT, como já discutimos, é que você só precisa construir a base sobre a qual o texto e os widgets são exibidos. Todo o resto é gerado automaticamente para cada arquivo o usuário carrega, de acordo com os comentários nos arquivos.

Isso significa que ainda que seja um app simples, ele pode carregar e editar código GLSL muito complexo como configurações complexas dos widget para editar os valores. Toda essa complexidade suportada vem com menos custo do que incorreríamos se fôssemos construir um app editor de shader completo.

Me permita te dar ainda mais contexto útil sobre este projeto a fim de contribuir com nossa análise: um dos meus objetivos no futuro é na verdade a criação de um editor completo baseado em nós para a edição de shaders no Panda3D. Eu provavelmente já tenho a maioria das abilidades necessários para construir todo o código de interface gráfica tal projeto iria requerer, porém dada minha falta de conhecimento em programação gráfica não posso fazê-lo neste exato momento. Em outras palavras, não importa o fato de que tenho as abilidades necessários para escrever todos os sistemas complexos da interface gráfica se não entendo o propósito interno a que eles estariam servindo.

É por isso que dei início a uma jornada dedicada apenas ao estudo de shaders, seu pipeline e também programção gráfica em geral, enquanto junto idéias e também estudo soluções existentes a fim de aprender com seus sucessos/fracassos/erros.

Se fosse continuar só estudando eu provavelmente alcançaria o conhecimento necessário em mais ou menos dois anos ou um pouco mais e precisaria de alguns anos extra para construir aquilo (todos esses seriam necessários porque também divido meu tempo entro alguns projetos de código aberto que criei e mantenho, isto é, não posso dedicar todo meu tempo livre a este único projeto). No entanto, com uma fração desse tempo alguém é capaz de entender o suficiente sobre...

- código GLSL (a linguagem de shader utilizada aqui)
- o pipeline dos shaders
- código para interfaces gráficas no Panda3D (na verdade, criei minha própria solução customizada)

...a fim de construir uma interface GUIFT para código GLSL que ainda serve como uma visualização em tempo real daquele código. De fato, levei mais ou menos uns 04 meses para criar o swshi e alcançar a versão 1.0 beta.

E agora, só com isso, por meio do emprego da abordagem GUIFT/stand-in widgets, cada arquivo de shader GLSL do tipo vertex e fragment pode se tornar sua própria interface gráfica. Pelo preço de uma interface fui recompensado com inúmeras interfaces, cada uma feita especificamente para o arquivo GLSL que lhe dá vida (de acordom com as escolhas do usuário acerca dos widgets).

E para todo esse ganho, não tive de escrever código de interface gráfica muito complexo. Tudo que fiz foi escrever uma interface gráfica que carrega o código GLSL e o exibe intercalado com wigdets que armazenam e controlam parte do código. Nem mesmo precisei escrever código que entendesse o formato GLSL, uma vez que já havia uma biblioteca para fazer isso (Pygments, com seu lexer/analizador léxico GLSL).

Usuárias também não precisam aprender APIs complexos de interfaces gráficas nem administrar quaisquer sistemas de interface gráfica para que possam editar e visualizar seus shaders em tempo real utilizando widgets. Como explicado anteriormente, tudo que precisam é adicionar comentários em partes específicas de seu código para dizer ao swshi onde colocar os widgets e quais configurações extras utilizar.

Mas haveriam desvantagens ou coisas que faltam neste app no que se refere à edição de shaders? Claro, mas como mencionei antes, o que é um pró ou um contra aqui depende de cada caso especificamente. Em outras palavras, para algumas pessoas, swshi provavelmente provê tudo que elas precisam para edição de shaders.

Por exemplo, como no futuro também quero criar um editor de shaders completo baseado em nós para Panda3D (vamos chamá-lo de "editor de nós" para facilitar, apartir de agora), vamos comparar tais soluções.

Um editor de nós permitiria às pessoas não apenas utilizar widgets para armazenar e editar valores, mas também mudar o algoritmo inteiro à vontade por meio da combinação de diferentes nós e mudando como os dados viajam pelo grafo. Neste sentido, o editor de nós poderia ser visto como uma solução mais completa, um superconjunto das funcionalidades providas pelo swshi. No entanto, isso só se aplica se você não tem o algoritmo pronto. Nesse caso, você de fato se beneficiaria de ser capaz de combinar diferentes nós até alcançar o resultado que precisasse.

No entanto, se você já tem o algoritmo pronto, você então se preocuparia muito mais em mudar os valores a fim de refinar sua solução.

Isto é, para algumas pessoas, um editor de shaders completo baseado em nós seria necessário. Para outras, swshi provavelmente seria suficiente.

Há até mesmo casos onde uma combinação de ambos seria desejável. Vamos explorar isso.

Em meus estudos de programação gráfica e softwares existentes para edição de shaders aprendi que um editor de nós é às vezes (não sei quão frequentemente) utilizado como um primeiro passo num fluxo de trabalho maior, ao invés de uma solução isolada.

Isto é, você trabalha no editor de nós criando seu shader (vamos assumir que você é uma designer), e uma vez que esteja satisfeita com seus resultados você repassa seu trabalho para uma programadora que irá refatorar sua solução para que seja otimizada para o projeto correspondente.

Isso é necessário porque os nós representam operações de alto nível que funcionam independentemente umas das outras, de maneira que recriam e/ou copiam dados desnecessariamente entre elas, assim como também repetem certas operações desnecessariamente (possivelmente muitas vezes). Por conta de tudo isso, há um estágio posterior nesse fluxo de trabalho (ou ao menos deveria haver!) onde alguém tem de simplificar/refatorar toda aquela bagunça, seja na forma de código GLSL final refatorado ou the um próprio layout de nós refatorado e reorganizado para ter mais performance e ser mais fácil de ler e manter.

Para os casos nos quais a solução final desejada será apresentada como código GLSL refatorado em que um programador trabalhou, swshi pode ser integrada nesse fluxo de trabalho: tendo em mãos o código gerado a partir do layout de nós, o programador poderia então iniciar a refatoração do código no seu editor de texto ou IDE preferido, enquanto ao mesmo tempo ou em intervalos carrega o código no swshi para experimentação com a edição de valores específicos a fim de garantir o shader ainda funciona como esperado ou mesmo para permitir que o shader seja melhorado no processo.

Em outras palavras, só porque swshi é um projeto de escopo menor comparado a um editor de nós, não significa que é uma solução inferior. Novamente, isso tudo depende de cada caso.

Tudo isso significa que mesmo quando eu criar um editor de shaders baseado em nós, swshi ainda terá valor por si mesmo. Há outra vantagem: quando eu chegar num nível em que seja capaz de criar um editor de shaders completo baseado em nós eu já terei criado muitos widgets a partir do meu trabalho no swshi, widgets que eu também posso usar no editor de nós.

Já que quando este ensaio for lançado o próprio swshi terá sido lançado quase no mesmo tempo, ainda haverá muito feedback a ser colhido dos usuários e da comunidade Panda3D a fim de melhorar esta análise ainda mais. Não obstante, independente da recepção, adoção e feedback, acredito que este é um projeto que oferece bastante considerando quão relativamente pequenos são seu tamanho e escopo/complexidade, sendo capaz de tornar quase qualquer arquivo GLSL numa interface para sua própria edição, acompanhado de uma visualização em tempo real e relativa facilidade de posicionar e configurar widgets para edição.

Adicionalmente, também é um importante degrau na minha jornada no sentido de entender programação gráfica e criar o editor de shaders completo baseado em nós para Panda3D.


## Final words

Como explorado aqui, uma vez que você tenha desenvolvido uma boa base de widgets e os serviços necessários para gerí-los e posicioná-los numa interface 2D de acordo com pistas fornecidas por usuários, você terá uma aplicação poderosa e flexível que segue a abordagem GUIFT/stand-in widgets.

Será como se todo texto que seu app pode carregar e editar funcionasse como sua própria distinta aplicação. Ao invés de entregar software de interface gráfica cujos subsistemas de geometria/layout/interface gráfica você terá de manter indefinidamente, você só precisará focar em trabalhar nos peças individuais (widgets) que formam o conjunto e deixar que seus usuários aproveitem seu app para definir interfaces 2D para editar seus textos como se estivessem pondo peças de Lego juntas.

Mais importante que isso, não haverá nenhuma necessidade de programação de interfaces gráficas por parte de seus usuários para que possam accessar uma interface gráfica customizada construída para suas necessidades com os widgets solicitados.

Acredito que é tanto desejável quanto útil que uma abordagem intermediária como GUIFT/stand-in widgets pode ser concebida, isto é, algo entre completamente basead em texto e completamente baseado em gráficos. Desta maneira, sempre que apropriado, as pessoas podem escolher um meio-termo ao invés de apostar tudo em uma das direções (especialmente na direção de uma interface gráfica que, como discutimos, consome mais tempo e é mais suscetível a se tornar de impossível manutenção).

Não seria maravilhoso se as pessoas pudessem conceber mais abordagens como esta?

Se você achou este ensaio interessante e quer ajudar a manter meu trabalho como um mantenedor de projetos de código aberto, você me encontra no [Patreon](https://patreon.com/KennedyRichard), GitHub [sponsors](https://github.com/sponsors/KennedyRichard), [Apoia-se](https://apoia.se/kennedyrichard) e outros websites como esses que você encontra listados aqui [https://indiesmiths.com/pt-br/doe](https://indiesmiths.com/pt-br/doe).
