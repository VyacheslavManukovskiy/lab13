# Лабораторная работа N13
## Домашнее задание
Для ввода строки с пробелами используете функцию fgets() (подсчитывает количество двухбуквенных слов).
### Алгоритм и блок-схема
### Алгоритм
1. Начало
2. Ввод данных
3. Составления условия и программы
4. Конец
### Блок-схема
![diagram](lab13_block.png)
## Реализация программы
```#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>
#include <locale.h>
#include <ctype.h>

#ifdef _WIN32
#include <windows.h>
#endif

int task1(void);
int task2(void);
int task3(void);

static void clear_input_buffer(void) {
    int c;
    while ((c = getchar()) != '\n' && c != EOF) {

    }
}

int main(void) {
#ifdef _WIN32
    SetConsoleCP(1251);          // ввод консоли в CP1251
    SetConsoleOutputCP(1251);    // вывод консоли в CP1251
#endif

    setlocale(LC_ALL, "Russian");

    printf("\n");
    task1();
    task2();
    task3();
    return 0;
}

int task1(void) {
    char name[40], greeting[100];
    puts("Пожалуйста, введите ваше имя: ");
    scanf("%39s", name);
    clear_input_buffer();   // убираем остаточный отстп

    strcpy(greeting, "Привет, ");
    name[0] = (char)toupper((unsigned char)name[0]);
    strcat(greeting, name);

    int len = (int)strlen(greeting);
    while (len < 40 && len < 99) {   // защита от выхода за пределы
        greeting[len++] = '!';
    }
    greeting[len] = '\0';
    puts(greeting);
    printf("\n");
    return 0;
}

int task2(void) {
    char name[40], greeting[100], res[100];
    int j = 0;
    puts("Пожалуйста, введите ваше имя: ");
    scanf("%39s", name);
    clear_input_buffer();   

    strcpy(greeting, "Привет, ");
    strcat(greeting, name);

    for (int i = 0; greeting[i] != '\0'; i++) {
        if (isalpha((unsigned char)greeting[i]) &&
            (greeting[i + 1] == '\0' || !isalpha((unsigned char)greeting[i + 1]))) {
            res[j++] = '_';
        }
        res[j++] = greeting[i];
    }
    res[j] = '\0';
    puts(res);
    return 0;
}

int task3(void) {
    char str[256];
    int count = 0;

    printf("Введите строку (можно с пробелами): ");

    if (fgets(str, sizeof(str), stdin) == NULL) {
        printf("Ошибка ввода.\n");
        return 1;
    }

    size_t len = strlen(str);
    if (len > 0 && str[len - 1] == '\n') {
        str[--len] = '\0';
    }

    int i = 0;
    while (i < (int)len) {
        while (i < (int)len && isspace((unsigned char)str[i])) {
            i++;
        }
        if (i >= (int)len) break;

        int start = i;
        while (i < (int)len && !isspace((unsigned char)str[i])) {
            i++;
        }
        int word_len = i - start;

        if (word_len == 2) {
            count++;
        }
    }

    printf("Количество двухбуквенных слов: %d\n\n", count);
    return 0;
}
