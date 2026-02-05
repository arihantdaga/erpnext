# Frappe Docker - FAQs and Troubleshooting

## Common Issues and Solutions

### Backend Container Error: "Module Core not found"

**Problem:**
After starting the application with `docker compose -f pwd.yml up -d`, the backend container throws the following error:
```
frappe.exceptions.DoesNotExistError: Module Core not found
```

**Cause:**
This error occurs when the backend container starts before the `create-site` container has finished creating the ERPNext site. The backend tries to serve the site but cannot find the necessary modules because the site creation is still in progress.

**Solution:**
1. Wait for the `create-site` container to complete (check with `docker compose -f pwd.yml ps -a`)
2. Restart the backend container:
   ```bash
   docker compose -f pwd.yml restart backend
   ```
3. Verify the backend is running without errors:
   ```bash
   docker compose -f pwd.yml logs backend --tail=20
   ```

**Prevention:**
This is a timing issue in the Docker Compose setup. The pwd.yml file doesn't have explicit dependency ordering with health checks between the `create-site` and `backend` containers.

---

## Access Information

- **Application URL:** http://localhost:8080
- **Default Username:** Administrator
- **Default Password:** admin (as configured in pwd.yml)

---

## Useful Commands

### Check container status
```bash
docker compose -f pwd.yml ps
```

### View logs for a specific service
```bash
docker compose -f pwd.yml logs <service-name> --tail=50
```

### Restart a specific service
```bash
docker compose -f pwd.yml restart <service-name>
```

### Stop all containers
```bash
docker compose -f pwd.yml down
```

### Stop and remove volumes (clean slate)
```bash
docker compose -f pwd.yml down -v
```
