---
marp: true
lang: en-US
title: Экономические и социальные последствия массового внедрения ИИ
description: Экономические и социальные последствия массового внедрения искусственного интеллекта
# theme: uncover-override
theme: gropius
# transition: fall
# transition: slide-up 1s
# theme: uncover
paginate: true
_paginate: false
---

<style>
:root {
    --marpx-theme-background-color: #e8f4ff;
    --marpx-quote-background-color: #fff;
    /* --marpx-title_academic-background-color: #e8f4ff; */
    --marpx-title_academic-background-color: #fff;
    /* --marpx-title_academic-border-color: var(--scarletRed-500); */
    --marpx-title_academic-border-color: transparent;
}

footer {
    font-size: 0.6em;
    line-height: 1.1em;
    bottom: 4px;
    display: flex;
    /* align-items: center; */
    height: 3.2em;
    flex-direction: column;
    justify-content: center;
}
footer small, section small {
    font-size: 75%
}
section:not([data-class="black-slide"]) footer {
    color: #000;
}

div[data-marpit-advanced-background-container="true"] figure {
    background-position: var(--background-position) !important;
}

section[data-background-position="top"] div[data-marpit-advanced-background-container="true"] {
    /* background-position: var(--background-position) !important; */
    max-height: calc(100% - 64px) !important;
    background-color: #fff !important;
    position: absolute !important;
    top: 0 !important;
}

section[data-background-position="top"] div[data-marpit-advanced-background-container="true"] figure {
    max-height: calc(100% - 12px) !important;
}

/** page counter */
section::after {
  bottom: 12px;
}
</style>

<!-- _class: title-academic -->

![bg left:33%](./assets/images/artificial-brain.jpg)

<div class="title"         > Экономические и социальные последствия внедрения ИИ</div>
<div class="subtitle"      > </div>
<div class="author"        > Комаров Дмитрий</div>
<div class="date"          > Челябинск, март 2026 </div>
<div class="organization"  > ЛКСМ РФ (Ленинский коммунистический союз молодёжи Российской Федерации) </div>

---
<!-- backgroundPosition: top -->
<!-- _class: quote -->
<!-- _backgroundColor: white  -->

«Возможно, инвестиция 30 миллиардов долларов в OpenAI будет последней»

/ Исполнительный директор NVidia Дженсен Хуанг, 4 марта 2026

<small>https://www.cnbc.com/2026/03/04/nvidia-huang-openai-investment.html</small>

---

<!--# _class: black-slide -->
<!-- _footer: 'История развития ИИ <small>https://medium.com/@lmpo/a-brief-history-of-ai-with-deep-learning-26f7948bc87b</small>' -->

![bg fit](./assets/images/ig-ai-golden-ages.jpg)

---

<!-- _backgroundColor: white  -->

# Сдувание "пузыря" или очередная ИИ-зима?

- Развитие ИИ началось ещё с появления перцептрона в 1950-х и претерпевало уже несколько периодов замедления развития (т. н. ИИ-зим).

---

<!-- #_class: black-slide -->
<!-- _footer: 'Планируемое строительство атомных электростанций <small>https://www.statista.com/chart/33730/projected-and-currently-operating-nuclear-capacity</small>' -->

![bg fit](./assets/images/ig-electricity-nuclear.jpg)

---

<!-- _backgroundColor: white  -->

# Рост потребности в электроэнергии

- Новые датацентры, которые потребовались для обучения ИИ, требуют огромное количество электроэнергии.
- Резервные мощности уже задействованы, цены на электроэнергию растут.
- Только атомная энергетика способна увеличить мощность с хорошим запасом и дать дешёвую электроэнергию, чтобы окупалось.
- Однако строительство атомных электростанций - дело медленное и дорогое.
- У Китая с его наполовину командно-административной экономикой есть все шансы вырваться вперёд.
- Экспериментирование с передвижными мини-атомными-электростанциями на базе грузовиков.

---

<!-- _footer: 'Цена за оперативную память <small>https://pcpartpicker.com/trends/price/memory/</small>' -->
<!-- _backgroundPosition: top -->

![bg fit](./assets/images/graph-ram-price-2x32gb.png)

---

<!-- _backgroundColor: white  -->

# Увеличение цен на компьютерные комплектующие

- Оперативная память и видеокарты скупаются разработчиками ИИ
- Обыватели, которые не хотят покупать ПК по завышенной цене, будут вынуждены покупать подписки на стриминг игр с сервера
    - Улучшение покрытия 5G-сетями этому дополнительно способствует

---

<!-- _footer: 'Число увольнений из международных технологических компаний <small>https://layoffs.fyi/</small>' -->

![bg fit](./assets/images/graph-tech-layoffs-2026.png)


---

<!-- _footer: 'Число вакансий в технологической сфере в США <small>https://www.interviewquery.com/p/us-tech-jobs-growth-q1-2026</small>' -->

![bg fit](./assets/images/graph-it-jobs-usa-2026-03.png)

---

<!-- _footer: 'Число предложений по работе с требованиями ИИ-навыков <small>https://www.appcast.io/top-recruiting-trends-for-2026-what-ta-leaders-need-to-know-to-stay-ahead</small>' -->

![bg fit](./assets/images/graph-2026-job-ai-skills.jpg)

---

<!-- _backgroundColor: white  -->

# Восстановление предложений по работе

- Предложения по работе в технологических сферах восстанавливаются
- Однако всё больший процент вакансий требует от работника умения работать с ИИ

---

<!-- _backgroundColor: white  -->

<style scoped>section { font-size: 20px; }</style>

# Анализ перспективы замены человека

- Видео "ИИ не справляется с 96% задач" ("AI Fails at 96% of Jobs") от ColdFusion
- https://www.youtube.com/watch?v=z3kaLM8Oj4o
- 1:00 ИИ — инструмент, экономящий время, а не замена челвоека
- Хуже человека на 96% задания для фрилансеров
- 3:30 Проблемы с честностью, неполностью сделанные задания, низкое непрофессиональное качество
- 4:00 Несоответствия в работе. Искажение 3D-интерьера на разных проекциях.
- 4:40 Где ИИ справился неплохо?
<div class=multicolumn vcenter><div align=center>

-
  - Из сфер: рекламная и развлекательная
  - Работа с аудио и изображениями
  - Написание текстов
  - Извлечение данных и веб-скрейпинг
</div><div align=center>

-
    - Создание рекламы и логотипов
    - Инфографика с помощью простого кода
    - Написание отчетов
    - Создание видео
</div></div>
- Но человеческий контроль ИИ по-прежнему необходим.

---

<style scoped>section { font-size: 20px; }</style>

<!-- _backgroundColor: white  -->

# Темы для более подробного освещения

- Политические взгляды в IT: Молдбаг (тёмное просвещение), Устойчивое развитие
- ИИ-психозы
- Массовое слежение
- Конкретные примеры увольнений и чем всё закончилось

---

![bg 40% opacity blur](https://avatars1.githubusercontent.com/u/3993388?v=4)

### Presentation system: created by Yuki Hattori ([@yhatt](https://github.com/yhatt))

https://github.com/yhatt/marp-cli-example

---

<!-- _backgroundColor: white  -->

Докладчик: Комаров Дмитрий

d9k@ya.ru

https://vk.com/d9kd9k