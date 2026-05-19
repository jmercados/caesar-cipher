# Caesar Cipher

A Python implementation of the classic Caesar Cipher encryption algorithm.

## What it does
Encrypts and decrypts text by shifting each letter a specified number of positions in the alphabet.

## How to use it
```python
encrypted = encrypt('Hello', 3)  # Returns 'Khoor'
decrypted = decrypt('Khoor', 3)  # Returns 'Hello'
```

## Validations
- Shift must be an integer
- Shift must be between 1 and 25

## What I learned
- Functions and scope in Python
- String manipulation with `maketrans`
- Input validation