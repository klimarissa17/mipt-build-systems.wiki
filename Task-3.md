## Task 3 

### Task description: 
Есть имеющийся проект на CMake, необходимо сделать этот проект cross-компилируемым!

Предыстория
Представим себе, что у нас есть небольшая плата, которая имеет arm-архитектуру, но собирать сложные библиотеки на плате - плохая затея. Поэтому на машину (ноутбук, персональный ноутбук) ставится Toolchain для сборки и Sysroot для эмуляции arm-архитектуры.

Вашей целью является адаптировать имеющийся CMake-проект под сборку для arm-архитектуры.

Сценарий исполнения:
* Собирается проект с указанием пути к Toolchain
* Готовится набор библиотек/хедеров/исполняемых файлов для переноса на машину под arm-архитектурой
* Файлы переносятся на плату (делается проверяющей системой автоматически)
* На плате собирается еще один проект, который подключает хедеры/библиотеки из предыдущего пункта

Алгоритм действия
1. Клонируйте репозиторий: https://github.com/akhtyamovpavel/TechProgSimpleLibrary (он собирается под Linux и Mac спокойно)
 В нем есть две цели: Main и MainLib, которые необходимо и запустить под ARM архитектурой!
2. Скачайте тулчейн по ссылке отсюда: https://releases.linaro.org/components/toolchain/binaries/latest-7/arm-linux-gnueabihf/gcc-linaro-7.5.0-2019.12-i686_arm-linux-gnueabihf.tar.xz 
3. Научитесь добавлять скачанный компилятор для сборки CMake (см. раздел “Параметры запуска сборки проекта”)
4. Скачайте sysroot для проверки проекта: http://releases.linaro.org/components/toolchain/binaries/7.5-2019.12/armv8l-linux-gnueabihf/sysroot-glibc-linaro-2.25-2019.12-armv8l-linux-gnueabihf.tar.xz
5. Скачайте QEMU для виртуализации запуска программ (можно подставить через apt-get). Пользователям mac-а советуется поставить виртуальную машину для выполнения заданий
6. Для тестирования задания можно использовать команду: qemu-arm -L <path/to/sysroot> <path/to/executable>
7. Однако если пункт 6 у вас работает, то это не значит, что будет работать в любом месте и на любой архитектуре. Для дистрибуции пакетов необходимо выполнять команду make install, поддержку которой вам необходимо будет реализовать. Запускаться код будет на другой машине через Main.
8. После выполнения команды make install вы обнаружите, что у вас не хватает путей к библиотекам, необходимо исправить эту проблему: ключевое слово для гугла - rpath. Тестирующая система запускает на другой машине (с ARM-архитектурой) файл MainLib с определенным путем, куда именно должен быть положен MainLib - можно посмотреть в оригинальном CMakeLists.txt или во втором задании
9. Если вы прошли пункт 8, то необходимо правильно прописать опции установки. На машине с arm-архитектурой будет производиться сборка cmake-проекта, который знает о том, что файлы для сборки проекта лежит в определенной папке. Ваша цель - правильно указать параметры, чтобы сборка прошла успешно! Если получится - вы получаете полный балл за задание!


### How to build: 

**REQUIREMENTS:**

The following build script assumes you have sysroot and toolchain from the links above stored in directories named 'sysroot' and 'toolchain' accordingly in the same directory with the TechProgSimpleLibrary repo (as on the scheme below):
```
--> big_dir 
----> big_dir/sysroot
----> big_dir/toolchain
----> big_dir/TechProgSimpleLibrary
-------> big_dir/TechProgSimpleLibrary/CMakeLists.txt
-------> big_dir/TechProgSimpleLibrary/Toolchain.cmake
-------> big_dir/TechProgSimpleLibrary/sources_and_some_other_stuff
```

Then, your build script will hopefully look like that: 

```
mkdir bld && cd bld
cmake .. -DCMAKE_TOOLCHAIN_FILE=../Toolchain.cmake
make 
make install
```

