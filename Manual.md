
<!--End of Navigation Panel-->
<h1 align="CENTER">G-Portugol</h1>
<div>

<p align="CENTER"><strong>Thiago Silva</strong></p>
</div>
<br>

<h2><a name="SECTION00100000000000000000">
Sum&aacute;rio</a>
</h2>
<!--Table of Contents-->

<ul>
<li><a name="tex2html55" href="manual.html#SECTION00200000000000000000">1. Introdução</a>
<li><a name="tex2html56" href="manual.html#SECTION00300000000000000000">2. Características Gerais</a>
<ul>
<li><a name="tex2html57" href="manual.html#SECTION00310000000000000000">2.1 Tipos de dados</a>
<li><a name="tex2html58" href="manual.html#SECTION00320000000000000000">2.2 Estruturas de controle</a>
<li><a name="tex2html59" href="manual.html#SECTION00330000000000000000">2.3 Subprogramas (funções)</a>
</ul>
<br>
<li><a name="tex2html60" href="manual.html#SECTION00400000000000000000">3. Programando em G-Portugol</a>
<ul>
<li><a name="tex2html61" href="manual.html#SECTION00410000000000000000">3.1 Olá Mundo</a>
<li><a name="tex2html62" href="manual.html#SECTION00420000000000000000">3.2 Variáveis</a>
<ul>
<li><a name="tex2html63" href="manual.html#SECTION00421000000000000000">3.2.1 Variáveis primitivas</a>
<li><a name="tex2html64" href="manual.html#SECTION00422000000000000000">3.2.2 Vetores e matrizes (conjuntos)</a>
</ul>
<li><a name="tex2html65" href="manual.html#SECTION00430000000000000000">3.3 Estruturas condicionais</a>
<li><a name="tex2html66" href="manual.html#SECTION00440000000000000000">3.4 Estruturas de repetição</a>
<ul>
<li><a name="tex2html67" href="manual.html#SECTION00441000000000000000">3.4.1 A estrutura ``enquanto''</a>
<li><a name="tex2html68" href="manual.html#SECTION00442000000000000000">3.4.2 A estrutura ``para''</a>
</ul>
<li><a name="tex2html69" href="manual.html#SECTION00450000000000000000">3.5 Funções</a>
<ul>
<li><a name="tex2html70" href="manual.html#SECTION00451000000000000000">3.5.1 Funções internas</a>
</ul>
</ul>
<br>
<li><a name="tex2html71" href="manual.html#SECTION00500000000000000000">4. Implementação da linguagem G-Portugol</a>
<ul>
<li><a name="tex2html72" href="manual.html#SECTION00510000000000000000">4.1 Introdução</a>
<li><a name="tex2html73" href="manual.html#SECTION00520000000000000000">4.2 A linguagem</a>
<ul>
<li><a name="tex2html74" href="manual.html#SECTION00521000000000000000">4.2.1 Diretrizes para o design da linguagem</a>
</ul>
<li><a name="tex2html75" href="manual.html#SECTION00530000000000000000">4.3 Formato Estrutural</a>
<ul>
<li><a name="tex2html76" href="manual.html#SECTION00531000000000000000">4.3.1 Declaração do algoritmo</a>
<li><a name="tex2html77" href="manual.html#SECTION00532000000000000000">4.3.2 Declaração de variáveis globais</a>
<li><a name="tex2html78" href="manual.html#SECTION00533000000000000000">4.3.3 Bloco Principal</a>
<li><a name="tex2html79" href="manual.html#SECTION00534000000000000000">4.3.4 Atribuições</a>
</ul>
<li><a name="tex2html80" href="manual.html#SECTION00540000000000000000">4.4 Funções</a>
<li><a name="tex2html81" href="manual.html#SECTION00550000000000000000">4.5 Funções internas</a>
<ul>
<li><a name="tex2html82" href="manual.html#SECTION00551000000000000000">4.5.1 A função ``imprima''</a>
<li><a name="tex2html83" href="manual.html#SECTION00552000000000000000">4.5.2 A função ``leia''</a>
</ul>
</ul>
<br>
<li><a name="tex2html84" href="manual.html#SECTION00600000000000000000">5. O programa GPT</a>
<ul>
<li><a name="tex2html85" href="manual.html#SECTION00610000000000000000">5.1 Intrudução</a>
<li><a name="tex2html86" href="manual.html#SECTION00620000000000000000">5.2 Opções gerais</a>
<li><a name="tex2html87" href="manual.html#SECTION00630000000000000000">5.3 Tratamento de erros</a>
<li><a name="tex2html88" href="manual.html#SECTION00640000000000000000">5.4 Execução de programas</a>
<ul>
<li><a name="tex2html89" href="manual.html#SECTION00641000000000000000">5.4.1 Compilação e geração de código executável</a>
<li><a name="tex2html90" href="manual.html#SECTION00642000000000000000">5.4.2 Tradução para a linguagem C</a>
<li><a name="tex2html91" href="manual.html#SECTION00643000000000000000">5.4.3 Interpretação de código</a>
<li><a name="tex2html92" href="manual.html#SECTION00644000000000000000">5.4.4 Processando algoritmos divididos em multiplos arquivos</a>
</ul>
</ul>
<br>
<li><a name="tex2html93" href="manual.html#SECTION00700000000000000000">A. Gramática da linguagem G-Portugol</a>
<ul>
<li><a name="tex2html94" href="manual.html#SECTION00710000000000000000">A.1 Termos léxicos</a>
<li><a name="tex2html95" href="manual.html#SECTION00720000000000000000">A.2 Gramática</a>
</ul></ul>
<!--End of Table of Contents-->
<p>

<h3>Resumo:</h3>
<div>

<p>
Esse n&#227;o &#233; um livro que ensina programa&#231;&#227;o, algoritmos ou l&#243;gica. Seu objetivo &#233;
servir de manual para a linguagem G-Portugol e ferramentas relacionadas.
Portanto, ele assume que o leitor seja versado em linguagens de programa&#231;&#227;o
e desenvolvimento de software.

<p>
</div>
<p>

<p>

<h1><a name="SECTION00200000000000000000"></a>
<a name="ch:intro"></a>
<br>
1. Introdu&#231;&#227;o
</h1>

<p>
G-Portugol &#233; um dialeto da linguagem/pseudo-c&#243;digo portugol (ou
portug&#234;s estruturado), que &#233; muito usada para descrever algoritmos em
portugu&#234;s, de forma livre e espont&#226;nea. Em geral, livros dedicados ao ensino
de algoritmos, l&#243;gica e estruturas de dados utilizam alguma forma
dessa linguagem.

<p>
A proposta de G-Portugol &#233; disponibilizar uma implementa&#231;&#227;o da
linguagem portugol, fornecendo ferramentas que ofere&#231;am recursos de edi&#231;&#227;o,
compila&#231;&#227;o, execu&#231;&#227;o e depura&#231;&#227;o de programas escritos nessa linguagem, de forma
a favorecer estudantes que d&#227;o os primeiros passos no aprendizado de
desenvolvimento de softwares, bem como professores que ensinam disciplinas
relacionadas a computa&#231;&#227;o. Portanto, seu foco &#233; primariamente did&#225;tico.

<p>
Se encontram dispon&#237;veis atualmente um compilador, tradutor e interpretador para
a linguagem (GPT) e um ambiente visual simples (GPTEditor) que permite a
edi&#231;&#227;o, execu&#231;&#227;o e depura&#231;&#227;o de programas escritos em G-Portugol.

<p>
A seguir &#233; apresentado os assuntos abordados nos cap&#237;tulos seguintes:

<p>

<ul>
<li>Cap&#237;tulo 2: pretende discutir as caracter&#237;sticas gerais da linguagem. 

<p>
</li>
<li>Cap&#237;tulo 3: aborda a programa&#231;&#227;o em G-Portugol, suas estruturas e recursos, utilizando exemplos ilustrativos e 
  comparando com linguagens populares. Embora o cap&#237;tulo trate da programa&#231;&#227;o, ele n&#227;o tem como objetivo explicar 
  programa&#231;&#227;o em si ou a teoria/historia por traz das estruturas abordadas. 

<p>
</li>
<li>Cap&#237;tulo 4: trata da implementa&#231;&#227;o da linguagem. Discute as decis&#245;es de design e recursos oferecidos por G-Portugol.

<p>
</li>
<li>Cap&#237;tulo 5: descreve o programa GPT.

<p>
</li>
</ul>

<p>
No ap&#234;ndice deste livro pode ser encontrado a gram&#225;tica da linguagem G-Portugol.

<p>

<h1><a name="SECTION00300000000000000000"></a>
<a name="ch:caracgerais"></a>
<br>
2. Caracter&#237;sticas Gerais
</h1>

<p>
A linguagem em si n&#227;o difere fundamentalmente ou apresenta novidades em rela&#231;&#227;o ao uso popular de 
portugol. Semelhante &#224; linguagens como Pascal e C, &#233; uma linguagem imperativa, com comandos de 
controle de fluxo, manipula&#231;&#227;o de dados e recursos de entrada e sa&#237;da b&#225;sicos.
A linguagem em <i>case sensitive</i>, o que significa que, por exemplo, uma
fun&#231;&#227;o chamada ``leia'' &#233; diferente de uma fun&#231;&#227;o chamada ``Leia''.

<p>

<h1><a name="SECTION00310000000000000000">
2.1 Tipos de dados</a>
</h1>

<p>
Tipos primitivos como inteiro e literal s&#227;o suportados. Literais s&#227;o tipos
integrais, e n&#227;o, tipos constru&#237;dos pelo usu&#225;rio. A tabela
<a href="#tb_tipos_primitivos">2.1</a> apresenta os tipos com respectivos exemplos de dados:

<p>
<br><p></p>
<div align="CENTER"><a name="47"></a>
<table>
<caption><strong>Tabela 2.1:</strong>
Tipos de dados primitivos</caption>
<tr><td>
<div align="CENTER">
<table cellpadding="3" border="1" align="CENTER">
<tr><td align="CENTER" colspan="2">Tipos primitivos</td>
</tr>
<tr><td align="LEFT">Tipo</td>
<td align="LEFT">Exemplos</td>
</tr>
<tr><td align="LEFT">inteiro</td>
<td align="LEFT">19</td>
</tr>
<tr><td align="LEFT">real</td>
<td align="LEFT">2.5</td>
</tr>
<tr><td align="LEFT">caractere</td>
<td align="LEFT">'a'</td>
</tr>
<tr><td align="LEFT">literal</td>
<td align="LEFT">``uma frase''</td>
</tr>
<tr><td align="LEFT">l&#243;gico</td>
<td align="LEFT">verdadeiro</td>
</tr>
</table>
  <a name="tb_tipos_primitivos"></a>  
</div></td></tr>
</table>
</div><p></p>
<br>

<p>
Com esses tipos, pode-se criar conjuntos como vetores ou matrizes ``n''
dimensionais. Tipos mais complexos n&#227;o s&#227;o suportados.

<p>

<h1><a name="SECTION00320000000000000000">
2.2 Estruturas de controle</a>
</h1>

<p>
O conjunto de estruturas de controle s&#227;o os mais primitivos. Uma
estrutura condicional (se/sen&#227;o) e duas estruturas de repeti&#231;&#227;o (enquanto/para)
s&#227;o suportadas. Embora a estrutura ``para'' seja uma especializa&#231;&#227;o de um la&#231;o
simples como o ``enquanto'', ela foi implementada, visto que uma variedade
de livros e muitos professores os discutem.

<p>
<br><p></p>
<div align="CENTER"><a name="60"></a>
<table>
<caption><strong>Tabela 2.2:</strong>
Estruturas de repeti&#231;&#227;o</caption>
<tr><td>  <div align="CENTER">
<table cellpadding="3" border="1" align="CENTER">
<tr><td align="CENTER" colspan="2">Estruturas de repeti&#231;&#227;o</td>
</tr>
<tr><td align="LEFT">Estrutura</td>
<td align="LEFT">Tipo</td>
</tr>
<tr><td align="LEFT">se/ent&#227;o/sen&#227;o/</td>
<td align="LEFT">condicional</td>
</tr>
<tr><td align="LEFT">enquanto</td>
<td align="LEFT">repeti&#231;&#227;o</td>
</tr>
<tr><td align="LEFT">para</td>
<td align="LEFT">repeti&#231;&#227;o</td>
</tr>
</table>
</div>
<p>
<div align="CENTER"><a name="tb_estruturas_de_repeticao"></a>    
</div></td></tr>
</table>
</div><p></p>
<br>

<p>

<h1><a name="SECTION00330000000000000000">
2.3 Subprogramas (fun&#231;&#245;es)</a>
</h1>

<p>
Subprogramas s&#227;o como fun&#231;&#245;es em C. Podem receber qualquer n&#250;mero de par&#226;metros, sejam tipos primitivos
ou vetores/matrizes, e podem retornar apenas valores primitivos. Entretanto,
n&#227;o &#233; permitido declarar fun&#231;&#245;es aninhadas ou fun&#231;&#245;es com par&#226;metros
vari&#225;veis. Vale ressaltar que passagem de par&#226;metros &#233; sempre feita por
<i>valor</i>.

<p>

<h1><a name="SECTION00400000000000000000"></a>
<a name="ch:programando"></a>
<br>
3. Programando em G-Portugol
</h1>

<p>
A proposta desse cap&#237;tulo &#233; mostrar os elementos da linguagem G-Portugol usando programas como exemplos. N&#227;o 
&#233; um cap&#237;tulo sobre como programar, nem tem como intuito ensinar algor&#237;tmos. Portanto, &#233; esperado que o 
leitor seja familiarizado com programa&#231;&#227;o.

<p>

<h1><a name="SECTION00410000000000000000">
3.1 Ol&#225; Mundo</a>
</h1>

<p>
Mantendo a tradi&#231;&#227;o, vamos criar nosso primeiro programa. O prop&#243;sito dele ser&#225; exibir na tela o 
texto "Ol&#225; mundo". Crie um arquivo  chamado "olamundo.gpt" com o seguinte 
conte&#250;do:

<p>
<br>
<img width="718" height="218" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img1.png" alt="\begin{program}
% latex2html id marker 68\begin{verbatim}/*
Nosso primeir...
...ndo!'');
fim\end{verbatim}
\caption{\lq\lq Olá Mundo'' em G-Portugol.}
\end{program}">
<br>

<p>
Ap&#243;s salvar o arquivo, digite o seguinte na linha de comando:
<br>

<p>
No linux:
<pre>
$ gpt -o olamundo olamundo.gpt
</pre>

<p>
No Windows:
<pre>
\&gt; gpt -o olamundo.exe olamundo.gpt
</pre>

<p>
Esse comando compila o algoritmo e salva o arquivo bin&#225;rio resultante como
``olamundo'' (ou ``olamundo.exe'') no diret&#243;rio atual. Se a op&#231;&#227;o ``-o
&lt;arquivo&gt;'' n&#227;o for informada, o GPT criar&#225; o execut&#225;vel usando o nome do
algoritmo. Ap&#243;s executar o programa criado, &#233; exibido o texto ``Ola mundo!'' na
tela.
<br>

<p>
Como j&#225; deve ter assumido, coment&#225;rios ao estilo C (/**/) e C++ (//) s&#227;o
permitidos e o que estiver entre aspas duplas (") &#233; tratado como uma string ou
constante literal. Escapes s&#227;o permitidos como EOL (<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">n), tabula&#231;&#227;o
(<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">t) dentre outros. N&#227;o &#233; permitido a concatena&#231;&#227;o em multiplas
linhas como na linguagem C:

<p>
<pre>
  imprima("Isso é uma "
          "Concatenação"); //erro!
</pre>

<p>
Outro detalhe &#233; a pontua&#231;&#227;o. Da mesma forma que em C, o ``;'' &#233; utilizado como
finalizador de enunciados.

<p>

<h1><a name="SECTION00420000000000000000">
3.2 Vari&#225;veis</a>
</h1>

<p>
A declara&#231;&#227;o de vari&#225;veis deve ser feita dentro de um bloco espec&#237;fico, que deve aparecer logo ap&#243;s a 
declara&#231;&#227;o do algoritmo. O bloco &#233; iniciado pela palavra-chave ``vari&#225;veis'' (sim, com acento) e 
termina com a palavra chave ``fim-vari&#225;veis''. Pelo menos uma vari&#225;vel deve
ser declarada dentro do bloco (embora o bloco em si seja opcional) e apenas
um bloco em escopo global deve ser declarado. Eis um exemplo para estudo:

<p>
<br>
<a name="programa_inutil"></a><img width="718" height="218" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img3.png" alt="\begin{program}
% latex2html id marker 80
\begin{verbatim}
algoritmo teste_...
...o
fim\end{verbatim}
\caption{Declaração de variáveis globais.}
\end{program}">
<br>

<p>

<h2><a name="SECTION00421000000000000000">
3.2.1 Vari&#225;veis primitivas</a>
</h2>

<p>
Vari&#225;veis primitivas s&#227;o declaradas seguindo o seguinte modelo:

<p>
<pre>
&lt;identificador&gt; [, identificador]* : &lt;tipo&gt;;
</pre>

<p>
Isso &#233;, um ou mais identificadores separados por virgula, seguido de um
``:'', seguido de um tipo, seguido, finalmente, de ``;''. Como pode-se notar, &#233;
parecido com Pascal. Assim que um programa &#233; executado, todas as vari&#225;veis,
primitivas ou vetores/matrizes, declaradas s&#227;o iniciadas com um valor nulo ou
``0'' automaticamente. Vale ressaltar que constantes (const, final, etc) n&#227;o s&#227;o
suportados. Os tipos primitivos suportados encontram-se na tabela
<a href="#tb_tipos_primitivos">2.1</a>

<p>
A fim explorar melhor os aspectos da declara&#231;&#227;o, seguem-se alguns coment&#225;rios a
respeito do &#250;ltimo exemplo (programa <a href="#programa_inutil">2</a>)

<p>

<ul>
<li>Observe que o nome do algoritmo (``teste_variaveis'')
n&#227;o tem
acento. Se declarar o algoritmo como ``teste_vari&#225;veis'' e tentar
compilar o c&#243;digo, o seguinte erro ser&#225; exibido:

<p>
<b>Linha: 1 - ``teste_vari&#225;veis'' n&#227;o pode ter caracteres
especiais.</b>

<p>
Portanto, identificadores (nomes de vari&#225;veis, fun&#231;&#245;es e do algoritmo) n&#227;o
  podem ter acentos ou caracteres especiais como $, #, etc. A defini&#231;&#227;o
  de um identificador em   G-Portugol &#233; equivalente ao das linguagens populares:
  uma letra (a-z ou A-Z) seguido de qualquer n&#250;mero de letras ou n&#250;meros.
  Finalmente, underlines s&#227;o permitidos.   Cedilhas, portanto, tamb&#233;m n&#227;o
  formam identificadores v&#225;lidos. 

<p>
</li>
<li>O segundo ponto, &#233; a palavra-chave ``vari&#225;veis'': ela tem acento, e isso &#233;
permitido e obrigat&#243;rio. 

<p>
</li>
<li>O terceiro, &#233; a defini&#231;&#227;o do bloco e sua (falta de) semelhan&#231;a com o Pascal. Todas os blocos em G-Portugol 
  tentam seguir o formato ``nome/fim-nome'', em favor da uniformidade e em detrimento de exce&#231;&#245;es lingu&#237;sticas 
  que confundem os estudantes.

<p>
</li>
<li>E, finalmente, o quarto ponto &#233; a aus&#234;ncia de c&#243;digo entre ``in&#237;cio'' e ``fim''. 
  O programa n&#227;o &#233; obrigado a ter enunciados ou comandos.
</li>
</ul>

<p>
Para maiores detalhes, veja o cap&#237;tulo <a href="#ch:impl">4</a>, sobre a implementa&#231;&#227;o
da linguagem.

<p>

<h2><a name="SECTION00422000000000000000">
3.2.2 Vetores e matrizes (conjuntos)</a>
</h2>

<p>
Vetores e matrizes ``n'' dimensionais de tipos primitivos s&#227;o suportados. Um
exemplo de declara&#231;&#227;o de uma matriz:

<p>
<pre>
variáveis
   bitset : matriz[10] de lógicos;
   quadr : matriz[4][4] de inteiros;
fim-variáveis
</pre>

<p>
O tipo do vetor ou matriz &#233; dado pelo nome do tipo no plural (``inteiros'' para tipo inteiro, ``literais'' 
para tipo literal, etc). Os subscritos na declara&#231;&#227;o (delimitados por ``[]'') indicam o tamanho da matriz, 
e sua dimens&#227;o &#233; informada pelo numero de subscritos. Portanto, ``bitset'' &#233; um vetor de 10 valores l&#243;gicos,
enquanto ``quadr'' &#233; uma matriz bidimensional, onde as duas dimens&#245;es tem tamanho 4.

<p>
&#201; importante observar que matrizes s&#227;o ``0 based'', isso &#233;, iniciam no
&#237;ndice 0 e seus &#237;ndices s&#227;o sempre inteiros positivos. Logo, a matriz ``bitset''
pode ser usada do &#237;ndice 0 at&#233; o &#237;ndice 9 (inclusive). Seu &#237;ndice 10 n&#227;o &#233;
v&#225;lido e seu uso poder&#225; acarretar em erros de execu&#231;&#227;o (<i>runtime
errors</i>). Matrizes, assim como vari&#225;veis de tipos primitivos, s&#227;o inicializadas
com o valor ``0'' ou ``nulo'' em todas as suas posi&#231;&#245;es. Quando usadas como
argumentos de fun&#231;&#245;es, matrizes s&#227;o passadas <i>por valor</i>.

<p>
<blockquote>
<i>``O mundo &#233; divido em dois grupos: aqueles que come&#231;am a
contar a partir do ''0``, e aqueles que n&#227;o.''</i>
   
<div align="RIGHT">
- An&#244;nimo
  
</div>
</blockquote>

<p>

<h1><a name="SECTION00430000000000000000">
3.3 Estruturas condicionais</a>
</h1>

<p>
Por enquanto, apenas a estrutura se/ent&#227;o/sen&#227;o &#233; suportada. Essa e as
demais estruturas utilizam express&#245;es, que s&#227;o avaliadas para que uma
decis&#227;o seja tomada (repetir execu&#231;&#227;o, selecionar bloco de instru&#231;&#245;es,
etc). Qualquer express&#227;o pode ser avaliada como express&#227;o l&#243;gica.
Express&#245;es num&#233;ricas de valor ``0'' s&#227;o avaliadas como falso. Demais valores
num&#233;ricos s&#227;o avaliados como verdadeiro. Valores literais nulos, da mesma forma,
s&#227;o avaliados como falso, e demais textos, como verdadeiro. Para maiores
detalhes sobre express&#245;es, veja a se&#231;&#227;o <a href="#sec:expr">4.3.3</a>.

<p>
<pre>
enquanto x faça                   //depende do valor de x
enquanto "nome" = "nome" faça     //avalia como verdadeiro
enquanto verdadeiro faça          //avalia como verdadeiro
enquanto 3+5 faça                 //avalia 8 como verdadeiro
enquanto "nome" faça              //avalia como verdadeiro
enquanto 0 faça                   //avalia 0 como falso
enquanto "" faça                  //avalia como falso
enquanto '' faça                  //avalia como falso
</pre>

<p>
O programa <a href="#programa_exemplo_condicional">3</a> ilustra um algoritmo simples
que verifica se o usu&#225;rio &#233; maior de idade.
<br>

<p>
<br>
<a name="programa_exemplo_condicional"></a><img width="718" height="505" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img4.png" alt="\begin{program}
% latex2html id marker 110\begin{verbatim}algoritmo idade;
...
... \caption{Exemplo de programa que utiliza estrutura condicional.
}
\end{program}">
<br>

<p>
Alguns pontos a serem considerados:

<p>

<ul>
<li>O nome do algoritmo &#233; ``idade'', assim como o nome de uma vari&#225;vel. N&#227;o h&#225;
conflitos.

<p>
</li>
<li>O operador de atribui&#231;&#227;o &#233; o <i>pascal-like</i> ``:=''.

<p>
</li>
<li>A fun&#231;&#227;o interna ``leia'' pode ser usada por vari&#225;veis primitivas de qualquer
tipo.

<p>
</li>
<li>A fun&#231;&#227;o ``imprima'' recebe um n&#250;mero de argumentos vari&#225;veis, que podem ser
  constantes literais (n&#250;meros, textos entre aspas, caracteres entre aspas
simples,...), vari&#225;veis primitivas ou &#237;ndices de vetores/matrizes. Os
  valores s&#227;o concatenados e adicionados de um caractere EOL (end of line, ou
  fim de linha).

<p>
</li>
<li>J&#225; vimos que strings/literais constantes s&#227;o denotados por texto entre aspas duplas ("). Tal qual em C, 
  um caractere entre aspas simples (') &#233; um caractere constante que,
tamb&#233;m, permite escapes para representar caracteres como EOL ('<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">n').

<p>
</li>
<li>Assim como a palavra-chave ``vari&#225;veis'', ``ent&#227;o'' e ``sen&#227;o'' devem ser acentuadas. 

<p>
</li>
<li>Par&#234;ntesis ao redor da express&#227;o da estrutura ``se/ent&#227;o'' s&#227;o opcionais.

<p>
</li>
<li>Como em ``vari&#225;veis/fim-vari&#225;veis'', blocos ``se'' tem seus respectivos e obrigat&#243;rios ``fim-se''. 
  N&#227;o h&#225; a op&#231;&#227;o de ignorar a defini&#231;&#227;o do bloco quando apenas um enunciado &#233;
  usado, como na linguagem C onde o uso de ``{}'' &#233; opcional. Tamb&#233;m, n&#227;o h&#225; 
  imposi&#231;&#245;es  sobre a indenta&#231;&#227;o. O programa <a href="#programa_se_incorreto">4</a>
ilustra esse assunto.

<p>
</li>
</ul>

<p>
<br>
<a name="programa_se_incorreto"></a><img width="718" height="199" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img5.png" alt="\begin{program}
% latex2html id marker 119\begin{verbatim}//código inválido...
...end{verbatim}
\caption{Uso incorreto de estrutura condicional.
}
\end{program}">
<br>

<p>

<h1><a name="SECTION00440000000000000000">
3.4 Estruturas de repeti&#231;&#227;o</a>
</h1>

<p>

<h2><a name="SECTION00441000000000000000">
3.4.1 A estrutura ``enquanto''</a>
</h2>

<p>
A estrutura ``enquanto'' &#233; a mais b&#225;sica e comum das estruturas de repeti&#231;&#227;o. Seu funcionamento &#233; o mesmo que
em outras linguagens populares, onde um conjunto de instru&#231;&#245;es &#233; executado repetidamente enquanto o valor 
l&#243;gico de uma dada express&#227;o for avaliado como ``verdadeiro''.

<p>
<br>
<img width="718" height="467" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img6.png" alt="\begin{program}
% latex2html id marker 126\begin{verbatim}algoritmo fatoria...
...caption{Exemplo de programa que utiliza a estrutura \lq\lq enquanto''.}
\end{program}">
<br>

<p>
Assim como na estrutura ``se/ent&#227;o'', par&#234;nteses em volta da express&#227;o s&#227;o
opcionais e as express&#245;es seguem as mesmas regras.

<p>

<h2><a name="SECTION00442000000000000000">
3.4.2 A estrutura ``para''</a>
</h2>

<p>
A estrutura ``para'' &#233; uma especializa&#231;&#227;o da estrutura ``enquanto'', e costuma ser ensinada em cursos de programa&#231;&#227;o.
Sua sint&#225;xe &#233; semelhante ao que se v&#234; em literatura sobre algoritmos e estruturas de dados, entretanto, &#233; uma sintaxe
diferente de linguagens populares como C e Java.

<p>
A estrutura ``para'' tem a seguinte forma:

<p>
<pre>
 para &lt;variável&gt; de &lt;expressão&gt; até &lt;expressão&gt; [passo &lt;inteiro&gt;] faça
  [lista de comandos]
 fim-para
</pre> 

<p>
Onde:

<ul>
<li>``vari&#225;vel'' deve ser uma vari&#225;vel num&#233;rica;
</li>
<li>``express&#227;o'' deve ser uma express&#227;o que tem seu valor avaliado como num&#233;rico;
</li>
<li>``passo'', se existir, deve ser seguido por um inteiro constante.
</li>
</ul>

<p>
As express&#245;es de/at&#233; controlam os valores que a vari&#225;vel num&#233;rica ter&#225; no
in&#237;cio e no fim do la&#231;o, respectivamente. Tanto o controle da frequ&#234;ncia, quanto
a decis&#227;o de incrementar ou decrementar a vari&#225;vel de controle &#233; feita pelo
termo opcional ``passo'', e seu valor padr&#227;o &#233; 1. Por exemplo, para iterar o
valor de uma vari&#225;vel num&#233;rica ``x'' de 0 at&#233; 10, escreve-se: 

<p>
<pre>
para x de 0 até 10 faça
  //comandos...
fim-para
</pre>

<p>
Da mesma forma, para uma itera&#231;&#227;o decrescente, de 2 em 2, escreve-se:

<p>
<pre>
para x de 10 até 0 passo -2 faça
  //comandos...
fim-para
</pre>

<p>
<br>
<img width="718" height="409" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img7.png" alt="\begin{program}
% latex2html id marker 140\begin{verbatim}algoritmo fatoria...
...}
\caption{Exemplo de programa que utiliza a estrutura ''para\lq\lq .}
\end{program}">
<br>

<p>
Em compara&#231;&#227;o com a estrutura ``for'' de linguagens com sintaxe baseadas em C,
h&#225; diferen&#231;as n&#227;o s&#243; de sintaxe, mas de implementa&#231;&#227;o. Um ``for'' que itera
sobre uma vari&#225;vel num&#233;rica de 0 at&#233; (incluindo) 10, ao sair do la&#231;o, o
valor dessa vari&#225;vel ser&#225; 11. Em G-Portugol, a vari&#225;vel ter&#225; o valor 10 ao
sair do la&#231;o. Essa diferen&#231;a acontece porque a sintaxe do ``para'' induz a esse
comportamento, diferente da sintaxe do ``for'', que tem um aspecto de mais
baixo n&#237;vel.

<p>
<pre>  
//código em C
for(x = 0; x &lt;= 10; x++);
printf("%d", x); //imprime ``11''
//--------------

//código equivalente em G-Portugol
para x de 0 até 10 faça
fim-para

imprima(x); //imprime ``10''
</pre>

<p>
Ademais, da mesma forma que o ``for'', &#233; poss&#237;vel que a vari&#225;vel de controle tenha seu valor
alterado pelos comandos aninhados. Isso permite que o la&#231;o seja encerrado prematuramente, como tamb&#233;m &#233; comum
em estruturas como ``enquanto''. A utilidade dessa t&#233;cnica est&#225; no fato de G-Portugol n&#227;o incorporar mecanismos
para refinar o controle de la&#231;os (como ``break'' e ``continue'', encontrados em linguagens populares).

<p>

<h1><a name="SECTION00450000000000000000">
3.5 Fun&#231;&#245;es</a>
</h1>

<p>
Subprogramas em G-Portugol s&#227;o implementados no modelo de fun&#231;&#245;es, que podem
ter zero ou mais par&#226;metros de qualquer tipo, tanto primitivos quanto
complexos (vetores e matrizes). Opcionalmente, elas podem definir valores de
retorno, que deve ser de tipo primitivo. Tanto o retorno de dados como a
passagem de argumentos s&#227;o feitos <i>por valor</i>.

<p>
Para retorno prematuro ou retorno de dados, a palavra chave ``retorne'' &#233; usada. Para fun&#231;&#245;es que retornam dados,
``retorne'' deve ser seguido de um operando, que &#233; uma express&#227;o cujo valor deve ser compat&#237;vel com o tipo da fun&#231;&#227;o.
J&#225; fun&#231;&#245;es que n&#227;o declaram um tipo de retorno expliticamente  (equivalente a fun&#231;&#245;es de retorno ``void'' em C), 
``retorne'' deve ser usado sem operando.

<p>
<br>
<img width="718" height="429" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img8.png" alt="\begin{program}
% latex2html id marker 149
[h!t]
\begin{verbatim}algoritmo fa...
...end{verbatim}
\caption{Exemplo de algoritmo que utiliza funções.}
\end{program}">
<br>

<p>

<h2><a name="SECTION00451000000000000000"></a>
<a name="sec:func_internas"></a>
<br>
3.5.1 Fun&#231;&#245;es internas
</h2>

<p>
Como j&#225; foi visto em exemplos anteriores, G-Portugol oferece duas fun&#231;&#245;es internas: ``leia'' e ``imprima'', que
permitem uso b&#225;sico de entrada e sa&#237;da, respectivamente.

<p>
A fun&#231;&#227;o ``leia'' n&#227;o recebe argumentos e retorna o valor lido da entrada padr&#227;o
(``STDIN''), o que significa, geralmente, ler os dados que o usu&#225;rio digitar
no teclado, seguido do caractere ``nova linha'' (em geral, associado a
tecla ``Enter'' no teclado). O tipo de dado retornado por ``leia''
&#233; implicitamente convertido para o tipo primitivo exigido no contexto em que ela
&#233; usada.

<p>
A fun&#231;&#227;o ``imprima'' recebe um n&#250;mero vari&#225;vel de argumentos de qualquer tipo
primitivo, sendo que pelo menos um argumento deve ser passado. Os
valores passados como argumentos s&#227;o convertidos para texto, concatenados
na ordem definida e enviados para ``STDOUT'' (em geral, associado ao
<i>display</i> ou monitor). N&#227;o h&#225; retorno de valor para esta fun&#231;&#227;o.

<p>
<br>
<img width="775" height="524" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img9.png" alt="\begin{program}
% latex2html id marker 157\begin{verbatim}algoritmo io;va...
...tion{Exemplo de usos das funções internas \lq\lq leia'' e \lq\lq imprima''.}
\end{program}">
<br>

<p>

<h1><a name="SECTION00500000000000000000"></a>
<a name="ch:impl"></a>
<br>
4. Implementa&#231;&#227;o da linguagem G-Portugol
</h1>

<p>

<h1><a name="SECTION00510000000000000000">
4.1 Introdu&#231;&#227;o</a>
</h1>

<p>
Ao definir uma linguagem de programa&#231;&#227;o voltada para o ensino de l&#243;gica e
algoritmos, v&#225;rios aspectos devem ser considerados. Ao contr&#225;rio de linguagens
de produ&#231;&#227;o, n&#227;o h&#225; preocupa&#231;&#245;es como o poder expressivo da linguagem,
dicion&#225;rio em ingl&#234;s, acesso a recursos de sistema, etc. A preocupa&#231;&#227;o central
est&#225; em oferecer uma ferramenta que:

<p>

<ul>
<li>reflita os processos computacionais, exigindo o m&#237;nimo de conhecimento e experi&#234;ncia do estudante;

<p>
</li>
<li>evidencie os processos relacionados com o desenvolvimento de softwares;

<p>
</li>
<li>estimule a abstra&#231;&#227;o e racioc&#237;nio l&#243;gico do estudante.

<p>
</li>
</ul>

<p>

<h1><a name="SECTION00520000000000000000">
4.2 A linguagem</a>
</h1>

<p>
O ponto fundamental que guia as diretrizes da linguagem G-Portugol &#233; seu
prop&#243;sito educacional: ela deve expressar processos computacionais de forma
que um leigo os compreenda sem enfatizar a si mesma. Isso &#233;, a linguagem em
si deve chamar o m&#237;nimo de aten&#231;&#227;o poss&#237;vel, fazendo com que a compreens&#227;o
dos processos computacionais seja t&#227;o natural quanto ler sua descri&#231;&#227;o
informal, ou n&#227;o-estruturada. 

<p>
Esse objetivo encontra restri&#231;&#245;es, quando se leva em considera&#231;&#227;o a natureza
das linguagens artificiais e o uso e forma popular atual da linguagem
portugol, principalmente em literaturas. &#201; de interesse que G-Portugol
ofere&#231;a compatibilidade com essas formas, o que pode gerar conflitos quanto
a decis&#245;es de design e restringir suas caracter&#237;sticas. Portanto, embora
as diretrizes marquem a base do design, muitas vezes, elas devem ser
sacrificadas ou ajustadas para incorporar formas populares.

<p>
&#201; interessante ressaltar que criar uma linguagem totalmente nova, que
utiliza outros paradigmas como, por exemplo, orienta&#231;&#227;o a objeto, possa ser
interessantes e, talvez, mais eficientes como ferramentas de ensino,
mas G-Portugol est&#225;, no momento, comprometida com a compatibilidade.

<p>
A seguir, alguns t&#243;picos ser&#227;o comentados quanto as diretrizes por traz
das formas l&#233;xicas e gramaticais da linguagem G-Portugol.

<p>

<h2><a name="SECTION00521000000000000000">
4.2.1 Diretrizes para o design da linguagem</a>
</h2>

<p>

<h3><a name="SECTION00521100000000000000">
4.2.1.1 A linguagem deve ser totalmente em portugu&#234;s e deve respeitar acentua&#231;&#245;es</a>
</h3>

<p>
Linguagens de programa&#231;&#227;o, em geral, n&#227;o se utilizam de caracteres especiais
(ex. caracteres acentuados, cedilhas, e outros que n&#227;o pertencem ao
alfabeto ingl&#234;s) para defini&#231;&#227;o de seu dicion&#225;rio, visto que s&#227;o baseadas
na l&#237;ngua inglesa. Portanto, letras acentuadas n&#227;o s&#227;o consideradas.

<p>
A decis&#227;o de incorporar palavras que respeitam a l&#237;ngua portuguesa &#233;
importante, visto que modificar a linguagem de forma a se afastar de
sua l&#237;ngua natural (o portugu&#234;s) pode evidenciar excess&#245;es as quais for&#231;ariam os
usu&#225;rios (estudantes e professores) a se ater mais com o estudo da linguagem do
que com o estudo da disciplina em quest&#227;o. Isso &#233;, a aus&#234;ncia de acentos, por
exemplo, obriga o usu&#225;rio a aprender seus termos excepcionais. Al&#233;m do mais,
o uso de termos como ``nao'', chama a aten&#231;&#227;o constante do usu&#225;rio para o fato
de a palavra n&#227;o estar acentuada, o que costuma desviar aten&#231;&#227;o do estudo.

<p>
Consequentemente, o uso de acentos permite que a linguagem seja o mais pr&#243;ximo
do portugu&#234;s quanto for poss&#237;vel, apoiando a regra de n&#227;o chamar aten&#231;&#227;o para
si. Ademais, o c&#243;digo fica mais leg&#237;vel e permite uma leitura mais agrad&#225;vel.

<p>
Al&#233;m dos acentos, &#233; exigido que as palavras-chave usadas sejam completas ou por
extenso, sem permitir abrevia&#231;&#245;es (ex. ``proc'', ``func'', ``char'', ``int'',
...), o que dificulta a leitura de programas por um leigo.

<p>
H&#225; tamb&#233;m decis&#245;es quanto a forma verbal de comandos e fun&#231;&#245;es. Em geral,
na literatura, os verbos nos algoritmos s&#227;o expressos no imperativo, visto que
a linguagem &#233; caracterizada como imperativa. Por outro lado, vale notar que,
mesmo em linguagens imperativas, &#233; comum ver programas que utilizam
termos em portugu&#234;s usando verbos no infinitivo.

<p>
Mesmo com essa perspectiva em vista, G-Portugol se utiliza de verbos no
imperativo para seus termos, de forma a se aproximar das formas utilizadas nas
literaturas sobre algoritmos.

<p>
<blockquote>
<i>``Programas devem ser escritos para pessoas lerem e, apenas incidentalmente, para m&#225;quinas executarem.''</i>
   
<div align="RIGHT">
- Abelson e Sussman
  
</div>
</blockquote>

<p>

<h3><a name="SECTION00521200000000000000">
4.2.1.2 A linguagem deve ser simples, uniforme e coerente</a>
</h3>

<p>
Essa diretriz diz respeito a evitar excess&#245;es entre as formas gramaticais e
comportamentos sem&#226;nticos na medida do poss&#237;vel. Isso significa n&#227;o s&#243; que as
estruturas e comandos devem ser simples, claros e &#243;bvios, como tamb&#233;m, sua forma
e comportamento devem ter um princ&#237;pio em comum, evidenciando um formato
uniforme. Naturalmente, a linguagem portugol j&#225; det&#233;m uma parcela relevante
de caracter&#237;sticas que se acomodam nessas diretrizes, no entanto, alguns
detalhes ainda merecem aten&#231;&#227;o, como a representa&#231;&#227;o de blocos estruturais.

<p>
A simplicidade implica em evitar constru&#231;&#245;es e recursos que desviam a aten&#231;&#227;o do
prop&#243;sito original para detalhes da linguagem. Isso &#233;, apenas recursos
essenciais devem fazer parte de seu n&#250;cleo. Portanto, em um primeiro momento,
n&#227;o &#233; interessante equipar a linguagem com recursos como aloca&#231;&#227;o din&#226;mica de
mem&#243;ria, controle de threads, etc.

<p>

<h3><a name="SECTION00521300000000000000">
4.2.1.3 Deve ser configur&#225;vel naquilo que diz respeito a
diferentes abordagens de ensino e estilo do professor</a>
</h3>

<p>
Essa diretriz diz respeito a permitir que a linguagem mude em certos aspectos
(ou disponibilizar meios simples para realizar essas mudan&#231;as) de acordo com
o gosto do professor, ou como modo de adapatar a forma de portugol de uma
dada literatura. Dialetos e formas da linguagem portugol variam de
literatura para literatura, e pode ser interessante permitir que a linguagem se
adapte ou oferecer diferentes formas da linguagem.

<p>
Entre os aspectos que podem ser adaptados com facilidade se encontram os
termos l&#233;xicos (palavras-chave, operadores,etc), e algumas formas de expressar
estruturas, como algumas declara&#231;&#245;es e enunciados. 

<p>
Por exemplo, pode ser interessante que, para se declarar uma var&#237;avel, n&#227;o se
use um bloco iniciado por ``vari&#225;veis'' e terminado por ``fim-vari&#225;veis'', mas
como um bloco parecido com a declara&#231;&#227;o de vari&#225;veis em Pascal, ou at&#233; em C (que
sequer exige delimita&#231;&#227;o de bloco de vari&#225;veis).

<p>
Isso pode ser interessante quando se quer, por exemplo, ensinar uma linguagem
espec&#237;fica como Pascal, fazendo com que G-Portugol possa usar estruturas
e operadores semelhantes a esta linguagem, de forma a oferecer uma transi&#231;&#227;o
mais direta e que aproveita melhor os conhecimentos do estudante.

<p>
Atualmente, o programa GPT n&#227;o implementa mecanismos para esse tipo de
mudan&#231;a, sendo nescessario modificar seu c&#243;digo fonte e recompil&#225;-lo. 

<p>

<h1><a name="SECTION00530000000000000000">
4.3 Formato Estrutural</a>
</h1>

<p>
Um programa escrito em G-Portugol tem o seguinte formato:

<p>

<ul>
<li>declara&#231;&#227;o do algoritmo

<p>
</li>
<li>declara&#231;&#227;o de vari&#225;veis globais

<p>
</li>
<li>bloco principal

<p>
</li>
<li>declara&#231;&#227;o de fun&#231;&#245;es
</li>
</ul>

<p>
A seguir, alguns pontos ser&#227;o discutidos a respeito do formato da linguagem.

<p>

<h2><a name="SECTION00531000000000000000">
4.3.1 Declara&#231;&#227;o do algoritmo</a>
</h2>

<p>
A declara&#231;&#227;o do algoritmo n&#227;o influencia o programa ou sua execu&#231;&#227;o, visto que &#233;
apenas uma sess&#227;o informativa no c&#243;digo que, embora n&#227;o seja um coment&#225;rio, tem
o mesmo efeito pr&#225;tico. A ado&#231;&#227;o dessa declara&#231;&#227;o pode ser discutida, e
foi escolhida por ser bastante utilizada em literaturas.

<p>

<h2><a name="SECTION00532000000000000000">
4.3.2 Declara&#231;&#227;o de vari&#225;veis globais</a>
</h2>

<p>
Como visto no cap&#237;tulo 2, essa declara&#231;&#227;o &#233; opcional, e seu formato pode ser
visto no exemplo a seguir:

<p>
<pre>
variáveis
  x : inteiro;
fim-variáveis
</pre>

<p>
Esse formato difere de linguagens como Pascal e C. Em Pascal, o bloco n&#227;o tem um
delimitador final (como ``fim-vari&#225;veis'') e em C, n&#227;o existe qualquer
delimitador.

<p>
Delimitar o bloco permite maior consist&#234;ncia com outras formas gramaticais
como os blocos de comando e estruturas de controle, e torna o c&#243;digo mais
claro e explicito, embora adicione constru&#231;&#245;es redundantes.

<p>
Os tipos primitivos englobam os tipos mais b&#225;sicos das linguagens populares.
No momento, agregados heterog&#234;neos como, por exemplo, estruturas/registros
(``struct'' em C) n&#227;o s&#227;o suportados. Para uma lista dos tipos suportados, veja
a tabela <a href="#tb_tipos_primitivos">2.1</a>.

<p>

<h2><a name="SECTION00533000000000000000">
4.3.3 Bloco Principal</a>
</h2>

<p>
As linguagens de programa&#231;&#227;o devem, de alguma forma, oferecer um ``entry point''
(ponto de entrada), de onde se inicia a execu&#231;&#227;o do programa. O ponto de entrada
pode ser uma fun&#231;&#227;o ou um bloco an&#244;nimo. Na literatura, em geral, o bloco
principal &#233; delimitado pelos termos ``in&#237;cio''e ``fim'' e G-Portugol segue
essa conven&#231;&#227;o. Essa decis&#227;o mant&#233;m um n&#237;vel satisfat&#243;rio de coer&#234;ncia
com o bloco de vari&#225;veis globais e estruturas de controle, embora n&#227;o sejam
intimamente relacionados.

<p>
Vale ressaltar que n&#227;o se faz imposi&#231;&#227;o sobre a identa&#231;&#227;o do c&#243;digo. Esse
recurso pode ser vantajoso no ensino, promovendo a clareza de c&#243;digo,
portanto, sua implementa&#231;&#227;o pode ser discutida para vers&#245;es futuras.

<p>

<h3><a name="SECTION00533100000000000000">
4.3.3.1 Estruturas de Controle</a>
</h3>

<p>
Estruturas de controle s&#227;o formadas por um cabe&#231;alho seguido por
um bloco de comandos e terminados por um delimitador final. Embora os
delimitadores do bloco n&#227;o sejam ``in&#237;cio'' e ``fim'', h&#225; um grau de semelhan&#231;a
mantido: o delimitador inicial &#233; omitido (uma vez que o cabe&#231;alho &#233; entendido
como delimitador inicial) e o delimitador final &#233; o termo ``fim-'' seguido do
nome da estrutura.

<p>
No cabe&#231;alho das estruturas como ``enquanto'' e ``se'', as express&#245;es n&#227;o
precisam ser delimitadas por par&#234;ntesis.

<p>

<h3><a name="SECTION00533200000000000000"></a>
  <a name="sec:expr"></a>
<br>
4.3.3.2 Express&#245;es
</h3>

<p>
Express&#245;es s&#227;o opera&#231;&#245;es que sintetizam, ao final, um valor. Em geral
constituem valores ou opera&#231;&#245;es aritim&#233;ticas com um ou mais termos que podem
ser vari&#225;veis, constantes ou chamadas a fun&#231;&#245;es e s&#227;o usadas em atribui&#231;&#245;es,
estruturas de controle e subscritos de matrizes e vetores. Enunciados (como
atribui&#231;&#245;es) n&#227;o podem ser avaliados como express&#245;es.

<p>
Constantes s&#227;o valores <i>inline</i>, e cada tipo de dado tem uma forma de
ser representada.

<p>

<ul>
<li>Inteiros: Podem ser representados em base decimal, hexadecimal, octal e
bin&#225;ria. Representa&#231;&#245;es decimais s&#227;o formadas, opcionalmente, por um sinal
(``+'' ou ``-'') seguido de um mais algarismos(ex.``120'', ``+5'', e ``-2'').
Representa&#231;&#245;es hexadecimais s&#227;o representadas com o prefixo ``0x'' ou
`` 0X'', seguido de algarismos entre ``0'' e ``9'' e letras entre ``a'' e ``f''
ou ``A'' e ``F'' (ex. ``0xF1A5''). Representa&#231;&#245;es octais s&#227;o representadas com o
prefixo ``0c'' ou ``0C'', seguido de algarismos entre ``0'' e ``7'' (ex.
``0c61''). Finalmente, representa&#231;&#245;es bin&#225;rias s&#227;o formadas pelo prefixo ``0b''
ou ``0B'', seguido de algarismos ``0'' e ``1'' (ex. ``0b101'').

<p>
</li>
<li>Reais: s&#227;o representados por, opcionalmente, um sinal (``+ ou
''-``), seguido de algarismos separados por um ``.'' como ``-1.2345''.

<p>
</li>
<li>Caracteres: s&#227;o representados por um &#250;nico simbolo entre aspas simples.
Alguns caracteres especiais s&#227;o representados com escape (``<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">'')
seguido de s&#237;mbolo identificador. Esses caracteres s&#227;o o LF (``<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">n''),
CR (``<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">r'') e barra invertida (``<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$"><img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">''). A
aus&#234;ncia de s&#237;mbolos entre as aspas simples indica um caractere ``nulo''.
Internamente, caracteres s&#227;o representados como n&#250;meros inteiros, o que permite
sua compatibilidade num&#233;rica.

<p>
</li>
<li>Literais: s&#227;o representados por um conjunto de caracteres entre aspas duplas.
Eles podem conter caracteres especiais como ``<img width="12" height="33" align="MIDDLE" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img2.png" alt="$\backslash$">n'' e devem ser
definidos em apenas uma linha de c&#243;digo. Valores literais s&#227;o os &#250;nicos que n&#227;o
tem uma representa&#231;&#227;o num&#233;rica, impedindo sua participa&#231;&#227;o em express&#245;es com
operadores aritm&#233;ticos (soma, divis&#227;o, etc). Compara&#231;&#245;es de igualdade
para valores literais s&#227;o feitas caractere por caractere em <i>case
sensitive</i>. Portanto, a express&#227;o ``portugol'' = ``Portugol'' &#233; avaliada como
falsa. J&#225; compara&#231;&#245;es de grandeza s&#227;o feitos calculando o n&#250;mero de caracteres
que comp&#245;em os valores literais. Ent&#227;o, a express&#227;o ``maria'' &gt; ``jos&#233;'' &#233;
avaliada como verdadeira.

<p>
</li>
<li>L&#243;gicos: s&#227;o representados pelas palavras ``verdadeiro'' e ``falso''.
Numericamente, qualquer valor diferente de ``0'' representa o valor verdadeiro e
``0'' representa o valor falso.

<p>
</li>
</ul>

<p>
A preced&#234;ncia de operadores &#233; mostrada na tabela <a href="#tb_precedencia_op">4.1</a> (da
menor preced&#234;ncia para a maior) e pode ser expl&#237;cicamente modificada com o uso
de par&#234;ntesis.

<p>
<br><p></p>
<div align="CENTER"><a name="311"></a>
<table>
<caption><strong>Tabela 4.1:</strong>
Preced&#234;ncia de Operadores </caption>
<tr><td>
<div align="CENTER">
<table cellpadding="3" border="1" align="CENTER">
<tr><td align="CENTER" colspan="2">Preced&#234;ncia de Operadores</td>
</tr>
<tr><td align="LEFT">Operador</td>
<td align="LEFT">Nome</td>
</tr>
<tr><td align="LEFT">ou</td>
<td align="LEFT">OR l&#243;gico</td>
</tr>
<tr><td align="LEFT">e</td>
<td align="LEFT">AND l&#243;gico</td>
</tr>
<tr><td align="LEFT">|</td>
<td align="LEFT">OR bin&#225;rio</td>
</tr>
<tr><td align="LEFT">^</td>
<td align="LEFT">XOR bin&#225;rio</td>
</tr>
<tr><td align="LEFT">&amp;</td>
<td align="LEFT">AND bin&#225;rio</td>
</tr>
<tr><td align="LEFT">=, &lt;&gt;</td>
<td align="LEFT">operadores igual e diferente</td>
</tr>
<tr><td align="LEFT">&gt;, &gt;=, &lt;, &lt;=</td>
<td align="LEFT">operadores relacionais maior, maior ou igual, menor,
menor ou igual</td>
</tr>
<tr><td align="LEFT">+, -</td>
<td align="LEFT">operadores aritm&#233;ticos soma e subtra&#231;&#227;o</td>
</tr>
<tr><td align="LEFT">&#42;, /, %</td>
<td align="LEFT">operadores aritm&#233;ticos multiplica&#231;&#227;o,
divis&#227;o, m&#243;dulo</td>
</tr>
<tr><td align="LEFT">+, -, ~, n&#227;o, ()</td>
<td align="LEFT">operadores un&#225;rios positivo, negativo, NOT bin&#225;rio, NOT
l&#243;gico, par&#234;ntesis</td>
</tr>
</table>
  
</div></td></tr>
</table>
</div><p></p>
<br>

<p>
Em G-Portugol, n&#227;o h&#225; coer&#231;&#227;o ou <i>casting</i> de tipos expliticamente.
Todos os tipos num&#233;ricos (inteiro, real, l&#243;gico e caractere) s&#227;o compativeis
entre si. &#201; importante ressaltar que express&#245;es envolvendo igualdade ou 
diferen&#231;a de valores reais n&#227;o s&#227;o apropriadas dado a forma como esses valores 
s&#227;o representados internamente. Tais compara&#231;&#245;es podem ter resultados 
imprevis&#237;veis, e at&#233; diferentes, ao serem executados nos modos compilado,
interpretado ou traduzido.

<p>
Existem dois casos em que ocorre uma coer&#231;&#227;o impl&#237;cita. O primeiro caso ocorre
durante a avalia&#231;&#227;o de uma express&#227;o que tem operandos de tipos diferentes (mas
compat&#237;veis entre si), onde n&#227;o h&#225; perda de dados e um dos termos &#233; promovido
para o tipo do seu termo complementar. Por exemplo, na express&#227;o ``2 + 1.5'', o
termo ``2'' &#233; promovido para o tipo ``real'', tendo o valor ``2.0'' antes
 que  a soma seja processada. Da mesma forma, sendo ``x'' uma vari&#225;vel de tipo
real, a express&#227;o ``x := 5 / 2'' atribuir&#225; a ``x'' o valor ``2.00''. Esse
comportamento n&#227;o muito &#243;bvio &#233; similar ao da linguagem C, onde ``5 / 2'' &#233;
avaliado como uma divis&#227;o de inteiros, onde apenas o valor inteiro final &#233;
relevante. Para obter o resultado real, a express&#227;o deve ser ``5.0 / 2'', para
informar ao compilador que a divis&#227;o usar&#225; valores reais, produzindo a promo&#231;&#227;o
de tipos mencionada anteriormente.

<p>
O segundo caso em que ocorre uma coer&#231;&#227;o impl&#237;cita &#233;
discutido na
se&#231;&#227;o <a href="#subsec:atribuicoes">4.3.4</a>.

<p>

<h2><a name="SECTION00534000000000000000"></a>
  <a name="subsec:atribuicoes"></a>
<br>
4.3.4 Atribui&#231;&#245;es
</h2>
Atribui&#231;&#245;es permitem a manipula&#231;&#227;o de valores na mem&#243;ria. Em G-Portugol,
como j&#225; foi visto, &#233; usado o operador ``:='', onde o termo a esquerda ou
``<i>lvalue</i>'' deve ser uma vari&#225;vel primitiva ou &#237;ndice de uma
matriz/vetor, e o termo a direita, uma express&#227;o que, quando avaliada, tem seu
tipo compat&#237;vel com o <i>lvalue</i>.

<p>
Pode haver coer&#231;&#227;o de tipos durante a atribui&#231;&#227;o, quando o resultado da
express&#227;o &#233; de um tipo diferente (mas compat&#237;vel) do tipo de <i>lvalue</i>.
&#201; poss&#237;vel que dados sejam comprometidos, por exemplo, tendo uma express&#227;o
avaliada como real sendo atribuida a uma vari&#225;vel de tipo inteiro (o valor ser&#225;
truncado).

<p>
Matrizes n&#227;o s&#227;o aceitas como <i>lvalue</i>, como pode ser visto no programa
<a href="#bad_matrix">9</a>.

<p>
<br>
<a name="bad_matrix"></a><img width="718" height="256" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img10.png" alt="\begin{program}
% latex2html id marker 217\begin{verbatim}algoritmo atribui...
...erro
fim\end{verbatim}
\par
\caption{Uso incorreto de matrizes.
}
\end{program}">
<br>

<p>

<h1><a name="SECTION00540000000000000000">
4.4 Fun&#231;&#245;es</a>
</h1>

<p>
Fun&#231;&#245;es s&#227;o os subprogramas de G-Portugol. S&#227;o definidas ap&#243;s o bloco principal
e podem receber argumentos e retornar valores. Em tempo de execu&#231;&#227;o, as fun&#231;&#245;es
criam um novo escopo sobreposto ao escopo principal. Isso permite recursos
como recurs&#227;o e possibilita que vari&#225;veis locais (no escopo da fun&#231;&#227;o) tenham o
mesmo nome que vari&#225;veis globais, onde essas &#250;ltimas ficam ``escondidas'', isso
&#233;, incapazes de serem acessadas enquanto o escopo durar. Ressalta-se que n&#227;o h&#225;
suporte para fun&#231;&#245;es aninhadas, isso &#233;, fun&#231;&#245;es declaradas dentro de fun&#231;&#245;es. 

<p>
O retorno de dados &#233; feito por meio da instru&#231;&#227;o ``retorne'' e o valor de
retorno (se houver) deve ser compat&#237;vel com o tipo da fun&#231;&#227;o. Esse tipo n&#227;o
pode ser um tipo agregado como matrizes e vetores.

<p>
Tanto a passagem de argumentos quanto o retorno &#233; feito <i>por valor</i>,
isso &#233;, a copia do valor &#233; feita, ao invez de a copia de endere&#231;o ou passagem
<i>por refer&#234;ncia</i>.

<p>
As vari&#225;veis locais de uma fun&#231;&#227;o s&#227;o formadas por seus par&#226;metros e pelas
vari&#225;veis declaradas em seu escopo. A declara&#231;&#227;o de vari&#225;veis locais &#233; feita
entre o cabe&#231;alho da fun&#231;&#227;o e a palavra-chave ``in&#237;cio'', portanto, n&#227;o &#233;
uniforme em rela&#231;&#227;o a declara&#231;&#227;o global, onde se usa as palavras-chave
``vari&#225;veis'' e ``fim-vari&#225;veis''. 

<p>
A declara&#231;&#227;o dos par&#226;metros da fun&#231;&#227;o tamb&#233;m n&#227;o segue estritamente o formato
de declara&#231;&#227;o de vari&#225;veis. O programa <a href="#exemplo_funcao">10</a> ilustra a
declara&#231;&#227;o de uma fun&#231;&#227;o.

<p>
<br>
<a name="exemplo_funcao"></a><img width="718" height="276" align="BOTTOM" border="0" src="/web/20081028112313im_/http://gpt.berlios.de/manual_big/img11.png" alt="\begin{program}
% latex2html id marker 226\begin{verbatim}algoritmo exemplo...
...es;
fim\end{verbatim}
\par
\caption{Exemplo de usos de funções.
}
\end{program}">
<br>

<p>

<h1><a name="SECTION00550000000000000000">
4.5 Fun&#231;&#245;es internas</a>
</h1>

<p>
G-Portugol oferece duas fun&#231;&#245;es internas para manipula&#231;&#227;o b&#225;sica de entrada e
sa&#237;da. Ambas as fun&#231;&#245;es tem comportamentos excepcionais quando comparadas
com as fun&#231;&#245;es de usu&#225;rio. Essas fun&#231;&#245;es s&#227;o discutidas na sess&#227;o a seguir.

<p>

<h2><a name="SECTION00551000000000000000">
4.5.1 A fun&#231;&#227;o ``imprima''</a>
</h2>

<p>
A fun&#231;&#227;o imprima tem como objetivo imprimir texto no dispositivo de sa&#237;da.
Ela recebe um n&#250;mero vari&#225;vel de argumentos (pelo menos um), onde cada
argumento deve ser um valor primitivo, e os imprime em sequencia. Ao final, &#233;
impresso um caractere de nova linha (LF) e a fun&#231;&#227;o retorna.

<p>
Essa fun&#231;&#227;o se comporta de forma excepcional visto que n&#227;o &#233;
poss&#237;vel declarar fun&#231;&#245;es em G-Portugol que recebem um n&#250;mero vari&#225;vel de
argumentos.

<p>

<h2><a name="SECTION00552000000000000000">
4.5.2 A fun&#231;&#227;o ``leia''</a>
</h2>

<p>
A fun&#231;&#227;o ``leia'' espera por uma entrada do teclado seguida do caractere LF (em
geral, associado a tecla ``Enter'') e retorna o valor lido. Esse valor &#233;
convertido implicitamente para o tipo do <i>lvalue</i>. A tabela
<a href="#tb_leia_casts">4.2</a> apresenta convers&#245;es impl&#237;citas processadas pela
fun&#231;&#227;o ``leia'' para o enunciado de exemplo ``x := leia()''.

<p>
Nota: n&#250;meros reais s&#227;o arredondados, se nescess&#225;rio, e exibidos no formato
.xx (com duas casas decimais). Portanto, o n&#250;mero ``250.0'' ou ``250'' seria
impresso como ``250.00'' e ``1.449'' seria impresso como ``1.45''. Se o
par&#226;metro for uma vari&#225;vel, seu valor n&#227;o ser&#225; modificado.

<p>
<br><p></p>
<div align="CENTER"><a name="314"></a>
<table>
<caption><strong>Tabela 4.2:</strong>
Convers&#245;es impl&#237;citas da fun&#231;&#227;o ``leia'' </caption>
<tr><td>
<div align="CENTER">
<table cellpadding="3" border="1" align="CENTER">
<tr><td align="CENTER" colspan="3">Convers&#245;es da fun&#231;&#227;o ``leia''</td>
</tr>
<tr><td align="LEFT">Tipo do LValue ``x''</td>
<td align="LEFT">Texto lido</td>
<td align="LEFT">Valor final de ``x''</td>
</tr>
<tr><td align="LEFT">inteiro</td>
<td align="LEFT">123</td>
<td align="LEFT">123</td>
</tr>
<tr><td align="LEFT">inteiro</td>
<td align="LEFT">123 456</td>
<td align="LEFT">123</td>
</tr>
<tr><td align="LEFT">inteiro</td>
<td align="LEFT">abc</td>
<td align="LEFT">0</td>
</tr>
<tr><td align="LEFT">inteiro</td>
<td align="LEFT">123s</td>
<td align="LEFT">123</td>
</tr>
<tr><td align="LEFT">l&#243;gico</td>
<td align="LEFT">falso</td>
<td align="LEFT">falso</td>
</tr>
<tr><td align="LEFT">l&#243;gico</td>
<td align="LEFT">``0''</td>
<td align="LEFT">falso</td>
</tr>
<tr><td align="LEFT">l&#243;gico</td>
<td align="LEFT">falso 12wtc</td>
<td align="LEFT">verdadeiro</td>
</tr>
<tr><td align="LEFT">l&#243;gico</td>
<td align="LEFT">0 umdois3</td>
<td align="LEFT">verdadeiro</td>
</tr>
</table>
  
</div></td></tr>
</table>
</div><p></p>
<br>

<p>
Essa fun&#231;&#227;o se comporta de forma excepcional visto que seu tipo de retorno n&#227;o
&#233; absoluto (<i>overloaded</i>, depende do tipo de <i>lvalue</i>) e, no
momento, &#233; restrita express&#245;es isentas de operadores. Isso &#233;, n&#227;o &#233; permitido
aplic&#225;-la como um termo em uma express&#227;o com multiplos operandos (ex. ``x :=  y
+ leia()``), embora seja poss&#237;vel utiliz&#225;-la em subscritos de vetores e
matrizes, assim como em express&#245;es de estruturas de controle. 

<p>
Em princ&#237;pio, pode-se levar em conta duas formas de implementar uma fun&#231;&#227;o de
leitura em alto n&#237;vel. A primeira, e mais simples &#233; o uso de fun&#231;&#245;es
sobrecarregadas, que n&#227;o retornam valor e recebem um par&#226;metro de um dado tipo
(inteiro, real, etc), que &#233; alimentado com o valor lido. Essa forma exige que a
passagem seja feita por refer&#234;ncia. A outra forma, &#233; a implementada em
G-Portugol, onde a fun&#231;&#227;o n&#227;o recebe par&#226;metros e retorna o valor lido.

<p>
As duas formas exigem comportamentos excepcionais, visto que G-Portugol n&#227;o tem
suporte para sobrecarga de fun&#231;&#245;es (por par&#226;metro ou retorno) ou passagem de
par&#226;metros por refer&#234;ncia.

<p>

<h1><a name="SECTION00600000000000000000">
5. O programa GPT</a>
</h1>

<p>

<h1><a name="SECTION00610000000000000000">
5.1 Intrudu&#231;&#227;o</a>
</h1>

<p>
GPT &#233; a ferramenta principal da linguagem G-Portugol. Entre suas fun&#231;&#245;es
principais est&#227;o:

<p>

<ul>
<li>Compilar algoritmos;
</li>
<li>Traduzir algortimos para outras linguagens;
</li>
<li>Executar algoritmos.
</li>
</ul>

<p>
Na vers&#227;o atual &#233; poss&#237;vel compilar algoritmos para sistemas Windows e
Unices que suportam o formato ELF e o assembler NASM. Tamb&#233;m, h&#225; suporte apenas
para a tradu&#231;&#227;o de algoritmos para a linguagem C. O resultado &#233; um c&#243;digo em C
100% equivalente ao algoritmo.

<p>
&#201; poss&#237;vel, tamb&#233;m, executar algoritmos sem gerar c&#243;digo ou arquivos extra, de
forma interpretada. Tamb&#233;m, com a interpreta&#231;&#227;o, &#233; poss&#237;vel depurar passo a
passo o algor&#237;tmo com o uso de uma ferramenta auxiliar (um cliente de
depura&#231;&#227;o).

<p>
Vale ressaltar que, qualquer que seja o modo de uso do algoritmo
(compilado, interpretado ou traduzido), se espera que eles tenham sempre
comportamentos equivalentes. Isso &#233;, o resultado de uma execu&#231;&#227;o interpretada
deve ser o mesmo se a execu&#231;&#227;o fosse feita por meio de um bin&#225;rio compilado.

<p>

<h1><a name="SECTION00620000000000000000"></a>
<a name="sec:opcoes_gerais"></a>
<br>
5.2 Op&#231;&#245;es gerais
</h1>

<p>
Ao executar o programa ``gpt'' com o argumento ``-h'', &#233; mostrado:

<p>
<pre>
Modo de uso: gpt [opções] arquivos

Opções:
   -v            mostra versão do programa
   -h            mostra esse texto
   -o &lt;arquivo&gt;  compila e salva executável como &lt;arquivo&gt;
   -t &lt;arquivo&gt;  salva o código em linguagem C como &lt;arquivo&gt;
   -s &lt;arquivo&gt;  salva o código em linguagem assembly como &lt;arquivo&gt;
   -i            interpreta

   -d            exibe dicas no relatório de erros

   Maiores informações no manual.
</pre>

<p>
As op&#231;&#245;es s&#227;o comentadas a seguir.

<p>

<ul>
<li>v: Exibe a vers&#227;o do programa ``gpt'', assim como informa&#231;&#245;es de copyright;

<p>
</li>
<li>h: exibe todas as op&#231;&#245;es suportadas pelo programa ``gpt'';

<p>
</li>
<li>o &lt;arquivo&gt;: Ao compilar um algoritmo, salva o execut&#225;vel com o nome de
<i>&lt;arquivo&gt;</i>. Se essa op&#231;&#227;o for omitida na compila&#231;&#227;o, o nome do
algoritmo ser&#225; usado para criar o arquivo execut&#225;vel.

<p>
</li>
<li>t &lt;arquivo&gt;: Traduz o algoritmo para C, salva o c&#243;digo fonte com o nome de
<i>&lt;arquivo&gt;</i>;

<p>
</li>
<li>s &lt;arquivo&gt;: Compila o algoritmo mas n&#227;o cria c&#243;digo execut&#225;vel. Salva o
c&#243;digo em assembly com o nome de <i>&lt;arquivo&gt;</i>;

<p>
</li>
<li>i: Executa o algoritmo diretamente, sem compilar ou criar arquivos. Op&#231;&#227;o
conhecida como ``interpreta&#231;&#227;o'' ou ``scripting''.

<p>
</li>
<li>d: Exibe mais informa&#231;&#245;es no relat&#243;rio de erros, como dicas de como proceder
para solucionar errors de sint&#225;xe.
</li>
</ul>

<p>
A &#250;ltima op&#231;&#227;o (``arquivos'') &#233; uma lista de arquivos contendo o c&#243;digo fonte
em G-Portugol, embora seja mais comum utilizar um arquivo apenas para cada
algoritmo.

<p>

<h1><a name="SECTION00630000000000000000">
5.3 Tratamento de erros</a>
</h1>

<p>
Em geral, as ferramentas de diversas linguagens de programa&#231;&#227;o oferecem o
m&#237;nimo de informa&#231;&#245;es a cerca de erros de compila&#231;&#227;o, as vezes, tendo uma
forma ``criptica'' dificultando seu entendimento e posterior corre&#231;&#227;o.
Comum, tamb&#233;m a possibilide de que determinados erros sejam reportados em
localiza&#231;&#245;es distantes de onde o erro efetivamente se encontra no c&#243;digo
fonte. Ademais, &#233; importante notar que nessas linguagens, os erros s&#227;o
reportados em ingl&#234;s. 

<p>
O tratamento de erros &#233; um aspecto importante do programa GPT. A reportagem de
erros deve ser o mais claro poss&#237;vel e ter um formato uniforme, informando o
local exato onde o erro foi localizado. Deve, tamb&#233;m, fornecer dicas de como
proceder para corrigir o erro, em alguns casos.

<p>
No momento, o analisador do GPT percorre o c&#243;digo fonte a procura de erros e,
mesmo que encontre, continua a an&#225;lise a procura de mais erros. Uma outra
abordagem, seria interromper a an&#225;lise assim que um erro fosse encontrado.

<p>

<h1><a name="SECTION00640000000000000000">
5.4 Execu&#231;&#227;o de programas</a>
</h1>

<p>

<h2><a name="SECTION00641000000000000000">
5.4.1 Compila&#231;&#227;o e gera&#231;&#227;o de c&#243;digo execut&#225;vel</a>
</h2>

<p>
O programa GPT &#233; capaz de gerar c&#243;digo execut&#225;vel para arquiteturas compat&#237;veis
com x86 e em dois formatos: ELF (<i>Executable and linking format</i>) e PE
(<i>Portable Executable</i>). Sistemas Unix, em geral, suportam o formato
ELF, e o formato PE &#233; conhecido nos sistemas Microsoft Windows. Ap&#243;s o processo
de an&#225;lise, o compilador gera c&#243;digo em assembly para, ent&#227;o, usar o NASM
(Netwide Assembler) como <i>backend</i> para montar e criar um execut&#225;vel
v&#225;lido. Consequentemente, n&#227;o existe etapa de linkagem. A fase de otimiza&#231;&#227;o de
c&#243;digo tamb&#233;m n&#227;o foi implementada.

<p>
Para usar esse recurso, &#233; nescess&#225;rio que o NASM esteja instalado no sistema.
Ele pode ser encontrado em http://www.sf.net/projects/nasm.

<p>

<h2><a name="SECTION00642000000000000000">
5.4.2 Tradu&#231;&#227;o para a linguagem C</a>
</h2>

<p>
&#201; poss&#237;vel usar o GPT para traduzir algoritmos escritos em G-Portugol para
linguagem C. O c&#243;digo resultante, entretanto, n&#227;o &#233; criado com o intuito de ser
facilmente lido, visto que a tradu&#231;&#227;o n&#227;o &#233; direta. Isso &#233;, o comportamento
esperado pelo algoritmo deve refletir o comportamento que o c&#243;digo em C. Sendo
assim, c&#243;digos extras s&#227;o adicionados no arquivo resultante, para, por exemplo,
permitir passagem de matrizes por valor, inicializa&#231;&#227;o autom&#225;tica de vari&#225;veis
e outras abstra&#231;&#245;es.

<p>
A tradu&#231;&#227;o para C &#233; limitada no que diz respeito a nomes e identificadores. &#201;
poss&#237;vel, por exemplo, declarar uma vari&#225;vel em G-Portugol com o nome de
<i>printf</i>. Ao traduzir para C e tentar compilar o c&#243;digo resultante, o
compilador pode emitir avisos e erros, visto que <i>printf</i> &#233; uma fun&#231;&#227;o da
biblioteca padr&#227;o, usada no c&#243;digo C resultante. Da mesma forma,
identificadores com <i>underlines</i> antes ou depois em seus nomes
(como ``__leia_texto'') devem ser evitados,
pois muitos identificadores internos utilizam essas conven&#231;&#245;es de nomea&#231;&#227;o, e
seu uso pode acarretar em conflitos durante a tradu&#231;&#227;o.

<p>

<h2><a name="SECTION00643000000000000000">
5.4.3 Interpreta&#231;&#227;o de c&#243;digo</a>
</h2>

<p>
O programa GPT permite que o algoritmo seja executado sem gerar c&#243;digo bin&#225;rio.
Esse modo &#233; conhecido como ``interpreta&#231;&#227;o'' e linguagens como Perl, PHP e Ruby
utilizam esta t&#233;cnica.

<p>
Esse modo permite depurar algoritmos passo a passo (por meio de um
<i>client debugger</i> como o GPTEditor) e inspecionar vari&#225;veis e a pilha de
fun&#231;&#245;es enquanto o algoritmo est&#225; em execu&#231;&#227;o.

<p>
A unica diferen&#231;a na execu&#231;&#227;o de algoritmos em modo interpretado em rela&#231;&#227;o a
outros modos &#233; que as matrizes/vetores tem seus subscritos checados
(``<i>bound checking</i>''). Isso &#233;, erros de execu&#231;&#227;o s&#227;o emitidos se um
&#237;ndice n&#227;o existir em uma matriz/vetor.

<p>

<h3><a name="SECTION00643100000000000000">
5.4.3.1 Depura&#231;&#227;o interativa</a>
</h3>

<p>
A depura&#231;&#227;o interativa &#233; feita em modo ``interpreta&#231;&#227;o'', portanto n&#227;o gera
c&#243;digo bin&#225;rio, executando o algoritmo diretamente. Para depurar
interativamente um algoritmo &#233; nescess&#225;rio um programa extra: o <i>client
debugger</i>. Atualmente, o programa GPTEditor suporta a depura&#231;&#227;o interativa.

<p>
Entre os recursos dispon&#237;veis, pode-se citar a execu&#231;&#227;o passo a passo em 3
modos (comumente conhecidas como ``step into'', ``step over'' e ``step out''),
inspe&#231;&#227;o de vari&#225;veis locais/globais e pontos de
parada (``<i>breakpoints</i>'').

<p>
A depura&#231;&#227;o ocorre tendo o programa GPT se comunicando via socket com o cliente
(ex: GPTEditor), iniciando transmiss&#227;o de dados entre esses dois pontos. As
informa&#231;&#245;es enviadas pelo GPT (vari&#225;veis, breakpoints, etc) usam o formato
baseado em XML, enquanto o cliente envia comandos simples (o que evita que o
programa GPT nescessite de um XML parser).

<p>
Por exemplo, a pilha de fun&#231;&#245;es pode ser representada da seguinte forma:

<p>
<pre>
&lt;stackinfo&gt;
  &lt;entry id="0"  function="@global" line="10"/&gt;
  &lt;entry id="1"  function="funcTeste" line="18"/&gt;
&lt;/stackinfo&gt;
</pre>

<p>

<h2><a name="SECTION00644000000000000000">
5.4.4 Processando algoritmos divididos em multiplos arquivos</a>
</h2>

<p>
A partir da vers&#227;o 1.0, o GPT suporta processar algoritmos divididos em
multiplos arquivos. Esse recurso &#233; poss&#237;vel utilizando duas formas: 

<p>

<ul>
<li>Passando os arquivos como op&#231;&#245;es na linha de comando;

<p>
</li>
<li>Utilizando a vari&#225;vel de ambiente GPT_INCLUDE.

<p>
</li>
</ul>

<p>
A primeira forma &#233; explicada na sess&#227;o <a href="#sec:opcoes_gerais">5.2</a>. A segunda forma
pretende facilitar a utiliza&#231;&#227;o de fun&#231;&#245;es que devem estar dispon&#237;veis por
padr&#227;o a cada execu&#231;&#227;o/compila&#231;&#227;o dos algoritmos. Pode-se definir a vari&#225;vel de
ambiente GPT_INCLUDE contendo v&#225;rios caminhos de arquivos separados por ``:''.
Em sistemas Unix, por exemplo, pode-se criar a essa vari&#225;vel da seguinte forma
(utilizando Bash):

<p>
<pre>
$ export GPT_INCLUDE="/usr/local/lib/gpt/base.gpt:/usr/local/lib/gpt/util.gpt"
</pre>

<p>
Onde ``base.gpt'' e ``util.gpt'' s&#227;o arquivos contendo fun&#231;&#245;es escritas em
G-Portugol.

<p>
Os arquivos passados pela linha de comando e/ou que se encontram na vari&#225;vel
GPT_INCLUDE s&#227;o concatenados e processados como se o algoritmo estivesse em
apenas um arquivo. Portanto, arquivos extras n&#227;o devem ter declara&#231;&#227;o de
algoritmo, bloco de vari&#225;veis globais ou bloco principal.

<p>

<p>

<h1><a name="SECTION00700000000000000000">
A. Gram&#225;tica da linguagem G-Portugol</a>
</h1>

<p>

<h1><a name="SECTION00710000000000000000">
A.1 Termos l&#233;xicos</a>
</h1>

<p>
A seguir &#233; apresentado as conven&#231;&#245;es l&#233;xicas usadas em G-Portugol.

<p>
<pre> 
    Regras para identificar literais numéricos

T_INT_LIT : T_OCTAL_LIT | T_HEX_LIT | T_BIN_LIT | T_DEC_LIT

T_DEC_LIT : [0-9]+

T_OCTAL_LIT : '0' ('c'|'C') [0-8]+

T_HEX_LIT : '0' ('x'|'X') [0-9a-fA-F]+

T_BIN_LIT : '0' ('b'|'B') [01]+

T_REAL_LIT : T_DEC_LIT+ '.' T_DEC_LIT+

    Regras para identificar caracteres e cadeias de caracteres

T_CARAC_LIT  : ''' ( ~('''|'\') |'\' . )? '''

T_STRING_LIT : '"' ( ~( '"' | '\' | CR | LF ) | '\' . )* '"'

  Regras para identificar comentários

SL_COMMENT  : "//" [^LF]* ('\n')?

ML_COMMENT  : "/*" ( ~('*') | '*' ~'/' )* "*/"

  Regra para identificar nomes de variáveis, funções, etc.

T_IDENTIFICADOR  : [a-zA-Z_] [a-zA-Z0-9_]*
</pre>

<p>
A tabela <a href="#tb_palavras_chave">A.1</a> cont&#233;m as palavras-chave padr&#227;o da linguagem
G-Portugol.

<p>
<br><p></p>
<div align="CENTER"><a name="315"></a>
<table>
<caption><strong>Tabela A.1:</strong>
Palavras-chave de G-Portugol</caption>
<tr><td>
<div align="CENTER">
<table cellpadding="3" border="1" align="CENTER">
<tr><td align="CENTER" colspan="5">Palavras-chave de G-Portugol</td>
</tr>
<tr><td align="LEFT">fim-vari&#225;veis</td>
<td align="LEFT">algoritmo</td>
<td align="LEFT">vari&#225;veis</td>
<td align="LEFT">inteiro</td>
<td align="LEFT">real</td>
</tr>
<tr><td align="LEFT">caractere</td>
<td align="LEFT">literal</td>
<td align="LEFT">l&#243;gico</td>
<td align="LEFT">in&#237;cio</td>
<td align="LEFT">verdadeiro</td>
</tr>
<tr><td align="LEFT">falso</td>
<td align="LEFT">fim</td>
<td align="LEFT">ou</td>
<td align="LEFT">e</td>
<td align="LEFT">n&#227;o</td>
</tr>
<tr><td align="LEFT">se</td>
<td align="LEFT">sen&#227;o</td>
<td align="LEFT">ent&#227;o</td>
<td align="LEFT">fim-se</td>
<td align="LEFT">enquanto</td>
</tr>
<tr><td align="LEFT">fa&#231;a</td>
<td align="LEFT">fim-enquanto</td>
<td align="LEFT">para</td>
<td align="LEFT">de</td>
<td align="LEFT">at&#233;</td>
</tr>
<tr><td align="LEFT">fim-para</td>
<td align="LEFT">matriz</td>
<td align="LEFT">inteiros</td>
<td align="LEFT">reais</td>
<td align="LEFT">caracteres</td>
</tr>
<tr><td align="LEFT">literais</td>
<td align="LEFT">l&#243;gicos</td>
<td align="LEFT">fun&#231;&#227;o</td>
<td align="LEFT">retorne</td>
<td align="LEFT">passo</td>
</tr>
</table>
  
</div></td></tr>
</table>
</div><p></p>
<br>

<p>

<h1><a name="SECTION00720000000000000000">
A.2 Gram&#225;tica</a>
</h1>

<p>
A seguir &#233; apresentado a gram&#225;tica da linguagem G-Portugol.

<p>
<pre>
algoritmo 
  : declaracao_algoritmo (var_decl_block)? stm_block (func_decls)* EOF
  ;

declaracao_algoritmo 
  : "algoritmo" T_IDENTIFICADOR ";"
  ;

var_decl_block  
  : "variáveis" (var_decl ";")+ "fim-variáveis"
  ;

var_decl
  : T_IDENTIFICADOR ("," T_IDENTIFICADOR)* ":" (tp_primitivo | tp_matriz)
  ;

tp_primitivo
  : "inteiro"
  | "real"
  | "caractere"
  | "literal"
  | "lógico"
  ;

tp_matriz
  : "matriz" ("[" T_INT_LIT  "]")+ "de" tp_prim_pl
  ;

tp_prim_pl
  : "inteiros"
  | "reais"
  | "caracteres"
  | "literais"
  | "lógicos"
  ;

stm_block
  : "início" (stm_list)* "fim"
  ;

stm_list
  : stm_attr
  | fcall ";"
  | stm_ret
  | stm_se
  | stm_enquanto
  | stm_para
  ;
stm_ret
  : "retorne" expr? ";"
  ;

lvalue
  : T_IDENTIFICADOR ("[" expr "]")*
  ;

stm_attr
  : lvalue ":=" expr ";"
  ;

stm_se
  : "se" expr "então" stm_list ("senão" stm_list)? "fim-se"
  ;

stm_enquanto
  : "enquanto" expr "faça" stm_list "fim-enquanto"
  ;

stm_para 
  : "para" lvalue "de" expr "até" expr  passo? "faça" stm_list "fim-para"
  ;

passo
  : "passo" ("+"|"-")? T_INT_LIT
  ;

expr
  : expr ("ou"|"||") expr
  | expr ("e"|"&amp;&amp;") expr
  | expr "|" expr
  | expr "^" expr
  | expr "&amp;" expr
  | expr ("="|"&lt;&gt;") expr
  | expr ("&gt;"|"&gt;="|"&lt;"|"&lt;=") expr
  | expr ("+" | "-") expr
  | expr ("/"|"*"|"%") expr
  | ("+"|"-"|"~"|"não")? termo
  ;

termo
  : fcall  
  | lvalue
  | literal
  | "(" expr ")" 
  ;

fcall
  : T_IDENTIFICADOR "(" fargs? ")"
  ; 

fargs
  : expr ("," expr)*
  ;

literal
  : T_STRING_LIT
  | T_INT_LIT
  | T_REAL_LIT
  | T_CARAC_LIT
  | T_KW_VERDADEIRO 
  | T_KW_FALSO
  ;

func_decls
  : "função" T_IDENTIFICADOR "(" fparams? ")" (":" tb_primitivo)?
    fvar_decl
    stm_block
  ;

fvar_decl
  : (var_decl ";")*
  ;

fparams
  : fparam ("," fparam)*
  ;

fparam
  : T_IDENTIFICADOR ":" (tp_primitivo | tp_matriz)
  ;
</pre>

<p>

<h1><a name="SECTION00800000000000000000">
About this document ...</a>
</h1>
 <strong>G-Portugol</strong><p>
This document was generated using the
<a href="https://web.archive.org/web/20081028112313/http://www.latex2html.org/"><strong>LaTeX</strong>2<tt>HTML</tt></a> translator Version 2002-2-1 (1.71)
<p>
Copyright &#169; 1993, 1994, 1995, 1996,
<a href="https://web.archive.org/web/20081028112313/http://cbl.leeds.ac.uk/nikos/personal.html">Nikos Drakos</a>, 
Computer Based Learning Unit, University of Leeds.
<br>
Copyright &#169; 1997, 1998, 1999,
<a href="https://web.archive.org/web/20081028112313/http://www.maths.mq.edu.au/~ross/">Ross Moore</a>, 
Mathematics Department, Macquarie University, Sydney.
<p>
The command line arguments were: <br>
 <strong>latex2html</strong> <tt>-split 0 manual.tex</tt>
<p>
The translation was initiated by  on 2006-04-08<hr>
<!--End of Navigation Panel-->
<address>
<i> <br>
2006-04-08</i>
</address>
</body>
</html>