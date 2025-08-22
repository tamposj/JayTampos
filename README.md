

def show_menu():
    print("\n=== Bitwise Operations Menu ===")
    print("1. AND (&)")
    print("2. OR  (|)")
    print("3. XOR (^)")
    print("4. NOT (~)")
    print("5. Left Shift (<<)")
    print("6. Right Shift (>>)")
    print("0. Exit")

def to_binary(n):
    return bin(n)[2:].zfill(8)  

while True:
    show_menu()
    choice = input("Select an operation (0-6): ")

    if choice == "0":
        print("Exiting program. Goodbye!")
        break

    
    if choice == "4":
        a = int(input("Enter a number: "))
        result = ~a
        print(f"\nNOT {a}")
        print(f"Decimal: {result}")
        print(f"Binary : {to_binary(a)} -> {to_binary(result & 0xff)}")  # masking to show 8-bit result
        
        
    elif choice == "5" or choice == "6":
        a = int(input("Enter a number: "))
        shift = int(input("Enter number of bits to shift: "))

        if choice == "5":
            result = a << shift
            print(f"\n{a} << {shift}")
        else:
            result = a >> shift
            print(f"\n{a} >> {shift}")

        print(f"Decimal: {result}")
        print(f"Binary : {to_binary(a)} -> {to_binary(result)}")

    
    else:
        a = int(input("Enter first number: "))
        b = int(input("Enter second number: "))

        if choice == "1":
            result = a & b
            operation = "&"
        elif choice == "2":
            result = a | b
            operation = "|"
        elif choice == "3":
            result = a ^ b
            operation = "^"
        else:
            print("Invalid choice! Try again.")
            continue

        print(f"\n{a} {operation} {b}")
        print(f"Decimal: {result}")
        print(f"Binary : {to_binary(a)} {operation} {to_binary(b)} = {to_binary(result)}")