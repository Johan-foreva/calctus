# Calctus

Calctus (カルクタス) — калькулятор для Windows, разработанный для инженеров.

![Screen Shot](img/ss.png)

----

## Загрузка

→ См. [релизы](https://github.com/shapoco/calctus/releases).

----

## Обзор

- Подсветка синтаксиса и автодополнение.
- В одном выражении можно использовать десятичные, шестнадцатеричные и двоичные числа.
- Поддерживаются приставки СИ, форматы даты и времени, представление цветов RGB и другие форматы.
- Историю формул можно редактировать: результаты вычислений пересчитываются автоматически.
- Встроенные константы и функции. Можно также определять собственные константы и функции.
- Численное решение уравнений методом Ньютона.

----

## Возможности

### Представления чисел

|Representation|Example|
|:--|--:|
|Decimal|`123`|
|Hexadecimal|`0x7b`, `0x7B`|
|Octadecimal|`0173`|
|Binary|`0b1111011`|
|SI Prefixed|`123k`, `456u`|
|Binary Prefixed|`123ki`, `456Mi`|
|Fraction|`2$3`|
|Character|`'A'`|
|String|`"ABC"`|
|Date Time|`#2022/34/56 12:34:56#`|
|Web Color|`#123`, `#112233`|
|Boolean|`true`, `false`|
|Array|`[1, 2, 3]`|

### Операторы

|Category|Symbol|Type|
|:--|:--|:--|
|Add, Sub, Mul, Div|`+`, `-`, `*`, `/`|`Decimal`|
|Integral Division|`//`|`Decimal`|
|Remainder|`%`|`Decimal`|
|Power|`^`|`Double`|
|Bit NOT|`~`|`Int64`|
|Bit AND|`&`|`Int64`|
|Bit OR|`\|`|`Int64`|
|XOR|`+\|`|`Int64`|
|Logical Shift|`<<`, `>>`|`Int64`|
|Arithmetic Shift|`<<<`, `>>>`|`Int64`|
|Bit/Part Select|`[ ]`, `[ : ]`|`Int64`|
|Compare|`>`, `>=`, `<`, `<=`, `==`, `!=`|`Decimal`|
|Logical NOT|`!`|`Boolean`|
|Logical AND|`&&`|`Boolean`|
|Logical OR|`\|\|`|`Boolean`|
|Conditional Operator|`? :`|`Boolean`|
|Range Operator|`..`, `..=`|`Array`|
|Arrow|`=>`|`Function`|

### Константы

|Symbol|Value|
|:--|--:|
|`PI`|`3.1415926535897932384626433833`|
|`E`|`2.7182818284590452353602874714`|
|`INT_MIN`|`-2,147,483,648`|
|`INT_MAX`|`2,147,483,647`|
|`UINT_MIN`|`0`|
|`UINT_MAX`|`4,294,967,295`|
|`LONG_MIN`|`-9,223,372,036,854,775,808`|
|`LONG_MAX`|`9,223,372,036,854,775,807`|
|`ULONG_MIN`|`0`|
|`ULONG_MAX`|`18,446,744,073,709,551,615`|
|`DECIMAL_MIN`|`-79,228,162,514,264,337,593,543,950,335`|
|`DECIMAL_MAX`|`79,228,162,514,264,337,593,543,950,335`|

Можно также использовать пользовательские константы. 

### Встроенные функции

Подробное описание см. в разделе [Встроенные функции](FUNCTIONS.md).

<!-- START_OF_BUILT_IN_FUNCTION_TABLE -->
В Calctus доступна 151 встроенная функция.

|Category|Functions|
|:--:|:--|
|Absolute/Sign|`abs(*x)`, `mag(x[]...)`, `sign(*x)`|
|Array|`aggregate(array,func)`, `all(array)`, `all(array,func)`, `any(array)`, `any(array,func)`, `concat(array0,array1)`, `contains(array,*val)`, `count(array,func)`, `except(array0,array1)`, `extend(array,func,count)`, `filter(array,func)`, `indexOf(array,*val)`, `intersect(array0,array1)`, `lastIndexOf(array,*val)`, `len(array)`, `map(array,func)`, `range(start,stop)`, `range(start,stop,step)`, `rangeInclusive(start,stop)`, `rangeInclusive(start,stop,step)`, `reverseArray(array)`, `sort(array)`, `sort(array,func)`, `union(array0,array1)`, `unique(array)`, `unique(array,func)`|
|Assertion|`assert(x)`|
|Bit/Byte Operation|`count1(*x)`, `pack(b,array[]...)`, `reverseBits(b,*x)`, `reverseBytes(b,*x)`, `rotateL(b,*x)`, `rotateL(b,n,*x)`, `rotateR(b,*x)`, `rotateR(b,n,*x)`, `swap2(*x)`, `swap4(*x)`, `swap8(*x)`, `swapNib(*x)`, `unpack(array,x)`, `unpack(b,n,x)`|
|Cast|`array(s)`, `rat(*x)`, `rat(*x,max)`, `real(*x)`, `str(array)`|
|Color|`hsl2rgb(h,s,l)`, `hsv2rgb(h,s,v)`, `pack565(x,y,z)`, `rgb(r,g,b)`, `rgb(*rgb)`, `rgb2hsl(*rgb)`, `rgb2hsv(*rgb)`, `rgb2yuv(r,g,b)`, `rgb2yuv(*rgb)`, `rgbFrom565(*rgb)`, `rgbTo565(*rgb)`, `unpack565(*x)`, `yuv2rgb(y,u,v)`, `yuv2rgb(*yuv)`|
|Date Time|`fromDays(*x)`, `fromHours(*x)`, `fromMinutes(*x)`, `fromSeconds(*x)`, `now()`, `toDays(*x)`, `toHours(*x)`, `toMinutes(*x)`, `toSeconds(*x)`|
|Encoding|`base64Dec(str)`, `base64DecBytes(str)`, `base64Enc(str)`, `base64EncBytes(bytes[]...)`, `urlDec(str)`, `urlEnc(str)`, `utf8Dec(bytes[]...)`, `utf8Enc(str)`|
|E Series|`esCeil(series,*x)`, `esFloor(series,*x)`, `esRatio(series,*x)`, `esRound(series,*x)`|
|Exponential|`clog10(*x)`, `clog2(*x)`, `exp(*x)`, `log(*x)`, `log10(*x)`, `log2(*x)`, `pow(*x,y)`, `sqrt(*x)`|
|Gcd/Lcm|`gcd(array...)`, `lcm(array...)`|
|Gray Code|`fromGray(*x)`, `toGray(*x)`|
|Min/Max|`max(array...)`, `min(array...)`|
|Parity/Ecc|`eccDec(b,ecc,x)`, `eccEnc(b,*x)`, `eccWidth(*b)`, `oddParity(*x)`, `xorReduce(*x)`|
|Plotting|`plot(func)`|
|Prime Number|`isPrime(*x)`, `prime(*x)`, `primeFact(*x)`|
|Random|`rand()`, `rand(min,max)`, `rand32()`, `rand64()`|
|Representaion|`bin(*x)`, `char(*x)`, `datetime(*x)`, `dec(*x)`, `hex(*x)`, `kibi(*x)`, `oct(*x)`, `si(*x)`|
|Rounding|`ceil(*x)`, `floor(*x)`, `round(*x)`, `trunc(*x)`|
|Solve|`solve(func)`, `solve(func,array)`, `solve(func,min,max)`|
|String|`endsWith(*s,key)`, `join(sep,array[]...)`, `replace(*s,old,new)`, `split(sep,s)`, `startsWith(*s,key)`, `toLower(*s)`, `toUpper(*s)`, `trim(*s)`, `trimEnd(*s)`, `trimStart(*s)`|
|Sum/Average|`ave(array...)`, `geoMean(array...)`, `harMean(array...)`, `invSum(array...)`, `sum(array...)`|
|Trigonometric|`acos(*x)`, `asin(*x)`, `atan(*x)`, `atan2(a,b)`, `cos(*x)`, `cosh(*x)`, `sin(*x)`, `sinh(*x)`, `tan(*x)`, `tanh(*x)`|
<!-- END_OF_BUILT_IN_FUNCTION_TABLE -->

### Переменные

Переменным можно присваивать значения с помощью знака равенства.

```c++
a = 2
b = 3
a * b // --> 6.
```

Поддерживается множественное присваивание в стиле JavaScript.

```c++
[a,b,c]=[10,20,30]
a // --> 10
b // --> 20
c // --> 30
```

### Пользовательские функции 

Пользовательские функции определяются с помощью ключевого слова `def`.

```c++
def f(x) = x^2
f(3) // --> 9.
```

### Лямбда-функции :new:

Поддерживается синтаксис лямбда-функций в стиле Rust.

```c++
f=(a,b)=>a*b
f(3,4) // --> 12.
```

Если аргумент только один, круглые скобки можно опустить.

```c++
f=x=>x^2
f(3) // --> 9.
```

### Функция solve (метод Ньютона — Рафсона) 

Для численного решения уравнений методом Ньютона используйте функцию `solve`.

```c++
def f(x)=x^2-2
solve(f) // --> [-1.414213562, 1.414213562].
solve(x=>x^2-2) // Результат будет таким же.
```

По умолчанию метод Ньютона запускается с автоматически сгенерированными начальными значениями. Поэтому результаты могут быть неточными, если корни сосредоточены в узкой области или находятся далеко от начала координат.

В таких случаях во втором аргументе можно задать начальное значение.

```c++
solve(sin,314) // --> 314.159265359.
```

Начальные значения также можно передать в виде массива.

```c++
solve(sin,[-314,314]) // --> [-314.159265359, 314.159265359].
```

Если одновременно указать второй и третий аргументы, можно задать диапазон начальных значений. В этом случае в качестве начальных используются 101 значение из указанного диапазона.

```c++
solve(sin,-5,5) // --> [-3.141592654, 0, 3.141592654].
```

:warning: Обратите внимание: решение, полученное функцией `solve`, является приближённым и не обязательно совпадает с аналитическим решением.

### Выбор битов и элементов (part-selection) 

Для массивов и скалярных значений поддерживается выбор диапазона в стиле Verilog.

```c++
array=[1,2,3]
array[1]   // --> 2.
array[1]=5 // --> [1, 5, 3].
```

```c++
x=0x1234
x[11:4]      // --> 0x23.
x[11:4]=0xab
x            // --> 0x1ab4.
```

Отрицательные индексы задают позицию относительно конца массива. :new:

```c++
array=[1,2,3,4,5]
array[-2]    // --> 4.
array[-3:-1] // --> [3, 4, 5].
```

### Оператор диапазона и функция range :new:

Для создания последовательностей чисел можно использовать операторы диапазона в стиле Rust.

```c++
1..5  // --> [1, 2, 3, 4]
1..=5 // --> [1, 2, 3, 4, 5]
```

Также доступны функции диапазона в стиле Python.

```c++
range(1,5)              // --> [1, 2, 3, 4]
range(1,5,0.5)          // --> [1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5]
rangeInclusive(1,5)     // --> [1, 2, 3, 4, 5]
rangeInclusive(1,5,0.5) // --> [1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5]
```

### Векторизация :new:

Многие унарные и бинарные операторы можно применять к массивам: операция будет выполнена над каждым их элементом.

```
-[1,2,3]        // --> [-1, -2, -3]
[1,2,3]*4       // --> [4, 8, 12]
[1,2,3]+[4,5,6] // --> [5, 7, 9]
```

Векторизацию также поддерживают функции, аргументы которых отмечены звёздочкой: достаточно передать такому аргументу массив.

Например, функция возведения в степень `pow(*x, y)` может принимать массив в качестве аргумента `x`. Вызов `pow([1,2,3],3)` эквивалентен выражению `[pow(1,3),pow(2,3),pow(3,3)]`.

```
pow(2,3)        // --> 8
pow([1,2,3],3)  // --> [1, 8, 27]
prime(0..5)     // --> [2, 3, 5, 7, 11]
```

### Пропуск открывающей скобки 

Если строка начинается с выражения в скобках, открывающую скобку можно опустить.

```c++
1+2)*3 // --> 9
```

### Автодополнение

![](img/auto_completion.gif)

### Изменение порядка и приставки

Порядок числа в экспоненциальной записи и приставку СИ можно изменять клавишей Alt вместе со стрелками.

![](img/exp_adj.gif)

### Проверка утверждений

![](img/assertion.gif)

### Операции в обратной польской записи (RPN)

Если ввести только оператор, выражения извлекаются из истории и объединяются с помощью этого оператора.

При использовании операций RPN рекомендуется отключить автоматическую подстановку `ans` в настройках.

```c++
1 [Return]
2 [Return]
+ [Return] // --> "1" and "2" replaced with "1+2"
3 [Return]
4 [Return]
+* [Return] // --> "1+2", "3" and "4" replaced with "(1+2)*(3+4)"
```

![](img/rpn_ops.gif)

### Вызов внешних скриптов как функций

Calctus позволяет вызывать скрипты, например на Python, как функции.

Аргументы функции передаются скрипту в виде аргументов командной строки, а стандартный вывод скрипта возвращается в Calctus.

1. Откройте вкладку `Scripts` в окне настроек Calctus.
2. Установите флажок `Enable External Script Functions`.
3. Если хотите выбрать папку для скриптов, нажмите `Change` и укажите нужную папку.
4. Нажмите `Open`. Если программа предложит создать папку, нажмите `Yes`.
5. Поместите в эту папку Python-скрипт `add.py` следующего вида.
    ```python
    import sys
    a = float(sys.argv[1])
    b = float(sys.argv[2])
    print(a + b)
    ```
6. После закрытия окна настроек функция `add` станет доступна.

Если вы хотите использовать не Python, зарегистрируйте расширение файлов и интерпретатор на вкладке `Scripts` окна настроек.

### Построение графиков

Для построения графика используется функция `plot(func)`. Аргумент `func` — функция от одного аргумента. Значение её аргумента откладывается по горизонтальной оси, а возвращаемое значение — по вертикальной.

:warning: Эта возможность экспериментальная и может быть удалена в будущих версиях.

![](img/graph.png)

### Горячие клавиши

|Key|Function|
|:--|:--|
|`Shift` + `Return`|Insert a new line before current expression|
|`Shift` + `Delete`|Delete current expression|
|`Ctrl` + `S`|Overwrite current sheet|
|`Ctrl` + `Z`|Undo|
|`Ctrl` + `Y`|Redo|
|`Ctrl` + `X`|Cut|
|`Ctrl` + `C`|Copy|
|`Ctrl` + `Shift` + `C`|Copy all expressions and answers|
|`Ctrl` + `V`|Paste (accepts multiple lines)|
|`Ctrl` + `Shift` + `V`|Paste with formatting|
|`Ctrl` + `Shift` + `N`|Insert current time|
|`Ctrl` + `Shift` + `Del`|Delete all expressions|
|`Ctrl` + `Shift` + `Up`/`Down`|Item move up/down|
|`Alt` ( + `Shift` ) + `Left`/`Right`|Move decimal point|
|`Alt` + `Up`/`Down`|Change SI prefix|
|`F1`|Help|
|`F5`|Recalculation|
|`F8`|Radix Mode = Auto|
|`F9`|Radix Mode = Dec|
|`F10`|Radix Mode = Hex|
|`F11`|Radix Mode = Bin|
|`F12`|Radix Mode = SI Prefixed|

----

## Настройки

![](img/settings_general.png)

![](img/settings_appearance.png)

![](img/settings_input.png)

![](img/settings_format.png)

![](img/settings_calculation.png)

![](img/settings_definitions.png)

![](img/settings_scripts.png)

----
