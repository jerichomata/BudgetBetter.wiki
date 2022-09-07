# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User Transactions

* A user can add a transaction to their expense tracker. A user can edit and delete their solution. A user can view their transactions.

  * `GET/api/users/:userId/transactions`
  * `POST /api/users/:userId/transactions`
  * `PUT /api/users/:userId/transactions/:transactionId`
  * `DELETE /api/users/:userId/transactions/:transactionId`

## User Reminders

* A user can add a reminder to their reminders list. A user can edit and delete their reminders. A user can view their reminders.

  * `GET/api/users/:userId/reminders`
  * `POST /api/users/:userId/reminders`
  * `PUT /api/users/:userId/reminders/:reminderId`
  * `DELETE /api/users/:userId/reminders/:reminderId`

## User Goals

* A user can add a goal to their goals list. A user can edit and delete their goals. A user can view their goals.

  * `GET/api/users/:userId/goals`
  * `POST /api/users/:userId/goals`
  * `PUT /api/users/:userId/goals/:goalId`
  * `DELETE /api/users/:userId/goals/:goalId`

## Completed Goals

* A user can mark a goal as complete and uncheck a completed goal.

  * `PUT /api/goals/:goalId`
  * `DELETE /api/goals/:goalId`

