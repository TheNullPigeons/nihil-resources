# Nihil tools: nhi and ndb

`nhi` (nihil-history) holds credentials, hosts with roles, and who can access what.
`ndb` (nihil-db) holds scan results: hosts, services and notes.

## nhi

```sh
nhi engagement init acme                 # also sets the nxc workspace name
nhi sync nxc                             # import creds and hosts found by nxc
nhi creds add --username jdoe --password 'P@ss' --domain corp.local
nhi creds list
nhi creds set --id 3                     # export $USER $PASSWORD $DOMAIN ... for new shells
nhi hosts add --ip 10.0.0.5 --hostname dc01 --domain corp.local --role DC   # exports $DC_IP $DC_HOST
nhi hosts add --ip 10.0.0.7 --role ADCS --ca-name corp-CA                    # $ADCS_IP $CA_NAME
nhi access link --cred-id 3 --host-id 1 --protocol smb --status admin
nhi access matrix
nhi env print                            # what the next shell will get
nhi tui
```

## ndb

```sh
ndb workspace add acme
ndb scope add 10.0.0.0/16 ; ndb scope add 10.0.9.0/24 --exclude
ndb nmap -sV -sC 10.0.0.0/24             # runs nmap, keeps out-of-scope addresses out, imports
ndb import nxc                           # also: masscan, nessus, msf, bloodhound, naabu, httpx, nuclei
ndb hosts --role DC -f ips               # roles: DC, ADCS, MSSQL from imports
ndb services -p 445 -f targets > smb.txt
ndb services -f urls | httpx             # feed other tools
ndb services --since 2h                  # what the last scan found new
ndb etchosts --apply                     # keep a managed block in /etc/hosts
ndb notes -t bloodhound                  # delegation, LAPS, roastable accounts
ndb report > report.md
ndbt                                     # TUI (ndbtf: inline)
```

Share a workspace with a teammate on another machine: `ndb export > acme.json`, then `ndb import json acme.json`.
