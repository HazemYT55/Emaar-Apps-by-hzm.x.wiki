= Display and Preview Screens

The repository includes separate display pages intended to preview task and team information without using the normal editing forms.

== Device Preview

preview_devices.html places two iframes side by side: a phone-sized frame and a desktop-sized frame. Its buttons switch both frames between preview_tasks.html and preview_worker.html.

== Task display

preview_tasks.html loads task and worker records through the shared Saves module. It sorts tasks by creation time, newest first, and displays the task title, status, description, assigned worker chain, location, and due date.

== Team display

preview_worker.html loads worker and task records. For each worker, it displays the name, role, phone number, and the number of tasks whose workerIds array includes that worker's ID.

== Access note

The preview pages do not show the same sign-in flow as the administrator and worker pages. Their ability to read Firestore data depends on the project's Firebase security rules. Configure those rules deliberately before exposing preview pages to a wider audience.

== Source files

* <tt>Emaar Tasks/preview_devices.html</tt>
* <tt>Emaar Tasks/preview_tasks.html</tt>
* <tt>Emaar Tasks/preview_worker.html</tt>
