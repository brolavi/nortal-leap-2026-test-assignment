# AI Usage

I used an AI coding assistant to review and modify the backend `LibraryService` implementation to enforce reservation and loan rules described in the assignment. Changes made with AI guidance:

- Prevent double loans and disallow borrowing when a reservation queue exists unless the requester is the head of the queue.
- Reject duplicate reservations and immediately loan an available book to an eligible reserver.
- Require returns to be initiated by the current borrower and hand off returned books to the next eligible reserver, skipping missing or ineligible members.
- Clarified and slightly optimized the borrow-limit check.

Actions I performed:

- Inspected repository code and updated `backend/core/src/main/java/com/nortal/library/core/LibraryService.java`.
- Ran backend tests (`./gradlew test`) and applied formatting (`./gradlew spotlessApply`).

The AI assisted with code edits and reasoning; I reviewed and executed all changes and verified tests locally.
