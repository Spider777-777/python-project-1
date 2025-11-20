import json
import os

# ---------------------- Utility Functions ----------------------

def load_data(filename):
    if not os.path.exists(filename):
        with open(filename, "w") as f:
            json.dump([], f)
    with open(filename, "r") as f:
        return json.load(f)

def save_data(filename, data):
    with open(filename, "w") as f:
        json.dump(data, f, indent=4)

# ---------------------- User System ----------------------

def register_user():
    users = load_data("users.json")
    username = input("Enter new username: ")
    password = input("Enter new password: ")

    for u in users:
        if u["username"] == username:
            print("User already exists.")
            return

    users.append({"username": username, "password": password})
    save_data("users.json", users)
    print("User registered successfully!")

def login():
    users = load_data("users.json")
    username = input("Username: ")
    password = input("Password: ")

    for u in users:
        if u["username"] == username and u["password"] == password:
            print("Login successful!")
            return username
    
    print("Invalid username or password.")
    return None

# ---------------------- Admin Panel ----------------------

def add_question():
    questions = load_data("questions.json")

    q = input("Enter question: ")
    a = input("Option A: ")
    b = input("Option B: ")
    c = input("Option C: ")
    d = input("Option D: ")
    correct = input("Correct option (A/B/C/D): ")

    questions.append({
        "question": q,
        "options": {"A": a, "B": b, "C": c, "D": d},
        "correct": correct.upper()
    })

    save_data("questions.json", questions)
    print("Question added successfully!")

def view_results():
    results = load_data("results.json")
    if not results:
        print("No results yet.")
        return

    for r in results:
        print(f"{r['user']} scored {r['score']} out of {r['total']}")

def admin_panel():
    print("\n----- ADMIN PANEL -----")
    while True:
        print("\n1. Add Question")
        print("2. View Results")
        print("3. Back to Main Menu")
        choice = input("Choose option: ")

        if choice == "1":
            add_question()
        elif choice == "2":
            view_results()
        elif choice == "3":
            break
        else:
            print("Invalid choice.")

# ---------------------- Exam System ----------------------

def take_exam(username):
    questions = load_data("questions.json")
    results = load_data("results.json")

    if not questions:
        print("No questions available.")
        return

    score = 0

    for q in questions:
        print("\nQ:", q["question"])
        for key, value in q["options"].items():
            print(f"{key}. {value}")

        answer = input("Your answer (A/B/C/D): ").upper()
        if answer == q["correct"]:
            score += 1

    print(f"\nExam finished! Your score: {score}/{len(questions)}")

    results.append({"user": username, "score": score, "total": len(questions)})
    save_data("results.json", results)

# ---------------------- Main Program ----------------------

def main():
    while True:
        print("\n===== EXAM PORTAL =====")
        print("1. Register")
        print("2. Login (Student)")
        print("3. Admin Login")
        print("4. Exit")
        
        choice = input("Choose option: ")

        if choice == "1":
            register_user()
        elif choice == "2":
            user = login()
            if user:
                take_exam(user)
        elif choice == "3":
            admin_user = input("Admin username: ")
            admin_pass = input("Admin password: ")
            if admin_user == "admin" and admin_pass == "admin123":
                admin_panel()
            else:
                print("Invalid admin credentials.")
        elif choice == "4":
            print("Goodbye!")
            break
        else:
            print("Invalid choice.")

if __name__ == "__main__":
    main()
