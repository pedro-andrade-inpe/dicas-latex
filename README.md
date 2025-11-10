# Dicas de LaTeX

O objetivo de escrever um texto em LaTeX é não somente estruturar o conteúdo em um código-fonte independente do formato usado, mas também produzir um documento visualmente agradável.

Este documento apresenta algumas dicas de LaTeX com o objetivo de auxiliar os alunos de pós-graduação do INPE a melhorar a qualidade visual das suas teses, dissertações e artigos.

Se você tiver alguma dica que considere interessante, escreva para pedro <dot> andrade <at> inpe <dot> br, que colocarei aqui.

---

## Aspas

As aspas em LaTeX usam caracteres especiais para início e final.  
O início é representado pelo símbolo de crase (`), e o final pelo símbolo de aspas simples (').  
Para aspas duplas, basta repetir os caracteres:

```latex
`texto entre aspas simples'
``texto entre aspas duplas''
```

---

## Traços e Travessões

- um traço para hífen, para separar palavras compostas;
- dois traços para intervalos;
- três traços para travessões (interrupção de sentença);
- para números negativos, melhor colocar entre cifrões.

Exemplos:

```latex
vaga-lume
3--7 (3 a 7)
Maria --- funcionária da prefeitura --- aconselhou-me que fizesse assim.
$-2$
```

---

## Final de Parágrafo e Referências a Figuras e Tabelas

Use o caractere `~` para impedir que duas palavras sejam separadas entre linhas, e também ao citar figuras e tabelas:

```latex
Na Figura~\ref{fig:intro} [...]
```

Também é recomendável usar `~` entre valores e unidades de medida.

---

## Forçar uma ou mais palavras na mesma linha

Quando o LaTeX quebra uma palavra ou expressão importante entre linhas, utilize `\mbox{}`:

```latex
Eu não quero uma linha com apenas um pedaço de \mbox{uma~palavra.}
```

---

## Lista do tipo *description*

Além de `enumerate` e `itemize`, existe o ambiente `description`, onde cada item possui um rótulo:

```latex
\begin{description}
\item[Pequena:] Zero a quatro módulos fiscais.
\item[Média:] Quatro a 15 módulos fiscais.
\item[Grande:] Mais de 15 módulos fiscais.
\end{description}
```

---

## Localização de Tabelas e Figuras

Posicionamento de figuras:

- `h` → aqui
- `t` → topo da página
- `b` → final da página

```latex
\begin{figure}[htb]
```

Para forçar um posicionamento:

```latex
\begin{figure}[!t]
```

---

## Citação

```latex
\citeonline{nust2017opening} propõem o \textit{Executable Research Compendium} (ERC), uma 
especificação para empacotar pesquisas computacionais a fim de reproduzir os resultados 
de pesquisas \cite{nust2017opening}.
```

Gera algo como:

> Nüst et al. (2017) propõem o Executable Research Compendium (ERC)... (NÜST et al., 2017).

Escolha apenas uma das duas formas (`\cite` ou `\citeonline`) para cada referência.

---

## Página com orientação paisagem

Adicionar no `publicacao.tex`:

```latex
\usepackage{pdflscape}
```

Usar em uma página específica:

```latex
\begin{landscape}
\begin{table}
[...]
\end{table}
\end{landscape}
```

---

## Capítulos com nota de rodapé no título

```latex
\chapter{LAND COVER CLASSIFICATIONS OF CLEAR-CUT DEFORESTATION USING DEEP LEARNING}
\vspace{-1.08cm}\hspace{7.02cm}
\footnote{This chapter is an adapted version of:\\
Sanchez, A., Picoli, M., Andrade, P.R., Simões, R., Santos, L., Chaves, M., Begotti, R., Camara, G. (2019). 
Land Cover Classifications of Clear-cut Deforestation Using Deep Learning. In: Geoinfo 2019. pp. 48–56.}
```

Ajuste o valor do `\hspace` para posicionar o número da nota corretamente.

---

## Caracteres em maiúsculo nas referências

Para evitar que palavras sejam convertidas para minúsculas no BibTeX:

```latex
Modelos de uso da terra {III}: Uma nova abordagem
```

---

## Macros

```latex
\newcommand{\arnold}{Arnold Schwarzenegger}
\newcommand{\script}{{\it script}}
\newcommand{\scripts}{{\it scripts}}
\newcommand{\code}[1]{{\tt #1}}
\newcommand{\function}[1]{\code{#1()}}
```

Uso:

```latex
\arnold~implementou um {\script} com a função \function{illbeback}.
```

---

## Links para páginas na Internet

```latex
\usepackage{hyperref}

\begin{document}

Acesse a página do INPE \href{http://www.inpe.br}{aqui}.
```

---

## Localização final de figuras e tabelas

- Figuras devem aparecer onde foram citadas pela primeira vez ou depois
- Pode-se usar `\vspace` para ajustes
- Ajustes finos devem ser feitos do começo ao fim do documento

---

## Separação de Sílabas em Português

```latex
\usepackage[portuguese]{babel}

\begin{document}
```
