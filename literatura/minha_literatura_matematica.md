# Minha literatura matemática

**Disciplina:** Cálculo Numérico (UNIFESP SJC)  
**Docente:** Profª. Raquel J. Lobosco  
**Aluno:** Guilherme Bento Ramos (RA: 185226)

## A obra escolhida

Para esta atividade, escolhi o livro *Elementos de Aritmética*, de Abramo Hefez, publicado pela Sociedade Brasileira de Matemática (SBM) na Coleção Textos Universitários e mais tarde ampliado sob o título *Aritmética* na Coleção PROFMAT. Já tinha lido esse livro antes da disciplina, e ele conversa direto com a parte da matemática de que eu mais gosto: a aritmética, a matemática discreta e as relações entre números naturais e inteiros que aparecem em problemas reais.

A obra parte das propriedades dos inteiros, da indução e da boa ordenação, passa por divisão euclidiana, sistemas de numeração em qualquer base e algoritmo de Euclides, e avança até equações diofantinas, números primos, números especiais e congruências. Entre as demonstrações, Hefez intercala notas históricas sobre o renascimento da aritmética no século XVII, onde Pierre de Fermat ganha papel central.

## Na margem do livro

No fim do expediente em Toulouse, o juiz fecha o processo,
limpa a pena das causas da comarca e abre Diofanto.
Sem contrato, cátedra ou prêmio em vista,
fica apenas a noite e a teimosia de um inteiro.

Na borda estreita do papel latino, ele anota a aposta:
nenhum cubo soma dois cubos, nenhuma quarta potência dobra outra.
Faltou margem para a conta, sobrou tinta para o desafio,
e a anotação atravessou três séculos sem resposta.

Nos primos, ele escuta o relógio dos restos girar em círculo.
Multiplique a base até um passo antes do divisor primo
e a divisão sempre devolve o resto igual a um.
Os inteiros guardam simetrias que parecem simples até alguém tentar prová-las.

Quando um feixe de luz cruza a superfície da água,
escolhe a trajetória que gasta menos tempo.
Do caderno de aritmética à curva da refração,
Fermat procura o mesmo ponto onde a variação zera.

Hoje o computador divide o espaço em intervalos curtos
e troca o infinito por sessenta e quatro bits de memória.
Entre a exatidão seca dos inteiros e o arredondamento da máquina,
cada algoritmo tenta se aproximar daquela margem.

## Fermat no livro de Hefez: o juiz que fazia matemática por diversão

Pierre de Fermat nasceu na França no início do século XVII e morreu em 1665. Passou a vida adulta trabalhando como advogado e conselheiro no Parlamento de Toulouse, atuando como juiz. A matemática ficava para depois do tribunal, nas horas livres. Por essa rotina dupla, o historiador Eric Temple Bell o chamou de "Príncipe dos Amadores".

Quase nada do que Fermat descobriu saiu em livro enquanto ele vivia. Seus resultados circulavam em cartas trocadas com estudiosos como Marin Mersenne, Blaise Pascal e John Wallis, ou nas margens dos volumes de sua biblioteca. Seu passatempo favorito era estender os problemas da edição de 1621 da *Arithmetica* de Diofanto, comentada por Claude Gaspard Bachet.

Em *Elementos de Aritmética*, Hefez dedica seções à equação pitagórica ($x^2 + y^2 = z^2$) e às equações diofantinas lineares, mostrando como achar todas as soluções inteiras usando o máximo divisor comum e ternas primitivas. Foi ao lado do Problema VIII do Livro II de Diofanto, sobre dividir um quadrado em dois quadrados, que Fermat escreveu sua nota mais famosa: para qualquer expoente inteiro $n > 2$, não existem inteiros positivos que satisfaçam $x^n + y^n = z^n$. Em seguida, justificou em latim que havia descoberto uma prova, mas que a margem era pequena demais para contê-la (*"Cuius rei demonstrationem mirabilem sane detexi. Hanc marginis exiguitas non caperet"*).

Fermat nunca enviou essa demonstração geral a ninguém; deixou apenas a prova do caso $n = 4$ pelo método da descida infinita. O enunciado ficou conhecido como Último Teorema de Fermat e só recebeu demonstração completa 358 anos depois, em 1994 (publicada em 1995), por Andrew Wiles com colaboração de Richard Taylor.

Fermat também aparece no estudo dos números especiais no livro de Hefez, com os chamados números de Fermat, $F_n = 2^{2^n} + 1$. Como trabalhava por conta própria, sem a pressão de publicar artigos revisados, ele arriscava palpites por intuição. Depois de conferir que os cinco primeiros valores eram primos ($F_0 = 3$, $F_1 = 5$, $F_2 = 17$, $F_3 = 257$ e $F_4 = 65\,537$), apostou que todo $F_n$ seria primo. Em 1732, Leonhard Euler fatorou o sexto termo, e desde então não se encontrou nenhum outro primo de Fermat além de $F_4$:

$$
F_5 = 2^{32} + 1 = 4\,294\,967\,297 = 641 \times 6\,700\,417
$$

## Aritmética dos restos e o Pequeno Teorema de Fermat

No capítulo sobre números primos e na parte de congruências, *Elementos de Aritmética* apresenta outro resultado de Fermat, enviado em uma carta de 1640 a Bernard Frénicle de Bessy. O Pequeno Teorema de Fermat afirma que, se $p$ é primo e $a$ é um inteiro não divisível por $p$, então $a^{p-1} - 1$ é múltiplo de $p$:

$$
a^{p-1} \equiv 1 \pmod{p}
$$

Na matemática discreta e na computação, essa congruência é um teste rápido de primalidade. Escolhendo uma base como $a = 2$ e calculando $2^{n-1} \bmod n$ por exponenciação modular, qualquer resto diferente de $1$ prova que $n$ é composto sem precisar fatorá-lo. O teste tem uma armadilha interessante: existem inteiros compostos, chamados números de Carmichael, que devolvem resto $1$ para toda base coprima com eles. O menor deles é $561 = 3 \times 11 \times 17$:

| $n$ | Classificação | $2^{n-1} \bmod n$ | Resultado do teste de Fermat ($a = 2$) |
| :---: | :--- | :---: | :--- |
| 5 | Primo | 1 | Passa no teste |
| 7 | Primo | 1 | Passa no teste |
| 11 | Primo | 1 | Passa no teste |
| 13 | Primo | 1 | Passa no teste |
| 9 | Composto ($3 \times 3$) | 4 | Reprovado (composto confirmado) |
| 15 | Composto ($3 \times 5$) | 4 | Reprovado (composto confirmado) |
| 561 | Composto ($3 \times 11 \times 17$) | 1 | Falso positivo (número de Carmichael) |

Para escapar de falsos positivos como $561$, testes probabilísticos modernos como o algoritmo de Miller-Rabin refinam a ideia de Fermat checando raízes quadradas da unidade durante a exponenciação. A generalização do Pequeno Teorema feita por Euler para o produto de dois primos $n = p \cdot q$ também dá a base matemática do sistema RSA, usado na troca de chaves pela internet e em assinaturas digitais.

## Da aritmética exata ao Cálculo Numérico

### Bases numéricas e ponto flutuante

Em *Elementos de Aritmética*, representar um inteiro em qualquer base $b \ge 2$ por divisões euclidianas sucessivas é um processo exato, sem perda de informação. Na Aula 4 de Cálculo Numérico, levamos a mesma mudança de base para a aritmética binária com largura fixa em bits (`float32` e `float64`), onde números reais passam a sofrer truncamento e arredondamento.

### Quase-soluções do Último Teorema em `float64`

A teoria dos números prova que $x^{12} + y^{12} = z^{12}$ não possui solução inteira positiva. Para a tripla $(1782, 1841, 1922)$, basta olhar a paridade nos inteiros: um par elevado a 12 somado a um ímpar elevado a 12 resulta em um número ímpar, que jamais iguala $1922^{12}$. Ainda assim, em `float64`, o erro relativo de $3987^{12} + 4365^{12}$ frente a $4472^{12}$ vale apenas `1.894e-11` (dando raiz 12ª igual a `4472.000000007058`), e o de $1782^{12} + 1841^{12}$ frente a $1922^{12}$ vale `2.755e-10` (raiz 12ª igual a `1921.999999955867`). Em calculadoras de 10 dígitos, o arredondamento esconde uma diferença inteira que passa de $10^{33}$.

### Princípio de Fermat na óptica e Método de Newton

Fora da teoria dos números, em 1662 Fermat propôs que a luz percorre o caminho de menor tempo entre dois pontos. Tome um raio saindo de $(0, 1)$ no ar ($v_1 = 1$), cruzando a interface $y = 0$ na coordenada $x$ e chegando a $(2, -1)$ na água ($v_2 = 0{,}75$, razão $n_2/n_1 = 4/3$). O tempo total de viagem vale:

$$
T(x) = \frac{\sqrt{x^2 + 1}}{1} + \frac{\sqrt{(2 - x)^2 + 1}}{0{,}75}
$$

Zerar a derivada $T'(x) = \frac{x}{\sqrt{x^2 + 1}} - \frac{2 - x}{0{,}75\sqrt{(2 - x)^2 + 1}} = 0$ recupera a Lei de Snell, $\frac{\sin \theta_1}{\sin \theta_2} = \frac{v_1}{v_2}$. Resolvendo $T'(x) = 0$ com o método de Newton da Atividade Prática III a partir de $x_0 = 1{,}0$, atingimos a precisão da máquina em quatro passos:

| Iteração $k$ | $x_k$ | $T'(x_k)$ | $\lvert x_k - x_{k-1} \rvert$ | Tempo $T(x_k)$ |
| :---: | :---: | :---: | :---: | :---: |
| 0 | `1.000000000000` | `-2.357e-01` | | `3.299831645537` |
| 1 | `1.285714285714` | `1.437e-02` | `2.857e-01` | `3.267360181959` |
| 2 | `1.270587566428` | `7.724e-05` | `1.513e-02` | `3.267251121304` |
| 3 | `1.270505364633` | `2.228e-09` | `8.220e-05` | `3.267251118130` |
| 4 | `1.270505362262` | `1.110e-16` | `2.371e-09` | `3.267251118130` |

Em $x^* \approx 1{,}270505362262$, a razão $\frac{\sin \theta_1}{\sin \theta_2}$ resulta em `1.333333333333333`, conferindo com $4/3$ até 15 casas decimais. O próprio método da adequalidade que Fermat usava para achar máximos e mínimos, somando uma perturbação pequena $E$ e anulando-a após simplificar, antecipa a ideia de derivada e de diferenças finitas.

## Por que escolhi este livro e Fermat

Já conhecia *Elementos de Aritmética* de leituras anteriores e quis trazer para a disciplina a parte da matemática de que mais gosto. O livro mostra como regras elementares sobre divisibilidade e restos levam a teoremas que demoraram séculos para serem provados, enquanto Fermat liga essa curiosidade de um juiz em Toulouse ao ponto flutuante e aos métodos numéricos usados em aula.

## Referências

- HEFEZ, Abramo. *Elementos de Aritmética*. Coleção Textos Universitários. Rio de Janeiro: Sociedade Brasileira de Matemática (SBM), 2005 (2ª ed., 2006). *(Obra protegida por direitos autorais; por esse motivo não é redistribuída em PDF nesta pasta.)*
- FERMAT, Pierre de. *Œuvres de Fermat*, Tome I (*Œuvres mathématiques diverses; Observations sur Diophante*). Org. Paul Tannery e Charles Henry. Paris: Gauthier-Villars et fils, 1891. *(Domínio público; edição digitalizada incluída nesta pasta em [Oeuvres_de_Fermat_Tome1_1891.pdf](./Oeuvres_de_Fermat_Tome1_1891.pdf).)*
- SINGH, Simon. *O Último Teorema de Fermat*. Trad. Jorge Luiz Calife. Rio de Janeiro: Record, 1998.
- BELL, Eric Temple. *Men of Mathematics*. New York: Simon & Schuster, 1937.
- BURDEN, Richard L.; FAIRES, J. Douglas. *Análise Numérica*. São Paulo: Cengage Learning.
