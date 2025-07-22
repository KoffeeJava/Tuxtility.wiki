## `Is Notifications Allowed?`
This Boolean checks weather if Notifications are, `Denied`, `Granted`, or `Default` But Both `Denied` and `Default` are shown as false.

Example:

<img width="222" height="111" alt="image" src="https://github.com/user-attachments/assets/453b01da-2748-4861-a295-154882bc0574" />
<img width="222" height="111" alt="image" src="https://github.com/user-attachments/assets/2478a9df-5ea8-427a-ba71-3be6e39b788d" />


Icon:

<img width="64" height="72" alt="notif" src="https://github.com/user-attachments/assets/bc7fb6c8-b9c0-426e-a06b-73c27df08054" />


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

Example:

https://github.com/user-attachments/assets/b0ebf9cf-f6c3-472f-871b-8c0c1f438fbd


Icon:

<img width="64" height="72" alt="notif" src="https://github.com/user-attachments/assets/bc7fb6c8-b9c0-426e-a06b-73c27df08054" />

Code Snippet:

    NOTIFY(args) {
            let title = args.TITLE
            let icon = args.ICO
            let body = args.MESS
            var notification = new Notification(title, { body, icon });
        }

## `Alert [TEXT]`
This block runs an alert pop up with customizable text.

Example:


https://github.com/user-attachments/assets/1444f499-8580-482a-a34d-f7ff82da1662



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