# Lab4-Function
#include <iostream>
using namespace std;

int factorialRecursive(int n) {
    if (n <= 1) return 1;
    return n * factorialRecursive(n - 1);
}

int factorialIterative(int n) {
    int result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}

bool isPrime(int n) {
    if (n <= 1) return false;
    for (int i = 2; i <= n / 2; i++) {
        if (n % i == 0) return false;
    }
    return true;
}

int main() {
    int num;
    cout << "Enter number: ";
    cin >> num;

    cout << "Factorial (Recursive): " << factorialRecursive(num) << endl;
    cout << "Factorial (Iterative): " << factorialIterative(num) << endl;

    if (isPrime(num))
        cout << "Prime Number" << endl;
    else
        cout << "Not Prime" << endl;

    return 0;
}
