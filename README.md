# Лабораторна робота №8: Робота з динамічними масивами та векторами у Windows Forms (C++/CLI)

**Виконала:** Лучко Анастасія Дмитрівна, студентка групи [4COM]  
**Варіант:** №7  

---

## 🎯 Мета роботи
Навчитися створювати та обробляти динамічні одновимірні й двовимірні масиви за допомогою вказівників (`new`, `delete[]`), а також використовувати контейнер `std::vector` у віконному інтерфейсі MS Visual Studio C++/CLI (Windows Forms) із виведенням результатів у `ListBox`, `MessageBox` та `DataGridView`.

## 📋 Завдання (Варіант №7)
1. **Завдання 1:**
   <img width="663" height="32" alt="image" src="https://github.com/user-attachments/assets/052ad4b4-92ff-4bac-9454-3ffed5763b77" />

2. **Завдання 2:**
   <img width="852" height="26" alt="image" src="https://github.com/user-attachments/assets/609697c8-648f-439c-8f9f-3fccae3f48ac" />


---

## 📸 Робота програми та опис інтерфейсу

### 1. Вкладка «Завдання 1» — Одновимірний динамічний масив
<img width="1005" height="732" alt="Снимок экрана 2026-12-07 212834" src="https://github.com/user-attachments/assets/e7a1aa3e-82f9-45ac-987c-ea9a83925e97" />
<img width="946" height="722" alt="Снимок экрана 2026-12-07 212845" src="https://github.com/user-attachments/assets/26a2a062-bffc-4c29-88db-8aaf42d00240" />


### 2. Вкладка «Завдання 2» — Квадратна матриця 
<img width="991" height="552" alt="Снимок экрана 2026-12-07 213822" src="https://github.com/user-attachments/assets/b676deaa-b7d5-45d2-a9c9-7b1ee41096b9" />


---

## 💻 Основний фрагмент коду

```cpp
// Завдання 1 — Реалізація через динамічний масив і вказівник (button1)
private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
    int n;
    if (!Int32::TryParse(textBox1->Text->Trim(), n) || n <= 0) {
        MessageBox::Show("Введіть коректний розмір масиву n > 0!", "Помилка",
            MessageBoxButtons::OK, MessageBoxIcon::Warning);
        return;
    }

    srand(static_cast<unsigned int>(time(NULL)));
    int* arr = new int[n];

    listBox1->Items->Clear();
    int positiveSum = 0;

    for (int i = 0; i < n; i++) {
        arr[i] = rand() % 21 - 10;
        listBox1->Items->Add(String::Format("arr[{0}] = {1}", i, arr[i]));

        if (arr[i] > 0) {
            positiveSum += arr[i];
        }
    }

    delete[] arr;

    String^ message = String::Format("Сума додатних елементів (вказівник): {0}", positiveSum);
    MessageBox::Show(message, "Результат", MessageBoxButtons::OK, MessageBoxIcon::Information);
}

// Завдання 1 — Реалізація через std::vector (button2)
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
    int n;
    if (!Int32::TryParse(textBox1->Text->Trim(), n) || n <= 0) {
        MessageBox::Show("Введіть коректний розмір вектора n > 0!", "Помилка",
            MessageBoxButtons::OK, MessageBoxIcon::Warning);
        return;
    }

    srand(static_cast<unsigned int>(time(NULL)));
    std::vector<int> vec(n);

    listBox1->Items->Clear();
    int positiveSum = 0;

    for (int i = 0; i < n; i++) {
        vec[i] = rand() % 21 - 10;
        listBox1->Items->Add(String::Format("vec[{0}] = {1}", i, vec[i]));

        if (vec[i] > 0) {
            positiveSum += vec[i];
        }
    }

    String^ message = String::Format("Сума додатних елементів (std::vector): {0}", positiveSum);
    MessageBox::Show(message, "Результат", MessageBoxButtons::OK, MessageBoxIcon::Information);
}

// Завдання 2 — Квадратна матриця через динамічний двовимірний масив (button3)
private: System::Void button3_Click(System::Object^ sender, System::EventArgs^ e) {
    int n;
    if (!Int32::TryParse(textBox2->Text->Trim(), n) || n <= 0) {
        MessageBox::Show("Введіть коректну розмірність квадратної матриці n > 0!", "Помилка",
            MessageBoxButtons::OK, MessageBoxIcon::Warning);
        return;
    }

    srand(static_cast<unsigned int>(time(NULL)));

    int** matrix = new int*[n];
    for (int i = 0; i < n; i++) {
        matrix[i] = new int[n];
    }

    dataGridView1->ColumnCount = n;
    dataGridView1->RowCount = n;
    dataGridView2->ColumnCount = n;
    dataGridView2->RowCount = n;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            matrix[i][j] = rand() % 19 - 9;
            dataGridView1->Rows[i]->Cells[j]->Value = matrix[i][j];
        }
    }

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (i > j) {
                matrix[i][j] = 0;
            }
            dataGridView2->Rows[i]->Cells[j]->Value = matrix[i][j];
        }
    }

    for (int i = 0; i < n; i++) {
        delete[] matrix[i];
    }
    delete[] matrix;
}
```

---

## 📝 Висновки
Під час виконання лабораторної роботи №8 у середовищі MS Visual Studio C++/CLI (Windows Forms) я реалізувала застосунок для роботи з динамічними одновимірними та двовимірними масивами за варіантом №7. Я закріпила навички виділення та звільнення динамічної пам'яті (`new` / `delete[]`), роботи з контейнером `std::vector`, генерації випадкових чисел і виведення результатів у `ListBox`, `MessageBox` та таблиці `DataGridView`, а також організації багатосторінкового інтерфейсу за допомогою `TabControl`.
