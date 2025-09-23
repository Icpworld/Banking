# =====================================================
# Bank Management System (Class 12 CBSE Project)
# Authors: Arjit Dubey, Aditya Gupta, Jaiveer Yadav
# Reference: Sumita Arora (CBSE Class 12 Computer Science)
# Database: MySQL
# =====================================================

import mysql.connector as sql
import datetime as dt

# -------------------------------
# CONNECT TO DATABASE
# -------------------------------
conn = sql.connect(host="localhost", user="root", passwd="6969", database="bank")
cur = conn.cursor()

if conn.is_connected():
    print("✅ Connected to Database Successfully!")
else:
    print("❌ Connection Failed!")

# -------------------------------
# CREATE TABLES (if not exists)
# -------------------------------
cur.execute("""
    CREATE TABLE IF NOT EXISTS user_table(
        username VARCHAR(25) PRIMARY KEY,
        passwd VARCHAR(25) NOT NULL
    )
""")

cur.execute("""
    CREATE TABLE IF NOT EXISTS customer_details(
        acct_no INT PRIMARY KEY,
        acct_name VARCHAR(30),
        phone_no VARCHAR(15),
        address VARCHAR(50),
        cr_amt BIGINT
    )
""")

cur.execute("""
    CREATE TABLE IF NOT EXISTS transactions(
        acct_no INT,
        date DATE,
        withdrawal_amt BIGINT,
        amount_added BIGINT
    )
""")

conn.commit()

# -------------------------------
# USER REGISTRATION
# -------------------------------
def register_user():
    print("\n=== REGISTER NEW USER ===")
    name = input("Enter a Username: ")
    passwd = input("Enter a 4 DIGIT Password: ")

    cur.execute("INSERT INTO user_table (username, passwd) VALUES (%s, %s)", (name, passwd))
    conn.commit()
    print("✅ User created successfully!")

# -------------------------------
# USER LOGIN
# -------------------------------
def login_user():
    print("\n=== USER LOGIN ===")
    name = input("Enter your Username: ")
    passwd = input("Enter your 4 DIGIT Password: ")

    cur.execute("SELECT * FROM user_table WHERE username=%s AND passwd=%s", (name, passwd))
    if cur.fetchone():
        print("✅ Login Successful!\n")
        menu()
    else:
        print("❌ Invalid username or password!")

# -------------------------------
# CREATE ACCOUNT
# -------------------------------
def create_account():
    print("\n=== CREATE BANK ACCOUNT ===")
    acc_no = int(input("Enter Account Number: "))
    acc_name = input("Enter Account Holder Name: ")
    ph_no = input("Enter Phone Number: ")
    address = input("Enter Address: ")
    cr_amt = int(input("Enter Initial Credit Amount: "))

    cur.execute("INSERT INTO customer_details VALUES (%s, %s, %s, %s, %s)",
                (acc_no, acc_name, ph_no, address, cr_amt))
    conn.commit()
    print("✅ Account Created Successfully!")

# -------------------------------
# TRANSACTIONS
# -------------------------------
def transaction():
    acc_no = int(input("\nEnter your Account Number: "))
    cur.execute("SELECT * FROM customer_details WHERE acct_no=%s", (acc_no,))
    data = cur.fetchone()

    if not data:
        print("❌ Invalid Account Number")
        return

    print("\n1. Withdraw Amount")
    print("2. Add Amount")
    choice = int(input("Enter your choice: "))

    if choice == 1:
        amt = int(input("Enter withdrawal amount: "))
        cur.execute("UPDATE customer_details SET cr_amt=cr_amt-%s WHERE acct_no=%s", (amt, acc_no))
        cur.execute("INSERT INTO transactions VALUES (%s, %s, %s, %s)",
                    (acc_no, dt.datetime.now().date(), amt, 0))
        conn.commit()
        print("✅ Amount Withdrawn Successfully!")

    elif choice == 2:
        amt = int(input("Enter amount to add: "))
        cur.execute("UPDATE customer_details SET cr_amt=cr_amt+%s WHERE acct_no=%s", (amt, acc_no))
        cur.execute("INSERT INTO transactions VALUES (%s, %s, %s, %s)",
                    (acc_no, dt.datetime.now().date(), 0, amt))
        conn.commit()
        print("✅ Amount Added Successfully!")

# -------------------------------
# SHOW CUSTOMER DETAILS
# -------------------------------
def customer_details():
    acc_no = int(input("\nEnter your Account Number: "))
    cur.execute("SELECT * FROM customer_details WHERE acct_no=%s", (acc_no,))
    data = cur.fetchone()

    if not data:
        print("❌ Invalid Account Number")
    else:
        print("\n=== CUSTOMER DETAILS ===")
        print("Account No   :", data[0])
        print("Name         :", data[1])
        print("Phone Number :", data[2])
        print("Address      :", data[3])
        print("Balance      :", data[4])

# -------------------------------
# SHOW TRANSACTION DETAILS
# -------------------------------
def transaction_details():
    acc_no = int(input("\nEnter your Account Number: "))
    cur.execute("SELECT * FROM transactions WHERE acct_no=%s", (acc_no,))
    data = cur.fetchall()

    if not data:
        print("❌ No Transactions Found!")
    else:
        print("\n=== TRANSACTION DETAILS ===")
        for row in data:
            print("Date:", row[1], "| Withdrawn:", row[2], "| Added:", row[3])

# -------------------------------
# DELETE ACCOUNT
# -------------------------------
def delete_account():
    acc_no = int(input("\nEnter your Account Number to Delete: "))
    cur.execute("DELETE FROM customer_details WHERE acct_no=%s", (acc_no,))
    conn.commit()
    print("✅ Account Deleted Successfully!")

# -------------------------------
# MAIN MENU
# -------------------------------
def menu():
    while True:
        print("\n============================")
        print("        BANK MENU")
        print("============================")
        print("1. Create Bank Account")
        print("2. Transaction")
        print("3. Customer Details")
        print("4. Transaction Details")
        print("5. Delete Account")
        print("6. Quit")

        choice = int(input("Enter your Choice: "))

        if choice == 1:
            create_account()
        elif choice == 2:
            transaction()
        elif choice == 3:
            customer_details()
        elif choice == 4:
            transaction_details()
        elif choice == 5:
            delete_account()
        elif choice == 6:
            print("🙏 Thank You! Please Visit Again.")
            break
        else:
            print("❌ Invalid Choice. Try Again.")

# -------------------------------
# MAIN PROGRAM
# -------------------------------
print("\n===== WELCOME TO PCR 6T9 BANK =====")
print("1. Register")
print("2. Login")

n = int(input("Enter your Choice: "))

if n == 1:
    register_user()
elif n == 2:
    login_user()
else:
    print("❌ Invalid Choice!")
