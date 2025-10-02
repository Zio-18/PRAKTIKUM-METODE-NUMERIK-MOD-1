#include <iostream>
#include <iomanip>
#include <cmath>
#include <vector>

using namespace std;

double g(double x) {
    return -pow(x,3) + pow(x,2) - 2*x + (x+2)*exp(-2*x);
}
void metodeSecant(double a, double b, double tol, int maxIter) {
    cout << "\n   Penyelesaian dengan Metode Secant\n";
    cout << "   Interval awal: [" << a << ", " << b << "]\n";
    cout << "   Toleransi     : " << tol << "\n\n";
    double x0 = a, x1 = b;
    double f0 = g(x0), f1 = g(x1);
    double x2, galat = 1.0;
    cout << left << setw(8) << "Iter"
         << setw(18) << "x_(k-1)"
         << setw(18) << "x_k"
         << setw(18) << "x_(k+1)"
         << setw(18) << "g(x_k)"
         << setw(18) << "Error" << "\n";
    cout << string(88, '-') << "\n";
    for (int k = 1; k <= maxIter; k++) {
        double penyebut = f1 - f0;
        if (fabs(penyebut) < 1e-18) {
            cout << "Metode gagal: penyebut mendekati nol.\n";
            return;
        }
        x2 = x1 - f1 * (x1 - x0) / penyebut;
        galat = (fabs(x2) > 0) ? fabs((x2 - x1)/x2) : fabs(x2 - x1);
        cout << left << setw(8) << k
             << setw(18) << x0
             << setw(18) << x1
             << setw(18) << x2
             << setw(18) << f1
             << setw(18) << galat << "\n";
        if (galat < tol) {
            cout << string(88, '-') << "\n   ===== Kesimpulan =====\n";
            cout << "   Akar hampiran = " << setprecision(12) << x2 << " setelah " << k << " iterasi.\n";
            cout << "   g(x) pada akar = " << g(x2) << ", galat akhir = " << galat << "\n";
            return;
        }
        x0 = x1; f0 = f1;
        x1 = x2; f1 = g(x1);
    }
    cout << "Batas iterasi " << maxIter << " tercapai tanpa konvergensi.\n";
}
int main() {
    double awal1 = 0.0, awal2 = 1.0;
    int batasIter = 100;
    vector<double> daftarTol = {0.0001, 0.000001, 0.000000000001};
    cout << "===== Penyelesaian Non-linear Metode Secant =====\n";
    for (auto eps : daftarTol) {
        metodeSecant(awal1, awal2, eps, batasIter);
    }
    return 0;
}
# PRAKTIKUM-METODE-NUMERIK-MOD-1
