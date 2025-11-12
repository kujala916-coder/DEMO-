/**
 * @file rational.cpp
 * @brief Implementation of the Rational class for rational number arithmetic.
 */

#include <iostream>
#include <stdexcept>

/**
 * @class Rational
 * @brief Represents a rational number with numerator and denominator.
 */
class Rational {
private:
    int numerator_; ///< Numerator of the rational number.
    int denominator_; ///< Denominator of the rational number.

    /**
     * @brief Calculates the greatest common divisor (GCD) of two numbers.
     * @param a First number.
     * @param b Second number.
     * @return GCD of a and b.
     */
    int gcd(int a, int b) const {
        if (b == 0) return a;
        return gcd(b, a % b);
    }

    /**
     * @brief Simplifies the rational number to its simplest form.
     */
    void simplify() {
        int commonDivisor = gcd(numerator_, denominator_);
        numerator_ /= commonDivisor;
        denominator_ /= commonDivisor;
    }

public:
    /**
     * @brief Constructor for Rational class.
     * @param num Numerator of the rational number (default is 0).
     * @param denom Denominator of the rational number (default is 1).
     * @throws std::invalid_argument if denominator is zero.
     */
    Rational(int num = 0, int denom = 1) : numerator_(num), denominator_(denom) {
        if (denominator_ == 0) {
            throw std::invalid_argument("Denominator cannot be zero");
        }
        simplify();
    }

    /**
     * @brief Overloads the + operator for rational number addition.
     * @param other Rational number to add.
     * @return Sum of the two rational numbers.
     */
    Rational operator+(const Rational& other) const {
        int newNumerator = numerator_ * other.denominator_ + other.numerator_ * denominator_;
        int newDenominator = denominator_ * other.denominator_;
        return Rational(newNumerator, newDenominator);
    }

    /**
     * @brief Overloads the - operator for rational number subtraction.
     * @param other Rational number to subtract.
     * @return Difference of the two rational numbers.
     */
    Rational operator-(const Rational& other) const {
        int newNumerator = numerator_ * other.denominator_ - other.numerator_ * denominator_;
        int newDenominator = denominator_ * other.denominator_;
        return Rational(newNumerator, newDenominator);
    }

    /**
     * @brief Overloads the * operator for rational number multiplication.
     * @param other Rational number to multiply.
     * @return Product of the two rational numbers.
     */
    Rational operator*(const Rational& other) const {
        int newNumerator = numerator_ * other.numerator_;
        int newDenominator = denominator_ * other.denominator_;
        return Rational(newNumerator, newDenominator);
    }

    /**
     * @brief Overloads the / operator for rational number division.
     * @param other Rational number to divide by.
     * @return Quotient of the two rational numbers.
     * @throws std::invalid_argument if other is zero.
     */
    Rational operator/(const Rational& other) const {
        if (other.numerator_ == 0) {
            throw std::invalid_argument("Cannot divide by zero");
        }
        int newNumerator = numerator_ * other.denominator_;
        int newDenominator = denominator_ * other.numerator_;
        return Rational(newNumerator, newDenominator);
    }

    /**
     * @brief Overloads the << operator for printing rational numbers.
     * @param os Output stream.
     * @param rational Rational number to print.
     * @return Output stream.
     */
    friend std::ostream& operator<<(std::ostream& os, const Rational& rational) {
        if (rational.denominator_ == 1) {
            os << rational.numerator_;
        } else {
            os << rational.numerator_ << "/" << rational.denominator_;
        }
        return os;
    }
};

int main() {
    // Create rational numbers
    Rational a(1, 2);
    Rational b(1, 3);
    Rational c(2, 4);

    // Perform arithmetic operations
    std::cout << "a = " << a << std::endl;
    std::cout << "b = " << b << std::endl;
    std::cout << "c = " << c << std::endl;
    std::cout << "a + b = " << a + b << std::endl;
    std::cout << "a - b = " << a - b << std::endl;
    std::cout << "a * b = " << a * b << std::endl;
    std::cout << "a / b = " << a / b << std::endl;

    return 0;
}
