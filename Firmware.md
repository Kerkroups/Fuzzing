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

Перед дизассамблированием можно сперва выполнить поиск интересных строк или других значений с помощью утилиты **strings**.  

Если бинарник "Dynamically linked" или "Stripped", то сперва нужно загрузить (найти) таблицу символов бинарника:  
```
objdump -T <file>
```
В Ghidra функции из динамических библиотек будут находиться в директории **<EXTERNAL>**. Чтобы показать список функций, кто вызывает интересующую функцию нужно выполнить действия: **References -> Show References to <func_name>**.  

**Из интересного**:  
 - Директория www;
 - Бинарник сервера (например httpd);
 - Файлы динамических страниц (ASP, JSP, etc.);
 - **hsearch_r** - функция получает HTTP параметры из GET запроса. В IDA отображается как WebsGetVar.

**Эмуляция устройства с прошивкой**:  
```
qemu-system-arm -M virt-2.9 - kernel arm-image -no-reboot -nographic -device virtio-net-pci -netdev iser,id=net1,hostfwd=tcp::8080-:80 -device virtio-net-pci,netdev=net1 -append "root=/dev/vda"
```
