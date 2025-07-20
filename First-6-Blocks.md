## `Is Notifications Allowed?`
This Boolean checks weather if Notifications are, `Denied`, `Granted`, or `Default` But Both `Denied` and `Default` are shown as false.

Code snippet:

    NOTIFYALLOW() {

            if (Notification.permission === "denied") {
                return false;
            }
            if (Notification.permission === "granted") {
                return true;
            }
            if (Notification.permission === "default") {
                return false;
            }
        }

## `Request Permission`
This block requests the browser to allow notifications.

Code Snippet:

    REQUEST() {
            Notification.requestPermission().then(function (permission) { });
        }

## `Notify; Icon [ICO] Title [TITLE] Message [MESS]`
This block sends a notification to the user including a customizable Icon, Title, and Message.

Code Snippet:

    NOTIFY(args) {
            let title = args.TITLE
            let icon = args.ICO
            let body = args.MESS
            var notification = new Notification(title, { body, icon });
        }

## `Alert [TEXT]`
This block runs an alert pop up with customizable text.

Code Snippet:

    ALERT(args) {
            alert(args.TEXT)
        }

## `Prompt [TEXT]`
this reporter runs a prompt pop up with customizable text and returns input.

Code Snippet:

    PROMPT(args) {
            return prompt(args.TEXT);
        }

## `Confirm [TEXT]`
This boolean runs a confirmation pop up with customization text, and returns truth if pressed ok/yes, or false if pressed cancel/no.

Code Snippet:

    CON(args) {
            return confirm(args.TEXT);
        }