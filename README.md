# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
~~~

#include <stdio.h>

int power(int a, int b, int p)
{
    int result = 1;
    for(int i = 0; i < b; i++)
        result = (result * a) % p;
    return result;
}

int main()
{
    int p, g, x, k, m;
    int y, c1, c2, s, s_inv, decrypted;

    // Input
    printf("Enter prime number: ");
    scanf("%d", &p);

    printf("Enter primitive root: ");
    scanf("%d", &g);

    printf("Enter private key: ");
    scanf("%d", &x);

    printf("Enter message: ");
    scanf("%d", &m);

    printf("Enter random key: ");
    scanf("%d", &k);

    // Key Generation
    y = power(g, x, p);

    printf("\nPublic Key: (%d, %d, %d)", p, g, y);
    printf("\nPrivate Key: %d", x);

    // Encryption
    c1 = power(g, k, p);
    c2 = (m * power(y, k, p)) % p;

    printf("\nEncrypted Message: (%d, %d)", c1, c2);

    // Decryption
    s = power(c1, x, p);

    for(s_inv = 1; s_inv < p; s_inv++)
    {
        if((s * s_inv) % p == 1)
            break;
    }

    decrypted = (c2 * s_inv) % p;

    printf("\nDecrypted Message: %d", decrypted);

    return 0;
}
~~~

## Output:
<img width="377" height="382" alt="image" src="https://github.com/user-attachments/assets/1039061c-c059-4e59-8ed1-804a72ec03ce" />


## Result:
The program is executed successfully.
