Problem
> ![image](https://user-images.githubusercontent.com/115369034/194767447-bd10ff91-cfaa-4bc3-928d-ed32c91acb58.png)

***

Solution
**import java.text.NumberFormat;**
**import java.util.Scanner;**

**public class Mortage {**
    **public static void main(String[] args) {**
        **final byte MONTH_IN_YEAR = 12;**
        **final byte PERCENT = 100;**
        **Scanner scanner = new Scanner(System.in);**
        **//Input Principal**
        **System.out.print("Principal: ");**
        **int principal = scanner.nextInt();**
        **//Input Annual Interest Rate**
        **System.out.print("Annual Interest Rate: ");**
        **float annualInterest = scanner.nextFloat();**
        **float monthlyInterest = annualInterest / MONTH_IN_YEAR / PERCENT;**
        **//Input years**
        **System.out.print("Period (years): ");**
        **byte years = scanner.nextByte();**
        **int numberOfPayments = years * MONTH_IN_YEAR;**
        **//Calculate mortgage**
        **double mortgage = principal**
                *** (monthlyInterest * Math.pow(1 + monthlyInterest, numberOfPayments))**
                **/ (Math.pow(1 + monthlyInterest, numberOfPayments) -1);**

        **//输出 currency $**
        **String mortgageFormatted = NumberFormat.getCurrencyInstance().format(mortgage);**
        **System.out.println("Mortgage: " + mortgageFormatted);**

    **}**
**}**



> ![image](https://user-images.githubusercontent.com/115369034/194767414-5cd85a09-f061-4bfd-bc5d-9143be6fce5e.png)
