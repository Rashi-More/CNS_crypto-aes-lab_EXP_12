AES Security Analysis: ECB vs CBC
Overview

This project demonstrates the security differences between AES (Advanced Encryption Standard) using ECB (Electronic Codebook) and CBC (Cipher Block Chaining) modes.

The experiment encrypts the same plaintext using both modes and compares their ciphertext blocks to demonstrate how ECB can reveal repeated plaintext patterns, while CBC hides those patterns through chaining and the use of a random Initialization Vector (IV).

Technologies Used
Python 3
PyCryptodome
AES-128 encryption
ECB mode
CBC mode
Google Colab / Jupyter Notebook
Installation

Install the required cryptography library using:

pip install pycryptodome

How It Works

The program performs the following operations:

Defines a 16-byte AES-128 key.
Creates plaintext containing repeated data.
Encrypts the plaintext using AES-ECB.
Decrypts the ECB ciphertext.
Splits the ECB ciphertext into 16-byte blocks.
Counts repeated ECB ciphertext blocks.
Encrypts the same plaintext using AES-CBC.
Generates a random 16-byte IV for CBC.
Decrypts the CBC ciphertext.
Splits the CBC ciphertext into blocks.
Compares the uniqueness of ECB and CBC ciphertext blocks.
Verifies that both encryption methods successfully recover the original plaintext.
Example Plaintext

The experiment intentionally uses repeated plaintext:

TEMP=30C;TEMP=30C;TEMP=30C;TEMP=30C;TEMP=30C;TEMP=30C;


The repeated values make it easier to observe the pattern leakage problem associated with ECB.

ECB Mode

In ECB mode, each plaintext block is encrypted independently.

If two plaintext blocks are identical and the same key is used, their ciphertext blocks will also be identical.

Therefore, repeated ciphertext blocks may reveal information about patterns in the original plaintext.

The program checks this using:

len(set(ecb_blocks))


If the number of unique blocks is smaller than the total number of blocks, repeated ciphertext blocks exist.

CBC Mode

CBC mode combines each plaintext block with the previous ciphertext block before encryption.

The first block uses a randomly generated Initialization Vector (IV).

iv = get_random_bytes(AES.block_size)


Because the IV is random and subsequent blocks depend on previous ciphertext blocks, identical plaintext patterns do not normally produce identical ciphertext blocks.

AES Block Size

AES operates on blocks of 16 bytes.

The program uses:

AES.block_size


to determine the block size and applies PKCS#7 padding using:

pad()


Padding is removed during decryption using:

unpad()

Security Comparison
Feature	ECB	CBC
Full name	Electronic Codebook	Cipher Block Chaining
IV required	No	Yes
Identical plaintext blocks	Produce identical ciphertext blocks	Normally produce different ciphertext blocks
Pattern leakage	Yes	Significantly reduced
Chaining	No	Yes
Suitable for general data encryption	Generally no	Better, but requires correct IV handling
Expected Output

The program displays:

Original plaintext
ECB ciphertext
ECB decrypted plaintext
ECB ciphertext blocks
Number of ECB blocks
Number of unique ECB blocks
CBC IV
CBC ciphertext
CBC decrypted plaintext
CBC ciphertext blocks
Number of CBC blocks
Number of unique CBC blocks
Security observations
Decryption verification
Final conclusion

The verification section should show:

ECB: Decryption successful.
CBC: Decryption successful.

Project Structure
.
├── Untitled0.ipynb
└── README.md

Important Security Note

This experiment is intended for educational purposes.

Although CBC hides the direct block-pattern leakage demonstrated by ECB, CBC by itself does not provide authentication or integrity protection. For new applications, an authenticated encryption mode such as AES-GCM is generally preferable.

Also, the example AES key is hard-coded solely for demonstration and should not be used for real-world security.

Conclusion

This experiment demonstrates why the choice of encryption mode is important.

ECB encrypts each block independently, allowing identical plaintext blocks to produce identical ciphertext blocks and potentially revealing patterns.

CBC uses a random IV and chaining between blocks, making repeated plaintext patterns much harder to identify from the ciphertext.

Therefore, ECB should generally be avoided for encrypting structured or multi-block data, while CBC requires careful IV management and does not provide authentication on its own.

License

This project is provided for educational and demonstration purposes.
