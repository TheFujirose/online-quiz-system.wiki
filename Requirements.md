# 3 System Requirements

## 3.1 Functional Requirements

### 3.1.1 User Accounts

1. The system must allow users to register with email and password.
2. Passwords must be hashed using `bcryptJS` before storage.
3. Users must login in over HTTPS.
4. Sessions must persist until browser close.

### 3.1.2 Quiz Interaction

1. The system must provide quizzes consisting of:
   - Fill-in-the-blank
   - Multiple-choice
   - Select-from-dropdown
2. Required questions must be answered before submission.
3. Leaving a quiz before completion resets its progress.
4. Users may retake a quiz unlimited times
5. a Quiz cannot be taken if they are archived

### 3.1.3 Analytics

1. The system must log timestamps for each answer submission
2. The system must produce logs on
    - Number of attempts per question
    - Number of correct attempts
    - Time since last attempt
    - Total time spent on quiz
    - progression of quiz success over time
3. Analytics are only visible to user and admins
4. Analytics are specific to the version of a quiz

### 3.1.4 Priority Queue Algorithm

1. The system must compute question priority using the formula: 
    - <img width="280" height="53" alt="image" src="https://github.com/user-attachments/assets/b023c70d-c466-4440-8fd1-46db040d08a4" />
    - Where _t_ is time since last attempt in hours, _s_ is success ratio, 1 = 0.1
2. The formula must be adjusted with Gaussian noise
3. The system must order questions descending priority

### 3.1.5 Admin Features

1. Admins must have a separate login.
2. Admin must be able to:
    - Create/update quizzes
    - Create/update questions
    - View quiz versions
    - Delete a quiz
    - Archive a quiz
3. Quiz versions must be created automatically when changes occur using semantic versioning

## 3.2 Non-functional Requirements

### 3.2.1 Performance
The system must support at least 10 users simultaneously.

### 3.2.2 Security

1. Enforce HTTPS
2. Use `helmet` for basic security headers

### 3.2.3 Usability

1. UI built with `EJS` templates.
2. Universal global `CSS` for consistency.
3. Minimalist layout: login, dashboard, quiz, results.