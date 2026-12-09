#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <locale.h>

int countPositive(const int* a, int n) {
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (a[i] > 0) {
            count++;
        }
    }
    return count;
}

int main() {
    setlocale(LC_ALL, "Russian");
    int arr1[] = { 1, -2, 3, 0, 5, -1 };
    int n1 = sizeof(arr1) / sizeof(arr1[0]);

    int arr2[] = { 0, -1, -5, -10, 0 };
    int n2 = sizeof(arr2) / sizeof(arr2[0]);

    int result1 = countPositive(arr1, n1);
    printf("Количество положительных в 1 массиве: %d\n", result1);

    int result2 = countPositive(arr2, n2);
    printf("Количество положительных в 2 массиве: %d\n", result2);

    return 0;
}
