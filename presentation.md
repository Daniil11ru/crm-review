---
marp: true
theme: my-dark
class: invert
paginate: true
math: true
size: 16:9
---

<!-- _class: lead -->

# Выбор CRM-системы

**Автор:** Мирошник Даниил, 122-ПИо

---

## Цель и актуальность

**Цель:** определить лучшую CRM-систему из предложенных.

**Актуальность:**

- Контроль, безопасность;
- Независимость;
- Низкие затраты.

---

## Рассматриваемые решения

| Решение | ⭐, тыс. | Лицензия | Стек |
|---|---:|---|---|
| **Twenty** | **37.2** | AGPL-3.0 | <span class="accent-green">TypeScript</span>, <span class="accent-green">NestJS</span>, <span class="accent-green">PostgreSQL</span>, <span class="accent-green">Redis</span> |
| **iDURAR** | 8.1 | AGPL-3.0 | <span class="accent-yellow">JavaScript</span>, Node.js, Express, React, Ant Design, Redux, <span class="accent-yellow">MongoDB</span> |
| **SuiteCRM** | 5.2 | AGPL-3.0 | <span class="accent-red">PHP</span>, <span class="accent-yellow">Apache</span>, <span class="accent-yellow">MySQL</span> или MariaDB |

<span class="muted">Данные за 14.12.2025.</span>

---

## Метод экспертных оценок

$$R = \sum_{i=1}^{n} V_i \cdot O_i$$

- $V_i$ — вес критерия;
- $O_i$ — оценка критерия (1-10);
- $R$ — оценка решения.

Выделяем **12 критериев**, разбитых на **3 группы**.

---

## Twenty

Современная CRM, пользователи сравнивают её с **Notion** или **Linear**.

<div class="cols">
  <div class="col good">
    <h3>Сильные стороны</h3>
    <ul>
      <li>Очень высокая популярность;</li>
      <li>Есть русский язык;</li>
      <li>Отзывчивый интерфейс;</li>
      <li>Гибкая настройка сущностей и их полей;</li>
      <li>Гибкая настройка ролей и прав доступа;</li>
      <li>Богатые возможности для автоматизации и интеграций;</li>
      <li>Реализована с помощью современных технологий.</li>
    </ul>
  </div>

  <div class="col bad">
    <h3>Слабые стороны</h3>
    <ul>
      <li>Частые "ломающие" изменения;</li>
      <li>Меньше модулей, чем в более зрелых CRM.</li>
    </ul>
  </div>
</div>

---

![bg contain](https://raw.githubusercontent.com/twentyhq/twenty/refs/heads/main/packages/twenty-website/public/images/readme/views-dark.png)

---

![bg contain](https://raw.githubusercontent.com/twentyhq/twenty/refs/heads/main/packages/twenty-website/public/images/readme/data-model-dark.png)

---

![bg contain](https://raw.githubusercontent.com/twentyhq/twenty/refs/heads/main/packages/twenty-website/public/images/readme/permissions-dark.png)

---

![bg contain](https://raw.githubusercontent.com/twentyhq/twenty/refs/heads/main/packages/twenty-website/public/images/readme/workflows-dark.png)

---

## iDURAR

Больше, чем CRM: счета, коммерческие предложения, модули для учета. Скорее напоминает **ERP**.

<div class="cols">
  <div class="col good">
    <h3>Сильные стороны</h3>
    <ul>
      <li>Высокая популярность;</li>
      <li>Есть русский язык;</li>
      <li>Широкий выбор модулей;</li>
      <li>Поддержка пользовательских полей и модулей:</li>
      <li>Ориентирована на работу в команде.</li>
    </ul>
  </div>

  <div class="col bad">
    <h3>Слабые стороны</h3>
    <ul>
      <li>Может быть сложной для настройки.</li>
    </ul>
  </div>
</div>

---

![bg contain](images/idurar/dashboard.png)

---

![bg contain](images/idurar/customers.png)

---

## SuiteCRM

Классическая CRM с богатой функциональностью.

<div class="cols">
  <div class="col good">
    <h3>Сильные стороны</h3>
    <ul>
      <li>Популярность;</li>
      <li>Много возможностей "из коробки" (продажи, маркетинг, поддержка);</li>
      <li>Зрелость;</li>
      <li>Развитая экосистема, хорошая документаци;</li>
      <li>Расширяемость.</li>
    </ul>
  </div>

  <div class="col bad">
    <h3>Слабые стороны</h3>
    <ul>
      <li>Интерфейс "тяжелее", чем у более современных аналогов;</li>
      <li>Сравнительно высокие системные требования;</li>
      <li>Кастомизация относительно сложна.</li>
    </ul>
  </div>
</div>

---

![bg contain](images/suitecrm/dashboard.png)

---

![bg contain](images/suitecrm/create-lead.png)

---

![bg contain](images/suitecrm/calls.png)

---

<!-- _class: small -->
## Развёртывание

<div class="cols">
  <div class="col">
    <h3>Twenty</h3>
    <ul>
      <li>Заполнить конфигурационный файл;</li>
      <li>Поднять с помощью Docker Compose;</li>
      <li>Желательно настроить Revers Proxy с TLS (Caddy, NGINX).</li>
    </ul>
  </div>

  <div class="col">
    <h3>iDURAR</h3>
    <ul>
      <li>Создать MongoDB-аккаунт, поднять базу данных;</li>
      <li>Заполнить конфигурационный файл;</li>
      <li>Установить зависимости для бэкенда;</li>
      <li>Запустить скрипт установки;</li>
      <li>Запустить бэкенд-сервер;</li>
      <li>Установить зависимости для фронтенда;</li>
      <li>Запустить фронтенд-сервер.</li>
    </ul>
  </div>

  <div class="col">
    <h3>SuiteCRM</h3>
    <ul>
      <li>Установить LAMP или LEMP;</li>
      <li>Подготовить базу данных, развернуть решение, пройти мастер установки, настроить права и почту.</li>
    </ul>
  </div>
</div>

<small class="muted">Примечание: точные команды и имена сервисов зависят от выбранного способа (Docker vs ручная установка) и вашей инфраструктуры.</small>

## Критерии

| Группа | Критерий | Вес |
|---|---|---:|
| **A. Функциональность (0.45)** | Воронка сделок (этапы, суммы, статусы) | 0.10 |
|  | Контакты, история взаимодействий | 0.08 |
|  | Задачи, встречи | 0.06 |
|  | Отчёты | 0.07 |
|  | Автоматизация| 0.07 |
|  | Роли и права доступа | 0.07 |
| **B. Технологичность (0.35)** | API и интеграции | 0.10 |
|  | Интерфейс | 0.08 |
|  | Настройка без кода (поля, формы и т.д.) | 0.07 |
|  | Простота установки и обновления | 0.10 |
| **C. Прочее (0.20)** | Документация, сообщество, темп развития | 0.10 |
|  | Лицензия | 0.10 |

---

## Матрица оценок

| Критерий | Вес | **Twenty** | **iDURAR** | **SuiteCRM** |
|---|---:|---:|---:|---:|
| Воронка сделок | 0.10 | 8 | 7 | 9 |
| Контакты, история взаимодействий | 0.08 | 8 | 7 | 9 |
| Задачи, встречи | 0.06 | 7 | 6 | 8 |
| Отчёты | 0.07 | 6 | 6 | 8 |
| Автоматизация | 0.07 | 6 | 6 | 8 |
| Роли, права | 0.07 | 7 | 7 | 8 |
| API и интеграции | 0.10 | 9 | 7 | 7 |
| Интерфейс | 0.08 | 9 | 7 | 4 |
| Настройка без кода | 0.07 | 7 | 6 | 6 |
| Установка, обновление | 0.10 | 8 | 7 | 6 |
| Документация, сообщество | 0.10 | 7 | 6 | 8 |
| Лицензия | 0.10 | 8 | 8 | 8 |

---

## Итоговый расчет

| Решение | A. Функциональность (0.45) | B. Технологичность (0.35) | C. Прочее (0.20) |
|---|---:|---:|---:|
| **Twenty** | 7.09 | 8.31 | 7.50 |
| **iDURAR** | 6.56 | 6.80 | 7.00 |
| **SuiteCRM** | 8.40 | 5.83 | 8.00 |

$$R_{Twenty} = 7.6(3)$$  
$$R_{iDURAR} = 6.73$$  
$$R_{SuiteCRM} = 7.42$$

Победитель – **Twenty**.

---

## Когда рациональнее выбрать другое решение

**iDURAR**:

- Нужен функционал ERP;
- Есть ресурсы на внедрение и поддержку.

**SuiteCRM**:

- Приоритет — зрелость и проверенность временем;
- Готовность мириться с более "тяжелым" интерфейсом ради функциональности.
