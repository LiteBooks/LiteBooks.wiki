> This page mirrors [INSTALL.md](https://github.com/LiteBooks/LiteBooks/blob/main/INSTALL.md) and the [guide](https://github.com/LiteBooks/LiteBooks/blob/main/docs/guide.md#install-litebooks) in the repository. If they ever disagree, the repository is correct.

## What you need

- A server with Docker Engine and the Docker Compose plugin (a home server, NAS, mini PC, or small VM)
- Git
- A terminal or SSH connection to the server
- TCP port `8000` free, unless LiteBooks will sit behind a reverse proxy
- Disk space for the database, receipts, invoices, and backups

These steps use `docker compose`. If your system only has the older `docker-compose`, install the Docker Compose plugin first.

## Install

```bash
git clone https://github.com/LiteBooks/LiteBooks.git
cd LiteBooks
./install.sh
```

The installer creates `.env` from `.env.example`, generates a secret key and database password, pulls the published images, starts LiteBooks with PostgreSQL, runs database migrations, and asks for the first owner's password.

## Open LiteBooks

On the server, open `http://localhost:8000` and sign in as the owner.

To reach it from another computer on your network, add the server's IP address or hostname to `DJANGO_ALLOWED_HOSTS` in `.env`, apply it, and open `http://SERVER-IP:8000`:

```dotenv
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,192.168.1.50,books.lan
```

```bash
docker compose up -d
```

Add more people from **Settings → Users**. LiteBooks doesn't send email, so give each person their username and temporary password yourself.

Before exposing LiteBooks to the internet, put it behind HTTPS. See [Internet access and HTTPS](https://github.com/LiteBooks/LiteBooks/blob/main/docs/guide.md#internet-access-and-https).

## Installer options

| Command | What it does |
| --- | --- |
| `./install.sh --skip-bootstrap` | Skip creating the first owner login. |
| `./install.sh --admin-username owner` | Use a different username for the first owner. |
| `./install.sh --no-start` | Prepare the config and containers but leave them stopped. |
| `./install.sh --build` | Build the images from your checkout instead of pulling published ones. |
| `./install.sh --force-env` | Regenerate `.env` with new secrets. **Fresh installs only:** it creates a new database password, which locks an existing install out of its own database. |

To use a different port, set `LITEBOOKS_PORT` in `.env`.

## Proxmox

The simplest path is a Debian or Ubuntu VM with Docker installed, then `./install.sh` inside the LiteBooks checkout. A Debian LXC also works if Docker is enabled for the container, usually by turning on nesting.

## After installing

LiteBooks updates itself from **Settings → Software update**, backing up the database first. See [Update LiteBooks](https://github.com/LiteBooks/LiteBooks/blob/main/docs/guide.md#update-litebooks) for how it works and how to turn it off, and set up [backups](https://github.com/LiteBooks/LiteBooks/blob/main/docs/guide.md#back-up-your-data) before you start entering real books.
