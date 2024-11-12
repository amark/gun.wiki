Notifications still pose a problem for decentralized applications because Google (Android) and Apple (iOS) control, limit, and charge for mobile notifications even if a user has an app installed.

ServiceWorkers can (last time we tested) do a notification up to about 15 minutes past app tab focus.

Unfortunately, email is probably the best option, but requires relay operators to opt in `require('gun/lib/email').send({subject: "", text: "", from: "", to: ""}, cb)` with `npm install emailjs` added on relay and `ENV` params set for `process.env.EMAIL` `process.env.EMAIL_KEY` `process.env.EMAIL_HOST` and (with gmail, last tried) only works with a special app key. If we get more people to opt into providing one of their emails as a proxy for sending notifications out, this could create a free notification service but MUST be limited to ~1 notification per day that groups all notifications. Also note, that email notification seems delayed on some devices too.

It may be worth looking into operators opting into providing SMS notifications that group and link to app notifications next.