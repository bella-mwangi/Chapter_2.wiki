**##  2.1 Identify and fix the errors in the following code:**

>  public class Test {
>    public void main(string[] args) {
>      double i = 50.0;
>      double k = i + 50.0;
>      double j = k + 1;

>  System.out.println("j is " + j + " and
>  k is " + k);
>  }
> }
The string "and k is" in the print line is broken by the end line. There are missing quotes at the end of the statement and the line under it is not a statement. To correct this, add quotation marks at the end of the first line and begining of the second, and then concatenate. 
     System.out.println("j is " +j + " and " 
                           + "k is " + k); 
 