# FreshLoaf order board
Two containers: a Flask API (port 5000, internal only)
and an nginx web page that shows the orders.
 
## Run it (Podman)
```
podman machine start
podman network create freshloaf
podman build -t freshloaf-api ./api
podman build -t freshloaf-web ./web
podman run -d --name api --network freshloaf freshloaf-api
podman run -d --name web --network freshloaf -p 8080:8080 freshloaf-web
```
Open http://localhost:8080 to see three orders.
 
## What we checked
- Running both services: Run_both_services.docx
- Connectivity, DNS, ports, network: CHECKS.docx
- Security checklist: Security_Checks.docx
- Test cases: FreshLoaf_testcase.docx
- Bug fixed: nginx version shown in Server header
