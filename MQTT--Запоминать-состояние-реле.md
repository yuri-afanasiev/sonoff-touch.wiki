## Запрос
`/save_state`

### Параметры
Version 1.0
- save_state 0-off 1-on

Version 2.0
- status 0-off 1-on
## Например

#### Запрос Version 2.0
`Topic /home/room1/switch/sonoff-touch/save_state ` 
 
Включение Message  `{"status":"1"}`

Выключение Message `{"status":"0"}`
      
#### Ответ
` Topic /home/room1/switch/sonoff-touch/save_state/status `  

Включение Message  `{"status":"1"}`

Выключение Message  `{"status":"0"}`