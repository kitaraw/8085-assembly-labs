# Лабораторные работы по ассемблеру I8085

Небольшой набор учебных программ для процессора Intel 8085 и ассемблера ASM85. В репозитории сохранены исходники двух вариантов операции сложения и результаты ассемблирования: листинги `.LST` и Intel HEX-файлы `.HEX`.

## Задание

Изучить последовательность выполнения простой программы I8085: загрузить два однобайтных операнда из памяти, сложить их и записать результат в память. Подготовить исходный модуль ASM85, получить машинный код и проверить листинг.

Вариант `ProcADD` использует адреса `3A26h` и `3A27h`; результат записывается в `3A27h`. Вариант `nikita` использует адреса `0800h` и `0801h`; результат записывается в `0802h`.

## Состав

| Путь | Назначение |
| --- | --- |
| [`programs/ProcADD.asm`](programs/ProcADD.asm) | Сложение значения по `3A26h` со значением по `3A27h` |
| [`programs/nikita.asm`](programs/nikita.asm) | Сложение значений по `0800h` и `0801h` |
| [`results/PROCADD.LST`](results/PROCADD.LST) | Листинг ASM85: 11 байт, ошибок нет |
| [`results/NIKITA.LST`](results/NIKITA.LST) | Листинг ASM85: 11 байт, ошибок нет |
| `results/*.HEX` | Intel HEX для загрузки в симулятор |

## Как выполняется программа

1. `LDA` загружает первый операнд в аккумулятор.
2. `MOV B,A` сохраняет его в регистре `B`.
3. Второй `LDA` загружает второй операнд.
4. `ADD B` складывает аккумулятор с регистром `B`.
5. `STA` записывает результат в указанную ячейку памяти.

Формат результата — восьмиразрядное значение; перенос сохраняется во флаге Carry процессора.

## Сборка

Для повторной сборки нужен совместимый комплект ASM85 и XLINK. Исполняемые файлы в репозиторий не добавляются.

```bat
asm85.exe ProcADD.asm ProcADD.lst ProcADD.obj
xlink.exe -c8085 ProcADD.obj -o ProcADD.hex
```

Для `nikita.asm` команды выполняются аналогично. Полученные листинги и HEX-файлы оставлены в `results/` как проверяемый результат учебной работы.

## English

Small Intel 8085 assembly exercises. Each program loads two one-byte operands from memory, adds them, and stores the result. The repository contains source code, assembler listings, and Intel HEX output; the original word-processing report is not required to build or understand the examples.
