# Найдите ошибки в программах и исправьте их, напишите результат вывода программ:
## a)
### с ошибками
cpp
```
//надо int вместо void и ) после (
void main( {
 short array[]{1,3,5,7,9};
 short *ptr = array;
//надо * перед ptr
 ptr = 111;
 for (int i = 0; i < sizeof(array); ++i)
//чтобы получить значение элемента, надо * перед array
 std::cout << " Значение элемента " << i << ": " << array +i << '\n';
}
```
### исправленный
cpp
```
int main() {
 short array[]{1,3,5,7,9};
 short *ptr = array;
 *ptr = 111;
 for (int i = 0; i < sizeof(array); ++i)
 std::cout << " Значение элемента " << i << ": " << *array +i << '\n';
}
/*будет 
" Значение элемента " 0 111
" Значение элемента " 1 112
" Значение элемента " 2 113
" Значение элемента " 3 114
" Значение элемента " 4 115
" Значение элемента " 5 116
" Значение элемента " 6 117
" Значение элемента " 7 118
" Значение элемента " 8 119
" Значение элемента " 9 120*/

## b)
### с ошибками
cpp
```
//сначала надо объявить функцию
int main() {
//надо задать значение размера массива константой compiltime или runtime
 int array[size]{1,3,5,7,9};
//знак & лишний
 Func(&array, size);
}
void Func(int *ptr, int size) {
 for (int i = 0; i < size; ++i)
//в коде не допустимы буквы, кроме английских
 std::cout << " Значение элемента " ББ<< ptr[i] << '\n';
//для получения адреса надо & перед ptr. надо ] после i
 std::cout << " Адрес элемента " << ptr[i << '\n';
}
```
### исправленный
cpp
```
void Func(int*, int);
int main() {
 const int size =5;
 int array[size]{1,3,5,7,9};
 Func(array, size);
}
void Func(int *ptr, int size) {
    for (int i = 0; i < size; ++i){
        std::cout << " Значение элемента " << ptr[i] << '\n';
        std::cout << " Адрес элемента " << &ptr[i] << '\n';
    }
}
/*" Значение элемента " 1
" Адрес элемента " адрес ячейки памяти
" Значение элемента " 3
" Адрес элемента " адрес ячейки памяти
" Значение элемента " 5
" Адрес элемента " адрес ячейки памяти
" Значение элемента " 7
" Адрес элемента " адрес ячейки памяти
" Значение элемента " 9
" Адрес элемента " адрес ячейки памяти*/
```

## c)
### с ошибками
cpp
```
#include <iostream>
int main() {
//value без значения, выведется мусор
 short value;
 short *p;
для определения указателя нужен & для доступа к адресу переменной rvalue 
 p = value;
 *p = value;
//разыменованному указателю нельзя присваивать адрес
 *p = &value;
 *p = *&value;
}
```
### исправленный
cpp
```
#include <iostream>
int main() {
 short value=5;
 short *p;
 p = &value ;//адрес
 *p = value;//5
 *p = *&value;//5
}
```

## d)
### с ошибками
cpp
```
#include <iostream>
int main() {
 char cvalue;
 int ivalue;
 short * ps;
 char *pc;
 void *pv {(int*)(cvalue)};
 void *pv_1 {(char*)(&ivalue)};
 //значок * надо ставить после типа данных в static_cast
 std::cout << "pv->int" << *static_cast<int>(pv) << std::endl;
 //значок * надо ставить после типа данных в C-style
  int *pi = {(int)(pv)};
 std::cout << "pi=" << pv_1 << std::endl;
}
```
### исправленный
cpp
```
int main() {
 char cvalue ;
 int ivalue;
 short * ps;
 char *pc;
 void *pv {(int*)(cvalue)};
 void *pv_1 {(char*)(&ivalue)};
 std::cout << "pv->int " << static_cast<int*>(pv) << std::endl;
  int *pi = {(int*)(pv)};
  std::cout << "pi= " << pv_1 << std::endl;
}
//будет 16-ричное значение pv->int 0х35, адрес pi= имя ячейки памяти
```
## e)
### с ошибками
cpp
```
#include <iostream>
int main() {
 //value без инициализации выведет мусор
 short value, value1(3);
 //ссылку надо сразу инициализировать
 short &ref;
 const short &ref1 = value;
 const short &ref2 = 78;
 //нельзя присвоить новое значение, ref1 это const
 ref1 = 3;
 *&value = 4;
 //значок указателя * надо после типа данных
  const *short const p3;
}
```
### исправленный
cpp
```
int main() {
 short value, value1(3);
 short &ref=value1;
 cout<<ref<<'\n';           //3
 const short &ref1 = value;
 cout<<ref1<<'\n';          //мусор 
 const short &ref2 = 78;
 cout<<ref2<<'\n';          //78
 *&value = 4;
 cout<<value<<'\n';         //4
 const short* p3;
 cout<<p3<<'\n';            //адрес ячейки мусора    
```
## f)
### с ошибками
cpp
```
int main() {
 short value = 13;
 short value_1 = 100;
 short *ptr = &value;
 std::cout << &value << '\n';
 std::cout << (value +=1) << '\n';
 //надо * перед указателем
 ptr = 9;
 std::cout << (value = value_1 + *ptr) << '\n';
 std::cout << "Результат: " << value << '\n';
}
### исправленный
cpp
```
int main() {
 short value = 13;
 short value_1 = 100;
 short *ptr = &value;
 std::cout << &value << '\n';                  //адрес ячейки памяти value
 std::cout << (value +=1) << '\n';             //14
 *ptr = 9;
 std::cout << (value = value_1 + *ptr) << '\n';//109
 std::cout << "Результат: " << value << '\n';  //Результат: 109
}
```

## g)
### с ошибками
cpp
```
int main() {
//надо в обеих строках = или () или {} для rvalue
int value1 45;
int value 63;
int *ptr = &value;
//надо убрать * для lvalue или & для rvalue
*ptr = &value;
//надо писать * для lvalue или & для rvalue
ptr = value;
std::cout << "Результат value1 + value2 : " << value1 + ptr << '\n';
}
```
### исправленный
cpp
```
int main() {
int value1 =45;
int value =63;
int *ptr = &value;
//63 и адрес ячейки
cout<<*ptr<<' '<<&value<<'\n';
*ptr = value;
//63 и 63
cout<<*ptr<<' '<<value<<'\n';
ptr = &value;
//адрес ячейки и адрес ячейки
cout<<ptr<<' '<<&value<<'\n';
//Результат value1 + value2 : 108
std::cout << "Результат value1 + value2 : " << value1 + *ptr << '\n';
}
```
# Исправьте ошибки можно что-то добавлять а удалять нельзя. Что выведет программа:
## a)
### с ошибками
cpp
```
int main() {
 std::cout << "Hi !\n";
 // Qt пишет expression result unused
 exit;
 //надо ; в конце строки
 std::cout << 3
}
```
### исправленный
cpp
```
int main() {
 std::cout << "Hi !\n";// Hi !
 exit;
 std::cout << 3;       // 3
}
```
## b)
### с ошибками
cpp
```
int main() {
switch (2) {
 // во всех case надо : после числа и break; в конце case
 case 1
 std::cout << 1 << '\n';
 case 2
 //надо ; в конце  строки
 std::cout << 2 << '\n'
 //надо значение case 
 case
 std::cout << 3 << '\n';
 case 4
 //надо ; в конце  строки
 std::cout << 4 << '\n'
 default:
 std::cout << 5 << '\n';
```
### исправленный
cpp
```
int main() {
switch (2) {
 case 1:
 std::cout << 1 << '\n';
    break;
 case 2:
 std::cout << 2 << '\n';
    break;
 case 3:
 std::cout << 3 << '\n';
    break;
case 4:
 std::cout << 4 << '\n';
    break;
 default:
 std::cout << 5 << '\n';
    break;
    }
  }
```

## c)
### с ошибками
cpp
```
#include <iostream>
const int size = 5;
void Func(int ptr, int size) {
 for (int i = 0; i < size; ++i)
 std::cout << ptr[i] << '\n'; // вывод элементов масива в цикле
 ptr = 5; // первому элементу массива присваиваем значение 5
 std::cout << '\n';
 for (int i = 0; i < size; ++i)
 std::cout << *ptr++ << '\n'; // вывод элементов масива в цикле
 *ptr = 55; // первому элементу массива присваиваем значение 55
 std::cout << '\n';
}
int main() {
 int array[];
 Func(array, size);
 for (int i = 0; i < size; ++i)
 std::cout << array[i] << '\n';
}
```
### исправленный
cpp
```
const int size = 5;
void Func(int *ptr, int size) {
 for (int i = 0; i < size; ++i)
 std::cout << ptr[i] << '\n'; // вывод элементов масива в цикле
 *ptr = 5; // первому элементу массива присваиваем значение 5
 std::cout << '\n';
 for (int i = 0; i < size; ++i)
 std::cout << *ptr++ << '\n'; // вывод элементов масива в цикле
 *ptr = 55; // первому элементу массива присваиваем значение 55
 std::cout << '\n';
}
int main() {
    int array[]{1,2,3,4,5};
 Func(array, size);
 for (int i = 0; i < size; ++i)
 std::cout << array[i] << '\n';
}
 /* вывод
1
2
3
4
5

5
2
3
4
5

5
2
3
4
5*/
```
