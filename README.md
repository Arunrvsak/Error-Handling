# Error Handling
Try/except, multiple exceptions, finally block 
# Summary: Handle errors gracefully without 
# crashing the program

# Basic try/except
print("=" * 40)
print("BASIC ERROR HANDLING")
print("=" * 40)

try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print(f"Result: {result}")
except ZeroDivisionError:
    print("❌ Cannot divide by zero!")
except ValueError:
    print("❌ Please enter a valid number!")
finally:
    print("✅ Program completed!")

# Real world example - Claims processing
print("\n" + "=" * 40)
print("CLAIMS PROCESSOR WITH ERROR HANDLING")
print("=" * 40)

claims = [
    {"id": "C001", "amount": 5000},
    {"id": "C002", "amount": 0},
    {"id": "C003", "amount": "invalid"},
    {"id": "C004", "amount": 3000},
]

for claim in claims:
    try:
        amount = int(claim["amount"])
        if amount == 0:
            raise ValueError("Amount cannot be zero!")
        result = 10000 / amount
        print(f"✅ {claim['id']} processed: Rs.{amount}")
    except ValueError as e:
        print(f"❌ {claim['id']} error: {e}")
    except Exception as e:
        print(f"⚠️ {claim['id']} unexpected error: {e}")