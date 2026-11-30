Скачиваем прошивку. Обычно прошивки распространяются в файле с расширением ".bin".  

Для извлечения файловой системы из файла прошивки используем утилиту **binwalk**.  
```
binwalk -eM <file.bin>
```
ИЛИ можно воспользоваться утилитой **dd** и **cpio**:  
```
dd if=file.bin skip=<number> bs=1 of=kernel.lzma // <number> - цыфра, означает начало "LZMA compressed data" секции.

Извлекаем LZMA архив:
unlzma kernel.lzma

После извлечения получим файл типа "data".
Извлекаем данные с помощтю утилиты "dd". После извлечения получим архив cpio.

Извлекаем архив cpio:
cpio -idm --no-absolute -filenames <archive>
```
