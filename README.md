# security-in-computing-RMIT-
This is security in computing Assignment 2 python codes at the RMIT university. 

## Setup

### 1. Install the libraries

```bash
pip install cryptography opencv-python numpy
```

- Python **3.8 or later** is required (task5 uses `pow(E, -1, L)`).

### 2. Folder structure

The code does not create `keys/` and `output/` automatically, so **create them before running**.

```
.
├── task1-aes-cbc.py
├── task2-aes-cbc.py
├── task3-rsa.py
├── task4-hybrid.py
├── task5-rsa-manual.py
├── task6-hide-and-seek.py
├── input/
│   ├── task1.txt      # used by task1 and task4
│   ├── task3.txt      # used by task3 (190 bytes or less)
│   └── base.jpg       # used by task6
├── keys/              # stores keys for task3 and task4 (can be empty)
└── output/            # stores results (can be empty)
```

### 3. How to run

```bash
python task1-aes-cbc.py
```

Run the other tasks the same way by changing the file name. File paths are based on the script's location, so the code works on Windows, macOS and Linux.

## Notes

- This code is **for learning purposes only**. Avoid practices such as hard-coding passwords in the code or printing keys to the screen in real-world use.
- task5 encrypts one character at a time, so the same character always produces the same ciphertext. This is not secure for real-world use.
- task6 does not include a function to extract (seek) the hidden message.

## References

- Cryptography documentation: https://cryptography.io/en/latest/
- Canvas course materials: Lectorials 5.1, 5.2, 6.1, 6.2, 7.1–7.3, 8.1, 8.2
- RSA (task5)
  - https://youtu.be/D_PfV_IcUdA
  - https://www.askpython.com/python/examples/rsa-algorithm-in-python
  - https://pythonmania.org/python-program-for-rsa-algorithm/
- Steganography (task6)
  - https://daniellerch.me/stego/intro/lsb-en/
  - https://www.geeksforgeeks.org/image-based-steganography-using-python/
  - https://youtu.be/JeV-WKK1A9Y
