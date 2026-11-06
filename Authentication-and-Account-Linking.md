#+TITLE: Authentication and Account Linking
#+OPTIONS: toc:2

* Overview
The task application uses Firebase Authentication for sign-in and stores application-specific user records in the Firestore users collection.

* Sign-in methods

- Email and password sign-in.
- Google sign-in using a Firebase popup provider.
- GitHub sign-in using a Firebase popup provider.

* Email registration

The registration form loads the workers collection and asks the new user to select an existing worker record. After Firebase creates the email/password account, the code sends an email-verification message and writes a users document containing the user's name, email, role, workerId, and creation timestamp.
The workerId connects the authenticated account to a document in the workers collection. Worker pages use this link to determine which worker record belongs to the signed-in account.

* OAuth account behavior

The Google and GitHub handlers create a users document for a first-time OAuth user when one does not already exist. In the inspected code, these first-time OAuth records do not receive a workerId automatically. A worker account that needs worker-specific pages therefore needs a valid account-to-worker link.

* Routing

After authentication, the sign-in page routes addresses on the administrator allowlist to dashboard.html and other signed-in users to worker_dashboard.html. The allowlist is implemented in client-side JavaScript; it must not be treated as the security boundary for database access.

* Source files

- =Emaar Tasks/index.html=
- =Emaar Tasks/worker_board.html=
- =Emaar Tasks/worker_profile.html=
