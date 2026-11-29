# Hipótese 01 · Com dados suficientes, o boosting dispensa engenharia de variáveis?

> **Hipótese:** se a base cobre, com volume suficiente, toda a região onde o modelo vai ser usado, transformar e combinar as variáveis que você já tem deixa de melhorar a previsão do boosting.

**Resposta curta:** se a base de treino cobre todo o domínio de aplicação, sim. Com volume, a vantagem de uma variável construída à mão fica pequena: no experimento prático, 0,2 a 0,3 ponto de Gini com 1 milhão de contratos. Se a cobertura é parcial, a conclusão continua valendo dentro da região coberta, mas não onde o modelo precisa extrapolar, e ali mais dados não corrigem o erro: a condição de cobertura é necessária. No produto novo deste mundo sintético, com 1 milhão de contratos, o modelo só com as variáveis brutas prevê 3,5% de inadimplência para 6,4% reais, e a validação, tirada de dentro da caixa, não mostra esse erro. Um pacote de contas sem premissa e sem a conta certa reduz parte do erro, mas não o resolve: das contas testadas, só a conta certa levou a estrutura do problema para fora da região coberta.

Aqui, engenharia de variáveis é transformar ou combinar colunas que já estão na base. Agregar o histórico fica de fora, porque traz informação nova.

## Como a hipótese foi testada

Há dois experimentos, para ver nesta ordem:

| Ordem | Experimento | O que mostra |
|---|---|---|
| 1 | [Geométrico](experimento_geometrico.ipynb) | Duas variáveis e uma classe dada por uma desigualdade: estar dentro de um círculo. A fronteira de cada modelo aparece no plano à medida que as árvores se somam. |
| 2 | [Prático](experimento_pratico.ipynb) | Um mundo de crédito sintético, com ruído, dois segmentos de clientes e uma política de crédito que define a região coberta. |

Cada experimento roda em dois cenários, que testam as duas condições da hipótese, volume e cobertura, uma de cada vez. O mundo é o mesmo nos dois; o que muda é a parte do domínio de aplicação que a base de treino cobre.

1. **Cenário 1 · cobertura completa.** A base de treino cobre todo o domínio em que o modelo vai ser usado. Toda previsão é uma interpolação, e só o volume de dados importa.
2. **Cenário 2 · cobertura parcial.** A base de treino cobre só uma parte do domínio, a "caixa", que no jargão estatístico é o suporte dos dados. Fora dela, prever é extrapolar.

Os modelos comparados são sempre três:

- **A:** só as variáveis brutas;
- **B:** as brutas mais a conta certa, uma variável construída que carrega a forma da fronteira;
- **C:** as brutas mais um pacote de contas feitas sem premissa: soma, diferença, produto e as duas razões de cada par das variáveis que entram no risco. É a engenharia de variáveis por força bruta sem a conta certa. No prático, a conta certa é uma dessas razões e fica de fora de propósito; no geométrico, ela não é uma conta entre pares. O teste é se as outras contas a substituem.

Os três usam LightGBM com early stopping: o treino para no mínimo da log-loss de uma validação com 20% da base de treino, tirada da mesma região que o treino. É o critério de parada usual, e essa mesma validação é a que se usaria para decidir se uma variável nova ajuda.

## Experimento 1 · geométrico

Os pontos têm x e y entre −2 e 2. A classe é 1 dentro do círculo unitário (x² + y² < 1), e não há ruído. O modelo A usa só x e y. O modelo B usa também o raio, r = √(x² + y²). Em coordenadas polares, o círculo é um corte só: r < 1. O modelo C usa x, y e cinco contas: x + y, x − y, x·y, x/y e y/x. Nenhuma delas é o raio.

As árvores são pequenas, de 4 folhas, e a taxa de aprendizado é 0,3, para que cada uma acrescente poucos cortes e a animação mostre o círculo se formando. Como as classes não têm ruído, a log-loss da validação pode cair por muito tempo; por isso, o treino também para em 1.000 árvores. Nas tabelas e figuras, só o modelo A com 200 pontos do cenário 2 chegou perto desse teto (996 árvores). Cada tamanho de base usa um sorteio de pontos; no fim do experimento, 20 sorteios novos mostram quanto os números mudam.

### Cenário 1 · cobertura completa

Os pontos de treino são sorteados no plano inteiro, o mesmo domínio em que o modelo vai ser usado.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/geometrico_cenario1_mundo_escuro.png">
  <img src="figuras/geometrico_cenario1_mundo.png" width="600" alt="O plano com x e y de −2 a 2 e o círculo de raio 1: dentro dele, a classe 1; fora, a classe 0. Os 2 mil pontos de treino cobrem o plano inteiro.">
</picture>

Cada corte de uma árvore é paralelo a um eixo. Por isso, o modelo A desenha o círculo empilhando retângulos, como num círculo pixelado, e cada degrau custa dados. Com mais dados, o círculo dele fica redondo, e a vantagem do raio quase some.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/geometrico_cenario1_volume_escuro.png">
  <img src="figuras/geometrico_cenario1_volume.png" width="800" alt="Fronteiras dos modelos A, B e C treinados com 200, 2 mil e 20 mil pontos sorteados no plano inteiro: os círculos pixelados dos modelos A e C ficam mais redondos com mais dados, e o modelo B acerta o círculo em todos os tamanhos.">
</picture>

| Pontos de treino | Acerto de A no plano | Acerto de B no plano | Acerto de C no plano |
|---|---|---|---|
| 200 | 97,2% | 99,7% | 97,6% |
| 2 mil | 98,7% | 99,8% | 99,3% |
| 20 mil | 99,5% | 99,8% | 99,7% |

Os valores são a fração da área classificada corretamente, e as diferenças são calculadas antes do arredondamento. A diferença entre A e B cai de 2,6 para 0,3 ponto percentual. As contas do C permitem cortes fora dos eixos: em diagonal, com somas e diferenças, e em curva, com o produto. Nesta amostra, isso põe o C entre A e B nos três tamanhos; nos 20 sorteios, ele fica entre os dois em todos os de 2 mil pontos e em todos os de 20 mil, mas só em 14 dos de 200.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="animacoes/geometrico_cenario1_fronteiras_escuro.gif">
  <img src="animacoes/geometrico_cenario1_fronteiras.gif" width="950" alt="Animação com cobertura completa, com as árvores se somando: em cima, as fronteiras dos modelos A, B e C, em que A e C montam círculos pixelados cada vez mais redondos e B acerta o círculo desde a primeira árvore; embaixo, a log-loss no treino e na validação de cada modelo, com o mínimo da validação marcado.">
</picture>

A animação usa 20 mil pontos e mostra, à medida que as árvores se somam, a fronteira de cada modelo em cima e a curva de viés e variância embaixo: a log-loss no treino e na validação, com um ponto no mínimo da validação, a árvore em que o early stopping corta o modelo. Os quadros são mais densos no começo, quando o modelo muda mais. A animação continua 50 árvores depois do mínimo, que é quanto o early stopping espera, sem melhora, antes de interromper o treino.

- **No começo,** a log-loss cai junto no treino e na validação: o modelo ainda é simples demais, e o erro é de viés.
- **Depois,** a do treino continua caindo e a da validação estaciona: o que o modelo ainda aprende é detalhe da base de treino, e o erro passa a ser de variância. Sem ruído nos rótulos, há pouco o que decorar, então o "U" fica raso. Ele aparece melhor no modelo B, que chega ao mínimo cedo.
- **No mínimo da validação,** o A acerta 99,5% do plano (na 323ª árvore), o B, 99,8% (na 28ª) e o C, 99,7% (na 231ª).

A versão em vídeo está em [`animacoes/geometrico_cenario1_fronteiras.mp4`](animacoes/geometrico_cenario1_fronteiras.mp4).

**Com cobertura completa, a hipótese vale.**

### Cenário 2 · cobertura parcial

Agora os pontos de treino só existem na metade de baixo do plano (y ≤ 0), a caixa. O modelo continua sendo usado no plano inteiro, e metade do círculo fica fora da caixa.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/geometrico_cenario2_mundo_escuro.png">
  <img src="figuras/geometrico_cenario2_mundo.png" width="600" alt="O mesmo plano e o mesmo círculo, mas os 2 mil pontos de treino só existem abaixo de y = 0, a caixa; a metade de cima do círculo fica fora da caixa.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/geometrico_cenario2_volume_escuro.png">
  <img src="figuras/geometrico_cenario2_volume.png" width="800" alt="Fronteiras dos modelos A, B e C treinados só com a metade de baixo do plano: dentro da caixa, os círculos pixelados de A e C ficam mais redondos com mais dados; fora dela, a fronteira de A vira uma chaminé, duas retas verticais que sobem da borda da caixa (de x = −1 e x = 1, com 2 mil e 20 mil pontos), e a de C também, a não ser com 200 pontos, em que as contas desenham diagonais sem relação com o círculo. O modelo B acerta o círculo inteiro em todos os tamanhos.">
</picture>

| Pontos de treino | A dentro | A fora | B dentro | B fora | C dentro | C fora |
|---|---|---|---|---|---|---|
| 200 | 96,8% | 75,0% | 99,6% | 99,6% | 97,5% | 29,3% |
| 2 mil | 99,2% | 69,9% | 100,0% | 100,0% | 99,2% | 69,4% |
| 20 mil | 99,7% | 69,9% | 99,8% | 99,8% | 99,8% | 69,9% |

- **Dentro da caixa, a conclusão continua valendo.** É o cenário 1 restrito à região coberta.
- **Fora da caixa, a fronteira congela na borda.** Acima de y = 0, a árvore usa o que aprendeu em y = 0, justamente onde o círculo é mais largo. Por isso, a fronteira do modelo A vira uma **chaminé**: duas retas verticais que sobem até o topo, em vez de fechar o semicírculo. A área entre a chaminé e o semicírculo, cerca de 30% da área de fora da caixa a partir de 2 mil pontos, continua errada por mais dados que se juntem.
- **Mais dados não ajudam fora da caixa.** Com 2 mil e 20 mil pontos, a chaminé chega à largura do círculo, e o acerto de fora fica em 69,9%. Com 200 pontos, ela costuma sair um pouco mais estreita e errar menos: nesta amostra, o acerto de fora foi 75,0%; nos 20 sorteios, a mediana é 72,8%.
- **O modelo B acerta fora da caixa** porque a classe só depende do raio, e os raios de lá já apareceram no treino: a regra r < 1, aprendida embaixo, vale em cima.
- **As cinco contas do C não ensinaram o modelo a extrapolar.** Nesta amostra, com 2 mil e 20 mil pontos, ele faz a mesma chaminé do A. Com 200, foi pior: as contas desenharam fora da caixa uma fronteira em diagonais, sem relação com o círculo, e o acerto de fora caiu para 29%.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="animacoes/geometrico_cenario2_fronteiras_escuro.gif">
  <img src="animacoes/geometrico_cenario2_fronteiras.gif" width="950" alt="Animação com cobertura parcial, com as árvores se somando: em cima, os modelos A e C montam um círculo pixelado dentro da caixa e uma chaminé fora dela, e o modelo B acerta o círculo inteiro; embaixo, a log-loss de cada modelo no treino, na validação e fora da caixa, em que a de fora sobe para A e C enquanto a validação melhora.">
</picture>

Na animação, a curva de baixo ganha uma terceira linha, tracejada: a log-loss em 20 mil pontos fora da caixa, que o modelo nunca viu e para a qual o early stopping não olha.

- **No modelo A,** o acerto dentro da caixa vai de 80,4% na 1ª árvore a 99,7% no mínimo da validação, na 203ª. Fora dela, a chaminé aparece junto, e o acerto **cai** de 80,4% para 69,9%: aprender melhor a metade de baixo piora a de cima.
- **A validação não vê.** Enquanto a log-loss do A na validação cai de 0,290 para 0,008, a de fora da caixa **sobe** de 0,41 para 4,74. O C repete o padrão: fora da caixa, vai de 0,65 para 3,57.
- **No B, a curva de fora acompanha a da validação,** de 0,249 a 0,003: com o raio, o que vale dentro da caixa vale fora.

O early stopping para no ponto ótimo para interpolar e não vê o que acontece fora. A versão em vídeo está em [`animacoes/geometrico_cenario2_fronteiras.mp4`](animacoes/geometrico_cenario2_fronteiras.mp4).

### Quanto os números mudam de uma amostra para outra

As tabelas acima usam um único sorteio de pontos por tamanho de base. No fim do notebook, o treino de A, B e C se repete em 20 sorteios novos de cada tamanho, com os mesmos parâmetros. Fora da caixa, o acerto fica assim (mediana e, entre parênteses, o menor e o maior valor):

| Pontos de treino | A fora | B fora | C fora |
|---|---|---|---|
| 200 | 72,8% (47,3 a 77,6) | 99,2% (97,3 a 100,0) | 36,9% (24,6 a 69,8) |
| 2 mil | 70,4% (69,6 a 71,4) | 99,8% (99,5 a 100,0) | 70,2% (52,4 a 71,3) |
| 20 mil | 69,8% (69,4 a 70,3) | 99,9% (99,7 a 100,0) | 69,6% (65,3 a 70,6) |

- **A chaminé se repete.** A mediana do A fora da caixa não sobe com mais dados: 72,8% com 200 pontos, 70,4% com 2 mil e 69,8% com 20 mil.
- **O B extrapola em todos os sorteios:** o menor acerto de fora é 97,3%.
- **As contas do C tornam a extrapolação instável.** Com 200 pontos, o acerto de fora do C vai de 24,6% a 69,8%, com mediana de 36,9%, bem abaixo da do A. Com mais dados, ele costuma fazer a mesma chaminé do A, mas fica mais de 5 pontos abaixo dela em 1 dos sorteios de 2 mil pontos.
- **Com cobertura completa,** o C fica entre A e B em 14 dos sorteios de 200 pontos e em todos os de 2 mil e de 20 mil.
- 4 dos 360 modelos dos sorteios chegaram perto do teto de 1.000 árvores.

## Experimento 2 · prático

- **O mundo (sintético).** O risco de cada proponente depende do comprometimento de renda (c = parcela/renda), do score, da idade e um pouco do nível de renda. A fórmula está no notebook.
- **O domínio de aplicação.** O banco vai usar o modelo em dois segmentos:
  - os clientes da política atual, com comprometimento de até 35% e parcela de até R$ 2 mil;
  - um produto novo para renda alta, com o mesmo teto de comprometimento e parcela de R$ 2 mil a R$ 8 mil.
- **Os modelos.** LightGBM com árvores de 31 folhas:
  - A: só as variáveis brutas (parcela, renda, score, idade e 4 ruídos);
  - B: as brutas mais a razão c;
  - C: as brutas mais 28 contas sem premissa: soma, diferença, produto e as duas razões de cada par entre parcela, renda, score e idade, menos parcela/renda e renda/parcela. Os 4 ruídos ficam fora das contas. Entre elas há contas que parecem fazer sentido, como a renda residual (renda − parcela).
- **Os testes,** iguais nos dois cenários: 400 mil clientes da política atual e 200 mil do produto novo.
- **O plano.** Bases de treino de 10 mil a 1 milhão de contratos, com 5, 5, 3, 2 e 1 rodadas por tamanho, cada uma com uma semente. As tabelas e as linhas das figuras mostram a média das rodadas, e as diferenças são calculadas antes do arredondamento.
- **Os termos.** PD é a probabilidade de inadimplência; maus são os contratos que inadimpliram; a inadimplência real é a taxa observada no teste; e o Gini, a medida de ordenação usual em crédito, é 2 × AUC − 1, em pontos.

Antes dos cenários, o notebook confirma a parte trivial da hipótese, a das transformações estritamente monótonas: trocar parcela e renda pelos seus logaritmos dá o mesmo modelo, com as mesmas 42 árvores, o mesmo Gini e as mesmas previsões para os 400 mil clientes do teste. A árvore só olha a ordem dos valores. Uma transformação que muda a ordem, como o quadrado de uma variável que troca de sinal, já muda o modelo.

### Cenário 1 · cobertura completa

O banco já aprovava os dois segmentos. A base de treino é uma amostra do domínio inteiro, com 75% de clientes da política atual e 25% do produto novo.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/pratico_cenario1_01_gini_escuro.png">
  <img src="figuras/pratico_cenario1_01_gini.png" width="900" alt="Gini dos modelos A, B e C por tamanho da base de treino, nos dois segmentos: a vantagem da razão cai de 3,1 para 0,3 ponto nos clientes da política atual e de 2,5 para 0,2 no produto novo; o modelo com as contas fica colado no modelo só com brutas.">
</picture>

| Contratos | Razão (B − A), política atual | Razão (B − A), produto novo | Contas (C − A), política atual | Contas (C − A), produto novo |
|---|---|---|---|---|
| 10 mil | +3,1 | +2,5 | +0,8 | +0,8 |
| 30 mil | +1,5 | +1,3 | +0,2 | −0,2 |
| 100 mil | +0,9 | +0,6 | +0,1 | −0,3 |
| 300 mil | +0,4 | +0,3 | +0,2 | 0,0 |
| 1 milhão | +0,3 | +0,2 | +0,2 | 0,0 |

Os valores são ganhos de Gini sobre o modelo A, em pontos. As 28 contas do C quase não mudam nada.

| Contratos | PD prevista A, produto novo | PD prevista B | PD prevista C |
|---|---|---|---|
| 10 mil | 6,34% | 6,67% | 6,32% |
| 30 mil | 6,16% | 6,51% | 6,16% |
| 100 mil | 6,43% | 6,67% | 6,44% |
| 300 mil | 6,46% | 6,59% | 6,45% |
| 1 milhão | 6,35% | 6,44% | 6,35% |

A inadimplência real do produto novo, observada no teste, é 6,43%.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/pratico_cenario1_02_produto_novo_escuro.png">
  <img src="figuras/pratico_cenario1_02_produto_novo.png" width="800" alt="PD média prevista no produto novo com cobertura completa: os três modelos ficam perto da inadimplência real de 6,4% em todos os tamanhos de base.">
</picture>

Com o produto novo na base de treino, o modelo só com as brutas acerta a inadimplência dele. Na faixa de 25% a 35% de comprometimento, com 1 milhão de contratos, os modelos A, B e C preveem 10,3%, 10,9% e 10,6%, para 10,9% reais.

**Com cobertura completa, a hipótese vale.** Com volume, o boosting aprende sozinho quase toda a combinação parcela/renda nos dois segmentos.

### Cenário 2 · cobertura parcial

O banco só aprovava clientes dentro da política atual. A base de treino é a caixa dessa política, com comprometimento de até 35% e parcela de até R$ 2 mil. O produto novo fica fora dela.

**Dentro da caixa, a conclusão continua valendo.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/pratico_cenario2_01_dentro_da_caixa_escuro.png">
  <img src="figuras/pratico_cenario2_01_dentro_da_caixa.png" width="800" alt="Gini dos modelos A, B e C nos clientes da política atual, com cobertura parcial: a diferença entre a razão e as brutas cai de 1,8 ponto com 10 mil contratos para 0,2 ponto com 1 milhão, perto do teto de 55,9; o modelo com as contas fica perto do modelo só com brutas.">
</picture>

| Contratos | Maus | Gini A (só brutas) | Gini B (+ razão) | Gini C (+ 28 contas) | Ganho da razão |
|---|---|---|---|---|---|
| 10 mil | 599 | 48,4 | 50,1 | 48,9 | +1,8 |
| 30 mil | 1.790 | 52,0 | 52,9 | 52,2 | +1,0 |
| 100 mil | 5.846 | 54,0 | 54,6 | 54,1 | +0,6 |
| 300 mil | 17.762 | 54,9 | 55,2 | 55,0 | +0,4 |
| 1 milhão | 58.471 | 55,4 | 55,6 | 55,4 | +0,2 |

**Fora da caixa, falta a condição de cobertura, e a conclusão deixa de valer.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/pratico_cenario2_02_fora_da_caixa_escuro.png">
  <img src="figuras/pratico_cenario2_02_fora_da_caixa.png" width="800" alt="PD média prevista no produto novo com cobertura parcial, com um ponto pequeno por rodada: o modelo só com brutas cai de 5,1% para 3,5% conforme a base cresce, o com as 28 contas vai de 5,4% para 4,5%, e o com a razão fica perto de 7%; a inadimplência real é 6,4%.">
</picture>

| Contratos | Rodadas | PD prevista A | PD prevista B | PD prevista C |
|---|---|---|---|---|
| 10 mil | 5 | 5,09% (4,22 a 6,18) | 6,86% (5,90 a 7,82) | 5,43% (4,64 a 7,12) |
| 30 mil | 5 | 4,08% (3,35 a 4,93) | 7,37% (5,65 a 9,87) | 4,80% (4,10 a 6,20) |
| 100 mil | 3 | 4,28% (4,01 a 4,57) | 7,68% (7,39 a 7,94) | 5,84% (4,63 a 7,61) |
| 300 mil | 2 | 3,42% (3,35 a 3,48) | 7,15% (7,03 a 7,27) | 4,40% (4,33 a 4,47) |
| 1 milhão | 1 | 3,53% | 6,97% | 4,50% |

A inadimplência real do produto novo é 6,43%. Entre parênteses, o menor e o maior valor entre as rodadas.

| Contratos | Gini A | Gini B | Gini C | B − A |
|---|---|---|---|---|
| 10 mil | 38,0 | 45,0 | 40,2 | +7,0 |
| 30 mil | 39,7 | 47,1 | 42,2 | +7,4 |
| 100 mil | 42,3 | 49,4 | 43,3 | +7,0 |
| 300 mil | 43,1 | 49,8 | 45,3 | +6,7 |
| 1 milhão | 44,6 | 50,6 | 46,3 | +6,0 |

Esse é o Gini no produto novo. Com a PD verdadeira, o teto é 51,0.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/pratico_cenario2_03_por_faixa_de_comprometimento_escuro.png">
  <img src="figuras/pratico_cenario2_03_por_faixa_de_comprometimento.png" width="800" alt="PD prevista e real no produto novo por faixa de comprometimento, com cobertura parcial: na faixa de 25% a 35%, o modelo só com brutas prevê 4,2%, o com as 28 contas 6,5%, o com a razão 11,4%, e a real é 10,9%.">
</picture>

- **A árvore de folhas constantes não extrapola.** Para uma parcela acima de R$ 2 mil, ela usa o que aprendeu na borda. Para quem tem renda alta, isso parece comprometimento baixo, e o risco sai subestimado, sobretudo em quem compromete mais a renda: na faixa de 25% a 35%, o modelo A prevê 4,2% para 10,9% reais.
- **Mais dados pioram o nível da PD.** Dentro da caixa, renda alta vem sempre com comprometimento baixo, porque a parcela não passa de R$ 2 mil. Com muito dado, o modelo aprende essa regra com nitidez e a aplica onde ela não vale. A ordenação, ao contrário, melhora: o Gini do A no produto novo sobe de 38,0 com 10 mil contratos para 44,6 com 1 milhão, mas fica de 6,0 a 7,4 pontos abaixo do B.
- **A razão resolve** porque o risco depende dela do mesmo jeito nos dois segmentos, e o comprometimento do produto novo (até 35%) está dentro da faixa de treino, mesmo com a parcela fora dela. Ainda assim, com 1 milhão de contratos, o modelo B superestima a PD em 0,5 ponto, porque nunca viu renda alta com comprometimento alto. Pelo menos, o erro vai para o lado conservador.
- **As 28 contas do C reduzem parte do erro, mas não o resolvem.**
  - Com 1 milhão de contratos, o C prevê 4,5%; o A prevê 3,5%, e a real é 6,4%. As contas tiram 33% do erro do A.
  - Na média das rodadas, ele subestima o risco em todos os tamanhos de base, mas varia muito de uma rodada para outra: com 30 mil contratos, vai de 4,1% a 6,2%.
  - Na faixa de 25% a 35%, prevê 6,5% para 10,9% reais.
  - Uma conta plausível como a renda residual não tem como ajudar: para quem ganha bem, ela é alta mesmo com comprometimento alto, e dentro da caixa renda residual alta sempre veio com risco baixo.

**A validação não vê o erro de fora da caixa.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figuras/pratico_cenario2_04_curvas_de_validacao_escuro.png">
  <img src="figuras/pratico_cenario2_04_curvas_de_validacao.png" width="800" alt="Curvas de log-loss na validação, árvore a árvore, para a base de 1 milhão, com o eixo ampliado: os três modelos chegam a mínimos quase iguais, 0,1910, 0,1907 e 0,1908.">
</picture>

Com 1 milhão de contratos, a log-loss mínima de validação é 0,1910 no modelo A, 0,1907 no B e 0,1908 no C. A validação até põe o B na frente do A, mas por 0,15%: nada nela indica que, fora da caixa, o A prevê 3,5% de inadimplência, o C, 4,5%, e o B, 7,0%, para 6,4% reais. Ela é tirada de dentro da caixa: julga bem a interpolação, mas não mede a extrapolação. O cenário 1 mostra que o problema não é a falta da razão, e sim a falta de dados naquela região.

## Limites

- **A forma da fronteira foi escolhida, não descoberta.** Nos dois experimentos, a variável do modelo B foi escolhida sabendo a resposta: o raio no geométrico, a razão parcela/renda no prático.
  - Na vida real, essa estrutura vem do conhecimento do negócio, e os dados de dentro da caixa não conseguem confirmá-la.
  - Se o círculo tivesse outro centro, ou fosse uma elipse, o raio medido a partir da origem não bastaria.
  - Se o risco de crédito dependesse da renda que sobra no fim do mês, a razão superestimaria o risco de quem ganha mais.
- **A conta certa é simples.** Nos dois experimentos, ela combina duas variáveis. Contas que cruzam várias colunas, como uma razão de diferenças, custam muito mais dados a uma árvore, e os dados suficientes podem não existir na prática: em Heaton (2016), nenhum dos modelos testados sintetizou sozinho uma razão de diferenças.
- **A conta certa também não extrapola o próprio valor.** Se a política nova afrouxa o próprio comprometimento (de 35% para 50%, por exemplo) ou o corte de score, a variável sai da faixa de treino, e a árvore congela na borda, como com as variáveis brutas.
- **O C tira a conta certa de propósito.** No prático, o pacote completo, com as duas razões de cada par, já traria parcela/renda. Aí a força bruta funcionaria porque contém a conta certa, e nada dentro da caixa diria qual das contas vale fora dela. Outro pacote também poderia carregar uma simetria do problema: no geométrico, o quadrado de y dobraria a metade de cima sobre a de baixo. Sem uma premissa, não dá para saber antes qual pacote funciona, e a validação, feita dentro da caixa, também não diz.
- **As contas do C só combinam as variáveis que entram no risco.** No prático, os 4 ruídos ficam fora delas, o que já ajuda o C: na vida real, não se sabe quais colunas são ruído.
- **O experimento geométrico não tem ruído.** O prático tem.
- **No geométrico, as tabelas e figuras usam um sorteio por tamanho de base.** Os 20 sorteios do fim mostram quanto os números mudam, sobretudo com 200 pontos.
- **No prático, a previsão fora da caixa muda bastante de uma rodada para outra.** As tabelas mostram médias, e a base de 1 milhão de contratos tem uma única rodada.
- **No cenário 1 do prático, o produto novo é 25% da base de treino.** Com uma fatia menor, o modelo bruto precisaria de mais contratos para chegar ao mesmo ponto nesse segmento.
- **Os números mostram o mecanismo, não o tamanho do efeito** numa carteira real.
- **Há um único algoritmo (LightGBM), com folhas constantes.** Outros boostings com folhas constantes, como XGBoost e CatBoost, também repetem a borda fora da faixa de treino, mas os números mudam. A opção `linear_tree` do LightGBM ajusta um modelo linear em cada folha: fora da faixa, a previsão segue a reta da última folha em vez de ficar constante. Ela não foi testada aqui.

## Conclusão

> Neste mundo, em que a conta certa combina duas variáveis, com cobertura completa e dados suficientes o boosting dispensa transformar e combinar variáveis: a hipótese vale. Com cobertura parcial, a conclusão continua valendo dentro da região coberta, mas não onde é preciso extrapolar. E, em crédito, toda expansão da política, aprovar quem ela antes recusava, é uma extrapolação.

Fazer contas sem premissa não substitui a premissa. Dentro da região coberta, as contas do modelo C quase não mudam nada. Fora dela, reduzem parte do erro (no prático, com 1 milhão de contratos, 33% do erro do modelo A), mas o modelo continua subestimando o risco; no geométrico, elas deixaram a extrapolação instável e, com poucos dados, a pioraram. Das contas testadas, só a conta certa, a do modelo B, levou a estrutura do problema para fora da caixa, porque o risco depende dela do mesmo jeito nos dois segmentos e porque o comprometimento do produto novo continua dentro da faixa de treino.

Volume e cobertura são as duas condições: dentro da região coberta, o volume ensina a forma ao modelo; fora dela, só a conta certa leva a forma junto. E fica a pergunta: como saber, em cada problema, qual é essa conta?

## Relação com outros trabalhos

Nada aqui é uma descoberta. As peças já são conhecidas:

- árvores de folhas constantes não extrapolam: fora da faixa de treino, repetem o valor da borda;
- com dados suficientes, modelos que crescem com os dados, como as árvores, podem em princípio aprender qualquer função (Domingos, 2012);
- se um modelo consegue sintetizar sozinho uma conta, não é preciso entregá-la pronta, e cada tipo de modelo sintetiza umas contas e não outras: o boosting de árvores sintetizou bem uma razão simples, e nenhum dos modelos testados sintetizou uma razão de diferenças (Heaton, 2016);
- uma validação tirada da mesma distribuição do treino não detecta mudança de população (Quiñonero-Candela et al., 2009);
- generalizar além dos dados exige premissa (Wolpert, 1996; Domingos, 2012);
- em crédito, treinar só com aprovados e aplicar em quem a política recusava é o problema da inferência de rejeitados (Kozodoi et al., 2019).

Este material junta essas peças num experimento só, com os dois cenários e os três modelos lado a lado, para ver o mecanismo acontecer. Alguns trabalhos tratam de partes dele:

- **Mudança de distribuição em dados tabulares.** No TableShift, com 15 tarefas tabulares reais e mudanças como trocar de região ou de subpopulação, Gardner, Popović e Schmidt (2023) viram que, comparando modelos, o acerto dentro da distribuição acompanha o de fora (correlação de 0,81). As tarefas que mais fogem dessa tendência são as de maior mudança na taxa do alvo. Uma delas é a única de crédito do conjunto e lembra uma política nova: o treino só tem proponentes com escore externo acima de 63, e o teste, os demais. O ponto cego da validação mostrado aqui é o desse tipo de caso, a extrapolação para fora do suporte.
- **Geração automática de variáveis.** OpenFE (Zhang et al., 2023) e CAAFE (Hollmann, Müller e Hutter, 2023) medem o ganho dentro da distribuição de treino. Malarkkan, Ying e Fu (2026) comparam, sob mudança de distribuição, variáveis geradas com e sem orientação causal (o método deles, o CAFE, é o com orientação): as geradas com orientação perdem bem menos desempenho, e as geradas sem ela chegam a ficar abaixo das variáveis brutas.
- **Variáveis que generalizam.** Variáveis adimensionais tiradas da física generalizam melhor para outra região geográfica (Bartlett et al., 2025). Muckley et al. (2023) acharam a variável sem premissa: sortearam produtos de potências das variáveis originais e ficaram com o de maior correlação com o alvo num grupo de dados fora do treino. Com essa única variável, uma regressão linear extrapolou com erro só cerca de 5% maior que o de florestas aleatórias e redes neurais. A busca não tinha premissa, mas a escolha usou dados de fora da região de treino, justamente o que falta quando a validação é tirada de dentro da caixa.

## Como reproduzir

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace experimento_geometrico.ipynb experimento_pratico.ipynb
```

Em 2 núcleos de CPU, o geométrico leva de 10 a 15 minutos, a maior parte nas animações e nos sorteios, e o prático, de 4 a 8. As sementes são fixas, então os números se repetem.

## Arquivos

| Arquivo | O que é |
|---|---|
| `experimento_geometrico.ipynb` | o experimento 1, com os dois cenários, salvo já executado |
| `experimento_pratico.ipynb` | o experimento 2, com os dois cenários, salvo já executado |
| `resultados/` | os números de cada cenário em CSV e JSON; o nome diz o experimento e o cenário (`geometrico_cenario1_…`, `pratico_cenario2_…`) |
| `figuras/` | os gráficos, em versão clara e escura (`_escuro.png`), com o mesmo padrão de nome |
| `animacoes/` | as animações de cada cenário, com as fronteiras e a curva de viés e variância, em GIF (claro e escuro) e em MP4 |
| `requirements.txt` | as versões das bibliotecas |

Nos arquivos `geometrico_cenario*_evolucao.csv`, cada linha é um quadro da animação, e as colunas `árvores A`, `árvores B` e `árvores C` dizem quantas árvores cada modelo tinha naquele quadro: depois que um modelo para, as linhas seguintes repetem o último estado dele. O `geometrico_sorteios.csv` tem os 20 sorteios de cada tamanho, e o `pratico_resultados.json`, cada rodada do prático.

## Referências

- Bartlett, M. S., Van Blitterswyk, J., Farella, M., Li, J., Smith, C., Parolari, A. J., Krishnamoorthy, L. e Mrad, A. (2025). Physically based dimensionless features for pluvial flood mapping with machine learning. *Water Resources Research*, 61(4), e2024WR039086. [doi:10.1029/2024WR039086](https://doi.org/10.1029/2024WR039086)
- Domingos, P. (2012). A few useful things to know about machine learning. *Communications of the ACM*, 55(10), 78–87. [doi:10.1145/2347736.2347755](https://doi.org/10.1145/2347736.2347755)
- Gardner, J., Popović, Z. e Schmidt, L. (2023). Benchmarking distribution shift in tabular data with TableShift. *NeurIPS Datasets and Benchmarks*. [arXiv:2312.07577](https://arxiv.org/abs/2312.07577)
- Heaton, J. (2016). An empirical analysis of feature engineering for predictive modeling. *IEEE SoutheastCon 2016*, 1–6. [doi:10.1109/SECON.2016.7506650](https://doi.org/10.1109/SECON.2016.7506650) · [arXiv:1701.07852v1](https://arxiv.org/abs/1701.07852v1)
- Hollmann, N., Müller, S. e Hutter, F. (2023). Large language models for automated data science: introducing CAAFE for context-aware automated feature engineering. *NeurIPS*. [arXiv:2305.03403](https://arxiv.org/abs/2305.03403)
- Kozodoi, N., Katsas, P., Lessmann, S., Moreira-Matias, L. e Papakonstantinou, K. (2019). Shallow self-learning for reject inference in credit scoring. Em *ECML PKDD 2019*, Lecture Notes in Computer Science, 11908, 516–532. Springer. [doi:10.1007/978-3-030-46133-1_31](https://doi.org/10.1007/978-3-030-46133-1_31) · [arXiv:1909.06108](https://arxiv.org/abs/1909.06108)
- Malarkkan, A. V., Ying, W. e Fu, Y. (2026). CAFE: causally-guided automated feature engineering with multi-agent reinforcement learning. *NeurIPS 2026* (aceito, segundo a versão 2 do arXiv). [arXiv:2602.16435](https://arxiv.org/abs/2602.16435)
- Muckley, E. S., Saal, J. E., Meredig, B., Roper, C. S. e Martin, J. H. (2023). Interpretable models for extrapolation in scientific machine learning. *Digital Discovery*, 2(5), 1425–1435. [doi:10.1039/D3DD00082F](https://doi.org/10.1039/D3DD00082F) · [arXiv:2212.10283](https://arxiv.org/abs/2212.10283)
- Quiñonero-Candela, J., Sugiyama, M., Schwaighofer, A. e Lawrence, N. D. (orgs.) (2009). *Dataset shift in machine learning*. MIT Press.
- Wolpert, D. H. (1996). The lack of a priori distinctions between learning algorithms. *Neural Computation*, 8(7), 1341–1390. [doi:10.1162/neco.1996.8.7.1341](https://doi.org/10.1162/neco.1996.8.7.1341)
- Zhang, T., Zhang, Z., Fan, Z., Luo, H., Liu, F., Liu, Q., Cao, W. e Li, J. (2023). OpenFE: automated feature generation with expert-level performance. *ICML*. [arXiv:2211.12507](https://arxiv.org/abs/2211.12507)
