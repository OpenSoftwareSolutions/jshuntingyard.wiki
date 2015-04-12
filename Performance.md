## Performance Tests
Run the test class "org.oss.performance.PerformanceTest" to see how JSHuntingYard perform against JEval.
There is a significant difference in the speed. 

## What makes the difference?
* JSHuntingYard doesn't calculate the number of parameters etc.
* JSHuntingYard has less string handling. 
* JSHuntingYard avoids running through the parsing and evaluation more then one time. 

## Concrete performance numbers
* **JEval** with parsing and evaluation together, time elapsed within _780 ms_
* **JSHuntingYard** with parsing and evaluation together, time elapsed within _399 ms_
* **JEval** with parsing separated from evaluation, time elapsed within _432 ms_
* **JSHuntingYard** with parsing separated from evaluation, time elapsed within _97 ms_
* **Compiled - Java byte code execution** using JSHuntingYard, time elapsed within **_13 ms_**