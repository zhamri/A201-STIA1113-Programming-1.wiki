## Instruction

1. MagicCopy Sdn. Bhd. is a  company located at UUM has three types of employees which are monthly workers, hourly workers and commission workers. Each type of employee has its own pay code:

|Pay Code|Employee Type     |
|--------|------------------|
|1       |Monthly Worker     |
|2       |Hourly Worker     |
|3       |Commission Worker |

1. The monthly worker is paid RM2000.00 per month. The hourly worker is paid RM30 per hour for the first 40 hours he/she works and “time-and-a-half” (1.5 times the hourly rate of RM30) for each of the hours above 40 hours (overtime hours). The commission worker receives RM500 plus 5.5% of their weekly sales.

1. You are asked by the company to write a Java program that can determine the salary for all employee types. The program must implement __Three (3)__ methods, namely calculatePayMonthlyWorker(), calculatePayHourlyWorker() and calculatePayCommWorker() to perform the salary calculations for the respective types of employee. Each of the methods returns the calculated salary amount.

1. The input for the program is the pay code and the appropriate information needed to calculate each employee’s salary based on the pay code. If the pay code entered is a negative value, the program will terminate. If it is invalid (other than 1 or 2 or 3), display an appropriate error message. The output is the calculated salary, which must be printed to __TWO (2)__ decimal places.

## The example format of input and output is as follows:

```
Welcome MagicCopy Sdn. Bhd.

Enter pay code: 1
Enter the number of workers: 2
Salary is RM4000.00 

Enter pay code: 2
Enter the number of workers: 2
Enter the number of hours worked: 50
Salary is RM3300.00 

Enter pay code: 4
Invalid code!

Enter pay code: 2
The monthly salary has been calculated!

Enter pay code: 3
Enter the number of workers: 1
Enter the amount of weekly sales: 10000
Salary is RM1050.00 

Enter pay code: -1
-------------------------------------------
Total Salaries need to be paid = RM8350.00 
-------------------------------------------
Thank You MagicCopy Sdn. Bhd.
```