#include <iostream>
#include <string>
#include <sstream>
#include <cmath>

using namespace std;

// =====================================================
// LABORATORNA ROBOTA No. 4
// Varianty: Proc34, Proc18, Integer41
// Tema: Strukturuvannia prohram z vykorystanniam funktsii
// =====================================================


// =====================================================
// OHOLOSHENNIA FUNKTSII (DO MAIN)
// =====================================================

// Funktsiia vvedennia tsiloho chysla z perevirkoiu
bool readInt(const string& message, int& value,
             int minValue, int maxValue);

// Funktsiia vvedennia diisnoho chysla z perevirkoiu
bool readDouble(const string& message, double& value,
                double minValue, double maxValue);


// ---------------- ZAVDANNIA 1 ----------------

// Proc34: perevirka parnosti chysla
bool Even(int K);

// Proc18: obchyslennia oporu paralelnykh rezystoriv
void ResistorParallel(double R1, double R2, double& R);

// Protsedura vykonannia Proc34
void taskProc34();

// Protsedura vykonannia Proc18
void taskProc18();


// ---------------- ZAVDANNIA 2 ----------------

// Integer41: vvedennia sumy z perevirkoiu
bool inputMoney(int& M);

// Integer41: obchyslennia kilkosti monet ta reshty
void calculateCoins(int M, int& coins, int& remainder);

// Integer41: vyvedennia rezultativ
void outputCoins(int coins, int remainder);

// Protsedura vykonannia Integer41
void taskInteger41();


// =====================================================
// HOLOVNA FUNKTSIIA MAIN
// =====================================================

int main()
{
    int choice;

    cout << "=====================================\n";
    cout << "       LABORATORNA ROBOTA No. 4\n";
    cout << "=====================================\n";

    cout << "Tema: Funktsii u movi C++\n";
    cout << "Varianty: 34, 18, 41\n\n";

    cout << "Oberit zavdannia:\n";
    cout << "1 - Proc34: Parni chysla\n";
    cout << "2 - Proc18: Paralelni rezystory\n";
    cout << "3 - Integer41: Monety po 5 hrn\n";
    cout << "0 - Vykhid\n\n";

    if (!readInt("Vash vybir: ", choice, 0, 3))
    {
        cout << "Pomylka: nekorektnyi vybir!\n";
        return 1;
    }

    // Vybir zavdannia za dopomohoiu switch
    switch (choice)
    {
    case 1:
        taskProc34();
        break;

    case 2:
        taskProc18();
        break;

    case 3:
        taskInteger41();
        break;

    case 0:
        cout << "Zavershennia prohramy.\n";
        break;

    default:
        cout << "Pomylka vyboru!\n";
        break;
    }

    return 0;
}


// =====================================================
// VYZNACHENNIA FUNKTSII (PISLIA MAIN)
// =====================================================


// =====================================================
// FUNKTSIIA VVEDENNIA TSILOHO CHYSLA
// =====================================================

bool readInt(const string& message, int& value,
             int minValue, int maxValue)
{
    string line;
    int temp;
    char extra;

    cout << message;

    // Zchytuvannia vsioho riadka
    if (!getline(cin, line))
    {
        cout << "Pomylka chytannia danykh!\n";
        return false;
    }

    istringstream input(line);

    // Perevirka tsiloho chysla bez zaivykh symvoliv
    if (!(input >> temp) || (input >> extra))
    {
        cout << "Pomylka: vvedit tsile chyslo!\n";
        return false;
    }

    // Perevirka dopustymoho diapazonu
    if (temp < minValue || temp > maxValue)
    {
        cout << "Pomylka: chyslo povynno buty v diapazoni ["
             << minValue << "; " << maxValue << "]!\n";

        return false;
    }

    value = temp;

    return true;
}


// =====================================================
// FUNKTSIIA VVEDENNIA DIISNOHO CHYSLA
// =====================================================

bool readDouble(const string& message, double& value,
                double minValue, double maxValue)
{
    string line;
    double temp;
    char extra;

    cout << message;

    if (!getline(cin, line))
    {
        cout << "Pomylka chytannia danykh!\n";
        return false;
    }

    istringstream input(line);

    // Perevirka pravilnosti diisnoho chysla
    if (!(input >> temp) || (input >> extra))
    {
        cout << "Pomylka: vvedit diisne chyslo!\n";
        return false;
    }

    // Perevirka diapazonu ta skinchennosti chysla
    if (!isfinite(temp) ||
        temp < minValue ||
        temp > maxValue)
    {
        cout << "Pomylka: chyslo povynno buty v diapazoni vid "
             << minValue << " do " << maxValue << "!\n";

        return false;
    }

    value = temp;

    return true;
}


// =====================================================
// ZAVDANNIA 1. PROC34
// =====================================================

// Funktsiia povertaie true, yakshcho chyslo parne.
// Yakshcho chyslo neparne, povertaie false.

bool Even(int K)
{
    return K % 2 == 0;
}


// Protsedura obrobky piaty tsilykh chysel.
// Tsykly ne vykorystovuiutsia.

void taskProc34()
{
    int K1, K2, K3, K4, K5;
    int count = 0;

    cout << "\n=====================================\n";
    cout << "       ZAVDANNIA PROC34\n";
    cout << "=====================================\n";

    cout << "Vvedit 5 tsilykh chysel.\n";
    cout << "Dopustymyi diapazon: [-100; 100]\n\n";

    // Vvedennia piaty chysel z perevirkoiu
    if (!readInt("K1 = ", K1, -100, 100) ||
        !readInt("K2 = ", K2, -100, 100) ||
        !readInt("K3 = ", K3, -100, 100) ||
        !readInt("K4 = ", K4, -100, 100) ||
        !readInt("K5 = ", K5, -100, 100))
    {
        cout << "Obchyslennia skasovano.\n";
        return;
    }

    // Piat okremykh vyklykiv funktsii Even
    if (Even(K1))
        count++;

    if (Even(K2))
        count++;

    if (Even(K3))
        count++;

    if (Even(K4))
        count++;

    if (Even(K5))
        count++;

    // Vyvedennia rezultatu
    cout << "\nRezultat:\n";
    cout << "Kilkist parnykh chysel: "
         << count << endl;
}


// =====================================================
// ZAVDANNIA 1. PROC18
// =====================================================

// Protsedura obchyslennia zahalnoho oporu
// dvokh paralelno ziednanykh rezystoriv.
//
// R1, R2 - vkhidni parametry
// R - vykhidnyi parametr za posylanniam
//
// Formula:
// R = (R1 * R2) / (R1 + R2)

void ResistorParallel(double R1, double R2, double& R)
{
    R = (R1 * R2) / (R1 + R2);
}


// Protsedura rozrakhunku trokh par rezystoriv.
// Tsykly ne vykorystovuiutsia.

void taskProc18()
{
    double R1, R2;
    double R3, R4;
    double R5, R6;

    double result1, result2, result3;

    cout << "\n=====================================\n";
    cout << "       ZAVDANNIA PROC18\n";
    cout << "=====================================\n";

    cout << "Obchyslennia oporu paralelnykh rezystoriv.\n";
    cout << "Vvedit opory trokh par rezystoriv.\n";
    cout << "Opir povynen buty bilshym za 0.\n\n";

    // Vvedennia pershoi pary
    cout << "Persha para:\n";

    if (!readDouble("R1 = ", R1, 0, 100) ||
        !readDouble("R2 = ", R2, 0, 100))
    {
        cout << "Obchyslennia skasovano.\n";
        return;
    }

    // Perevirka dodatnoho oporu
    if (R1 <= 0 || R2 <= 0)
    {
        cout << "Pomylka: opir povynen buty dodatnym!\n";
        return;
    }

    // Vvedennia druhoi pary
    cout << "\nDruha para:\n";

    if (!readDouble("R3 = ", R3, 0, 100) ||
        !readDouble("R4 = ", R4, 0, 100))
    {
        cout << "Obchyslennia skasovano.\n";
        return;
    }

    if (R3 <= 0 || R4 <= 0)
    {
        cout << "Pomylka: opir povynen buty dodatnym!\n";
        return;
    }

    // Vvedennia tretoi pary
    cout << "\nTretia para:\n";

    if (!readDouble("R5 = ", R5, 0, 100) ||
        !readDouble("R6 = ", R6, 0, 100))
    {
        cout << "Obchyslennia skasovano.\n";
        return;
    }

    if (R5 <= 0 || R6 <= 0)
    {
        cout << "Pomylka: opir povynen buty dodatnym!\n";
        return;
    }

    // Try okremi vyklyky protsedury
    ResistorParallel(R1, R2, result1);
    ResistorParallel(R3, R4, result2);
    ResistorParallel(R5, R6, result3);

    // Vyvedennia rezultativ
    cout << "\nRezultaty:\n";

    cout << "Opir pershoi pary: "
         << result1 << " Om\n";

    cout << "Opir druhoi pary: "
         << result2 << " Om\n";

    cout << "Opir tretoi pary: "
         << result3 << " Om\n";
}


// =====================================================
// ZAVDANNIA 2. INTEGER41
// =====================================================

// Funktsiia vvedennia sumy hroshei.
// Povertaie true, yakshcho dani korektni.
// Povertaie false pry pomyltsi.

bool inputMoney(int& M)
{
    cout << "\nVvedit sumu hroshei u hryvniakh.\n";

    return readInt("M = ", M, 0, 100);
}


// Funktsiia obchyslennia kilkosti monet po 5 hrn
// ta zalyshku hroshei.
//
// M - vkhidnyi parametr
// coins - kilkist monet
// remainder - zalyshok

void calculateCoins(int M, int& coins, int& remainder)
{
    // Tsilochyselne dilennia
    coins = M / 5;

    // Zalyshok vid dilennia
    remainder = M % 5;
}


// Protsedura vyvedennia rezultativ

void outputCoins(int coins, int remainder)
{
    cout << "\nRezultat:\n";

    cout << "Kilkist monet po 5 hrn: "
         << coins << endl;

    cout << "Zalyshok hroshei: "
         << remainder << " hrn\n";
}


// Protsedura vykonannia Integer41.
// Vykorystovuie try okremi funktsii:
// vvedennia, obchyslennia ta vyvedennia.

void taskInteger41()
{
    int M;
    int coins;
    int remainder;

    cout << "\n=====================================\n";
    cout << "       ZAVDANNIA INTEGER41\n";
    cout << "=====================================\n";

    // Perevirka vvedenykh danykh
    if (!inputMoney(M))
    {
        cout << "Pomylka vvedennia!\n";
        cout << "Obchyslennia skasovano.\n";
        return;
    }

    // Obchyslennia kilkosti monet ta zalyshku
    calculateCoins(M, coins, remainder);

    // Vyvedennia rezultatu
    outputCoins(coins, remainder);
}
