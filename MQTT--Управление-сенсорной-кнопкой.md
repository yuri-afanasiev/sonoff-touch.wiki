- Сенсор можно выключить и тогда он не будет реагировать на прикосновения
- Состояние сенсора не сохраняется при перезагрузке 

## Нажатие на сенсорную поверхность при подключенном mqtt
#### Включение  
` Topic /home/room1/switch/sonoff-touch/relay/status`

`Message  {"status":"1","activated":"0"} `
#### Выключение
` Topic /home/room1/switch/sonoff-touch/relay/status`  

`Message  {"status":"0","activated":"0"}`

## Управление сенсорной кнопкой
## Запрос
`/button`

## Параметры 
- status 0 - OFF 1 - ON

## Например
### (Уровень устройства)
#### Включение 
``` Topic /home/room1/switch/sonoff-touch/button ```

``` Message {"status":"1"} ```

#### Ответ
``` Topic /home/room1/switch/sonoff-touch/button/status ```
   
``` Message {"status":"1","activated":"2"} ```

#### Выключение
``` Topic /home/room1/switch/sonoff-touch/button  ```    

``` Message {"status":"0"} ```

#### Ответ
``` Topic /home/room1/switch/sonoff-touch/button/status  ```

``` Message {"status":"0","activated":"2"} ```

### (Уровень комнаты)
#### Включение 
``` Topic /home/room1/sonoff-touch/button ``` 
  
``` Message {"status":"1"} ```

#### Ответ
``` Topic /home/room1/switch/sonoff-touch/button/status ```

``` Message {"status":"1","activated":"2"} ```

#### Выключение 
``` Topic /home/room1/sonoff-touch/button ```     

``` Message {"status":"0"} ```

#### Ответ 
``` Topic /home/room1/switch/sonoff-touch/button/status ``` 
  
``` Message {"status":"0","activated":"2"} ```

###  (Уровень дома)
#### Включение 
```Topic /home/sonoff-touch/button ``` 
  
``` Message {"status":"1"}```

#### Ответ 
``` Topic /home/room1/switch/sonoff-touch/button/status ``` 

``` Message {"status":"1","activated":"2"} ```

#### Выключение
` Topic /home/sonoff-touch/button  `

``` Message {"status":"0"} ```

#### Ответ 
` Topic /home/room1/switch/sonoff-touch/button/status  `

` Message {"status":"0","activated":"2"} `
