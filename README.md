def display_menu():
    print("\nBitwise Operations Menu:")
    print("1. AND (&)")
    print("2. OR (|)")
    print("3. XOR (^)")
    print("4. NOT (~)")
    print("5. Left Shift (<<)")
    print("6. Right Shift (>>)")
    print("0. Exit")

def get_number(prompt):
    while True:
        try:
            return int(input(prompt))
        except ValueError:
            print("Please enter a valid integer.")

def show_result(operation, a, b, result):
    print(f"\nResult of {operation}:")
    print(f"Decimal: {result}")
    print(f"Binary: {bin(result)}")

def main():
    while True:
        display_menu()
        choice = input("Select an operation (0-6): ")

        if choice == '0':
            print("Exiting program.")
            break

        if choice in ['1', '2', '3']:
            a = get_number("Enter first integer: ")
            b = get_number("Enter second integer: ")
            if choice == '1':
                result = a & b
                operation = f"{a} & {b}"
            elif choice == '2':
                result = a | b
                operation = f"{a} | {b}"
            elif choice == '3':
                result = a ^ b
                operation = f"{a} ^ {b}"
            show_result(operation, a, b, result)

        elif choice == '4':
            a = get_number("Enter integer: ")
            result = ~a
            operation = f"~{a}"
            show_result(operation, a, None, result)

        elif choice in ['5', '6']:
            a = get_number("Enter integer: ")
            b = get_number("Enter shift amount: ")
            if choice == '5':
                result = a << b
                operation = f"{a} << {b}"
            elif choice == '6':
                result = a >> b
                operation = f"{a} >> {b}"
            show_result(operation, a, b, result)

        else:
            print("Invalid choice, please try again.")

if __name__ == "__main__":
    main()
