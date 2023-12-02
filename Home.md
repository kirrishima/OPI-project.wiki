# Документация по коду

### Функция  `inputMatrix()`
принимает переменную типа `ConfigSettings`, хронящую в себе текущие настройки приложения.
функция возвращает двухмерный вектор, хранящий вектора с числами, представлющий собой матрицу. в случае некоректного ввода может вернуть пустой вектор, поэтому делать проверку используя `.empty()` обязательно. 
для использования функции необходим подключить модуль с этой функцией `#include "input_matrix.h"`, объявить переменную типа `ConfigSettings`, инициализированную вызовом функции `configureSettings()`. пример: `ConfigSettings settings = configureSettings();`

### Фукция `displayMatrix()`
Принимает двухмерный вектор и выводит матрицу на экран, не осуществляет проверку на непустоту вектора, не возвращает значений
Для использования необходимо подключить `display_matrix.h`

### ## Ai generated docs:
## `input_matrix.h`:

```cpp
#pragma once
#include "config.h"
#include <vector>

// Функция для ввода матрицы
std::vector<std::vector<double>> inputMatrix(const ConfigSettings& settings);
```

### Описание модуля `input_matrix`:
Модуль `input_matrix` предоставляет функцию для ввода матрицы с возможностью удаления строк при активированной опции "backspace". Функция возвращает двумерный вектор типа double, представляющий введенную матрицу.

### Использование:
1. Подключите заголовочный файл `input_matrix.h` в вашем коде.
   ```cpp
   #include "input_matrix.h"
   ```

2. Используйте функцию `inputMatrix` для ввода матрицы с учетом текущих настроек.
   ```cpp
   ConfigSettings settings = configureSettings(); // Получение текущих настроек
   std::vector<std::vector<double>> myMatrix = inputMatrix(settings);
   ```

---

## `display_matrix.h`:

```cpp
#pragma once
#include <vector>

// Функция для отображения матрицы
void displayMatrix(const std::vector<std::vector<double>>& matrix);
```

### Описание модуля `display_matrix`:
Модуль `display_matrix` предоставляет функцию для вывода матрицы на экран. Функция принимает двумерный вектор типа double, представляющий матрицу, и выводит его элементы на стандартный вывод.

### Использование:
1. Подключите заголовочный файл `display_matrix.h` в вашем коде.
   ```cpp
   #include "display_matrix.h"
   ```

2. Используйте функцию `displayMatrix` для отображения матрицы.
   ```cpp
   std::vector<std::vector<double>> myMatrix = /* ваша матрица */;
   displayMatrix(myMatrix);
   ```

---

## `config.h`:

```cpp
#pragma once
#include <string>

// Структура для хранения настроек
struct ConfigSettings {
    // Переменная, хранящая настройку того, активирована ли возможность удаления строк матрицы
    bool backspace_enabled;
};

// Функция для ввода и обработки настроек
ConfigSettings configureSettings();

// Функция для изменения и обработки настроек
ConfigSettings configureSettings(std::string setup);
```

### Описание модуля `config`:
Модуль `config` предоставляет структуру `ConfigSettings` для хранения настроек и функции `configureSettings` для ввода, обработки и изменения этих настроек.

### Использование:
1. Подключите заголовочный файл `config.h` в вашем коде.
   ```cpp
   #include "config.h"
   ```

2. Используйте функцию `configureSettings` для получения или изменения настроек.
   ```cpp
   ConfigSettings settings = configureSettings(); // Получение текущих настроек
   ```