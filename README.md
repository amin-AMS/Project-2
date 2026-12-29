# Project-2print("Shop Management System")

products = []
prices = []
quantities = []

while True:
    print("\n1. Add Product")
    print("2. Show Products")
    print("3. Calculate Total")
    print("4. Search Product")
    print("5. Exit")

    choice = input("Choose an option: ")

    if choice == "1":
        name = input("Product name: ")
        price = float(input("Product price: "))
        quantity = int(input("Product quantity: "))

        products.append(name)
        prices.append(price)
        quantities.append(quantity)

        print("Product added successfully")

    elif choice == "2":
        print("\nProduct List:")

        for i in range(len(products)):
            print(products[i], prices[i], quantities[i])

    elif choice == "3":
        total = 0

        for i in range(len(products)):
            total = total + prices[i] * quantities[i]

        print("Total value:", total)

    elif choice == "4":
        search = input("Enter product name: ")

        if search in products:
            index = products.index(search)
            print("Price:", prices[index])
            print("Quantity:", quantities[index])
        else:
            print("Product not found")

    elif choice == "5":
        print("Goodbye")
        break

    else:
        print("Invalid choice")
