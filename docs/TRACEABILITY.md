# TRACEABILITY MATRIX

This document maps user stories to implementation, test cases, and Git releases.
It ensures that every requirement is implemented, tested, and versioned properly.

---

## Sprint 1 – Book Registration

**User Story:**  
As a librarian, I want to add new books with a unique Book ID so that the library can store book details.

| Requirement | Implementation | Test Case | Git Tag |
|------------|---------------|-----------|---------|
| Add book with ID, Title, Author | add_book() | test_add_book_success | v0.1 |
| Reject duplicate Book ID | add_book() | test_duplicate_book_raises_error | v0.1 |

---

## Sprint 2 – Borrow and Return Book

**User Story:**  
As a librarian, I want to borrow and return books so that book availability can be managed.

| Requirement | Implementation | Test Case | Git Tag |
|------------|---------------|-----------|---------|
| Borrow available book | borrow_book() | test_borrow_book | v0.2 |
| Prevent borrowing borrowed book | borrow_book() | test_borrow_unavailable_book | v0.2 |
| Return borrowed book | return_book() | test_return_book | v0.2 |

---

## Sprint 3 – Library Report

**User Story:**  
As a librarian, I want to generate a report of all books so that the library status can be viewed.

| Requirement | Implementation | Test Case | Git Tag |
|------------|---------------|-----------|---------|
| Generate library report | generate_report() | test_report_contains_header | v0.3 |
| Report includes book entries | generate_report() | test_report_contains_book | v0.3 |
