# laba13

## Условие задания

Использование стандартных шаблонов: 1. Задана строка символов. Используя контейнерные классы stack и queue определить, является ли заданная строка палиндромом. 2. Задана строка, содержащая скобки " ( , ) , { , }". Проверить баланс скобок (для каждой открывающейся скобки должна быть закрывающаяся скобка такого же вида) (для решения использовать контейнерный класс stack). См. прилагаемые файлы.

## Код  программы для 1 задачи:

```cpp
#include <iostream>
#include <string>
#include <stack>
#include <queue>
using namespace std;

int main() {
    string polyndrome = "aboba";

    stack<char> polystack;
    queue<char> polyqueue;

    for (char symbol : polyndrome) {
        polystack.push(symbol);
        polyqueue.push(symbol);
    }

    bool isPolyndrome = true;

    while (!polystack.empty() && !polyqueue.empty()) {
        if (polystack.top() != polyqueue.front()) {
            isPolyndrome = false;
            break;
        }
        polystack.pop();
        polyqueue.pop();
    }

    cout << polyndrome << " is "
         << (isPolyndrome ? "a polyndrome" : "not a polyndrome") << endl;

    return 0;
}
```

## Код  программы для 2 задачи:

```cpp
#include <iostream>
#include <string>
#include <stack>
using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");
    stack<char> st;
    bool balance = true;
    string text;
    getline(cin, text);

    for (char symbol : text) {
        if (symbol == '(' || symbol == '{') {
            st.push(symbol);
        }
        else if (symbol == ')') {
            if (st.empty() || st.top() != '(') {
                balance = false;
                break;
            }
            st.pop();
        }
        else if (symbol == '}') {
            if (st.empty() || st.top() != '{') {
                balance = false;
                break;
            }
            st.pop();
        }
    }

    if (balance && st.empty())
        cout << "Есть баланс" << endl;
    else
        cout << "Нет баланса" << endl;

    return 0;
}
```

## Реализация и вывод:

1) <img width="228" height="46" alt="image" src="https://github.com/user-attachments/assets/0be380af-73cf-4e7e-bad2-08a481b06300" />

2)  <img width="118" height="58" alt="image" src="https://github.com/user-attachments/assets/ea6f2bb6-4873-4417-bb4f-831b07a2bb33" />

<img width="118" height="66" alt="image" src="https://github.com/user-attachments/assets/9a42877e-bf3d-471e-b649-fabacd32ae77" />


