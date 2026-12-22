# defender

Blue team, forensics and DFIR material for the `defender` image.

Recommended subfolders:

- `detection/`: Sigma and YARA rules worth carrying to every engagement
- `collection/`: triage scripts run on a host under investigation
- `hunting/`: queries for Splunk, KQL or Velociraptor

Tools that run inside the container (Volatility, Chainsaw, Hayabusa) belong in `nihil-images`; this folder holds what is copied to a host or loaded into another tool.
