
[Анализ предметной области.docx](https://github.com/user-attachments/files/27901352/default.docx)

[Техническое задание.docx](https://github.com/user-attachments/files/27901358/default.docx)

[Спецификации.docx](https://github.com/user-attachments/files/29405396/default.docx)

## Цель:

Целью разработки является создание удобного и функционального мобильного приложения для управления деятельностью спортивного клуба, обеспечивающего автоматизацию основных процессов записи на тренировки, управления абонементами и взаимодействия между администраторами и клиентами, а также повышение качества обслуживания посетителей.

## Задачи, необходимые для достижения поставленной цели:

* выявление потребностей пользователей (администратора и клиента) и определение функциональных возможностей, необходимых для эффективного управления тренировками, абонементами и записями на занятия;
* проектирование структуры базы данных для хранения информации о пользователях, тренировках, тренерах, абонементах и истории посещений;
* разработка программного кода мобильного приложения, обеспечивающего регистрацию и авторизацию пользователей, просмотр каталога тренировок, запись и отмену записи на занятия, управление абонементами, а также администрирование тренировок и клиентов;
* проведение тестирования приложения на различных версиях операционной системы Android и на разных устройствах;
* выявление, анализ и устранение ошибок, сбоев и некорректной работы приложения в процессе отладки.

# Функциональные требования

## Система должна обеспечивать:

Для администратора:

* •	Авторизацию в систему;
* •	Добавление тренировок;
* •	Редактирование тренировок;
* •	Удаление тренировок;
* •	Управление расписанием занятий;
* •	Управление клиентскими абонементами и сроками их действия;
* •	Просмотр списка клиентов;
* •	Контроль количества записей на тренировки;
* •	Просмотр статистической информации по работе спортзала.
 
Для гостя:
* •	Регистрация; 

Для клиента:


* •	Авторизация;
* •	Просмотр доступных тренировок;
* •	Запись на тренировки;
* •	Отмена записи на тренировки;
* •	Просмотр истории посещений и бронирований;
* •	Просмотр личного профиля;
* •	Редактирование личного профиля;
* •	Просмотр информации об абонементе;
* •	Просмотр отзывов о тренерах; 
* •	Добавление собственных отзывов о тренерах.

Нефункциональные требования:

* •	Система должна обеспечивать быстрый отклик пользовательского интерфейса;
* •	Система должна обеспечивать стабильную работу без сбоев и аварийных завершений, сохранять данные при неожиданных остановках приложения;
* •	Обеспечивать сохранность данных и защищать персональную информацию пользователей;
* •	Иметь понятный и удобный интерфейс;
* •	Обеспечивать быстрый доступ к информации;
* •	Корректно функционировать на устройствах с Android версии 7.0 и выше.

[Прецедент.docx](https://github.com/user-attachments/files/27901406/default.docx)
# Диаграмма вариантов использования
<img width="1231" height="1021" alt="Диаграмма вар использования практика ЛЕТО" src="https://github.com/user-attachments/assets/717fd4b9-80ad-440b-b3e1-7912115b5210" />

# Инфологическая модель
<img width="1231" height="1021" alt="ИНФОЛОГИЧЕСКАЯ МОДЕЛЬ ПРАКТИКА ЛЕТО" src="https://github.com/user-attachments/assets/ff1c373e-93e8-4a9e-aca6-765f8585af49" />


# ER-диаграмма
<img width="1131" height="601" alt="Диаграмма ER ПРАКТИКА ЛЕТО" src="https://github.com/user-attachments/assets/02ce33ad-60d1-4ad8-a990-2c96ba182dd9" />



# Диаграмма классов
<img width="1121" height="592" alt="Диаграмма классов 2" src="https://github.com/user-attachments/assets/0fd5e0a9-3933-4e2b-9b74-e22c3c766b0a" />


# Диаграмма последовательности действий
<img width="932" height="1131" alt="Диаграмма последовательности" src="https://github.com/user-attachments/assets/d6e577e9-6f7c-4931-8fa7-4e184c11a4a5" />


# Диаграмма компонентов

<img width="1392" height="962" alt="Снимок экрана 2026-06-27 113937" src="https://github.com/user-attachments/assets/871097f2-f85c-4c03-87be-92a9cd63468b" />

# Тестирование
## Модульное тестирование
### Таблица 1 – Тест-кейсы для модульного тестирования окна «Авторизация»

<img width="501" height="743" alt="image" src="https://github.com/user-attachments/assets/da0f31f4-a6de-4f25-803e-9a0fee1f68d2" />

### Таблица 2 – Тест-кейсы для модульного тестирования окна «Регистрация»

<img width="505" height="703" alt="image" src="https://github.com/user-attachments/assets/dedd5b8e-8e1a-4558-b9df-9ebabab2152d" />

## Интеграционное тестирование
<img width="1068" height="1191" alt="интеграционное тестирование" src="https://github.com/user-attachments/assets/5eb0dfe7-b5df-4dc9-823a-059574853c0e" />



### Тестовые пути

-	Т1: 1–2–3–2–4–12
-	Т2: 1–2–4–7–4–8–4–6–4–9–12
-	Т3: 1–2–4–9–12
-	Т4: 1–2–5–10–5–11–12
-	Т5: 1–2–5–10–12
-	Т6: 1–2–5–10–5–11–5–12
-	Т7: 1–2–5–10–5–11–5–12
-	Т8: 1–2–3–12
-	Т9: 1–2–3–2–12

### Таблица – Тест-кейсы для интеграционного тестирования

<img width="510" height="682" alt="image" src="https://github.com/user-attachments/assets/a2f062c9-87d7-4ad4-9e39-60764347d17f" />
<img width="511" height="369" alt="image" src="https://github.com/user-attachments/assets/80c46445-8780-4f61-86ef-3235588eba71" />

# Окна
## Окно регистрации и авторизации

<img width="429" height="945" alt="xzK6CCGi_Hu5YqzHhlBlCXX5yQA_vjOS1L4bEuAJmZa1motcb-L69IiQubKXY-cj9aBl7hqMPaRzd_SyQmFAVWPj" src="https://github.com/user-attachments/assets/47fba920-68c3-4fb9-bb57-302052c8aa3f" />


<img width="429" height="945" alt="escOPdEyE2g7TsoYBN2dwfkKHBTkZJLCVlW61ri2fYFnotEt8wilL36gYIwmaJUGWOx04zPZUEet3EteSE7GF3bj" src="https://github.com/user-attachments/assets/302e0d73-f537-4d9c-b6b1-9d21b0caccbf" />

## Окно сводка (Администратор)

<img width="429" height="945" alt="hRunV67UhdFOMLSZgJZ0FX3Fa8Nj_HrzlHNRnYl5mGPitToH2y4-TbjOcx8sr19dqc9yIjdRzSbSU8lFbGRMY1mH" src="https://github.com/user-attachments/assets/5bf423a4-e20f-4f2d-9854-3119f205c460" />

## Окно тренировки (Администратор)

<img width="429" height="945" alt="rjdOI6EnYa58OBv3ah34Kzb20OpE46JM18jeA7mLbn8REsdO9_gBvyGnKzOfLvAZdBm1bsPTt9ylJpAcwr5AWVxR" src="https://github.com/user-attachments/assets/9f36725c-b041-4050-ac54-a673a70c3672" />

<img width="429" height="945" alt="RPOcwZJMrePqqnFIgKKUqqwX3DeJXpfxu9FcVlRcXYtWxRlC-XIFLFAlTsiVzrXt8EZkSMaXp0jzBDOayykT234i" src="https://github.com/user-attachments/assets/3763c5a4-8ebf-4916-9e04-4f2b984b6553" />

## Окно клиенты (Администратор)

<img width="429" height="945" alt="P9loqCYhdajUQe4P97AzqJgmXsT7BsdLAitg-Rnd1MV44ThHp2Gj2gZ45bQvv4TPsimuT16oZ5OIUwMFa-tot-h6" src="https://github.com/user-attachments/assets/103b469b-62cc-4265-82b4-4985a1871d70" />

## Окно тренировки (Клиент)

<img width="429" height="945" alt="jwYXK5nlLvowP0AiY8vPBBYNCZXVK13CWhhxbT2RHziOBCF8RAn1Sae9ysPUSUPFnVX1XkWSUkaXM1uppicBCt9W" src="https://github.com/user-attachments/assets/3b813d84-0434-44fb-9bfe-0216701abb60" />

## Окно история (Клиент)

<img width="429" height="945" alt="LersUXLtM1y081cXlQmooTMiBYkqg3X_iFFRN3rSB2Er7WohIdOBYQgQwcj2Xdd2eBeHpJJ2sa2_YBU9ltFGcsDv" src="https://github.com/user-attachments/assets/3b226f53-bf5f-4f54-b47a-20f1a6334111" />

## Окно профиль (Клиент)

<img width="429" height="945" alt="5kXogf-sJozlpG8O4Id4-dWFIco9w0oAQwtEoWbfIrXk6wTEHdjpteBfhPRizz1zl7evlbeCm1oGuIjxj7bsiVkn" src="https://github.com/user-attachments/assets/ae6168a6-ad6f-4a49-83ff-c324b99c784f" />

# Руководство пользователя

### Для скачивания приложения необходимо перейти по ссылке (https://disk.yandex.ru/d/FGpV40uNzNQd2A), откуда можно скачать программу, нажав на apk файл.
После скачивания нужно выбрать с помощью чего установить приложение (к примеру стандартный установщик Android).(рисунок 1), (рисунок 2).

<img width="429" height="945" alt="nM3z378-5LQJ82vJ67ps4Pg1nFSI30-q91OwsCeaGJTUjegeVeBGzUnZqJz8ueKWtm7XX1SyKnC2pvP5d-vrm9v6" src="https://github.com/user-attachments/assets/23f2a2a9-030d-4b6a-9699-6f2488374cca" />

<img width="429" height="945" alt="3py2-IqeGw0GdrUrasS17qm9O0EBVxaG3e09BCzWKerXB9vSTF9gRuezbmFtxwKHNZxRfBdBUidW7mQzTgoNxfaa" src="https://github.com/user-attachments/assets/7e051c26-5b2a-46fa-be03-74728c6b1b00" />

После появится сообщение о том что приложение установлено (рисунок 3).

<img width="429" height="945" alt="IonvxJC1MvmMjbQ4aIuspGwbmXnd4uofxaUIYcy7q1LoCFuphXNw7F73YuPLWZosiJYrw40JEROXg-2iiM-VfcjV" src="https://github.com/user-attachments/assets/23cac0f7-e6f7-4660-a40f-b2cb036b1556" />

После можно выбрать «Готово» или открыть программу сразу. Перед нами открывается приложение и главное окно входа для администратора и клиента (рисунок 4). 

<img width="429" height="945" alt="escOPdEyE2g7TsoYBN2dwfkKHBTkZJLCVlW61ri2fYFnotEt8wilL36gYIwmaJUGWOx04zPZUEet3EteSE7GF3bj" src="https://github.com/user-attachments/assets/1638a3ce-da31-4d5f-b037-46a64c5ddc6a" />

Окно регистрации предназначено для создания новой учетной записи пользователя в мобильном приложении. После успешной регистрации пользователь получает доступ к функционалу приложения (рисунок 5).

<img width="429" height="945" alt="xzK6CCGi_Hu5YqzHhlBlCXX5yQA_vjOS1L4bEuAJmZa1motcb-L69IiQubKXY-cj9aBl7hqMPaRzd_SyQmFAVWPj" src="https://github.com/user-attachments/assets/f953483e-9155-4ca3-a002-3a20b267355e" />

Главное окно приложения клиента состоит из набора кнопок навигации, расположенных на основном экране. Пользователю доступны разделы «Тренировки», «Профиль» и «История». Кнопка «Тренировки» открывает список доступных тренировок с возможностью записи на занятие. Кнопка «Профиль» позволяет просматривать информацию о пользователе и абонементе. Кнопка «История» отображает список посещённых и запланированных тренировок. (рисунок 6)

<img width="429" height="945" alt="5kXogf-sJozlpG8O4Id4-dWFIco9w0oAQwtEoWbfIrXk6wTEHdjpteBfhPRizz1zl7evlbeCm1oGuIjxj7bsiVkn" src="https://github.com/user-attachments/assets/510ba97a-3c8c-45bd-b69e-68660b0ce86b" />

Главное окно администратора состоит из набора кнопок управления, расположенных на основном экране приложения. Администратору доступны разделы «Тренировки», «Клиенты» и «Статистика». Кнопка «Тренировки» открывает экран управления тренировками, где можно добавлять, редактировать и удалять занятия. Кнопка «Клиенты» позволяет просматривать список зарегистрированных пользователей. Кнопка «Статистика» отображает информацию о количестве клиентов, тренировок и записей. Данное окно обеспечивает быстрый доступ к основным функциям управления спортивным клубом. (рисунок 7)

<img width="429" height="945" alt="hRunV67UhdFOMLSZgJZ0FX3Fa8Nj_HrzlHNRnYl5mGPitToH2y4-TbjOcx8sr19dqc9yIjdRzSbSU8lFbGRMY1mH" src="https://github.com/user-attachments/assets/15d3bd5f-49c4-499b-9a49-bcf7a2299717" />

# Заключение

Мобильное приложение Gym Club Pro было разработано, протестировано и отлажено в среде разработки Android Studio с использованием базы данных SQLite для хранения информации о пользователях, тренировках, абонементах, записях на занятия и истории посещений. В результате выполнения поставленных задач цель проекта была успешно достигнута.
В процессе разработки была изучена предметная область автоматизации деятельности спортивного клуба, проведён анализ функциональных требований пользователей, а также спроектирована структура базы данных и реализован удобный пользовательский интерфейс для клиентов и администратора.
Таким образом, разработанное мобильное приложение полностью соответствует поставленным задачам и может использоваться для автоматизации основных процессов управления спортивным клубом, повышения эффективности работы администрации и обеспечения удобного взаимодействия клиентов с системой.

# Ссылка на скачивание

<img width="145" height="145" alt="qr" src="https://github.com/user-attachments/assets/8054bf00-ea1d-405c-a200-8485a53f5540" />
