* Authentication
** Sign-in Methods
- Email and Password
- Google Sign-In
- GitHub Sign-In
** Email Registration
The registration form links the user to a worker record in the database. After Firebase creates the account, it sends an email-verification message and writes a users document.
** Routing
Administrators are routed to dashboard.html. Other signed-in users are routed to worker_dashboard.html.