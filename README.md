# ==============================
# Class: Book
# ==============================
class Book:
    def __init__(self, book_id, title, author):
        self.book_id = book_id
        self.title = title
        self.author = author
        self.available = True

    def getBook(self):
        status = "Available" if self.available else "Borrowed"
        return f"{self.book_id} | {self.title} | {self.author} | {status}"


# ==============================
# Class: Member
# ==============================
class Member:
    def __init__(self, member_id, name):
        self.member_id = member_id
        self.name = name

    def getMember(self):
        return f"{self.member_id} | {self.name}"


# ==============================
# Class: Loan
# ==============================
class Loan:
    def __init__(self, book, member):
        self.book = book
        self.member = member

    def getLoan(self):
        return f"{self.member.name} borrowed '{self.book.title}'"


# ==============================
# Class: Library
# ==============================
class Library:
    def __init__(self):
        self.books = []
        self.members = []
        self.loans = []

    # ==========================
    # Add Book
    # ==========================
    def addBook(self):
        book_id = input("Enter Book ID: ")
        title = input("Enter Book Title: ")
        author = input("Enter Book Author: ")

        book = Book(book_id, title, author)
        self.books.append(book)

        print(f"Book added: {title}")

    # ==========================
    # Register Member
    # ==========================
    def registerMember(self):
        member_id = input("Enter Member ID: ")
        name = input("Enter Member Name: ")

        member = Member(member_id, name)
        self.members.append(member)

        print(f"Member registered: {name}")

    # ==========================
    # Borrow Book
    # ==========================
    def borrowBook(self):
        book_id = input("Enter Book ID to borrow: ")
        member_id = input("Enter Member ID: ")

        selected_book = None
        selected_member = None

        # Find Book
        for book in self.books:
            if book.book_id == book_id and book.available:
                selected_book = book
                break

        # Find Member
        for member in self.members:
            if member.member_id == member_id:
                selected_member = member
                break

        # Borrow Process
        if selected_book and selected_member:
            loan = Loan(selected_book, selected_member)
            self.loans.append(loan)

            selected_book.available = False

            print(f"{selected_member.name} borrowed '{selected_book.title}'")

        else:
            print("Book not available or member not found")

    # ==========================
    # Return Book
    # ==========================
    def returnBook(self):
        book_id = input("Enter Book ID to return: ")

        for loan in self.loans:
            if loan.book.book_id == book_id:

                loan.book.available = True
                self.loans.remove(loan)

                print(f"Book returned: {loan.book.title}")
                return

        print("Loan record not found")

    # ==========================
    # View Books
    # ==========================
    def viewBooks(self):

        print("\n===== BOOK LIST =====")

        if not self.books:
            print("No books available")

        else:
            for book in self.books:
                print(book.getBook())

    # ==========================
    # View Members
    # ==========================
    def viewMembers(self):

        print("\n===== MEMBER LIST =====")

        if not self.members:
            print("No members registered")

        else:
            for member in self.members:
                print(member.getMember())

    # ==========================
    # View Loans
    # ==========================
    def viewLoans(self):

        print("\n===== LOAN LIST =====")

        if not self.loans:
            print("No active loans")

        else:
            for loan in self.loans:
                print(loan.getLoan())


# ==============================
# Main Program
# ==============================
library = Library()

while True:

    print("\n===== Library Management System =====")
    print("1. Add Book")
    print("2. Register Member")
    print("3. Borrow Book")
    print("4. Return Book")
    print("5. View Books")
    print("6. View Members")
    print("7. View Loans")
    print("8. Exit")

    choice = input("Choose an option: ")

    # ==========================
    # Menu Conditions
    # ==========================
    if choice == "1":
        library.addBook()

    elif choice == "2":
        library.registerMember()

    elif choice == "3":
        library.borrowBook()

    elif choice == "4":
        library.returnBook()

    elif choice == "5":
        library.viewBooks()

    elif choice == "6":
        library.viewMembers()

    elif choice == "7":
        library.viewLoans()

    elif choice == "8":
        print("Exiting Library Management System...")
        break

    else:
        print("Invalid option. Try again.")
