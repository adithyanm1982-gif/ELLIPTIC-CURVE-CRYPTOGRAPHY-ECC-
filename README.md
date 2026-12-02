# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

### DEVELOPER: ADITHYA NM
### REG NO: 212225040011

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    long long x;
    long long y;
    int is_infinity; 
} Point;

long long a, b, p;

long long mod(long long n, long long m) {
    long long r = n % m;
    return (r < 0) ? r + m : r;
}

long long modInverse(long long n, long long m) {
    n = mod(n, m);
    for (long long x = 1; x < m; x++) {
        if ((n * x) % m == 1)
            return x;
    }
    return -1;
}

Point pointAdd(Point P, Point Q) {
    Point R;
    R.is_infinity = 0;

    if (P.is_infinity) return Q;
    if (Q.is_infinity) return P;

    if (P.x == Q.x && mod(P.y + Q.y, p) == 0) {
        R.is_infinity = 1;
        R.x = 0;
        R.y = 0;
        return R;
    }

    long long lambda;
    if (P.x == Q.x && P.y == Q.y) {

        long long num = mod(3 * P.x * P.x + a, p);
        long long den = modInverse(2 * P.y, p);
        lambda = mod(num * den, p);
    } else {

        long long num = mod(Q.y - P.y, p);
        long long den = modInverse(Q.x - P.x, p);
        lambda = mod(num * den, p);
    }

    R.x = mod(lambda * lambda - P.x - Q.x, p);
    R.y = mod(lambda * (P.x - R.x) - P.y, p);
    return R;
}

Point scalarMultiply(long long k, Point P) {
    Point R = {0, 0, 1};
    Point current = P;

    while (k > 0) {
        if (k & 1) {
            R = pointAdd(R, current);
        }
        current = pointAdd(current, current);
        k >>= 1;
    }
    return R;
}

Point pointNegate(Point P) {
    if (P.is_infinity) return P;
    Point R = {P.x, mod(-P.y, p), 0};
    return R;
}

int main() {
    Point G, Q, M, C1, C2, decryptedM;
    long long d, k;

    printf("DEVELOPER: ADITHYA NM\n");

    printf("Enter elliptic curve parameters (a, b, prime p): ");
    scanf("%lld %lld %lld", &a, &b, &p);

    printf("Enter Base Point G (x y): ");
    scanf("%lld %lld", &G.x, &G.y);
    G.is_infinity = 0;

    printf("Enter Receiver's Private Key (d): ");
    scanf("%lld", &d);

    Q = scalarMultiply(d, G);
    printf("\n--- Key Generation ---\n");
    printf("Receiver's Public Key Q = d * G = (%lld, %lld)\n", Q.x, Q.y);

    printf("\nEnter Message Point M on the curve (x y): ");
    scanf("%lld %lld", &M.x, &M.y);
    M.is_infinity = 0;

    printf("Enter random integer k for encryption: ");
    scanf("%lld", &k);

    C1 = scalarMultiply(k, G);
    Point kQ = scalarMultiply(k, Q);
    C2 = pointAdd(M, kQ);

    printf("\n--- Encryption ---\n");
    printf("Ciphertext Point C1 = (%lld, %lld)\n", C1.x, C1.y);
    printf("Ciphertext Point C2 = (%lld, %lld)\n", C2.x, C2.y);

    Point dC1 = scalarMultiply(d, C1);
    decryptedM = pointAdd(C2, pointNegate(dC1));

    printf("\n--- Decryption ---\n");
    printf("Decrypted Message Point M = (%lld, %lld)\n", decryptedM.x, decryptedM.y);

    if (M.x == decryptedM.x && M.y == decryptedM.y) {
        printf("\nECC Encryption & Decryption Successful! Message matches.\n");
    } else {
        printf("\nDecryption Failed! Ensure inputs lie on the curve.\n");
    }

    return 0;
}
```


## Output:
<img width="832" height="615" alt="image" src="https://github.com/user-attachments/assets/8669db84-ada8-4060-ae94-e62c309ad694" />


## Result:
The program is executed successfully

