# Password-Generator
#we can generate strong passwords using this 

import secrets
import string

def simple_password(length=16):
    alphabet = string.ascii_letters + string.digits + string.punctuation
    return ''.join(secrets.choice(alphabet) for _ in range(length))

if __name__ == "__main__":
    print(simple_password(16))  # change length if you want
