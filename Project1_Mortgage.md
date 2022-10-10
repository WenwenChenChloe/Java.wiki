Problem
> ![image](https://user-images.githubusercontent.com/115369034/194767447-bd10ff91-cfaa-4bc3-928d-ed32c91acb58.png)

***

Solution
_****import java.text.NumberFormat;****_
_****import java.util.Scanner;****_

_****public class Mortage {****_
    _****public static void main(String[] args) {****_
        _****final byte MONTH_IN_YEAR = 12;****_
        _****final byte PERCENT = 100;****_
        _****Scanner scanner = new Scanner(System.in);****_
        _****//Input Principal****_
        _****System.out.print("Principal: ");****_
        _****int principal = scanner.nextInt();****_
        _****//Input Annual Interest Rate****_
        _****System.out.print("Annual Interest Rate: ");****_
        _****float annualInterest = scanner.nextFloat();****_
        _****float monthlyInterest = annualInterest / MONTH_IN_YEAR / PERCENT;****_
        _****//Input years****_
        _****System.out.print("Period (years): ");****_
        _****byte years = scanner.nextByte();****_
        _****int numberOfPayments = years * MONTH_IN_YEAR;****_
        _****//Calculate mortgage****_
        _****double mortgage = principal****_
                _***** (monthlyInterest * Math.pow(1 + monthlyInterest, numberOfPayments))****_
                _****/ (Math.pow(1 + monthlyInterest, numberOfPayments) -1);****_

        _****//输出 currency $****_
        _****String mortgageFormatted = NumberFormat.getCurrencyInstance().format(mortgage);****_
        _****System.out.println("Mortgage: " + mortgageFormatted);****_

    _****}****_
_****}****_



> ![image](https://user-images.githubusercontent.com/115369034/194767414-5cd85a09-f061-4bfd-bc5d-9143be6fce5e.png)
