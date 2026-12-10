# laba13

## Условие задания:

Использование стандартных шаблонов: 1. Задана строка символов. Используя контейнерные классы stack и queue определить, является ли заданная строка палиндромом. 2. Задана строка, содержащая скобки " ( , ) , { , }". Проверить баланс скобок (для каждой открывающейся скобки должна быть закрывающаяся скобка такого же вида) (для решения использовать контейнерный класс stack). См. прилагаемые файлы.

## Код 1 программы:

```cpp
#include <iostream>
#include <string>
#include <stack>
#include <queue>

using namespace std;

int main()
{
    string word = "aboba";

    stack<char> revChars;
    queue<char> fwdChars;

    for (char c : word)
    {
        revChars.push(c);
        fwdChars.push(c);
    }

    bool ok = true;

    while (!revChars.empty() && !fwdChars.empty())
    {
        if (revChars.top() != fwdChars.front())
        {
            ok = false;
            break;
        }

        revChars.pop();
        fwdChars.pop();
    }

    cout << word << " is "
         << (ok ? "a polyndrome" : "not a polyndrome") << endl;

    return 0;
}
```


## Код второй программы:

```cpp
#include <iostream>
#include <string>
#include <stack>

using namespace std;

int main()
{
    stack<char> brackets;
    bool ok = true;
    string line;

    getline(cin, line);

    for (char c : line)
    {
        if (c == '(' || c == '{')
        {
            brackets.push(c);
        }
        else if (c == ')')
        {
            if (brackets.empty() || brackets.top() != '(')
            {
                ok = false;
                break;
            }

            brackets.pop();
        }
        else if (c == '}')
        {
            if (brackets.empty() || brackets.top() != '{')
            {
                ok = false;
                break;
            }

            brackets.pop();
        }
    }

    if (ok && brackets.empty())
        cout << "Есть баланс" << endl;
    else
        cout << "Нет баланса" << endl;

    return 0;
}
```

## Реализация и вывод:

<img width="451" height="148" alt="Снимок экрана 2026-12-10 в 23 42 54" src="https://github.com/user-attachments/assets/b290118b-3857-4f9e-8d15-0f9713119f39" />

