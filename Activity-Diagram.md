# Алгоритм выдачи рекомендаций (Activity Diagram)

На данной диаграмме отражен процесс формирования рекомендаций. Алгоритм учитывает как динамические правила (управляемые менеджером), так и статические правила (зашитые в код согласно ТЗ-1).

```mermaid
flowchart TD
    Start([Запрос на получение рекомендаций<br/>от API или Telegram-бота]) --> CheckCache{Данные есть<br/>в кеше?}
    
    CheckCache -- Да --> ReturnCache[Вернуть рекомендации из кеша] --> End([Конец])
    
    CheckCache -- Нет --> LoadDynamic[Загрузить динамические правила из БД]
    LoadDynamic --> ApplyDynamic[Применить динамические правила]
    
    ApplyDynamic --> ApplyStatic[Применить статические правила<br/>из первого ТЗ]
    
    ApplyStatic --> Filter[Отфильтровать и сформировать<br/>итоговый список]
    
    Filter --> SaveCache[Сохранить результат в Redis]
    
    SaveCache --> UpdateStats[Обновить статистику запросов]
    
    UpdateStats --> ReturnResult[Вернуть рекомендации клиенту]
    
    ReturnResult --> End