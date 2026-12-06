---
## Front matter
title: "Отчет по лабораторной работе №8"
subtitle: "*дисциплина: Computer Skills for Scientific Writing*"
author: "Морозова Ульяна"

## Generic options
lang: ru-RU
toc-title: "Содержание"
reference-section-title: "Список литературы"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: false # List of figures
lot: false # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# **Цель работы**

Освоить программное построение векторных иллюстраций, графов, графиков функций и рекурсивных фрактальных структур в LaTeX с помощью пакета `tikz` [@practical_scientific_writing].

# Выполнение лабораторной работы

### **1. Построение графа с использованием полярных координат и кривых**

Для построения графа из шести вершин (`A`–`F`) был использован класс `standalone` и окружение `tikzpicture`(`\usepackage{tikzpicture}`). Вершины размещены равномерно по окружности радиуса `3` с шагом $60^\circ$ с помощью полярных координат `(угол:радиус)`. Для оформления узлов применялись опции `circle, draw`, заливка `fill=green` (для вершин `A`, `C`, `E`) и двойной контур `double` (для вершин `B`, `D`, `F`).

Внутренние рёбра треугольника `B–F–D` выполнены пунктирной линией (`blue, dotted, very thick`) с весовыми подписями (`6`, `2`, `4`), добавленными через `node[midway, ...]`. Плавные внешние и внутренние дуги построены с помощью операторов `to[out=..., in=...]`.

![Код TikZ и результат компиляции графа](image/1.png){ #fig:001 width=95% }

### **2. Построение графиков функций **

Для визуализации функций $y = \mathrm{e}^x$ и $y = \ln(x)$ были построены координатные оси с направляющими стрелками (`gray, ->`), отмечено начало координат $O$ и нанесены единичные засечки $y = 1$ и $x = 1$.

Построение кривых выполнено командой `\draw ... plot (\x, {...})` с явным ограничением области определения `domain` (в частности, для логарифма задан интервал `domain=0.1:2`) и числом точек дискретизации `samples=150`.

![Код TikZ и графики функций $y = \mathrm{e}^x$ и $y = \ln(x)$](image/2.png){ #fig:002 width=95% }

### **3. Рекурсивное построение ковра Серпинского**

Для генерации первых четырёх итераций ($d = 0, 1, 2, 3$) ковра Серпинского была подключена библиотека `\usetikzlibrary{math}` и определён пользовательский макрос `\Square` для отрисовки закрашенного квадрата методом `\fill ... rectangle ++(...)` [@practical_scientific_writing].

Внутри блока `\tikzmath` реализована рекурсивная функция `carpet(\x, \y, \s, \d)`. На нулевой глубине рекурсии (`\d == 0`) отрисовывается сплошной квадрат со стороной `\s`. На каждом шаге рекурсии сторона делится на три части (`\ns = \s / 3`), а вложенные циклы `for \i in {0,1,2}` и `for \j in {0,1,2}` запускают построение для восьми внешних подквадратов, исключая центральный элемент условием `if !((\i == 1) && (\j == 1))`.

![Рекурсивная генерация итераций ковра Серпинского](image/3.png){ #fig:003 width=95% }

# Выводы

В ходе выполнения лабораторной работы были изучены базовые и продвинутые возможности языка TikZ в LaTeX: работа с декартовыми и полярными координатами, настройка стилей узлов, построение математических графиков по аналитическим формулам и программирование рекурсивных геометрических алгоритмов с помощью библиотеки `tikzlibrary{math}`.

# Список литературы

::: {#refs}
:::