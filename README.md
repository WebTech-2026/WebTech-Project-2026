# 📚 ReadSpace — Online Library Management System

> Discover, search, borrow, and manage books through a simple and user-friendly online library.

---

## 📌 Project Information

- **Project Name:** ReadSpace
- **Project Number:** 2 — Online Library
- **Course:** IS231 — Web Technology
- **Faculty:** Faculty of Computing and Artificial Intelligence
- **University:** Cairo University
- **Academic Year:** 2026–2027
- **Semester:** First Semester
- **Project Phase:** Phase 2

---

## 📖 Project Overview

ReadSpace is an online library management system designed to help users discover books, search the library catalogue, borrow available books, and manage their borrowed books.

Administrators manage the library catalogue by adding, editing, and deleting books.

Phase 1 focused on designing the website using HTML and CSS.

Phase 2 introduces JavaScript functionality, form validation, dynamic rendering, browser-based data storage, authentication, and role-based access control.

The project uses browser storage as a temporary database until a real database is introduced in Phase 3.

---

## 🛠️ Technologies Used

| Technology      | Purpose                                   |
| --------------- | ----------------------------------------- |
| HTML5           | Website structure and forms               |
| CSS3            | Styling and responsive design             |
| JavaScript      | Website functionality and dynamic content |
| Local Storage   | Persistent data storage                   |
| Session Storage | Login session management                  |
| JSON            | Data serialization and deserialization    |
| Web Crypto API  | Password hashing                          |
| Git & GitHub    | Version control and team collaboration    |

No external frameworks or libraries are used.

---

## 👥 User Roles

### Guest

- Visit the home page.
- Create a new account.
- Log in to an existing account.
- Cannot access protected pages.

### Regular User

- Browse the book catalogue.
- Search books by title and author.
- Filter books by category.
- View book details.
- Borrow available books.
- View personal borrowed books.
- Return previously borrowed books.
- Log out.

### Administrator

- Access the administrator dashboard.
- View all library books.
- Add new books.
- Edit existing book information.
- Delete available books.
- View book availability and borrower information.
- Log out.

---

## 📄 Website Pages

| No. | Page              | File                     | Access   |
| --- | ----------------- | ------------------------ | -------- |
| 1   | Home              | index.html               | Everyone |
| 2   | Sign Up           | 2-signup.html            | Guest    |
| 3   | Login             | 3-login.html             | Guest    |
| 4   | Book Catalogue    | 4-catalogue.html         | User     |
| 5   | Book Details      | 5-book-details.html      | User     |
| 6   | My Borrowed Books | 6-my-borrowed-books.html | User     |
| 7   | Admin Dashboard   | 7-admin-dashboard.html   | Admin    |
| 8   | Add/Edit Book     | 8-add-edit-book.html     | Admin    |

---

## 📁 Project Structure

```text
WebTech-Project-2026/
│
├── index.html
├── 2-signup.html
├── 3-login.html
├── 4-catalogue.html
├── 5-book-details.html
├── 6-my-borrowed-books.html
├── 7-admin-dashboard.html
├── 8-add-edit-book.html
│
├── assets/
│   │
│   ├── css/
│   │   ├── style.css
│   │   ├── 1-home.css
│   │   ├── 2-Authentication.css
│   │   ├── 4-catalogue.css
│   │   ├── 5-book-details.css
│   │   ├── 6-borrowed.css
│   │   ├── 7-admin-dashboard.css
│   │   └── 8-add-edit-book.css
│   │
│   ├── js/
│   │   ├── storage.js
│   │   ├── auth.js
│   │   ├── validation.js
│   │   ├── nav.js
│   │   ├── home.js
│   │   ├── signup.js
│   │   ├── login.js
│   │   ├── catalogue.js
│   │   ├── book-details.js
│   │   ├── my-borrowed-books.js
│   │   ├── admin-dashboard.js
│   │   └── add-edit-book.js
│   │
│   └── images/
│
├── README.md
└── README.txt
```

---

## ⚙️ System Architecture

The project separates presentation, business logic, authentication, validation, and data storage.

```text
HTML Pages
    │
    ├── CSS Stylesheets
    │
    └── Page JavaScript
            │
            ├── validation.js
            ├── auth.js
            ├── nav.js
            └── storage.js
                    │
                    └── localStorage

auth.js
    │
    └── sessionStorage
```

Page scripts use the shared storage functions instead of accessing localStorage directly.

---

## 💾 Data Storage

### Local Storage

Local Storage acts as the temporary database of the application.

Data is stored as JSON arrays and remains available after refreshing the page or closing the browser.

### Storage Keys

| Key                    | Description                       |
| ---------------------- | --------------------------------- |
| readspace_users        | Stores registered user accounts   |
| readspace_users_nextId | Stores the next available user ID |
| readspace_books        | Stores all library books          |
| readspace_books_nextId | Stores the next available book ID |

### Storage Prefix

All persistent storage keys use the following prefix:

```text
readspace_
```

This prevents naming conflicts with other projects running on the same origin.

---

## 🗃️ Data Models

### Users Table

Storage key:

```text
readspace_users
```

| Field    | Type   | Description                     |
| -------- | ------ | ------------------------------- |
| id       | Number | Unique system-generated user ID |
| username | String | Unique username                 |
| email    | String | Unique email address            |
| password | String | Hashed password                 |
| role     | String | user or admin                   |

Example record:

```json
{
  "id": 1,
  "username": "example_user",
  "email": "user@example.com",
  "password": "<SHA-256 password hash>",
  "role": "user"
}
```

The example is illustrative only. It is not a predefined account.

### Books Table

Storage key:

```text
readspace_books
```

| Field       | Type           | Description                     |
| ----------- | -------------- | ------------------------------- |
| id          | Number         | Unique system-generated book ID |
| title       | String         | Book title                      |
| author      | String         | Book author                     |
| category    | String         | Book category                   |
| description | String         | Book description                |
| status      | String         | Available or Borrowed           |
| borrowedBy  | Number or Null | ID of the current borrower      |
| borrowDate  | String or Null | Date of borrowing               |

Example record:

```json
{
  "id": 1,
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "category": "technology",
  "description": "A guide to writing clean and readable code.",
  "status": "Available",
  "borrowedBy": null,
  "borrowDate": null
}
```

The example is for documentation only and is not automatically inserted into storage.

### Record Relationships

The borrowedBy field references the id of a record in the users table.

```text
Users                         Books
-----                         -----
id <------------------------- borrowedBy
username                      title
email                         author
password                      category
role                          status
                              borrowDate
```

Each book record represents one borrowable copy.

No separate borrowing table is required.

---

## 🔢 Automatic ID Generation

Each storage table has its own ID counter.

For example:

```text
readspace_books_nextId
readspace_users_nextId
```

When a new record is inserted:

1. The storage layer determines the next available ID.
2. The generated ID is assigned to the record.
3. The counter is increased.
4. The record is saved.

IDs are never reused after deleting records.

Users and administrators do not manually enter record IDs.

---

## 🔧 Shared JavaScript Modules

### storage.js

Responsible for data storage and CRUD operations.

| Function                   | Description                           |
| -------------------------- | ------------------------------------- |
| getAll(table)              | Returns all records in a table        |
| getById(table, id)         | Finds a record using its ID           |
| insert(table, record)      | Inserts a record and generates its ID |
| update(table, id, changes) | Updates an existing record            |
| remove(table, id)          | Deletes a record                      |
| find(table, predicate)     | Returns records matching a condition  |
| saveAll(table, records)    | Saves records in localStorage         |
| takeNextId(table, records) | Generates the next unique ID          |

Missing or corrupted JSON data is handled by returning an empty array.

---

### auth.js

Responsible for authentication, sessions, and access control.

| Function               | Description                                             |
| ---------------------- | ------------------------------------------------------- |
| setSession(user)       | Creates a login session                                 |
| getSession()           | Retrieves the current session                           |
| clearSession()         | Removes the current session                             |
| requireLogin()         | Restricts access to logged-in users                     |
| requireRole(role)      | Restricts access to a specific role                     |
| guardPage(role)        | Checks permissions and protects pages                   |
| redirectIfLoggedIn()   | Redirects authenticated users from authentication pages |
| hashPassword(password) | Generates a SHA-256 password hash                       |

Protected page content remains hidden until the access guard passes.

---

### validation.js

Provides reusable form validation and search utilities.

| Function               | Description                                |
| ---------------------- | ------------------------------------------ |
| addRule()              | Registers a custom validation rule         |
| checkField()           | Validates a field                          |
| initValidation()       | Registers validation event listeners       |
| validateForm()         | Validates the complete form                |
| addPasswordMatchRule() | Checks password confirmation               |
| addUniqueRule()        | Checks stored records for duplicate values |
| initSignupValidation() | Initializes registration validation        |
| getFormValues()        | Retrieves and trims form values            |
| showMessage()          | Displays feedback messages                 |
| clearMessage()         | Removes feedback messages                  |
| normalizeText()        | Trims text and converts it to lowercase    |
| matchesSearch()        | Performs case-insensitive partial matching |

---

### nav.js

Responsible for generating the navigation bar dynamically.

Navigation links depend on the current session role.

#### Guest Navigation

- Home
- Login
- Sign Up

#### User Navigation

- Home
- Catalogue
- My Borrowed Books
- Username
- Logout

#### Admin Navigation

- Home
- Book List
- Add Book
- Username
- Logout

The selected role is retrieved from the stored session rather than a static role selector.

---

## 🔐 Authentication and Session Management

### Registration

The intended registration workflow allows users to enter:

- Username
- Email
- Password
- Confirm Password
- Account Role

The selected role is stored with the user record.

After successful registration, the user is redirected to the login page.

### Login

1. The user enters a username and password.
2. The stored user account is located.
3. The entered password is hashed and compared.
4. Invalid credentials produce a generic error message.
5. Valid credentials create a session.
6. The user is redirected according to their stored role.

| Role  | Destination     |
| ----- | --------------- |
| user  | Book Catalogue  |
| admin | Admin Dashboard |

### Session Storage

Session key:

```text
readspace_session
```

Example:

```json
{
  "id": 1,
  "username": "example_user",
  "role": "user"
}
```

Passwords are never stored in the session.

Refreshing the page preserves the session.

Closing the tab ends the session, and independent tabs have separate sessions.

### Logout

Logging out removes the current session and redirects the user to the login page.

---

## ✅ Form Validation

Validation is divided into two layers:

1. HTML5 built-in validation.
2. JavaScript custom validation.

Rules supported by HTML5 attributes are not unnecessarily duplicated in JavaScript.

Custom validation uses setCustomValidity().

### Sign-Up Form

#### HTML5 Validation

| Field            | Validation                                                |
| ---------------- | --------------------------------------------------------- |
| Username         | Required, 3–20 characters                                 |
| Username Format  | Letters, digits and underscores only                      |
| Email            | Required, valid email format                              |
| Password         | Required, minimum 8 characters                            |
| Password Format  | At least one uppercase letter, lowercase letter and digit |
| Confirm Password | Required                                                  |
| Role             | Required, User or Administrator                           |

#### JavaScript Validation

- Username must be unique, ignoring case.
- Email must be unique, ignoring case.
- Password and confirmation must match.
- Password confirmation is rechecked when either password changes.
- Required text values cannot contain only whitespace.
- Text values are trimmed before saving.

### Login Form

#### HTML5 Validation

| Field    | Validation |
| -------- | ---------- |
| Username | Required   |
| Password | Required   |

#### JavaScript Validation

- Username and password must match a stored account.
- Password hashes are compared.
- Invalid credentials display the following message:

```text
Invalid username or password
```

- Logged-in users are redirected away from login and registration pages.

### Add/Edit Book Form

#### HTML5 Validation

| Field       | Validation                                       |
| ----------- | ------------------------------------------------ |
| Title       | Required, 2–100 characters                       |
| Author      | Required, letters, spaces, dots and hyphens only |
| Category    | Required selection                               |
| Description | Required, 20–500 characters                      |

#### JavaScript Validation

- Text values are trimmed before saving.
- Required text fields cannot contain only whitespace.
- New books automatically receive the Available status.
- New books have no borrower or borrowing date.
- Record IDs are generated automatically.
- Administrators cannot manually modify borrowing information.
- Edit mode preserves the existing record ID and borrowing state.

### Search Forms

#### HTML5 Validation

- Appropriate search input types are used.
- Search fields are optional.
- Category is selected using a dropdown list.

#### JavaScript Behavior

- Leading and trailing spaces are ignored.
- Search is case-insensitive.
- Title and author support partial matching.
- Multiple search criteria are combined using AND.
- Empty search fields do not restrict results.

---

## 📚 Book Categories

The intended shared category list contains:

| Category   | Stored Value |
| ---------- | ------------ |
| Fiction    | fiction      |
| Science    | science      |
| Technology | technology   |
| History    | history      |
| Self-Help  | self-help    |

Category values must remain consistent between the catalogue and administrator forms.

---

## 🔍 Book Catalogue

The catalogue dynamically displays books retrieved from the storage layer.

No static sample book cards are required.

### Features

- Dynamic book cards.
- Search by book title.
- Search by author.
- Filter by category.
- Combined search criteria.
- Availability status.
- Result count.
- Clear Filters button.
- Empty library state.
- No search results state.
- Links to individual book details.

### Search Logic

A book must match every active search criterion.

```text
Title Match
    AND
Author Match
    AND
Category Match
```

For example:

```text
Title: Clean
Author: Robert
Category: Technology
```

Only books matching all three criteria are displayed.

Selecting All Categories disables category filtering.

### Dynamic Rendering

The catalogue retrieves books using shared storage functions and creates HTML elements using JavaScript.

Stored text is inserted using textContent instead of innerHTML.

### Main Catalogue Functions

| Function         | Description                                    |
| ---------------- | ---------------------------------------------- |
| createElement()  | Creates an HTML element                        |
| createBookCard() | Generates an individual book card              |
| renderBooks()    | Displays books and updates the result count    |
| searchBooks()    | Retrieves matching books using search criteria |

### Details Navigation

Every book links to its details page using its unique ID.

Example:

```text
5-book-details.html?id=1
```

The details page reads this ID using URLSearchParams.

---

## 📘 Book Details

The details page is designed to display:

- Book title.
- Author.
- Category.
- Description.
- Availability status.
- Borrow or Return action.

If the requested book ID does not exist, a clear not-found message must be displayed.

Available books can be borrowed.

Books borrowed by the current user can be returned.

Books borrowed by another user cannot be borrowed or returned by the current user.

---

## 🔄 Borrowing and Returning Books

### Borrowing Rules

When an available book is borrowed:

```text
status = Borrowed
borrowedBy = Current User ID
borrowDate = Current Date
```

Before updating the record:

- Verify the user is logged in.
- Verify the user has the regular user role.
- Verify the book still exists.
- Recheck that its status is Available.

The status is checked again at the moment of borrowing because another tab may have changed the record.

### Returning Rules

Only the original borrower can return a book.

After returning:

```text
status = Available
borrowedBy = null
borrowDate = null
```

Both the catalogue and My Borrowed Books use the same book records.

This avoids storing duplicate borrowing information.

### My Borrowed Books

The page displays only books whose:

```text
status = Borrowed
borrowedBy = Current User ID
```

Each borrowed book provides a Return action.

An empty-state message is displayed when the user has no borrowed books.

---

## 🛡️ Administrator Dashboard

The administrator dashboard is restricted to administrator accounts.

### Responsibilities

- Display all books.
- Display book availability.
- Display borrower usernames when applicable.
- Add new books.
- Edit existing books.
- Delete available books.
- Prevent deletion of borrowed books.

### Adding Books

New books receive:

- A system-generated ID.
- Available status.
- No borrower.
- No borrowing date.

### Editing Books

The edit form receives the book ID through the URL.

Example:

```text
8-add-edit-book.html?id=1
```

Existing book information is loaded into the form.

Administrators may edit:

- Title
- Author
- Category
- Description

Administrators cannot change:

- Book ID
- Borrowing status
- Borrower ID
- Borrowing date

### Deleting Books

Available books can be deleted after confirmation.

The confirmation message must:

- Include the book title.
- Explain that deletion is permanent.
- Warn that the action cannot be undone.
- Allow cancellation.

Borrowed books cannot be deleted.

Attempting to delete a borrowed book displays an explanatory message without opening a confirmation dialog.

Permissions are checked inside the corresponding JavaScript operations, not only through hidden buttons.

---

## 🔒 Security Considerations

Passwords are hashed using the built-in Web Crypto API with SHA-256 before being stored.

However, browser storage is not suitable for real authentication systems.

Anyone with access to browser developer tools can inspect or modify localStorage and sessionStorage.

Client-side role checks can also be bypassed by modifying stored data.

SHA-256 without a unique salt and a dedicated password-hashing algorithm is not sufficient for production password security.

Therefore, this implementation is intended for educational purposes only.

Phase 3 should replace browser-based authentication and storage with server-side authentication, secure password hashing, authorization checks, and a real database.

Stored user-generated text should be rendered safely using textContent to prevent HTML or script injection.

---

## 📋 Assumptions

1. Each book record represents one physical borrowable copy.

2. Multiple copies of the same book may exist as separate records with different IDs.

3. Book titles are not required to be unique.

4. All administrators share the same library catalogue.

5. A book can be borrowed by only one user at a time.

6. Only the current borrower can return a borrowed book.

7. Borrowed books cannot be deleted.

8. Administrators cannot manually modify borrowing status or borrower information.

9. Returning a book clears its borrower ID and borrowing date.

10. Empty search fields display all books.

11. Title and author searches are case-insensitive and support partial matching.

12. Category filtering uses normalized exact matching.

13. All active search criteria are combined using AND.

14. Selecting All Categories disables category filtering.

15. Usernames and email addresses are unique regardless of letter case.

16. Record IDs are generated automatically and are not reused after deletion.

17. The catalogue starts empty when no books have been added.

18. Book records are added through the administrator workflow rather than predefined sample data.

19. Browser storage is specific to the browser profile and website origin.

20. Login sessions are managed using sessionStorage.

21. Account roles are represented internally as user and admin.

22. Only current borrowing information is stored. Borrowing history, due dates, fines, and reservations are outside the scope of Phase 2.

---

## 🚀 How to Run the Project

### Requirements

- A modern web browser.
- Visual Studio Code or another code editor.
- A local web server, such as Live Server.

### Steps

1. Clone or download the project repository.
2. Open the project folder in Visual Studio Code.
3. Install the Live Server extension if needed.
4. Open index.html using Live Server.
5. Register an administrator account.
6. Log in as the administrator.
7. Add books to the library.
8. Log out.
9. Register a regular user account.
10. Log in and browse the catalogue.
11. Search, borrow, and return books.

A local web server is recommended because the Web Crypto API requires a secure context, such as localhost.

No additional database installation or external libraries are required for Phase 2.

---

## 🧪 Testing Checklist

### Authentication

- [x] Register a regular user.
- [x] Register an administrator.
- [x] Reject duplicate usernames.
- [x] Reject duplicate email addresses.
- [x] Reject mismatched passwords.
- [x] Reject invalid login credentials.
- [x] Redirect users according to their roles.
- [x] Preserve sessions after refreshing.
- [x] Clear sessions after logout.

### Catalogue

- [x] Display books dynamically from storage.
- [x] Search by title.
- [x] Search by author.
- [x] Filter by category.
- [x] Combine multiple search criteria.
- [x] Support partial matching.
- [x] Ignore letter case.
- [x] Display the result count.
- [x] Display book availability.
- [x] Clear search filters.
- [x] Display empty and no-results states.
- [x] Generate book details links.
- [x] Restrict catalogue access to regular users.

### Borrowing

- [x] Borrow an available book.
- [x] Prevent borrowing an unavailable book.
- [x] Display only the current user's borrowed books.
- [x] Return a borrowed book.
- [x] Prevent unauthorized returns.
- [x] Update availability after borrowing or returning.

### Administrator

- [x] Add a new book.
- [x] Edit an existing book.
- [x] Preserve book IDs after editing.
- [x] Cancel a deletion.
- [x] Confirm a deletion.
- [x] Prevent deletion of borrowed books.
- [x] Prevent unauthorized administrator operations.

### Storage and Integration

- [x] Preserve records after refreshing.
- [x] Preserve records after restarting the browser.
- [x] Prevent ID reuse after deletion.
- [x] Handle missing records.
- [x] Handle corrupted stored JSON.
- [x] Start with an empty catalogue on a fresh browser.
- [x] Verify all pages after team integration.

---

## 🚧 Development Status

| Component              | Status      |
| ---------------------- | ----------- |
| HTML and CSS — Phase 1 | Completed   |
| Shared Storage Layer   | Implemented |
| Authentication Helpers | Implemented |
| Shared Navigation      | Implemented |
| Shared Validation      | Implemented |
| Book Catalogue         | Implemented |
| Sign-Up Role Selection | Implemented |
| Book Details           | Implemented |
| My Borrowed Books      | Implemented |
| Admin Dashboard        | Implemented |
| Add/Edit Book          | Implemented |
| Final Integration      | Completed   |

The testing checklist and development status should be updated after the final team integration.

---

## 📦 Phase 2 Submission

The final submission includes:

- All HTML source files.
- External CSS files.
- External JavaScript files.
- Images and other project assets.
- Updated project cover page.
- README.txt documentation.

The cover page includes student names, student IDs, group number, project name, and project number.

Submission file naming convention:

```text
LeaderID_ProjectNumber_TAName_2.zip
```

For this project:

```text
LeaderID_2_TAName_2.zip
```

---

## 🎓 Educational Purpose

This project was developed as part of the IS231 Web Technology course at the Faculty of Computing and Artificial Intelligence, Cairo University.

It demonstrates the practical use of:

- Semantic HTML.
- External CSS.
- JavaScript DOM manipulation.
- Event handling.
- Form validation.
- CRUD operations.
- Browser storage.
- Authentication.
- Role-based access control.
- Dynamic search and filtering.
- Team collaboration using Git and GitHub.

---

<div align="center">

### 📚 ReadSpace

**Your next chapter starts here.**

Developed by the ReadSpace Team

Cairo University — FCAI © 2026

</div>
