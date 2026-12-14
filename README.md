# Test

members = {}
books = {}

def add_member(id, name):
    members[id] = name
    print("Member added:", name)

def issue_book(book_id, member_id):
    books[book_id] = member_id
    print("Book", book_id, "issued to", members[member_id])

def return_book(book_id):
    del books[book_id]
    print("Book", book_id, "returned")

member_id = input("Enter member ID: ")
name = input("Enter member name: ")
add_member(member_id, name)

book_id = input("Enter book ID to issue: ")
issue_book(book_id, member_id)

book_id = input("Enter book ID to return: ")
return_book(book_id)


