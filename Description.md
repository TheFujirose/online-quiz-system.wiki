# 2 Description

## 2.1 System Perspective

The online-quiz-system is a web application running on a single Express server. Users access via browser over HTTPS. MongoDB stores users, quizzes, questions, and analytics.

## 2.2 Users

There are two User classes:

1. **Regular User**: Take quizzes and view it's analytics.
2. **Admin User**: Creates/edit quizzes, upload images for questions.

## 2.3 Features Summary

- User authentication with hashed passwords (bcryptJS).
- Admin quiz management.
- Quiz-taking with required/optional questions.
- Analytics from timestamps, attempts, success rate, and quiz duration.
- Gaussian-randomized priority queue for question order.
- EJS templating with a global CSS.

## 2.4 Constraints

- Must use Node.js, Express, EJS, MongoDB, HTTPs, Helmet, bcryptJS, express-validator, and express-session.
- Data data persists on MongoDB
- No AI assisted code or AI generated code