* Unit Testing - To test developer code 
* Which is written and run by developer only.
* Unit Test cases are mainly focused on the methods.
* TestCase - 
* First we need to write method - business requirement (class Prime ) - (def is_given_number_prime_number(number))
* import unittest
* From com.utils.Prime import is_given_number_prime_number
Class UnitTestDemo(unittest.TestCase):
     def test_check_prime_number(self):
          self.assertTrue(is_given_number_prime_number(5))


---------
code
--------
com/Utils/CheckForPrimeNumber.py

def is_given_number_primer_number(number):
    flag = False
    for index in range(2,number):
        if (number % index) == 0:
            flag = False
            break
        else:
            flag =  True
    return flag

com/Utils/test_CheckForPrimeNumber.py

import unittest
from com.Utils.CheckForPrimeNumber import is_given_number_primer_number

class PrimeTestCases(unittest.TestCase):
    def test_is_number_prime(self):
        self.assertTrue(is_given_number_primer_number(6))

if __name__ == '__main__':
    unittest.main



