# wordlists

Small, targeted lists. Large generic ones (SecLists, rockyou) ship in the images.

- `fuzz.txt`: web content discovery (catalog resource, about 5,400 paths)
- `ad/accounts-common.txt`: service, admin and test account names seen in AD, English and French
- `passwords/spray-short.txt`: about 35 seasonal and welcome passwords for one spray round
- `passwords/corporate-seasons.txt`: seasons, months and common bases with years 2024-2027 and usual suffixes, French and English

Before any spray, read the lockout policy and stay under it:

```sh
nxc smb $DC_IP -u "$USER" -p "$PASSWORD" --pass-pol
nxc smb $DC_IP -u users.txt -p 'Hiver2026!' --continue-on-success   # one password per round
```

Add the client's name to a few entries (`Acme2026!`, `Acme@2026`) by hand; it is the most common pattern of all.
