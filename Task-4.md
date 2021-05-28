# Welcome to the mipt-build-systems wiki!


## Task 4

### Task description:

https://github.com/magdasta/instagram-7.7.-decompiled-/blob/master/assets/filters/lo_fi/map.png

Это разрешение размером 3x256, это преобразование входной фотографии.
Необходимо сделать две вещи:
Используя OpenCV, загрузить изображение из файла
Для каждого пикселя, необходимо перевести красный цвет в значение пикселя в первой строке, зеленого - во второй, синего - в третьей
После этого напишите кодогенерацию этого массива, чтобы использовать этот массив из g++
Сравните времена работы этих подходов

Кодогенерация должна быть сделана через CMake.

### Notes:
There is a cat image included in this repository as an example of this stuff actually working. Here is the [source image](https://github.com/klimarissa17/mipt-build-systems/blob/main/task4/cat.jpg) and [here](https://github.com/klimarissa17/mipt-build-systems/tree/main/task4/res) you can find its transformed versions.


### How to build:

You'll need to specify path to the image you want to be transformed. 

**IMPORTANT!!!!**
The codegen way requires your transformation matrix to be located in the source directory and be named 'map.png' (as it does in this repository). If you want to relocate or rename it, you have to edit the following part in the CMakeLists.txt: 

```
add_custom_command(
     COMMAND ${PYTHON3_EXECUTABLE} ${source_dir}/gen_matrix.py ${source_dir}/map.png ${CMAKE_CURRENT_BINARY_DIR}/matrix.h
     OUTPUT  "${CMAKE_CURRENT_BINARY_DIR}/matrix.h"
)   

```


You'll need to replace `${source_dir}/map.png` with the new path to you matrix file.

For the no-codegen way, you must specify the path to the matrix explicitly as the 2nd argument.

You can also specify the output path in the last argument -- it's optional. If the last argument was not provided, the outputs are created in the current working directory.


So the build process itself looks like this:

```
mrdir bld && cd bld 
cmake ..
make
./with_codegen path/to/img [path/to/res]
./no_codegen path/to/img path/to/matrix [path/to/res]
```


That's it. Enjoy your lo-fi pictures.
