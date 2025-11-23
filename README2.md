# Webapp Ansible Deployment Project

## 1. Generate SSH Key

Used for authenticating to the target server.

```bash
ssh-keygen -t ed25519 -C "kali@kali"
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@192.168.0.108
```

Test connection:

```bash
ssh ubuntu@192.168.0.108
```

## 2. Create Ansible Project Directory

```bash
mkdir webapp-ansible
cd webapp-ansible
```

## 3. Create Required Roles

Created two roles:

```bash
ansible-galaxy init roles/database
ansible-galaxy init roles/webapp
```

Generated structure:

```
roles/
 ├─ database/
 │   └─ tasks/main.yml
 └─ webapp/
     ├─ tasks/main.yml
     └─ files/ (contains app.py, Dockerfile)
```

Role task contents can be viewed in the GitHub repository.

## 4. Add Application Files

Placed inside:

```
roles/webapp/files/
 ├─ app.py
 └─ Dockerfile
```

## 5. Create Inventory File

Create `hosts.ini`:

```ini
[webservers]
192.168.0.108 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

## 6. Create Vault File

```bash
ansible-vault create vault.yml
```

Vault stores DB credentials and host information.
Encrypted content is available in the repository.

## 7. Create Main Playbook

Created `site.yml` in the project root:

```
webapp-ansible/
 └─ site.yml
```

This playbook loads variables from `vault.yml` and runs both roles.
Full content available in GitHub.

## 8. Run the Playbook

```bash
ansible-playbook -i hosts.ini site.yml --ask-vault-pass
```

When prompted → enter vault password.

This performs:

* MySQL installation & DB/user creation
* Docker installation
* Uploading app + Dockerfile
* Docker image build
* Running container with DB credentials

## 9. Verify Deployment

Login request:

```bash
curl -X POST http://192.168.0.108:3000/login \
-H "Content-Type: application/json" \
-d '{"username":"admin","password":"admin"}'
```

Expected output:

```json
{"status": "success", "message": "Login successful!"}
```

