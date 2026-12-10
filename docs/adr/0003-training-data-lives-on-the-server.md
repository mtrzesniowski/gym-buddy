# Training data lives on the server, and the phone only buffers it offline

The server is the source of truth for every Athlete's data: the Athlete Profile, Plans, Sessions and posture photos. The phone writes each Working Set locally first and syncs it when it has a connection. The Athlete always sees whether data is not yet synced, syncing, or synced. We rejected the alternative of keeping data on the device with a private iCloud copy, even though it would have needed no accounts and kept health data off our servers, because we want:

- a web panel,
- several devices per Athlete (such as an Apple Watch),
- the Coach reading full training history directly,
- analytics across Athletes after launch,
- an Android client later.

## Consequences

- Accounts exist from day one, even while there is a single Athlete. Sign in with Apple comes first, and other sign-in options are added before launch.
- We store health data, which is special-category data under GDPR: Restrictions, pain reports and posture photos. So:
  - hosting is in the EU,
  - posture photos sit in private storage, reachable only through short-lived links,
  - no health data (photos, Coach conversations, pain reports) ever reaches product analytics or logs,
  - sending data to the Coach needs explicit consent,
  - deleting an account deletes all of its data.
- Sync conflicts are unlikely because a Session is run on one device and its sets are only ever appended.
