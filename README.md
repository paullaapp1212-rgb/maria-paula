# maria-paula
https://paullaapp1212-rgb.github.io/maria-paula/


## 1.construcao de texto e paragrafos com html

### A. criacao de paragrafos ou frases

#### Exemplo:

```html
<p id ="pr1" onclick ="mudar_cor()">aqui vai qualquer texto ou frase que queira</p>
```

### B.Adicionando CSS aos paragrafos

#### Exemplo adicionando cores:

```css
#p1{

    color: blue;

}
```

### C. Adicionando javaScript aos paragrafos 

#### Exemplo mudando cores:
```js
function mudar_cor(){

    document.getElementByid("p1").style.color = "brown";

}
```

#### observe que o mesmo p1 esta sendo repetido no HTML, CSS e javaScript!!!



## 2. construcao de titulos e subtitulos 


### A. toda pagina possui um unico tema. para isso, use h1.
```html
<h1 id ="h1" onclick ="mudar_h1()">tema da minha pagin</h1>
```


### B.adicionando CSS ao tema 


#### Exemplo adicionando um tipo de capitalizacao:

```css
#h1{

    text-transform: lowercase;
}
```



### C.adicionando javaScript ao tema 

#### Exemplo mudandando a capitalizacao padrao do CSS:
```js
function mudar_h1(){
    
    document.getelementbyid("h1").style.texttransform = "uppercase";
}
```

### D. tod pagina pode ter subtitulos para cada pedaco de conteudo,assim como um mercado possui um nome para cada corredor.para isso,use h2.
```html
<h2 id ="h2" onclick ="mudar_h2()">subtitulo da secao frutas</h2>

<h2 id ="h_2" onmouseenter="mudar_h_2()">subtitulo da secao de frios</h2>
```
<br>

### E. adicionando CSS aos subtitulos 

#### Exemplos adicionando cor de fundo e alterando alinhamento:
```css
#h_2{

       background-color: cyan;

}


```
#h_2{ 

      text-aling: right;

}

### F.adicionando javaScript ao subtitulos 

#### Exemplo mudandando a cor d fundo e o alinhamento padrao do CSS.
```js
function mudar_h2(){

       document.getelementbyid("h2").style.backgroundcolor = "yellow";

}

function mudar_h_2(){

      document.getelementbyid("h_2").style.textalign = "left";

}
```
<br>

## 3. construcao listas ordenadas e desordenadas 

<br>

### A) listas ordenadas: agrupar itens que possuem uma relacao de ordem crescente ou descrecente entre si.

### exemplo 
```html
<h1>selecoes nacionais mais vencedores da copa do mundo fifa:</h1>

<ol id ="ol1" onclick ="mudar_ol1()">
    <li>brasil - 5</1i>
    <1i>alemanha - 4</1i>
    <1i>italia - 4</1i>
    <1i>argentina - 3</1i>
    <1i>uruguai - 2</1i>
    <1i>franca - 2</1i>
    <1i>espanha - 2</1i>
    <1i>inglaterra - 1</1i>
</o1>
```
<br>

### b) customizando com o css


#### exemplo alterando o tipo de ordenamento e sua cor:
```css
#ol1{

    
      list-style-type: lower alpha;

}

#ol1 > li::marker{

      color: red;

}
```
<br>

### c)adicionando interacao com o js.

#### exemplo modificando o tipo de ordenamento:
```js
function mudar_ol1(){

      document.getelementbyid("ol1").style.liststyletype = "decimal";

}
```
<br>

### d)listas nao ordenadas: agrupar itens que nao possuem uma relacao de ordem crescente ou descrecente entre si.

### exemplo 
```html
<h1>os assuntos mais comuns em estatistica</h1>

<ul id ="ul1" onclick ="mudar_ul1()">

     <li>media</li>
     <li>moda</li>
     <li>mediana</li>
     <li>variancia</li>
     <li>amostragem</li>
     <li>desvio padrao</li>
     <li>intervalo de confianca</li>
</ul>
```
<br>

### e)customizando com o css

#### exemplo alterando o simbolo de destaque ao lado do nome e sua cor:
```css
#ul1{

     list-style-type: square;
}

#ul1 > l1::marker{

      color: coral;

}
```
<br>

### f)adicionando interacao com o js.

#### exemplo modificando o simbolo de destaque 
```js
function mudar_ul1(){

      document.getelementbyid("ul1").style.liststyletype = "circle";

}

<br>
```
## 4.imagens

<br>

### a)imagens por padrao em um site:

#### exemplo:
```html
<figure>

       <img id ="gifo" onmouseenter ="mudar_gifo()" src="./imagens/html-css-js.gif"
alt="gif com a diferenca entre html, css e javascript" width="480" height="480>

</figure>
```
<br>

### b)customatizando com o css

#### exemplo adiciocando arredondamento da barda, opacidade,borrao,brilho e sombreado de uma imagem:

<br>

```css
#gifo{

      border-radius: 30px;
      opacity: 0.8;
      filter: blur(2px) brightness(150%) drop-shadow(10px 10px 1px red);

}
```
<br>

### c) adicionando interacao com o js.

#### exemplo modificando a imagem:
```js
function mudar_gif0(){

      document.getelementbyid("gif0").style.borderradius = "15px";
      document.getelementbyid("gif0").style.opactiy = "0.7";
      document.getelementbyid("gif0").style.filter = "bluer(3px)";
      document.getelementbyid("gif0").style.filter = "grightness(70%)";
      document.getelementbyid("gif0").style = "drop-shadow(6px 7px 2px coral)";

}

<br>
```
## 5.videos

<br>

### a) videos por padrao em um site 

#### exemplo:
```html
<video id="video_0" width ="640" height="360" controls>

       <source src="./videos/movie1.mp4" type="video/mp4">

</video>

<br>
```
### b)videos vindo do youtube com iframe 

#### exemplo:
```html
<iframe width="640" height="360" src="https://www.youtube.com/embed/lxb3ekwsinq"
title="costa rica in 4k 60fps hdr (ultra hd)" allowfullscreen></iframe>
```
<br>

### c)customizando com o css

#### exemplo adicionando arredondamento da borda e sombreado no video:

<br>

```css
#video_0{

     border-radius: 10px;
     filter: drop-shadow(2px 2px 5px gray);

}
```
<br>

## 6. hiperlinks

<br>

### a) hiperlinks para outros sites

#### exemplo abrindo o link em outra aba do navegador:

```html
<nav>

      <a id="link_0" href ="https://www.google.com" target ="_blank">google</a>

      </nav>

       <a id="link_1" href ="https://www.youtube.com">youtube</a>

</nav>
```

<br>

### c) customizando com o css

#### exemplo com os 4 estados de um link:

<br>

```css

/* a aparencia padrao do link */
#link_0:link {


       color: magenta;
       transition: font-size 2s;

}

/* segundos apos o link ser clicado a aparencia do link e alterado*/
#link_0:visited {

      color: nome;

}

/* altera a aparencia quando o mouse passa por cima (hover) do link */
#link_0:hover {

    color:hotpink;
    font-size: 2em;
    transition: font-size 2s;

}

/* altera a cor no exato momento que o link e clicado com o mouse */
#link_0:active {

       color: nome;

}
```
<br>

## 6. hiperlinks

<br>

### a) hiperlinks para outros sites 

#### exemplo abrindo o link em outra aba do navegador:

```html
<nav>

      <a id="link_0" href ="https://www.google.com" target ="_blank">google</a>

</nav>

#### exemplo abrindo o link na mesma aba do navegador:
```html
<nav>

       <a id="link_1" href ="https://www.youtube.com">youtube</a>

</nav>

<br>
```
### c)customizando com o css

#### exemplo com os 4 estados de link:

<br>

```css
/* a aparencia padrao do link */
#link_0:link {

      color: magenta;
      transition: font-size 2s;

}

/* segundos apos o link ser clicado a aparencia do link ealterada*/
#link_0:visited {

      color: nome;

}

/* altera a aparencia quando o mouse passa por cima (hover) do link */
#link_0:hover {

      color: hotpink;
      font-size: 2em;
      transition: font-size 2s;
}

/* altera a corna exato momento que o link e clicado com o mouse */
#link_0:active {

       colo: nome;

}

