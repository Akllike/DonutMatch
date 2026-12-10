<p align="center">
  <img width="300" alt="DonutMatch" src="https://github.com/user-attachments/assets/e23ba4f5-5091-40af-ba7c-89d365da4420" />
</p>

<h1 align="center">DonutMatch</h1>
<h3 align="center">Полноценная система организации матчей — от ready-up до финального результата.</h3>

<p align="center"><code>v1.3.9-latest</code> · <code>SourceMod 1.11</code> · <code>CS:S | СS:S v34</code> <p align="center"><a href="./CONTRIBUTING.md">🍩 Проекты на DonutMatch</a></p></p>

---


## Возможности

- Режимы **Mix** и **War**, составы от 1×1 до 5×5.
- Сбор готовых игроков, выбор капитанов игроками или автоматическое назначение, ножевой раунд и драфт в Mix.
- Поддержка команд War, выбора стороны после ножевого раунда и серий BO1, BO3 и BO5 с veto карт.
- Основное время с настраиваемым числом раундов за сторону, сменой сторон и восстановлением счёта/статистики после рестартов.
- Овертайм с отключением, голосованием или принудительным запуском. При стандартном MR3 играется до четырёх побед в блоке из шести раундов; при 3:3 начинается следующий блок.
- Замены в Mix, очередь запасных, AFK-проверка, тактические паузы и голосование за остановку.
- Отчёт о нанесённом и полученном уроне после смерти и в конце раунда для выживших; функция отключается через ConVar.
- Автоматическая SourceTV-запись, JSONL-журнал событий и необязательное сохранение результатов в базу данных.
- Methodmap API для управления матчем и игроками и для получения событий через форварды.
- Обновление hostname с учётом состояния матча, счёта и названий команд.

## Требования

- Counter-Strike: Source.
- SourceMod 1.11 и компиляция исходника SourcePawn 1.11.
- Плагин **MapChooser**: DonutMatch завершает загрузку с ошибкой, если библиотека `mapchooser` недоступна.
- Для записи демо серверу нужна включённая SourceTV (`tv_enable 1`). Для сохранения результатов в БД требуется настроить в SourceMod базу с алиасом `donutmatch`.

## Установка

1. Скопируйте `donut_match.smx` в `addons/sourcemod/plugins/`.
2. Скопируйте `scripting/translations/donut_match.phrases.txt` в `addons/sourcemod/translations/`.
3. Убедитесь, что MapChooser загружен, затем загрузите DonutMatch или перезапустите сервер.
4. Плагин создаёт конфигурацию `cfg/donutmatch/donutmatch.cfg` через `AutoExecConfig`. Остальные игровые конфиги должны находиться в `cfg/donutmatch/`.

Плагин применяет следующие конфиги в соответствующих фазах: `donut_server_start.cfg`, `donut_warmup.cfg`, `donut_mix_start.cfg`, `donut_war_start.cfg`, `donut_mix_overtime_start.cfg`, `donut_war_overtime_start.cfg`, `donut_half_time.cfg`, `donut_mix_end.cfg`, `donut_war_end.cfg`. Отсутствующие конфиги не заменяют обязательные файлы SourceMod, но серверу следует предоставить настройки, нужные для выбранного формата игры.

## Режимы матча

### Mix

Игроки собираются в ReadySystem. Когда набран требуемый состав, начинается этап выбора капитанов. Игроки могут самостоятельно занять стороны T и CT в течение `donut_captain_pick_time`; по окончании таймера недостающие капитаны назначаются автоматически. Затем начинается ножевой раунд. Победитель получает выбор стороны, после чего капитаны по очереди набирают команды из кандидатов. Невыбранные игроки остаются в спектаторах и могут ждать свободного места. После готовности составов начинается отсчёт и выполняются рестарты перед Live.

Во время Live запасной может предложить свою кандидатуру на замену командой `!ask` / `sm_ask`; игрок из спектаторов принимает или отклоняет предложение. Если игрок выходит, плагин обрабатывает свободное место, замену и, согласно настройкам, временный бан. При нехватке состава работает `donut_too_few_delay`.

### War

Команды заранее распределены по T и CT. Капитан может вызвать ножевой раунд командой `!knife` / `sm_knife`, а победитель выбирает сторону продолжения. Команда `!stay` / `sm_stay` позволяет капитану начать матч без ножевого раунда. Для серий доступны BO1, BO3 и BO5: карты выбираются из `donut_map_pool` в ходе veto, а состояние серии и победы на картах доступны через API.

### Половины и овертайм

Число раундов основного времени задаёт `donut_rounds_per_half`. После смены сторон применяется общий для режимов `donut_halftime_delay`, затем выполняются рестарты. Если включено `donut_preserve_halftime_score`, плагин восстанавливает счёт команд и статистику игроков после рестартов.

`donut_overtime_mode` определяет поведение при ничьей: овертайм выключен, запускается голосование или начинается принудительно. Число раундов за сторону задаёт `donut_default_overtime_rounds` (минимум 3). Команды меняются сторонами после половины блока; при равном счёте блок повторяется.

## Игровые команды

Команды `sm_*` также доступны в чате с префиксом `!` (например, `!ready`).

| Команда | Назначение |
| --- | --- |
| `sm_ready`, `sm_r` | Изменить готовность игрока в ReadySystem. |
| `sm_info` | Посмотреть готовность игроков во время ReadySystem. |
| `sm_score`, `sm_scores` | Показать текущий счёт или результат последнего матча. |
| `sm_lastscore` | Показать подробный результат последнего матча. |
| `sm_teamname <название>` | Капитану изменить название своей команды в разрешённом состоянии. |
| `sm_money` | Показать деньги игроков своей команды во время Live. |
| `sm_pause` | Запросить тактическую паузу, если она включена и у команды остались паузы. |
| `sm_votestop` | Подать голос за остановку матча. |
| `sm_knife` | В War вызвать ножевой раунд (капитан). |
| `sm_stay` | В War начать матч без ножевого раунда (капитан). |
| `sm_ask` | Игрок состава Mix открывает предложение замены. |

Во время драфта, ножевых раундов и матча плагин может блокировать команды, перечисленные в `donut_blocked_commands`. Он также ограничивает смену команды и некоторые покупки в подготовительных фазах.

## Администрирование

Доступ к перечисленным административным командам и меню требует флаг **Z** (`ADMFLAG_ROOT`). В меню SourceMod пункт DonutMatch находится в разделе **Управление сервером**.

| Команда | Назначение |
| --- | --- |
| `sm_forcematch` | Принудительно запустить матч без проверки готовности состава и без ножевого раунда/выбора стороны. |
| `sm_donut_forceallready` | Отметить игроков готовыми. |
| `sm_donut_forceallunready` | Снять готовность игроков. |
| `sm_donut_debug` | Вывести диагностическое состояние матча в консоль администратора. |
| `sm_forcevote` | Запустить голосование SourceMod за карту; требуется флаг смены карты. |

В админ-меню доступны переключение запуска/остановки, выбор Mix/War, изменение размера состава и вывод отладки.

## ConVar

Значения по умолчанию и описания ниже соответствуют регистрации ConVar в исходнике. Описания ConVar в самом плагине содержат русский и английский текст.

| ConVar | По умолчанию | Назначение |
| --- | ---: | --- |
| `donut_mode` | `1` | Режим: `1` Mix, `2` War. |
| `donut_allow_bots` | `0` | Разрешить ботам оставаться на сервере. Боты не входят в состав матча. |
| `donut_players_per_side` | `5` | Игроков в каждой команде, от 1 до 5. |
| `donut_restart_delay` | `3.5` | Задержка перед стартом матча и перед рестартом в начале овертайма. |
| `donut_auto_ready` | `0` | Автоматически отмечать новых игроков готовыми. |
| `donut_draft_pick_time` | `10` | Время на выбор игрока капитаном в секундах; `-1` отключает автовыбор, `0` выбирает сразу. |
| `donut_captain_pick_time` | `10` | Время на самостоятельный выбор капитанов в секундах; `-1` отключает таймер и автоназначение, `0` назначает капитанов сразу. |
| `donut_captains_no_self_join` | `0` | Запретить игрокам самостоятельно выбираться в капитаны. При `1` капитаны назначаются автоматически по таймеру. Не используйте вместе с `donut_captain_pick_time -1`, иначе автоматического назначения не будет. |
| `donut_sub_time` | `10` | Время на ответ по предложению замены, 5–30 секунд. |
| `donut_auto_record` | `1` | Автоматически записывать SourceTV-демо матчей. |
| `donut_demo_path` | `demos` | Каталог демо относительно каталога игры. |
| `donut_demo_keep_days` | `5` | Срок хранения демо в днях; `0` отключает очистку. |
| `donut_default_map` | `de_dust2` | Карта для пустого сервера. |
| `donut_default_map_timer` | `40` | Через сколько секунд пустой сервер сменит карту; `0` отключает таймер. |
| `donut_log_matches` | `1` | Записывать события матча в JSONL. |
| `donut_database_enabled` | `0` | Сохранять результаты в SourceMod-БД с алиасом `donutmatch`. |
| `donut_block_warmup_grenades` | `1` | Блокировать гранаты, autobuy и rebuy до Live. |
| `donut_round_money` | `1` | Показывать деньги команды игроку после его появления в Live. |
| `donut_death_damage` | `1` | Показывать игроку отчёт о нанесённом и полученном уроне после смерти и в конце раунда для выживших. |
| `donut_preserve_halftime_score` | `1` | Сохранять счёт команд и статистику игроков при смене сторон. |
| `donut_overtime_mode` | `2` | Овертайм: `0` выключен, `1` голосование, `2` принудительно. |
| `donut_rounds_per_half` | `15` | Число раундов за сторону в основном времени. |
| `donut_default_overtime_rounds` | `3` | Число раундов за сторону в блоке овертайма; минимум 3. |
| `donut_ready_timer` | `20` | Время подтверждения готовности в Mix; неготовый игрок будет кикнут. `0` отключает кик. |
| `donut_afk_time` | `120` | Время бездействия до отметки AFK; `0` выключает проверку. |
| `donut_afk_window` | `0` | Учитывать сигнал свёрнутого окна игры; он должен держаться 5 секунд. |
| `donut_ban_in` | `0` | Время на переподключение после выхода из Live до бана; `0` отключает баны. |
| `donut_ban_time` | `1440` | Длительность бана в минутах; `0` означает постоянный бан. |
| `donut_ban_allow_replace` | `1` | Не банить вышедшего, если его место занял запасной. |
| `donut_ban_all_reasons` | `0` | Банить при любом отключении, включая тайм-аут и кик; при `0` учитывается добровольный выход. |
| `donut_blocked_commands` | `kill,explode` | Список блокируемых игровых команд через запятую. |
| `donut_too_few_delay` | `15` | Время на восстановление минимального состава перед остановкой матча; `0` отключает остановку. |
| `donut_votestop_ratio` | `0.60` | Доля голосов для остановки матча; `0` отключает голосование. |
| `donut_log_level` | `1` | Уровень журнала: `0` Debug, `1` Info, `2` Warn, `3` Error. |
| `donut_map_pool` | См. исходник | Пул карт для War-серий, названия через запятую. Для veto нужны минимум 7 допустимых уникальных карт. |
| `donut_pause_enabled` | `0` | Разрешить тактические паузы. |
| `donut_pause_duration` | `30` | Длительность тактической паузы в секундах. |
| `donut_pause_limit` | `4` | Максимум тактических пауз на команду за матч. |
| `donut_warmup_spawn_money` | `16000` | Деньги игроку при каждом появлении во время разминки. |
| `donut_halftime_delay` | `7.0` | Задержка перед тройным рестартом после смены сторон во всех режимах. |

ConVar `donut_map_pool` по умолчанию содержит: `de_dust2_ob,de_inferno_ob,de_mirage_csgo_v2,de_nuke_csgo,de_overpass_csgo,de_vertigo_csgo_v34_fix,de_cache_csgo`. Проверьте наличие этих карт на сервере или задайте собственный пул.

## Конфиги матча

Плагин применяет конфиги из `cfg/donutmatch/`:

| Файл | Когда применяется |
| --- | --- |
| `donut_server_start.cfg` | При запуске плагина. |
| `donut_warmup.cfg` | Во время разминки. |
| `donut_mix_start.cfg` | Перед стартом Mix. |
| `donut_war_start.cfg` | Перед стартом War. |
| `donut_mix_overtime_start.cfg` | При запуске овертайма Mix. |
| `donut_war_overtime_start.cfg` | При запуске овертайма War. |
| `donut_half_time.cfg` | При смене сторон. |
| `donut_mix_end.cfg` | При завершении Mix. |
| `donut_war_end.cfg` | При завершении War. |

`donut_halftime_delay` задаёт задержку перед рестартами после смены сторон. Таймеры старта и этапов матча также управляются плагином.

## Журналы, база и демо

- JSONL-файлы событий сохраняются в `addons/sourcemod/logs/donutmatch/` при `donut_log_matches 1`. Порог подробности задаёт `donut_log_level`.
- Для сохранения итогов в базу включите `donut_database_enabled 1` и добавьте подключение с именем `donutmatch` в конфигурацию баз SourceMod.
- Демо записываются командой SourceTV в `donut_demo_path`. Для работы записи нужны `donut_auto_record 1` и `tv_enable 1`. Имя содержит режим, дату/время и карту.
- Старые файлы демо удаляются по `donut_demo_keep_days`; очистка запускается периодически.

## API для других плагинов

Публичный include находится в `scripting/include/donutmatch.inc`. Плагин экспортирует библиотеку `donutmatch`; API построен на methodmap. Вызовы управления проверяют допустимость действия и возвращают результат там, где это предусмотрено сигнатурой. Внешний плагин должен сам проверять права пользователя перед вызовом управляющих методов.

### Methodmap `DonutMatch`

**Состояние и управление:** `IsLive`, `State`, `Mode`, `Start`, `ConfigureMatch`, `SetMode`, `SetPlayersPerSide`, `StartKnifeRound`, `Stop`, `SwapTeams`, `CanStart`, `SetReadyHintEnabled`.

**Состав, команды и счёт:** `PlayersPerSide`, `LivePlayers`, `IsPlayerInMatch`, `Captain`, `TeamScore`, `TeamPlayers`, `QueuedPlayers`, `OpenSlots`, `MissingPlayersToStart`, `GetScore`, `TeamName`, `SetTeamName`.

**Раунды и овертайм:** `MaxRounds`, `RoundsPerHalf`, `SetRoundsPerHalf`, `HalftimeScore`, `StartOvertime`, `GetOvertimeVote`.

**Паузы и журнал:** `IsPaused`, `IsPausePending`, `SetPaused`, `LogEvent`, `DatabaseStatus`.

**Результат последнего матча:** `HasLastMatch`, `LastMatchMode`, `GetLastMatchScore`, `LastTeamName`, `LastWarMatchFormat`.

**War-серии и veto:** `WarMatchFormat`, `WarSeriesMode`, `IsWarSeriesActive`, `WarSeriesWins`, `WarSeriesMapsToWin`, `WarSeriesMapIndex`, `CurrentWarVetoAction`, `CurrentWarVetoTeam`, `CurrentWarVetoCaptain`, `GetWarVetoProgress`, `WarSeriesMapPool`, `WarSeriesAvailableMaps`, `WarSeriesBannedMaps`, `WarSeriesPickedMaps`, `WarSeriesMaps`, `SetWarSeriesMode`, `SetWarSeriesMapPool`, `SetWarSeriesMapOrder`, `WarSeriesSide`, `ChooseWarVetoMap`.

### Methodmap `MatchPlayer`

`IsValid`, `IsReady`, `SetReady`, `IsInRoster`, `IsCaptain`, `Team`, `Frags`, `Deaths`, `AssignToTeam`, `MoveToTeam`, `RemoveFromRoster`, `UserId`, `AuthId`, `Name`, `IsAlive`, `Money`, `DamageTo`, `HitsTo`, `PendingSubstituteRequester`, `PendingSubstituteTarget`, `AskForSubstitute`.

Объект `MatchPlayer` привязан к UserID, поэтому после отключения игрока он не начнёт ссылаться на другого игрока, занявшего тот же слот. `MoveToTeam` управляет участниками War в разрешённых состояниях; во время Live/Overtime нельзя переводить игрока в наблюдатели, менять сторону капитана или занимать место, не освободившееся в активной серии. Для смены сторон всего матча используйте `DonutMatch.SwapTeams()`.

### Methodmap `MatchDraft`

`IsActive`, `CandidateCount`, `CurrentPicker`, `Candidates`, `ForcePick`, `Finish`, `ChooseSide`.

### Форварды

Доступные форварды:

```text
DonutMatch_OnPlayerReady, DonutMatch_OnPlayerAFK
DonutMatch_OnPauseChanged, DonutMatch_OnPauseRequested
DonutMatch_OnRoundScore, DonutMatch_OnScoreChanged
DonutMatch_OnMatchStart, DonutMatch_OnMatchEnd, DonutMatch_OnMatchReset
DonutMatch_OnHalfTime, DonutMatch_OnMatchHalfTime, DonutMatch_OnTeamsSwapped
DonutMatch_OnRoundsPerHalfChanged, DonutMatch_OnRestartsCompleted
DonutMatch_OnOvertime, DonutMatch_OnOvertimeVoteFinished
DonutMatch_OnPlayerReplacePre, DonutMatch_OnPlayerReplacePost
DonutMatch_OnStateChanged, DonutMatch_OnRosterChanged, DonutMatch_OnTeamNameChanged
DonutMatch_OnDraftPick, DonutMatch_OnLogEvent, DonutMatch_OnDatabaseResultSaved
DonutMatch_OnWarSeriesStart, DonutMatch_OnWarVetoChoice
DonutMatch_OnWarSeriesVetoComplete, DonutMatch_OnWarSeriesMapEnd
DonutMatch_OnWarSeriesEnd
```

Полные параметры, порядок вызова и форматы массивов данных описаны комментариями в `donutmatch.inc`.

Для необязательной интеграции include позволяет объявить natives optional; проверьте наличие библиотеки перед использованием API. Вспомогательные функции `DonutMatch_ParseMatchStartData` и `DonutMatch_ParseMatchEndData` разбирают массивы форвардов начала и завершения матча.

## Переводы

Игровые сообщения загружаются из `translations/donut_match.phrases.txt`. Файл содержит русские и английские фразы; язык игрока выбирается настройками SourceMod. Чтобы изменить формулировки или добавить язык, редактируйте файл переводов, сохраняя соответствие ключей и секций языков.

---

**DonutMatch** · War & Mix system for Counter-Strike: Source  
Автор: [phenom](https://t.me/phenom1337)
