## Запрос
`/reset`
### Например
### (Уровень устройства)
` Topic /home/room1/switch/sonoff-touch/reset   `                  

#### (Уровень комнаты)
`Topic /home/room1/sonoff-touch/reset`

#### (Уровень дома)
- Перезагружаются устройства только sonoff-touch

`Topic /home/sonoff-touch/reset`

#### Ответ 
` Topic /home/room1/switch/sonoff-touch/reset/status`

` Message {"status":"1"}`
