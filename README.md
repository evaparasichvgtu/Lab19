# Домашнее задание к работе 19

# Вариант 18

# Условие

Разработать программу, которая записывает в файл поля структуры задания 3 работы 18.

Запись «Авиарейс»:

- № авиарейса;
- время вылета;
- время прилета;
- направление;
- марка самолета;
- расстояние.

# Блок-схемы

## Функция task_3

<img width="815" height="834" alt="image" src="https://github.com/user-attachments/assets/771479ba-2828-4f61-a35b-5828b056a648" />

## Функция get_flight

<img width="654" height="838" alt="image" src="https://github.com/user-attachments/assets/33398c46-a7c1-49f9-8c0a-5621422a99c4" />

## Функция writefile

<img width="1010" height="843" alt="image" src="https://github.com/user-attachments/assets/ed1ee054-990f-4894-a471-b5e4cdd1058f" />

# Код

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h>
#include <locale.h>

struct flight_time
{
    int h;
    int m;
};

typedef struct flight_time Time;

struct flight
{
    int number;
    Time departure;
    Time arrival;
    char direction[50];
    char plane[50];
    double distance;
};

typedef struct flight Flight;

int task_1();
int task_2();
int task_3();
Flight get_flight();
int writefile(char* fname, Flight* arr, int size);

int main()
{
    setlocale(LC_ALL, "Rus");
    // task_1();
    // task_2();
    task_3();
    return 0;
}

int task_1()
{
    char fname[20] = "number.txt";
    FILE* out;
    puts("создание файла");
    if ((out = fopen(fname, "at")) == NULL)
    {
        printf("ошибка открытия файла");
        return 0;
    }
    fprintf(out, "\n%.2f", 12.56);
    fclose(out);
    return 1;
}

int task_2()
{
    char fname2[20] = "temp.txt";
    FILE* f;
    int choice;
    double start_x, end_x, step, x, fx;

    printf("функция: y = x^3 + 3*x^2 - 3\n");
    printf("введите границы интервала: \n");
    scanf("%lf %lf", &start_x, &end_x);
    printf("введите шаг табуляции: \n");
    scanf("%lf", &step);

    printf("1 - запись в новый файл\n");
    printf("2 - дозапись в существующий файл\n");
    printf("выберите действие: \n");
    scanf(" %d", &choice);

    switch (choice)
    {
    case 1:
        f = fopen(fname2, "wt");
        break;
    case 2:
        f = fopen(fname2, "at");
        break;
    default:
        printf("неверный выбор");
        return 0;
    }

    if (f == NULL)
    {
        printf("ошибка открытия файла");
        return 0;
    }

    fprintf(f, "-------------------\n");
    fprintf(f, "|   x   |  f(x)   |\n");
    fprintf(f, "-------------------\n");

    for (x = start_x; x <= end_x + 0.000000001; x += step)
    {
        fx = pow(x, 3) + 3 * pow(x, 2) - 3;
        fprintf(f, "| %5.2f | %7.2f |\n", x, fx);
    }

    fprintf(f, "-------------------\n");
    fclose(f);
    printf("результаты записаны в файл\n");

    return 1;
}

int task_3()
{
    Flight arr[10];
    int size;

    puts("введите количество авиарейсов (от 5 до 10):");
    if (scanf("%d", &size) != 1 || size < 5 || size > 10)
        return -1;

    for (int i = 0; i < size; i++)
    {
        printf("\nавиарейс %d:\n", i + 1);
        arr[i] = get_flight();
    }

    if (writefile("flights.txt", arr, size))
        puts("данные записаны в файл");
    else
        return -1;

    return 0;
}

Flight get_flight()
{
    Flight f = { 0 };

    puts("введите номер авиарейса (например, 101):");
    scanf("%d", &f.number);

    puts("введите время вылета (например, 10:30):");
    scanf("%d:%d", &f.departure.h, &f.departure.m);

    puts("введите время прилета (например, 12:45):");
    scanf("%d:%d", &f.arrival.h, &f.arrival.m);

    puts("введите направление (например, Москва-Сочи):");
    scanf(" %49[^\n]", f.direction);

    puts("введите марку самолета (например, Boeing 737):");
    scanf(" %49[^\n]", f.plane);

    puts("введите расстояние в км (например, 1400):");
    scanf("%lf", &f.distance);

    return f;
}

int writefile(char* fname, Flight* arr, int size)
{
    FILE* out = fopen(fname, "wt");

    if (out == NULL)
    {
        puts("ошибка открытия файла для записи");
        return 0;
    }

    for (int i = 0; i < size; i++)
        fprintf(out, "Номер: %d; Вылет: %02d:%02d; Прилет: %02d:%02d; Направление: %s; Самолет: %s; Расстояние: %g\n",
            arr[i].number,
            arr[i].departure.h, arr[i].departure.m,
            arr[i].arrival.h, arr[i].arrival.m,
            arr[i].direction,
            arr[i].plane,
            arr[i].distance);

    fclose(out);
    return 1;
}
```

# Заключение

В ходе выполнения работы была разработана программа для записи массива структур в текстовый файл. Реализованы ввод данных об авиарейсах, открытие файла, запись полей структуры и закрытие файла.
