# Produto de Números Inteiros

Apresentação matemática animada e interativa desenvolvida em **Python (Manim / Manim Slides)** e exportada para **HTML** para o estudo do **Produto de Números Inteiros**, do **significado geométrico da multiplicação na reta numérica** e da **regra dos sinais**.

O projeto constrói visualmente a passagem da multiplicação de números naturais para a multiplicação envolvendo números negativos, interpretando a troca de sinal como uma **rotação de $180^\circ$ ($\pi\text{ rad}$) em torno da origem** sobre a reta numérica.

## Links de Acesso

- **Página do Projeto (GitHub Pages):** https://alexjordane.github.io/Produto_Inteiros/
- **Apresentação Interativa em Slides (HTML):** https://alexjordane.github.io/Produto_Inteiros/apresentacao.html
- **Repositório no GitHub:** https://github.com/AlexJordane/Produto_Inteiros/

---

## Fundamento Matemático

Uma dificuldade frequente no ensino de Números Inteiros é compreender por que o produto de um número negativo por um positivo resulta em um número negativo e, especialmente, por que o produto de dois números negativos resulta em um número positivo. A abordagem geométrica na reta numérica oferece uma justificativa visual intuitiva por meio de vetores orientados e rotações em torno da origem $0$.

### 1. Multiplicação de Números Naturais ($2 \cdot 3 = 6$)

Na reta numérica, um fator positivo indica quantas vezes um segmento orientado (vetor) é replicado mantendo o mesmo sentido a partir da origem:

- Um vetor de comprimento $3$, partindo da origem no sentido positivo, representa:
  $$1 \cdot 3 = 3$$
- Concatenando uma segunda cópia desse mesmo vetor a partir do ponto $3$, alcança-se o ponto $6$:
  $$2 \cdot 3 = 6$$

### 2. Produto de Negativo por Positivo ($(-2) \cdot 3 = -6$)

A multiplicação por um fator negativo pode ser interpretada geometricamente como a **rotação de $180^\circ$ ($\pi$ radianos) em torno da origem** aplicada ao bloco de vetores obtido em $2 \cdot 3$:

$$(-2) \cdot 3 = -(2 \cdot 3) = -6$$

Ao girar o conjunto de vetores em torno do ponto $0$, a extremidade que estava em $+6$ passa a ocupar a posição simétrica $-6$ no semieixo negativo.

### 3. Produto de Dois Números Negativos ($(-2) \cdot (-3) = 6$)

Aplicando o mesmo princípio ao produto $(-2) \cdot (-3)$, realiza-se uma nova **rotação de $180^\circ$ em torno da origem** sobre o resultado obtido em $(-2) \cdot 3$:

$$(-2) \cdot (-3) = -\bigl((-2) \cdot 3\bigr) = 6$$

Com o segundo giro, o bloco de vetores retorna ao semieixo positivo, alcançando novamente o ponto $+6$ e justificando geometricamente a regra dos sinais.

---

## Arquivos e Ferramentas do Repositório

### 1. Página Inicial (`index.html`)
Portal de entrada publicado no GitHub Pages que contextualiza o projeto, apresenta o roteiro da apresentação passo a passo, reúne as instruções de navegação nos slides e disponibiliza acesso direto à apresentação em HTML e ao código-fonte em Python.

### 2. Apresentação Interativa em Slides (`apresentacao.html`)
Apresentação autossuficiente gerada via **Manim Slides** (baseada em Reveal.js com vídeos embutidos), pronta para ser executada diretamente em qualquer navegador web moderno sem necessidade de instalação. A sequência é composta por **7 slides**:
- **Slide 1 — Abertura e Identificação:** Título, identificação institucional (*Educimat* — Prof. Alex Jordane) e guia de instruções de navegação.
- **Slide 2 — Multiplicação de Números Naturais ($2 \cdot 3$):** Construção da reta numérica e composição animada dos vetores correspondentes a $1 \cdot 3 = 3$ e $2 \cdot 3 = 6$.
- **Slide 3 — Transição para os Números Negativos ($(-2) \cdot 3$):** Atualização da expressão e apresentação da interpretação geométrica da multiplicação de negativo por positivo como rotação em torno da origem.
- **Slide 4 — Primeiro Giro ($(-2) \cdot 3 = -6$):** Rotação animada do bloco de vetores em $180^\circ$ ($\pi\text{ rad}$) em torno da origem, alcançando o ponto $-6$.
- **Slide 5 — Produto de Dois Negativos ($(-2) \cdot (-3)$):** Introdução conceitual do segundo fator negativo como uma nova rotação do resultado anterior em torno da origem.
- **Slide 6 — Segundo Giro e Resultado Final ($(-2) \cdot (-3) = 6$):** Nova rotação animada de $180^\circ$ em torno da origem, levando o bloco de vetores de volta ao ponto $+6$.
- **Slide 7 — Encerramento:** Tela final com instrução para reiniciar a apresentação.

**Controles de navegação na apresentação:**
- `Seta para a Direita` (`→`): Avança para o próximo slide (aguarde o ícone verde de *play* aparecer no canto inferior direito).
- `Seta para a Esquerda` (`←`): Volta ao slide anterior.
- `Barra de Espaço`: Reinicia a animação do slide atual do começo.
- `F`: Entra no modo de tela cheia.
- `ESC`: Sai do modo de tela cheia.

### 3. Código-Fonte da Animação (`multip_manim_2_slides.py`)
Script em Python que implementa a cena `MultiplicacaoRelativosSlides(Slide)` utilizando as bibliotecas **Manim** e **Manim Slides**:
- Define o método auxiliar `pausar_com_play()` para exibir o indicador visual verde de pausa entre slides.
- Constrói a reta numérica (`NumberLine`), os vetores orientados (`Arrow`), as expressões matemáticas (`MathTex`/`Tex`) e as animações de rotação em torno da origem (`Rotate`).

**Como renderizar e gerar o HTML novamente:**
```bash
manim-slides render multip_manim_2_slides.py MultiplicacaoRelativosSlides
manim-slides convert MultiplicacaoRelativosSlides apresentacao.html --one-file
```

### Pré-requisito para execução local
Para visualizar `apresentacao.html`, basta abrir o arquivo em qualquer navegador web. Para recompilar a animação a partir do código Python, é necessário ter Python, LaTeX, FFmpeg, Manim e Manim Slides instalados:
```bash
pip install manim manim-slides
```

---

## Autoria

Elaborado por **Alex Jordane**, em colaboração com Inteligência Artificial (Gemini).
