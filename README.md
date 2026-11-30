# MathQuiz
Привет 👋 Моё имя Данила
================================

* 🌍  Родился я в Красноярске
* ✉️  Моя почта: [danila.bezrukix@bk.ru](mailto:danila.bezrukix@bk.ru)
* 🧠  Учусь я в КФЭК

В этом проекте я сделал приложение-викторину по математике на Windows Forms. При запуске открывается окно с четырьмя примерами: на сложение, вычитание, умножение и деление. Пользователь вводит ответы, а в правом верхнем углу идет обратный отсчет времени. Когда время заканчивается или все ответы верны, тест завершается.

![Начало](/screen/Начало.png)

Как устроена форма. На форме есть четыре строки с примерами. Каждая строка состоит из двух меток для чисел, метки со знаком действия и элемента NumericUpDown для ввода ответа. Для сложения это plusLeftLabel, plusRightLabel и поле sum. Для вычитания minusLeftLabel, minusRightLabel и difference. Для умножения timesLeftLabel, timesRightLabel и product. Для деления dividedLeftLabel, dividedRightLabel и quotient. Справа сверху стоит метка timeLabel, где показывается оставшееся время. Внизу по центру кнопка startButton с надписью "Start the quiz".

![Старт игры](/screen/Старт%20игры.png)

Логика работы. Когда пользователь нажимает кнопку запуска, срабатывает обработчик startButton_Click. Он вызывает метод StartTheQuiz, который заполняет все примеры случайными числами и запускает таймер на 30 секунд. После этого кнопка запуска становится неактивной, чтобы нельзя было начать тест заново, пока он идет.
Для генерации примеров используется объект Random. Для сложения берутся два числа от 0 до 50, для вычитания уменьшаемое от 1 до 100, а вычитаемое меньше него, чтобы ответ был положительным. Для умножения и деления берутся числа от 2 до 10. В делении делимое вычисляется так, чтобы ответ был целым числом, без дробей.
Каждую секунду срабатывает таймер и вызывает метод timer1_Tick. Внутри него вызывается метод CheckTheAnswer, который сравнивает ответы пользователя с правильными. Если все ответы верны, таймер останавливается, появляется сообщение с поздравлением, и кнопка запуска снова становится активной.

![Прохождение игры](/screen/Прохождение%20игры.png)

Если время заканчивается, а ответы не все верны, таймер останавливается, в метке времени появляется надпись Time's up, выводится сообщение о том, что время вышло, и в поля автоматически подставляются правильные ответы. После этого кнопка запуска снова доступна.

![Время закончилось](/screen/Время%20закончилось.png)

### Контакты

<p align="left"> <a href="https://www.github.com/danyaklaK" target="_blank" rel="noreferrer"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github-dark.svg" /> <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" /> <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" width="32" height="32" alt="GitHub" title="GitHub" /> </picture> </a></p>
