# Running n8n 24/7 on an Oracle Cloud Always Free server

I moved n8n from my laptop to a free cloud server, so the Telegram workflows keep answering when my laptop is off. This page lists every step, so I can repeat it from scratch and explain it.

`<SERVER_IP>` is the server's public IP and `<KEY>` is the private key file I downloaded. Both stay out of Git.

## The big picture

```mermaid
flowchart LR
    P[Phone: Telegram] <--> T[Telegram servers]
    T <-- "n8n asks every minute (outbound)" --> N
    subgraph O[Oracle Cloud, Frankfurt]
      N[Docker: n8n<br/>127.0.0.1:5678 only]
    end
    L[My laptop] -. "SSH tunnel, only when I edit" .-> N
```

- n8n polls Telegram (`getUpdates`), so the server only makes outbound calls. No inbound port has to be opened for the bot to work.
- n8n listens on `127.0.0.1` inside the server. I open its editor through an SSH tunnel, so nothing is exposed to the internet except SSH.

## Step 1: Create the Always Free server

In the Oracle Cloud console: Compute, Instances, Create instance.

| Setting | Choice | Why |
|---|---|---|
| Shape | `VM.Standard.E2.1.Micro` (1 OCPU share, 1 GB RAM) | Marked Always Free. The Ampere A1 shape is bigger but often out of capacity |
| Image | Canonical Ubuntu 22.04 (not Minimal, not aarch64) | Free, well supported by Docker. aarch64 images are for ARM shapes only |
| Network | New VCN, **new public subnet** | A public subnet is needed to get a public IP |
| Boot volume | Default (about 50 GB) | Always Free allows 200 GB in total |
| SSH keys | Generate a key pair, **download the private key** | Oracle shows it once. Without it I cannot log in |

Problem I hit: the "Automatically assign public IPv4 address" switch was greyed out in the wizard. I created the server without it and added the IP afterwards (Step 2).

## Step 2: Give it a public IP

Instance page, Networking, Attached VNICs, click the VNIC, IPv4 Addresses, three dots, Edit, **Ephemeral public IP**, Update. The instance page then shows the public IP and the username `ubuntu`.

## Step 3: Log in over SSH

```bash
chmod 400 ~/Downloads/<KEY>          # SSH refuses keys that other users can read
ssh -i ~/Downloads/<KEY> ubuntu@<SERVER_IP>
```

## Step 4: Add swap (the server has only 1 GB RAM)

Swap is disk space the system uses as extra memory. Without it n8n can be killed when memory runs out.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo "/swapfile none swap sw 0 0" | sudo tee -a /etc/fstab   # keep it after reboot
free -m                                                       # Swap should show 2047
```

## Step 5: Install Docker

```bash
curl -fsSL https://get.docker.com | sudo sh     # Docker's official install script
sudo usermod -aG docker ubuntu                  # run docker without sudo after next login
sudo docker --version
sudo docker compose version
```

Docker runs programs in isolated containers, so n8n and its dependencies come as one package and run the same on my laptop and on the server.

## Step 6: Copy the Compose file and secrets

From my laptop, inside the project folder:

```bash
ssh -i ~/Downloads/<KEY> ubuntu@<SERVER_IP> 'mkdir -p ~/n8n'
scp -i ~/Downloads/<KEY> docker-compose.yml .env ubuntu@<SERVER_IP>:~/n8n/
ssh -i ~/Downloads/<KEY> ubuntu@<SERVER_IP> 'chmod 600 ~/n8n/.env && sudo docker volume create n8n_data'
```

`.env` holds the bot token, so it goes over SSH only and `chmod 600` makes it readable only by its owner. `docker-compose.yml` declares `n8n_data` as an external volume, so I create it first.

## Step 7: Move my workflows, logins and encryption key

All of it lives in the `n8n_data` Docker volume (SQLite database plus the encryption key that unlocks saved credentials). Copying the volume keeps every login working. Re-importing workflow JSON would mean setting up each credential again.

1. **Stop n8n on the laptop first** (`docker compose stop n8n`). This makes the copy consistent. It also prevents two n8n instances polling the same Telegram bot, which makes both fail.
2. Pack the volume on the laptop, copy it to the server, and unpack it into the server's volume:

```bash
docker run --rm -v n8n_data:/data -v "$PWD":/out alpine tar czf /out/n8n_data.tgz -C /data .
scp -i ~/Downloads/<KEY> n8n_data.tgz ubuntu@<SERVER_IP>:~/
ssh -i ~/Downloads/<KEY> ubuntu@<SERVER_IP> \
  'sudo docker run --rm -v n8n_data:/data -v $HOME:/in alpine sh -c "cd /data && tar xzf /in/n8n_data.tgz && chown -R 1000:1000 /data"'
rm n8n_data.tgz        # the archive contains credentials, delete it from the laptop
```

`chown 1000:1000` matters: n8n runs as user `node` (id 1000) inside its container and must own the files.

## Step 8: Start n8n

```bash
cd ~/n8n && sudo docker compose up -d
sudo docker logs --tail 20 n8n
curl localhost:5678/healthz        # {"status":"ok"}
```

The first start took several minutes: the image download and first start are slow on this small server. `restart: unless-stopped` in the Compose file starts n8n again after a reboot.

## Step 9: Open the n8n editor (SSH tunnel)

```bash
ssh -i ~/Downloads/<KEY> -L 5678:localhost:5678 ubuntu@<SERVER_IP>
```

Leave that window open and visit http://localhost:5678. The `-L` option forwards my laptop's port 5678 to port 5678 on the server, through the encrypted SSH connection. A plain `ssh` login without `-L` opens no tunnel, which is why the page did not load the first time.

Telegram commands do not need the tunnel. The tunnel is only for editing workflows.

## Step 10: Check it works

- n8n Executions shows the Script Writer running about once a minute.
- A `new <topic>` message to the bot gets a reply.

## Problems I hit

| Symptom | Cause | Fix |
|---|---|---|
| Public IPv4 switch greyed out in the wizard | Console state glitch with a new VCN | Created the server without it, added an ephemeral public IP afterwards |
| `localhost:5678` did not open | I was logged in over SSH without `-L` | Start the tunnel with `-L 5678:localhost:5678` |
| Looked like the scheduler was stuck | I copied only `database.sqlite`. SQLite also keeps recent writes in `database.sqlite-wal`, so my copy was old | Copy `database.sqlite*` together. n8n was running fine |
| Replies can take a minute or two | The free shape has only a fraction of one CPU | Acceptable for this workload |

## Limits of the free tier

- Oracle may stop an Always Free instance it considers idle (CPU and network under 20% for 7 days). The Telegram polling every minute helps, but it is not a guarantee. The workflows are in this repo, so I can rebuild.
- Accounts unused for 30 days can be suspended.
- Keep a budget alert in Billing, and do not create paid resources.

## Interview answers

**Why host n8n in the cloud?** It polls Telegram every minute and runs a daily schedule. On a laptop that stops whenever the laptop sleeps.

**Why Docker?** One image contains n8n and everything it needs. Compose describes ports, volume and environment in one file, so the laptop and the server run the same setup.

**How do you keep the editor private?** The container publishes its port on `127.0.0.1` only, and the subnet's default security list only allows SSH (port 22) from outside. I reach the editor through an SSH tunnel. Only SSH (port 22, key login) is reachable from outside.

**How did you move the data?** I stopped the old instance, archived the Docker volume, copied it with `scp`, and restored it into a volume on the server with the right file owner. The volume includes the encryption key, so saved credentials kept working. I deleted the archive afterwards because it contained credentials.

**Why swap?** The server has 1 GB of RAM. Swap on disk prevents out-of-memory kills when memory is tight, at the cost of speed.

**Why does Telegram work without opening a port?** Polling is outbound: n8n asks Telegram for new messages. A webhook would need a public HTTPS address.

**What would you improve?** Use a reserved public IP, run n8n's task runner in external mode as the log suggests, add automatic backups of the volume, and put HTTPS in front if I ever want editor access without a tunnel.
