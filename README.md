# Чернева Анастасия УИБО-10-24
Алгоритмы сортировки и поиска на C++

1. Сортировка выбором

Принцип работы

На каждом шаге находим самый маленький элемент в оставшейся части массива и ставим его на текущую позицию.

Реализация
void selectionSort(vector<int>& arr) {
    int n = arr.size();
    
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        
        // Ищем минимальный элемент в неотсортированной части
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIdx]) {
                minIdx = j;
            }
        }
        
        // Ставим минимальный элемент на текущую позицию
        if (minIdx != i) {
            swap(arr[i], arr[minIdx]);
        }
    }
}

Пример выполнения
Начальное состояние: [29, 10, 14, 37, 13]
Шаг 1: [10, 29, 14, 37, 13]  // 10 меняется с 29
Шаг 2: [10, 13, 14, 37, 29]  // 13 меняется с 29
Шаг 3: [10, 13, 14, 37, 29]  // 14 уже на месте
Шаг 4: [10, 13, 14, 29, 37]  // 29 меняется с 37
Результат: [10, 13, 14, 29, 37]

Эффективность

· Время: O(n²) во всех случаях
· Память: O(1)
· Стабильность: Нет

---

2. Сортировка пузырьком

Принцип работы

Последовательно сравниваем соседние элементы и меняем их местами, если они не в порядке.

Реализация
void bubbleSort(vector<int>& arr) {
    int n = arr.size();
    
    for (int i = 0; i < n - 1; i++) {
        // Флаг для оптимизации - если не было обменов, массив отсортирован
        bool swapped = false;
        
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                swap(arr[j], arr[j + 1]);
                swapped = true;
            }
        }
        
        // Если не было обменов, выходим досрочно
        if (!swapped) break;
    }
}

Пример выполнения
Исходный массив: [5, 3, 8, 4, 2]
Проход 1: [3, 5, 4, 2, 8]
Проход 2: [3, 4, 2, 5, 8]
Проход 3: [3, 2, 4, 5, 8]
Проход 4: [2, 3, 4, 5, 8]

Эффективность

· Лучший случай: O(n) (уже отсортирован)
· Худший случай: O(n²)
· Память: O(1)
· Стабильность: Да

---

3. Сортировка вставками

Принцип работы

Каждый новый элемент вставляется в правильную позицию в уже отсортированной части массива.

Реализация
void insertionSort(vector<int>& arr) {
    int n = arr.size();
    
    for (int i = 1; i < n; i++) {
        int current = arr[i];
        int j = i - 1;
        
        // Сдвигаем элементы больше текущего вправо
        while (j >= 0 && arr[j] > current) {
            arr[j + 1] = arr[j];
            j--;
        }
        
        // Вставляем текущий элемент на правильное место
        arr[j + 1] = current;
    }
}

Пример выполнения
Исходный: [12, 11, 13, 5, 6]
Вставка 11: [11, 12, 13, 5, 6]
Вставка 13: [11, 12, 13, 5, 6]
Вставка 5:  [5, 11, 12, 13, 6]
Вставка 6:  [5, 6, 11, 12, 13]

Эффективность

· Лучший случай: O(n)
· Худший случай: O(n²)
· Память: O(1)
· Стабильность: Да

---

4. Сортировка слиянием

Принцип работы

Разделяем массив пополам, сортируем каждую половину рекурсивно, затем объединяем результаты.

Реализация
// Слияние двух отсортированных массивов
void merge(vector<int>& arr, int left, int mid, int right) {
    vector<int> leftArr(arr.begin() + left, arr.begin() + mid + 1);
    vector<int> rightArr(arr.begin() + mid + 1, arr.begin() + right + 1);
    
    int i = 0, j = 0, k = left;
    
    // Сливаем пока есть элементы в обоих массивах
    while (i < leftArr.size() && j < rightArr.size()) {
        if (leftArr[i] <= rightArr[j]) {
            arr[k++] = leftArr[i++];
        } else {
            arr[k++] = rightArr[j++];
        }
    }
    
    // Добиваем остатки
    while (i < leftArr.size()) arr[k++] = leftArr[i++];
    while (j < rightArr.size()) arr[k++] = rightArr[j++];
}

// Основная функция
void mergeSort(vector<int>& arr, int left, int right) {
    if (left >= right) return;
    
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}

Эффективность

· Время: O(n log n) во всех случаях
· Память: O(n)
· Стабильность: Да

---

5. Быстрая сортировка

Принцип работы
Выбираем опорный элемент, перераспределяем элементы так, чтобы меньшие оказались слева, большие - справа, затем рекурсивно применяем к частям.

Реализация
int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[high];  // опорный элемент
    int i = low - 1;        // индекс для меньших элементов
    
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quickSort(vector<int>& arr, int low, int high) {
    if (low < high) {
        int pivotIndex = partition(arr, low, high);
        quickSort(arr, low, pivotIndex - 1);
        quickSort(arr, pivotIndex + 1, high);
    }
}

Эффективность

· Лучший случай: O(n log n)
· Худший случай: O(n²)
· Память: O(log n)
· Стабильность: Нет

---

6. Пирамидальная сортировка

Принцип работы

Строим из массива бинарную кучу, затем последовательно извлекаем максимальные элементы.

Реализация
void heapify(vector<int>& arr, int n, int root) {
    int largest = root;
    int left = 2 * root + 1;
    int right = 2 * root + 2;
    
    if (left < n && arr[left] > arr[largest])
        largest = left;
    
    if (right < n && arr[right] > arr[largest])
        largest = right;
    
    if (largest != root) {
        swap(arr[root], arr[largest]);
        heapify(arr, n, largest);
    }
}

void heapSort(vector<int>& arr) {
    int n = arr.size();
    
    // Строим кучу
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i);
    
    // Извлекаем элементы из кучи
    for (int i = n - 1; i > 0; i--) {
        swap(arr[0], arr[i]);
        heapify(arr, i, 0);
    }
}

Эффективность

· Время: O(n log n) во всех случаях
· Память: O(1)
· Стабильность: Нет

---

7. Линейный поиск

Принцип работы

Последовательно проверяем каждый элемент массива до нахождения искомого.

Реализация
int linearSearch(const vector<int>& arr, int target) {
    for (int i = 0; i < arr.size(); i++) {
        if (arr[i] == target) {
            return i;  // возвращаем индекс найденного элемента
        }
    }
    return -1;  // элемент не найден
}

Эффективность

· Время: O(n)
· Память: O(1)

---

8. Бинарный поиск

Принцип работы

Ищем в отсортированном массиве, постоянно деля область поиска пополам.

Реализация
int binarySearch(const vector<int>& arr, int target) {
    int left = 0;
    int right = arr.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return -1;
}

Пример выполнения
Массив: [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
Поиск 23:
1. mid=4, arr[4]=16 < 23 → ищем справа
2. mid=7, arr[7]=56 > 23 → ищем слева  
3. mid=5, arr[5]=23 == 23 → найден

Эффективность

· Время: O(log n)
· Память: O(1)

---

Сравнительная таблица алгоритмов

Сортировка

Алгоритм Лучший Средний Худший Память Стабильность Применение
Выбором O(n²) O(n²) O(n²) O(1) Нет Малые массивы
Пузырьком O(n) O(n²) O(n²) O(1) Да Образовательные цели
Вставками O(n) O(n²) O(n²) O(1) Да Малые/частично отсортированные
Слиянием O(n log n) O(n log n) O(n log n) O(n) Да Большие данные, стабильность важна
Быстрая O(n log n) O(n log n) O(n²) O(log n) Нет Универсальная, средние массивы
Пирамидальная O(n log n) O(n log n) O(n log n) O(1) Нет Большие данные, ограниченная память

Поиск

Алгоритм Время Память Условия
Линейный O(n) O(1) Любой массив
Бинарный O(log n) O(1) Только отсортированный массив
