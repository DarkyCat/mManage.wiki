
rcon
* enable: true/false- Включает функции ниже (общая кнопка включения и выключения :D)
* log-message - Отправляет сообщение с командой при использовании RCON (Плейсхолдер: {cmd} - выводит команду)
* patch-exploit: true/false- Патчит плохие команды, которые могут быть выполнены через RCON.
* detect-exploit-message - Отправляет сообщение при обнаружение команду которая может причинить вред серверу

![](https://i.imgur.com/YRPuoiS.png)

* always-day: true/false - Вечный день в мирах
* drops-remove-after-death: true/false - Удаление предметов после смерти игрока
* flight-kick-disable: true/false - Отключение киков за полёт игрока (vanilla)
* gravity-disable: true/false - Отключает гравитацию в майкрафте (wtf?)
* cooldown-portal: true/false - Ставит задержку на телепортацию в 5 секунд.
* disable-leaf-decay: true/false - Отключает опадание листвы
* disable-weather: true/false - Отключает изменение погоды

![](https://i.imgur.com/RRxHqsr.png)

join-actions
* custom-join-msg - сообщение при входе игрока (если пусто не отправляет)
* full-heal-on-join: true/false - Восстановление здоровья при входе
* full-food-on-join: true/false - Восстановление голода при входе
* default-gamemode: 0/1/2/3 - Установка режима игры игроку при входе
* info-message - Отправляет сообщение с информацией игроку (если пусто не отправляет)

effects: true/false - выдача эффектов при входе на сервер

![](https://i.imgur.com/mjzERlj.png)

quit-actions
* custom-quit-msg: - Сообщение при выходе игрока (если пусто не отправляет)
* clear-effects: true/false - Снятие эффектов при выходе (работает только с эффектами которые из join-actions)
* deop-after-leave: true/false - Снятие опки при выходе с сервера, если она есть

![](https://i.imgur.com/o8SEEj5.png)

damage-actions: true/false - Отключение урон при различных обстоятельствах

![](https://i.imgur.com/0zmj5AU.png)

modes

* syntax-mode
> 0 - Отключено

> 1 - Пишет только игроку о том, что команды с двоеточием запрещена

> 2 - Пишет игроку и в консоль, что команда с двоеточием запрещена


![](https://i.imgur.com/hqcFsjk.png)