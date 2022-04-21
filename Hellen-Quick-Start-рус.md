Hellen One - набор повторно используемых модулей плюс скрипты склеивания gerber файлов. Готовая плата получается из платы-скелета "фрейма" и модулей.

Чаще всего KiCAD 6, самая важная папка - https://github.com/andreika-git/hellen-one/tree/master/kicad

## Важные мысли

Смотреть на примеры :)

У модулей есть версии, версии всегда нужно брать самые новые

Модули бывают однослойные (power5, power12) и двухслойные (mcu, input, ouptut, wbo, vr-discrete, st-link). В двухслойных модулях есть переходные отверстия, о которых не знают футпринты - так что средние слои двухслойных модулей тоже нельзя трогать.

Внутри модулей бывают пады конфигурации - input, wbo.


## Примеры

Список существующий плат:

https://github.com/rusefi/alphax-4chan

https://github.com/rusefi/alphax-2chan

https://github.com/rusefi/hellen154hyundai

https://github.com/rusefi/hellen121vag

