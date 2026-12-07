# Atividade – Seletores CSS

### 1. Qual a diferença entre `.atividade.destaque` e `.atividade .destaque`?
#### .atividade.destaque: seleciona um elemento que possui as duas classes ao mesmo tempo.
#### .atividade .destaque: seleciona um elemento com a classe destaque que esteja dentro de outro elemento com a classe atividade.

### 2. Por que `.atividade p` alcança nove elementos e `.atividade > p` alcança seis?
#### .atividade p: seleciona todos os parágrafos dentro de .atividade, inclusive os que estão dentro de outros elementos e .atividade > p: seleciona apenas os parágrafos que são filhos diretos de .atividade.

### 3. Qual a diferença entre `+` e `~`? O que os elementos precisam ter em comum?
#### o + seleciona somente a tag que vem imediata já o ~ seleciona todas as tags posteriores

### 4. Em `input:checked + span`, qual elemento recebe a formatação?
##### O elemento que recebe a formatação é o span. O seletor vai verificar se o input está marcado e aplica logo em seguida a formatação ao span.

### 5. Por que o aviso continua azul mesmo se uma regra `.recado` com outra cor for movida para o final?
#### O aviso continua azul porque o seletor #aviso possui maior especificidade que .recado.

https://gist.github.com/joseolinda/96e1364a972975af4e011621179ae881
