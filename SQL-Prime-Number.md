## 1. Prime Number

The sql request calculates the **prime number** up to 1000.

## 2. How it woorks !!! 👍 

This portion of code tests if the variable i is a **prime number** with a complexity of O(sqrt(n)).

```sql

    not_prime: while x*x <= i do
        if mod(i, x) = 0 then
            set p = 0;
            leave not_prime;
        end if;
        set x = x + 1;
    end while not_prime;

```