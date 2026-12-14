#include <iostream>
#include <cmath>

using namespace std;

int main()
{
    setlocale(LC_ALL, "ukr");
    // =====================================
    // Завдання Integer41
    // =====================================

    cout << "=========================" << endl;
    cout << "Завдання Integer41" << endl;
    cout << "=========================" << endl;

    int M;

    cout << "Введіть суму M (грн): ";

    while (!(cin >> M) || M < 0)
    {
        cout << "Помилка! Введіть невід'ємне ціле число: ";

        cin.clear();
        cin.ignore(10000, '\n');
    }

    int coins = M / 5;
    int rest = M % 5;

    cout << "Кількість монет по 5 грн: " << coins << endl;
    cout << "Залишок: " << rest << " грн" << endl;


    // =====================================
    // Завдання Boolean8
    // =====================================

    cout << "\n=========================" << endl;
    cout << "Завдання Boolean8" << endl;
    cout << "=========================" << endl;

    int A, B;

    cout << "Введіть число A: ";

    while (!(cin >> A))
    {
        cout << "Помилка! Введіть ціле число: ";

        cin.clear();
        cin.ignore(10000, '\n');
    }

    cout << "Введіть число B: ";

    while (!(cin >> B))
    {
        cout << "Помилка! Введіть ціле число: ";

        cin.clear();
        cin.ignore(10000, '\n');
    }

    bool result = (A % 2 != 0) && (B % 2 != 0);

    cout << boolalpha;
    cout << "Обидва числа непарні: " << result << endl;


    // =====================================
    // Завдання Math10
    // =====================================

    cout << "\n=========================" << endl;
    cout << "Завдання Math10" << endl;
    cout << "=========================" << endl;

    double x;

    cout << "Введіть значення x: ";

    while (!(cin >> x))
    {
        cout << "Помилка! Введіть дійсне число: ";

        cin.clear();
        cin.ignore(10000, '\n');
    }
}
const double pi = 3.141592653589793;
