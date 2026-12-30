# Code Testing and Mistakes Identified

Both models generated Python code was examined and tested using different input values, including 1, 2, 3 and 10.

**Gemma 2B:**
The model generated a working iterative solution that uses a `while` loop to count prime numbers. Its `is_prime()` function correctly checks primality using the square-root method. However, despite describing the function as recursive, it does not actually use recursion. It also incorrectly returns 0 for inputs less than or equal to 1. Testing showed that it correctly returns 29 for `nth_prime(10)`, but fails for `nth_prime(1)`.

**Gemma 3 1B:**
The model attempted to implement recursion but used an incorrect recursive step, calling `find_nth_prime(n - 2)`. It also failed to include any primality checking logic. Testing showed that `find_nth_prime(2)` returns `None` instead of 3, `find_nth_prime(3)` returns 2 instead of 5, and `find_nth_prime(10)` returns `None` instead of 29. The example outputs mentioned in its comments are therefore inconsistent with the actual implementation.

**Conclusion:**
Gemma 2B generated a more functionally correct solution, although it failed to follow the recursion requirement. Gemma 3 1B generated a recursive-looking solution, but its logic was incorrect. This comparison demonstrates the importance of executing and testing AI-generated code rather than relying solely on the explanations provided by the models.

### Gemma 2B n=1
<img width="1267" height="757" alt="image" src="https://github.com/user-attachments/assets/58b77f05-9a36-4e07-b4bc-e5e59b0c581c" />

### Gemma 2B n>1
<img width="1272" height="790" alt="image" src="https://github.com/user-attachments/assets/cc09d3aa-7655-462b-a91e-0b9c9b3d8c4b" />

### Gemma 3 1B n=1
<img width="1265" height="752" alt="image" src="https://github.com/user-attachments/assets/d8092b95-dfcc-4021-a683-91bdc3506783" />

### Gemma 3 1B n=2
<img width="1272" height="766" alt="image" src="https://github.com/user-attachments/assets/ae73d140-fc44-4f61-abe2-59fe98f78e9b" />

### Gemma 3 1B n=3
<img width="1272" height="762" alt="image" src="https://github.com/user-attachments/assets/9d663bdf-43e6-42ce-b07f-89cbc15c966c" />

### Gemma 3 1B n=10
<img width="1267" height="762" alt="image" src="https://github.com/user-attachments/assets/f73f30f2-d372-4d18-a6f5-7a4b44cdc5e2" />
