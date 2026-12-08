### 1. Que valores de font-family, font-size e line-height o parágrafo `.resumo` herda nesta prática? Como o tamanho próprio de `.apresentacao` afeta o cálculo de sua altura de linha?

#### O `.resumo` herda Arial, tamanho de fonte de 1rem (16px) e line-height de 1.6 (25,6px). Já `.apresentacao` tem tamanho próprio de 1.125rem (18px), fazendo sua altura de linha ser 28,8px.

### 2. Por que uma abreviação `font` pode remover um itálico anterior?

#### Porque a propriedade `font` redefine as propriedades de fonte que não foram especificadas, podendo voltar o `font-style` para normal e remover o itálico.

### 3. Qual a diferença entre `white-space`, `overflow-wrap` e `text-overflow`? Cite uma amostra aplicada a cada uma.

#### `white-space` controla os espaços e as quebras de linha, como em `.mensagem-pre`; `overflow-wrap` quebra palavras longas, como em `.codigo-longo`; e `text-overflow` indica o corte do texto com reticências, como em `.titulo-curto`.

### 4. O que mudou entre `inline` e `block` nas dimensões das três amostras? Qual a diferença entre `display: none` e `visibility: hidden`?

#### O `inline` não permite definir largura e altura normalmente, o `block` ocupa toda a linha e permite dimensões, enquanto o `inline-block` permite dimensões sem sair do fluxo da linha. O `display: none` remove o elemento do layout, enquanto `visibility: hidden` o oculta, mas mantém seu espaço.

### 5. Escolha sua sombra de cartão e identifique deslocamentos, desfoque, propagação e cor. Por que essa sombra não substitui a margem nem o foco do teclado?

#### A sombra `.atividade` possui deslocamento horizontal de 0, vertical de 4px, desfoque de 12px, propagação de 0 e cor RGB (23, 40, 59) com 18% de opacidade. Ela não substitui a margem, pois não cria espaçamento entre elementos, nem o foco do teclado, pois é apenas um efeito visual decorativo.