---
layout: default
title: "Horizon Summary: 2026-12-04 (RU)"
date: 2026-12-04
lang: ru
---

> Из 418 материалов отобрано важных: 6

---

**Политика**
1. [Пашинян: российские пограничники уйдут из Армении к 2029 году](#item-politics-1) ⭐️ 7.0/10

**НБА**
1. [«Сакраменто» уволил главного тренера Дага Кристи](#item-nba-1) ⭐️ 7.0/10
2. [Пеликанс и Санз обменялись Мюрреем и Грином](#item-nba-2) ⭐️ 6.0/10

**Релизы и open source**
1. [Qwen4-35B-A3B: новая открытая MoE-модель Qwen](#item-tech-1) ⭐️ 8.0/10
2. [MiniMax выпустила открытую мультимодальную MoE-модель M4](#item-tech-2) ⭐️ 8.0/10
3. [OpenEuroLLM выпустила полностью открытую модель Prelude 9B](#item-tech-3) ⭐️ 7.5/10

---

## Политика

<a id="item-politics-1"></a>
### [Пашинян: российские пограничники уйдут из Армении к 2029 году](https://meduza.io/news/2026/12/03/pashinyan-zayavil-chto-dogovorilsya-s-putinym-o-vyvode-rossiyskih-pogranichnikov-iz-armenii-k-2029-godu-o-sudbe-voennoy-bazy-v-gyumri-poka-ne-dogovorilis) ⭐️ 7.0/10

Премьер Армении Никол Пашинян после визита в Москву и встречи с Владимиром Путиным заявил, что российские пограничники перестанут охранять границы Армении с Турцией и Ираном с 2029 года. По его словам, вопрос о российской военной базе в Гюмри пока не решён.

rss · Медуза · Dec 3, 10:03

**Теги**: `#Армения`, `#Пашинян`, `#Путин`, `#российско-армянские отношения`, `#пограничники`

---

## НБА

<a id="item-nba-1"></a>
### [«Сакраменто» уволил главного тренера Дага Кристи](https://www.cbssports.com/nba/news/how-did-kings-get-here-inside-most-dysfunctional-franchise-in-nba/) ⭐️ 7.0/10

«Сакраменто Кингз» уволили главного тренера Дага Кристи. CBS Sports разбирает, как клуб пришёл к организационному кризису.

rss · CBS Sports NBA · Dec 3, 18:41

**Теги**: `#Sacramento Kings`, `#coaching change`, `#Doug Christie`, `#front office`, `#analysis`

---

<a id="item-nba-2"></a>
### [Пеликанс и Санз обменялись Мюрреем и Грином](https://www.cbssports.com/nba/news/dejounte-murray-jalen-green-trade-grades-pelicans-suns/) ⭐️ 6.0/10

Нью-Орлеан и Финикс провели обмен защитниками: Дежаунте Мюррей и Джейлен Грин сменили клубы. По оценке CBS Sports, «Санз» могут наконец получить настоящего разыгрывающего.

rss · CBS Sports NBA · Dec 3, 13:30

**Теги**: `#trade`, `#Dejounte Murray`, `#Jalen Green`, `#Pelicans`, `#Suns`, `#analysis`

---

## Релизы и open source

<a id="item-tech-1"></a>
### [Qwen4-35B-A3B: новая открытая MoE-модель Qwen](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen выпустила Qwen4-35B-A3B — открытую модель с архитектурой mixture-of-experts \(по названию, 35 млрд параметров всего и около 3 млрд активных\). Квантованные GGUF-сборки от Unsloth уже доступны, так что модель можно запускать локально.

hackernews · Philpax · Dec 4, 02:12 · [Обсуждение](https://news.ycombinator.com/item?id=50755448)

**「Мнение читателей」** По мнению одного из комментаторов, модель хороша для администрирования и домашней автоматизации, но для серьёзного программирования пока слабовата: она чаще делает неудачные архитектурные решения, которые коммерческие модели быстро замечают.

**Теги**: `#qwen4`, `#open-weight-llm`, `#mixture-of-experts`, `#local-inference`, `#quantization`

---

<a id="item-tech-2"></a>
### [MiniMax выпустила открытую мультимодальную MoE-модель M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax-M4 — открытая нативно мультимодальная модель на архитектуре Mixture-of-Experts, по сообщениям, почти на 3 трлн параметров и с контекстом 1 млн токенов. По заявлению MiniMax, на чипах Huawei 950DT при скорости 100 TPS она даёт втрое большую пропускную способность, чем Kimi K3.1 на NVIDIA GB300.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Обсуждение](https://news.ycombinator.com/item?id=50747624)

**「Мнение из обсуждения」** Пользователь ianlevesque по личному опыту считает, что M2 и M3 были переобучены под бенчмарки и в реальной работе уступали Kimi K2.7 и K3/3.1 в программировании, поэтому к M4 советует относиться осторожно.

**Теги**: `#open-weight-llm`, `#mixture-of-experts`, `#multimodal`, `#huawei-ascend`, `#minimax`

---

<a id="item-tech-3"></a>
### [OpenEuroLLM выпустила полностью открытую модель Prelude 9B](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.5/10

OpenEuroLLM выпустила Prelude 9B — европейскую базовую языковую модель. Вместе с ней под лицензией Apache 2.0 опубликованы чекпоинты \(до и после anneal, промежуточные\), обучающие данные, код и конфигурация обучения, логи W&amp;B и результаты оценок; instruct-версия пока не готова.

hackernews · magru · Dec 3, 17:32 · [Обсуждение](https://news.ycombinator.com/item?id=50749376)

**「Мнение сообщества」** Комментатор armcat считает главным достоинством релиза то, что это действительно открытая модель: код обучения и подготовки данных открыт, а ход обучения публично наблюдаем.

**Теги**: `#open-source-llm`, `#european-ai`, `#apache-2.0`, `#reproducible-training`, `#foundation-model`

---