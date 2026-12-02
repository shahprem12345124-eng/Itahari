# Administrator access

The admin page offers separate Super Admin and ward-admin sign-in modes. The Super Admin signs in with the configured Super Admin passphrase (initially `ADMIN_PASSWORD`) and can manage all complaints and global portal content.

From the Super Admin dashboard, set an individual passphrase for each of the 20 wards. Passphrases must be at least 12 characters. Ward admins sign in by selecting their ward and entering the passphrase; they can review and update complaint status only for complaints assigned to that ward. Ward admins cannot view another ward's complaints, delete complaints, change passwords, or edit global portal content.

Super Admins can also manage a chairperson profile for each ward, including Nepali and English name, title, biography, contact details, and portrait.

Administrator sessions use time-limited signed tokens with an 8-hour expiry. The client keeps the tab-scoped session across page refreshes, clears it when navigating away from the admin page, and the browser clears it when the tab closes. Ward passwords are stored as scrypt hashes, and changing a ward password invalidates existing sessions for that ward.
