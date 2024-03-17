## Вариант с заглушкой 


![image](https://github.com/EveryoneNoone/AllRoadsLeadToRome/assets/21961404/daf8bec2-f194-4c4a-a0b0-9f939366c58e)

### Объяснение процесса:
1. Заказчик инициирует запрос на расчет маршрута через API Gateway.
2. API Gateway перенаправляет этот запрос в Geolocation Service.
3. Geolocation Service выполняет асинхронный запрос к внешнему API провайдера услуг навигации (External Navigation API) для получения данных о маршруте.
4. External Navigation API обрабатывает запрос, выполняет необходимые расчеты и асинхронно возвращает данные маршрута обратно в Geolocation Service.
5. Geolocation Service сохраняет полученные данные о маршруте в PostgreSQL DB для дальнейшего использования или анализа.6. 
6. После успешного сохранения данных в базе, Geolocation Service отправляет информацию о рассчитанном маршруте обратно через API Gateway к Заказчику.
