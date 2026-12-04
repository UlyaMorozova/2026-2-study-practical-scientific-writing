---
## Front matter
title: "Отчет по лабораторной работе №7"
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

Освоить средства создания презентаций в LaTeX с помощью класса документа `beamer`, а также изучить три основных подхода к вёрстке научных постеров (`a0poster`, `beamerposter`, `tikzposter`) [@practical_scientific_writing].

# Выполнение лабораторной работы

**1. Базовая структура презентации в классе `beamer`**

Для создания презентаций в LaTeX используется класс `\documentclass{beamer}`. В преамбуле задаются тема оформления (`\usetheme{Copenhagen}`), автор (`\author`) и название доклада (`\title`). Отдельные слайды формируются с помощью окружения `frame`: для титульного листа вызывается команда `\titlepage`, а для содержательных слайдов заголовок передаётся обязательным аргументом окружения `\begin{frame}{Заголовок}`.

![Базовая презентация на основе класса `beamer` с темой `Copenhagen`](image/1.png){ #fig:001 width=95% }

**2. Структурирование материала с помощью блоков (`block`)**

Для логического выделения определений, теорем и примеров на слайде в `beamer` предусмотрено окружение `block`. Внутри одного слайда последовательно размещены два блока с заголовками `Example` и `Euclid's theorem`, которые автоматически оформляются в соответствии с выбранной темой.

![Использование `block` для выделения структурных элементов на слайде](image/2.png){ #fig:002 width=95% }

**3. Пошаговое отображение элементов с помощью команды `\pause`**

Чтобы элементы слайда появлялись последовательно при переключении кадров (оверлеев), между блоками или пунктами списка вставляется команда `\pause`. При компиляции один `frame` разбивается на несколько страниц PDF: на первом шаге отображается только блок `Definition`, а на следующем добавляется блок `Euclid's theorem`.

![Поэтапное раскрытие блоков на слайде с использованием команды `\pause`](image/3.png){ #fig:003 width=95% }

**4. Точное управление порядком появления элементов (`\uncover`)**

Команда `\uncover<диапазон>{содержимое}` позволяет задавать точный номер шага, на котором появляется конкретный фрагмент текста или формулы, в том числе внутри математического окружения `align*`.

![Пошаговый вывод математических преобразований с помощью `\uncover` внутри `align*`](image/4.png){ #fig:004 width=95% }

**5. Изменение темы оформления и цветовой схемы (`Warsaw` и `beaver`)**

Внешний вид презентации настраивается в преамбуле без изменения содержимого слайдов путём замены темы и цветовой палитры.

![Применение темы оформления `Warsaw` и цветовой схемы `beaver`](image/5.png){ #fig:005 width=95% }

**6. Создание научного постера с помощью класса `a0poster`**

Класс `\documentclass[a0, portrait]{a0poster}` по синтаксису близок к обычному классу `article` и ориентирован на вёрстку крупноформатных плакатов формата A0. 

![Формирование шапки научного постера в классе `a0poster` с помощью `minipage`](image/6.png){ #fig:006 width=95% }

**7. Создание научного постера с помощью класса `tikzposter`**

Класс `\documentclass[24pt, a0paper, portrait]{tikzposter}` автоматически генерирует стилизованный заголовочный блок по команде `\maketitle`. В отличие от `a0poster`, весь основной контент в `tikzposter` размещается внутри колонок (`\column{width}`) и оформляется в виде специализированных блоков `\block{заголовок}{текст}`.

![Автоматическое формирование заголовка постера в классе `tikzposter` командой `\maketitle`](image/7.png){ #fig:007 width=95% }

**8. Создание научного постера с помощью пакета `beamerposter`**

Пакет `beamerposter` позволяет использовать привычные инструменты, темы (`\usetheme{Berlin}`) и окружения (`block`, `columns`) класса `beamer` для вёрстки постеров формата A0 в альбомной или книжной ориентации.

![Макет двуколоночного постера на базе `beamer` и пакета `beamerposter` с темой `Berlin`](image/8.png){ #fig:008 width=95% }

# Выводы

В ходе выполнения лабораторной работы были освоены базовые и расширенные средства подготовки презентаций в LaTeX на основе класса `beamer`, а также сравнены три основных способа вёрстки научных постеров (`a0poster`, `tikzposter` и `beamerposter`).

# Список литературы

::: {#refs}
:::