=head1 NAME

Security Considerations

=head1 DESCRIPTION

This page records security-relevant implementation observations from the repository. It is a review guide, not a claim that the current deployment has passed a security audit.

=head1 AUTHENTICATION AND AUTHORIZATION

=over 4

Firebase Authentication is used to identify signed-in users. Several pages also compare the signed-in email with a client-side administrator allowlist to decide which interface to show. Client-side checks control the interface but cannot replace Firestore Security Rules.

=back

=head1 FIRESTORE RULES

=over 4

The developer documentation contains an example rule that permits any authenticated user to read and write every document in the database. That is a broad example and should not be copied as a production authorization policy. Production rules should enforce least-privilege access by collection, document ownership, worker linkage, and administrator permissions.

=back

=head1 PREVIEW PAGES

=over 4

The task and team preview pages call the shared data layer without presenting the normal sign-in screen. Whether they can read data is determined by Firestore rules, not by the visual design of the page.

=back

=head1 WORKER ACCOUNT MAPPING

=over 4

Worker-facing pages rely on a relationship between a Firebase user document and a worker document. The current worker dashboard also contains a hard-coded worker lookup and fallback ID. Review this inconsistency and ensure each account is mapped to the correct worker record.

=back

=head1 CONFIGURATION AND REPORTING

=over 4

The Firebase web configuration is included in client-side code. Do not treat client configuration values as a substitute for database authorization. Keep private credentials and administrative secrets out of browser code and public documentation.

=back

=head1 VULNERABILITY REPORTING

=over 4

The repository's SECURITY.md asks users to report vulnerabilities privately to the system administrator rather than opening a public issue. Follow the current repository policy when reporting a security concern.

=back

=head1 SOURCE FILES

=over 4

=item *

C<SECURITY.md>

=item *

C<Emaar Tasks/dev-docs.html>

=item *

C<Emaar Tasks/firebase-config.js>

=item *

C<Emaar Tasks/index.html>

=item *

C<Emaar Tasks/worker_dashboard.html>

=back

=cut
