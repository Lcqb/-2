#include <iostream>
#include <cmath>
#include <limits>

using namespace std;

// Оголошення функцій для виконання завдань
void task_if35();
void task_geom6();
void task_if34();

int main()
{
    int menu;

    // Головне меню програми
    cout << "===== LABORATORNA ROBOTA 3 =====" << endl;
    cout << "1 - Zavdannia If35" << endl;
    cout << "2 - Geometrychne zavdannia 6" << endl;
    cout << "3 - Zavdannia If34" << endl;
    cout << "Vyberit zavdannia (1-3): ";

    cin >> menu;

    // Перевірка правильності введення номера завдання
    if (!cin)
    {
        cout << "Pomylka! Vvedit tsile chyslo." << endl;
        return 1;
    }

    // Вибір завдання за допомогою switch
    switch (menu)
    {
        case 1:
            task_if35();
            break;

        case 2:
            task_geom6();
            break;

        case 3:
            task_if34();
            break;

        default:
            cout << "Pomylka! Vyberit 1, 2 abo 3." << endl;
            break;
    }

    return 0;
}


// ==========================================
// ЗАВДАННЯ 1 - IF35
// ==========================================

// Для заданого дійсного x знайти значення функції:
// u(x) = -x^2, якщо x <= 0
// u(x) = x, якщо 0 < x <= 3
// u(x) = 9 - x, якщо x > 3

void task_if35()
{
    double x;
    double result;

    cout << "\n===== IF35 =====" << endl;
    cout << "Vvedit x: ";
    cin >> x;

    // Перевірка правильності введених даних
    if (!cin || !isfinite(x))
    {
        cout << "Pomylka! Nekorektne chyslo." << endl;
        return;
    }

    // Обчислення функції залежно від значення x
    if (x <= 0)
    {
        result = -x * x;
    }
    else if (x <= 3)
    {
        result = x;
    }
    else
    {
        result = 9 - x;
    }

    // Перевірка діапазону цілого типу
    if (!isfinite(result) ||
        result < numeric_limits<int>::min() ||
        result > numeric_limits<int>::max())
    {
        cout << "Pomylka! Rezultat poza diapazonom int."
             << endl;
        return;
    }

    // Перетворення результату на цілий тип
    int u = static_cast<int>(result);

    // Виведення результату
    cout << "u(x) = " << u << endl;
}


// ==========================================
// ЗАВДАННЯ 2 - ГЕОМЕТРИЧНИЙ ВАРІАНТ 6
// ==========================================

// Дано координати точки (x, y).
// Необхідно визначити, чи належить точка
// жовтій області великого кола.
//
// r1 - радіус внутрішніх кіл
// r2 - радіус зовнішнього кола
// a  - відстань між центром великого кола
//      та центрами внутрішніх кіл

void task_geom6()
{
    double r1, r2, a;
    double x, y;

    cout << "\n===== GEOMETRYCHNE ZAVDANNIA 6 ====="
         << endl;

    // Введення радіуса внутрішніх кіл
    cout << "Vvedit radius vnutrishnikh kil r1: ";
    cin >> r1;

    // Введення радіуса зовнішнього кола
    cout << "Vvedit radius zovnishnoho kola r2: ";
    cin >> r2;

    // Введення відстані між центрами
    cout << "Vvedit vidstan a: ";
    cin >> a;

    // Перевірка коректності параметрів
    if (!cin || !isfinite(r1) || !isfinite(r2) ||
        !isfinite(a) ||
        r1 <= 0 || r2 <= 0 || a <= 0 ||
        a + r1 > r2)
    {
        cout << "Pomylka! Nekorektni parametry."
             << endl;
        return;
    }

    // Введення координат точки
    cout << "Vvedit koordynatu x: ";
    cin >> x;

    cout << "Vvedit koordynatu y: ";
    cin >> y;

    // Перевірка введених координат
    if (!cin || !isfinite(x) || !isfinite(y))
    {
        cout << "Pomylka! Nekorektni koordynaty."
             << endl;
        return;
    }

    // Обчислення координат центрів малих кіл.
    // Центри розташовані під кутом 45 градусів.

    double c = a / sqrt(2.0);

    // Центр першого малого кола
    double x1 = -c;
    double y1 = c;

    // Центр другого малого кола
    double x2 = c;
    double y2 = -c;

    // Відстань від точки до початку координат
    double d0 = hypot(x, y);

    // Відстань від точки до першого малого кола
    double d1 = hypot(x - x1, y - y1);

    // Відстань від точки до другого малого кола
    double d2 = hypot(x - x2, y - y2);

    // Перевірка належності великому колу
    bool insideOuter = d0 <= r2;

    // Перевірка належності малим колам
    bool insideCircle1 = d1 <= r1;
    bool insideCircle2 = d2 <= r1;

    // Точка належить жовтій області,
    // якщо вона знаходиться у великому колі,
    // але не знаходиться у малих колах

    bool insideYellow =
        insideOuter &&
        !insideCircle1 &&
        !insideCircle2;

    // Виведення результату перевірки
    if (insideYellow)
    {
        cout << "Tochka nalezhyt zhovtii oblasti."
             << endl;
    }
    else
    {
        cout << "Tochka NE nalezhyt zhovtii oblasti."
             << endl;
    }
}


// ==========================================
// ЗАВДАННЯ 3 - IF34
// ==========================================

// Для заданого дійсного x знайти значення функції:
// v(x) = x^2 - 2*x, якщо x < 1
// v(x) = 2*x + 1, якщо 1 <= x <= 3
// v(x) = 7, якщо x > 3

void task_if34()
{
    double x;
    double result;

    cout << "\n===== IF34 =====" << endl;
    cout << "Vvedit x: ";
    cin >> x;

    // Перевірка правильності введених даних
    if (!cin || !isfinite(x))
    {
        cout << "Pomylka! Nekorektne chyslo." << endl;
        return;
    }

    // Обчислення функції залежно від значення x
    if (x < 1)
    {
        result = x * x - 2 * x;
    }
    else if (x <= 3)
    {
        result = 2 * x + 1;
    }
    else
    {
        result = 7;
    }

    // Перевірка діапазону цілого типу
    if (!isfinite(result) ||
        result < numeric_limits<int>::min() ||
        result > numeric_limits<int>::max())
    {
        cout << "Pomylka! Rezultat poza diapazonom int."
             << endl;
        return;
    }

    // Перетворення результату на цілий тип
    int v = static_cast<int>(result);

    // Виведення результату
    cout << "v(x) = " << v << endl;
}
