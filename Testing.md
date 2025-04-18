# Тестирование приложения Memory Game

[Home](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/wiki)        
[Функциональные требования](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/wiki/Functional-requirements)  
[Спецификация](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/wiki/Specification)  
[Диаграмма файлов приложения](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/wiki/File-diagram)   
[Схема базы данных](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/wiki/Database-scheme)          
[Презентация проекта](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/wiki/Project-Presentation)     
[Тестирование](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/wiki/Testing)

## Описание

Проект включает в себя набор unit и UI тестов для Android приложения Memory Game. Основная цель тестов — проверка корректности работы различных функциональных компонентов приложения, таких как игровое поле, навигация, настройки, статистика, база данных.

## Покрытие тестами

Покрытие тестами составляет 100%, что гарантирует высокую надёжность и устойчивость приложения.

![coverage](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/blob/doc/imgs/image_2025-04-16_10-19-57.png?raw=true)

![coverage](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/blob/doc/imgs/image_2025-04-16_10-45-27%20(2).png?raw=true)

![coverage](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/blob/doc/imgs/image_2025-04-16_10-45-27%20(3).png?raw=true)

![coverage](https://github.com/fpmi-pmvs2025/pmvs12b-lab8-capricorn/blob/doc/imgs/image_2025-04-16_10-45-27.png?raw=true)

## Примечание

Было уделено больше внимания UI тестам. Это позволяет более детально проверить взаимодействие пользователя с интерфейсом и обеспечить стабильную работу приложения.

## Содержание
- [ConfigurationScreenTest](#ConfigurationScreenTest)
- [MainScreenTest](#MainScreenTest)
- [NavigationTest](#NavigationTest)
- [PlayScreenTest](#PlayScreenTest)
- [SettingsScreenTest](#SettingsScreenTest)
- [StatsScreenTest](#StatsScreenTest)
- [ApiDependentTest](#ApiDependentTest)

## ConfigurationScreenTest

Файл: `ConfigurationScreenTest.kt`

Тестирует функционал конфигурации игры

## MainScreenTest

Файл: `MainScreenTest.swift`

Тестирует функционал главного экрана

## NavigationTest

Файл: `NavigationTest.swift`

Тестирует навигацию

## PlayScreenTest

Файл: `PlayScreenTest.swift`

Тестирует игру

## SettingsScreenTest

Файл: `SettingsScreenTest.swift`

Тестирует смену темы

## StatsScreenTest

Файл: `StatsScreenTest.swift`

Тестирует экран статистики

## ApiDependentTest

Файл: `ApiDependentTest.swift`

Тестирует связь с API