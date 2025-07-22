## `[Redirect] to [URL]`
This block redirect to or opens a new tab with the URL.

Code Snippet:

Menu:

    REDER: {
         acceptReporters: false,
         items: ['Redirect', 'New Tab']
    },

## `Open Pop Up [LINK] Width [WID] Height [HIE]`
This block opens a pop up window with the provided URL, height and, Width.

Code Snippet: 

    POPUP(args) {
            Scratch.openWindow(args.LINK, `width=${args.WID},height=${args.HIE}`);
        }