# Credential handling

Use the checked-in `.env.example` as an empty template and store real credentials outside Git. A committed token must be treated as exposed until its owner revokes or rotates it; deleting the file from the current tree is not sufficient. Review usage at the issuing provider, and coordinate any history cleanup separately so that collaborators, references and backups are not silently broken.

The Credential hygiene workflow checks the tracked snapshot and the ignore contract, and runs a redacted secret scanner. It is not a certification of historical safety, data rights or absence of every possible credential. Do not post token values or unredacted scanner output in issues or pull requests.
