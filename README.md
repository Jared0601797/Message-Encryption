message = input("Enter your message: ")
key = int(input("Enter a secret number: "))

encrypted = ""

for letter in message:
    if letter.isalpha():
        base = ord('A') if letter.isupper() else ord('a')
        new_letter = chr((ord(letter) - base + key) % 26 + base)
        encrypted += new_letter
    else:
        encrypted += letter

print("Encrypted message:", encrypted)
