# -_-_-
Технология разработки программных приложений
#include <stdio.h>

#define MAX_SIZE 15

int main() {
    int array[MAX_SIZE];
    int size;
    
    // Ввод размера массива
    printf("Введите количество элементов в массиве (максимум %d): ", MAX_SIZE);
    scanf("%d", &size);
    
    // Проверка корректности размера
    if (size <= 0 || size > MAX_SIZE) {
        printf("Ошибка: размер массива должен быть от 1 до %d\n", MAX_SIZE);
        return 1;
    }
    
    // Ввод элементов массива
    printf("Введите %d целых чисел:\n", size);
    for (int i = 0; i < size; i++) {
        printf("Элемент [%d]: ", i);
        scanf("%d", &array[i]);
    }
    
    // Вывод массива
    printf("\nВведенный массив:\n");
    printf("[");
    for (int i = 0; i < size; i++) {
        printf("%d", array[i]);
        if (i < size - 1) {
            printf(", ");
        }
    }
    printf("]\n");
    
    // Альтернативный вывод с нумерацией
    printf("\nЭлементы массива с индексами:\n");
    for (int i = 0; i < size; i++) {
        printf("array[%d] = %d\n", i, array[i]);
    }
    
    return 0;
}
