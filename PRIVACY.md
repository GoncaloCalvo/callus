# Callus privacy statement

Callus collects nothing about you.

- Everything you enter (sessions, notes, cards, images, milestones) stays in one database file on your computer:
  `%APPDATA%\Callus\forge.db` on Windows, `~/.config/Callus/forge.db` on Debian.
- Callus has no account, no analytics, no telemetry and no crash reporting that sends anything on its own.
- The app's own server listens on 127.0.0.1 only, so other computers cannot reach it.
- The one thing Callus asks the internet for is whether a newer version exists (GitHub Releases). That request
  carries the app's version and the kind of computer it runs on, as any download would. It carries nothing you entered.
- Running a C# starter uses the .NET SDK if you have installed it. Callus turns off its telemetry and builds in a
  folder inside Callus's own data folder. SQL, TypeScript and Python checks run inside Callus and touch no files.
- A Pro licence key, if you buy one, is typed into the app once and stored in your own database. Callus checks it on
  your computer by its signature and never sends it anywhere. Buying a key happens on the seller's page (payment,
  VAT and refunds are handled there, not by Callus), and that page has its own privacy terms. To get your Callus key,
  you paste the store's key on getcallus.pages.dev/key: the site sends it to the store only to check it, makes your
  key from the order (your email and order) and keeps nothing.
- Backups are files you save yourself, and automatic backups go to a folder on your own computer.

Uninstalling Callus does not delete your data. Delete the folder above to remove it.
