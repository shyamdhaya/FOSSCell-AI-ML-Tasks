### Model Comparison: Gemma 2 2B vs Gemma 3 1B

**Hardware:** AMD Ryzen 7 250, NVIDIA RTX 5050 Laptop GPU (8GB VRAM), 16GB RAM. Both models were run using Ollama in Ubuntu 26.04.1 LTS via WSL2.

**Performance:** Gemma 3 1B was able to generate tokens at 150.69 tokens/s whereas Gemma 2 2B generated at 31.82 tokens/s. However, Gemma 3 1B took much longer to evaluate the prompt and hence the overall time was ~99s compared to ~59s for Gemma 2 2B.

**Code Quality:** Gemma 2 2B gave an iterative solution using a while loop (didn’t meet the recursive requirement). Gemma 3 1B tried to give a recursive answer but the recursion needs more verification to see if it is correct.

**Conclusion:** Gemma 3 1B showed that it could do the token generation much quicker but Gemma 2 2B finished quicker in this particular test. Both need some form of verification.
