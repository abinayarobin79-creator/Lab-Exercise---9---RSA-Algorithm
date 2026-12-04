# Lab-Exercise---9---RSA-Algorithm

AIM

To implement RSA Encryption Algorithm in Cryptography using Python.


ALGORITHM

1.Select two prime numbers p and q.

2.Calculate n = p × q.

3.Calculate Euler's Totient: φ(n) = (p-1) × (q-1).

4.Choose a public key e which is coprime with φ(n).

5.Calculate the private key d using modular inverse.

6.Read the plaintext message.

7.Encrypt the message using c = m^e mod n.

8.Decrypt the ciphertext using m = c^d mod n.

9.Display the encrypted and decrypted messages.

PROGRAM

~~~
# RSA Encryption Algorithm

# Step 1: Select two prime numbers
p = 3
q = 11

# Step 2: Calculate n
n = p * q

# Step 3: Calculate Euler's Totient
phi = (p - 1) * (q - 1)

# Step 4: Select public key
e = 3

# Step 5: Calculate private key
d = 7

# Display keys
print("Public Key:", (e, n))
print("Private Key:", (d, n))

# Step 6: Read message
message = int(input("Enter message (number): "))

# Encryption
cipher = pow(message, e, n)
print("Encrypted Message:", cipher)

# Decryption
decrypted = pow(cipher, d, n)
print("Decrypted Message:", decrypted)
~~~

OUTPUT

<img width="1502" height="697" alt="Screenshot 2026-12-04 085311" src="https://github.com/user-attachments/assets/7085bf97-9ea1-48ab-acd3-07113b45dba2" />


RESULT

Thus, the RSA Encryption Algorithm was implemented and executed successfully.
