# Respostas – Aula 10

**1.** No `content-box`, o tamanho aumenta por causa do padding e da borda. Já no `border-box`, esses valores ficam dentro da largura definida.

**2.** As margens não se juntam. Nesse caso, fica valendo a maior, que é 40px.

**3.** O `em` depende do tamanho da fonte do elemento. Já o `rem` depende do tamanho da fonte principal da página.

**4.** O filho fica com metade da largura e da altura do pai, desde que essas medidas estejam definidas.

**5.** O `overflow` serve para controlar o que acontece quando o conteúdo não cabe dentro da caixa. Pode mostrar, esconder ou criar uma rolagem.

**6.** O `relative` permite mudar a posição do elemento sem tirar seu espaço. O `absolute` posiciona o elemento em relação a outro elemento de referência.

**7.** O selo fica posicionado em relação à atividade. O espaço no topo evita que ele fique em cima do título.

**8.** O `fixed` deixa o elemento parado na tela, mesmo quando a página é rolada.

**9.** O `sticky` faz o elemento acompanhar a rolagem até chegar ao ponto definido.

**10.** O `float` permite que o texto fique ao lado de uma imagem. O `clear` faz o próximo conteúdo começar abaixo dela.

**11.** O `z-index` define qual elemento aparece na frente do outro. Quanto maior o valor, maior a prioridade dentro do mesmo contexto de empilhamento.

## Respostas finais

**1.** No `content-box`, o padding e a borda aumentam o tamanho da caixa. No `border-box`, eles já estão incluídos.

**2.** O overflow controla o conteúdo que passa do limite da caixa. No exemplo, a rolagem permite visualizar o restante.

**3.** Algumas posições mantêm o espaço do elemento na página, enquanto outras tiram o elemento do fluxo normal.

**4.** O elemento filho não consegue ficar acima de outro contexto de empilhamento só por ter um `z-index` maior.

**5.** Mesmo mudando a posição dos elementos pelo CSS, a ordem do HTML continua importante para a leitura e a navegação.