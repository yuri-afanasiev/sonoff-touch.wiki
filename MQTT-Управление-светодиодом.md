## Запрос
`/led`

## Параметры 
- status 0 - OFF 1 - ON

## Например


## (Уровень устройства)
- Состояние светодиода не сохраняется при перезагрузке
#### Включение
`Topic /home/room1/switch/sonoff-touch/led `
`Message  {"status":"1"}`

#### Ответ
`Topic /home/room1/switch/sonoff-touch/led/status `
`Message  {"status":"1","activated":"2"}`

#### Выключение 
`Topic /home/room1/switch/sonoff-touch/led `
`Message  {"status":"0"}`

#### Ответ
`Topic /home/room1/switch/sonoff-touch/led/status `
`Message  {"status":"0","activated":"2"}`

## (Уровень комнаты)
- На команды реагируют все выключатели которые находятся в комнате
#### Включение
`Topic /home/room1/sonoff-touch/led `
 
`Message  {"status":"1"}`

#### Ответ 
`Topic /home/room1/switch/sonoff-touch/led/status`

`Message  {"status":"1","activated":"2"} `

#### Выключение 
`Topic /home/room1/sonoff-touch/led`    
 
`Message  {"status":"0"}`
#### Ответ
`Topic /home/room1/switch/sonoff-touch/led/status`
	
`Message  {"status":"0","activated":"2"} `

## (Уровень дома)
- На команды реагируют все выключатели которые находятся в доме


#### Включение
` Topic /home/sonoff-touch/led `

` Message  {"status":"1"} `

#### Ответ
` Topic /home/room1/switch/sonoff-touch/led/status `

` Message  {"status":"1","activated":"2"} `

#### Выключение
`Topic /home/sonoff-touch/led `
         
`Message  {"status":"0"} `

#### Ответ
`Topic /home/room1/switch/sonoff-touch/led/status `

`Message  {"status":"0","activated":"2"} `

 