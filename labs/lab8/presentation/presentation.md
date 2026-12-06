---
## Front matter
lang: ru-RU
title: Лабораторная работа №8
author:
  - Морозова Ульяна
institute:
  - Российский университет дружбы народов, Москва, Россия

date: 6 december 2026

## i18n babel
babel-lang: russian
babel-otherlangs: english

## Formatting pdf
toc: false
toc-title: Содержание
slide_level: 2
aspectratio: 169
section-titles: true
theme: metropolis
header-includes:
- \metroset{progressbar=frametitle,sectionpage=progressbar,numbering=fraction}
---

## **Цель работы**

Освоить программное построение векторных иллюстраций, графов, графиков функций и рекурсивных фрактальных структур в LaTeX с помощью пакета `tikz`.

## **1. Построение графа с использованием полярных координат и кривых**

![](image/1.png){ #fig:001 width=95% }

## **2. Построение графиков функций**

![](image/2.png){ #fig:002 width=95% }

## **3. Рекурсивное построение ковра Серпинского**

![](image/3.png){ #fig:003 width=95% }

## Выводы

В ходе выполнения лабораторной работы были изучены базовые и продвинутые возможности языка TikZ в LaTeX: работа с декартовыми и полярными координатами, настройка стилей узлов, построение математических графиков по аналитическим формулам и программирование рекурсивных геометрических алгоритмов с помощью библиотеки `tikzlibrary{math}`
