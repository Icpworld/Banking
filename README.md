# ================================
# Bank Management System (Class 12 CBSE Project)
# Authors: Arjit Dubey, Aditya Gupta, Jaiveer Yadav
# Reference: Sumita Arora (CBSE Class 12 Computer Science)
# ================================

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
    address = input
