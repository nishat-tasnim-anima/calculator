# calculator
a simple calculator using C++

#include <iostream>
#include <cmath>
using namespace std;
int main() {
    int choice;
    double num1, num2, result;
    do {
        cout << "\n===== SCIENTIFIC CALCULATOR =====\n";
        cout << "1. Addition (+)\n";
        cout << "2. Subtraction (-)\n";
        cout << "3. Multiplication (*)\n";
        cout << "4. Division (/)\n";
        cout << "5. Power (x^y)\n";
        cout << "6. Square Root\n";
        cout << "7. Modulus (%)\n";
        cout << "8. Sine (sin)\n";
        cout << "9. Cosine (cos)\n";
        cout << "10. Tangent (tan)\n";
        cout << "11. Logarithm (log)\n";
        cout << "12. Natural Log (ln)\n";
        cout << "13. Exit\n";
        cout << "\nEnter your choice: ";
        cin >> choice;
        switch (choice) {
            case 1:
                cout << "Enter two numbers: ";
                cin >> num1 >> num2;
                result = num1 + num2;
                cout << "Result = " << result;
                break;

            case 2:
                cout << "Enter two numbers: ";
                cin >> num1 >> num2;
                result = num1 - num2;
                cout << "Result = " << result;
                break;

            case 3:
                cout << "Enter two numbers: ";
                cin >> num1 >> num2;
                result = num1 * num2;
                cout << "Result = " << result;
                break;

            case 4:
                cout << "Enter two numbers: ";
                cin >> num1 >> num2;

                if (num2 != 0)
                    cout << "Result = " << num1 / num2;
                else
                    cout << "Error! Division by zero.";

                break;

            case 5:
                cout << "Enter base and exponent: ";
                cin >> num1 >> num2;
                result = pow(num1, num2);
                cout << "Result = " << result;
                break;

            case 6:
                cout << "Enter a number: ";
                cin >> num1;

                if (num1 >= 0)
                    cout << "Result = " << sqrt(num1);
                else
                    cout << "Error! Negative number.";

                break;

            case 7:
                cout << "Enter two integers: ";
                cin >> num1 >> num2;

                if ((int)num2 != 0)
                    cout << "Result = " << (int)num1 % (int)num2;
                else
                    cout << "Error! Division by zero.";

                break;

            case 8:
                cout << "Enter angle in degrees: ";
                cin >> num1;
                result = sin(num1 * 3.14159265 / 180);
                cout << "Result = " << result;
                break;

            case 9:
                cout << "Enter angle in degrees: ";
                cin >> num1;
                result = cos(num1 * 3.14159265 / 180);
                cout << "Result = " << result;
                break;

            case 10:
                cout << "Enter angle in degrees: ";
                cin >> num1;

                if (fmod(num1, 180.0) == 90.0)
                    cout << "Error! Tangent is undefined.";
                else {
                    result = tan(num1 * 3.14159265 / 180);
                    cout << "Result = " << result;
                }

                break;

            case 11:
                cout << "Enter a number: ";
                cin >> num1;

                if (num1 > 0)
                    cout << "Result = " << log10(num1);
                else
                    cout << "Error! Enter a positive number.";
                break;
            case 12:
                cout << "Enter a number: ";
                cin >> num1;

                if (num1 > 0)
                    cout << "Result = " << log(num1);
                else
                    cout << "Error! Enter a positive number.";

                break;

            case 13:
                cout << "\nThank you for using the calculator!";
                break;

            default:
                cout << "Invalid choice! Try again.";
        }

        cout << "\n";

    } while (choice != 13);

    return 0;
}
