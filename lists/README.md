# Fix lists

UbiFixIt (0.43 and newer) looks here once a day for newer lists for its **Network** page. They can change which addresses are checked and unblocked, and which ways are tried, without a new version of the app.

- `index.json`: the list number, its date and the SHA-256 of each list.
- `sites.json`: for each service, the addresses the check looks at and the domains the fix works on.
- `ways.json`: for each engine, the ways to try, in order, and the providers each one is tried first on.
- `packs.json` (0.44 and newer): the ready-made sites on the Network → Sites tab and their addresses.
- `phone.json`: for the phone app only. The PC app does not read it.

UbiFixIt uses a list only when its SHA-256 matches and every entry passes the app's own checks. If not, it keeps the lists it came with. A list can't change programs, download addresses or DNS servers.
