Transit TV is a web application that can be deployed in various ways to suit different organizational needs and technical capabilities. This guide walks through the available deployment options, from simplest to most complex.

## Prerequisites

### Transit API Key

Regardless of deployment method, you'll need an API key from Transit:

* Request a key from the [Transit API page](https://transitapp.com/partners/apis)
  * **For testing or very limited use**: The default free tier **should be adequate**
  * **For production deployments**: You'll need a paid tier

**Transit partners**: If your agency subscribes to Transit Royale or has other relationships with Transit, contact your account representative for API access information.

### Display Hardware

You'll need display hardware to show the Transit TV interface. Options range from:
- Simple: Monitor connected to a PC or mini-PC
- Moderate: Raspberry Pi with display
- Advanced: Dedicated digital signage displays

## Deployment Options

### Option 1: One-Click Deployment (Railway) - Recommended for Most Users

**Best for**: Organizations comfortable with cloud PaaS platforms and looking for quickest setup

Railway provides a one-click deployment experience:

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kYRHes?referralCode=9qzudG&utm_medium=integration&utm_source=template&utm_campaign=generic)

**What happens when you click**:
1. You'll be guided through creating a Railway account (if needed)
2. Railway creates a new project for Transit-TV
3. You'll configure your API key and settings
4. Railway automatically deploys the *latest* Docker image
5. Your Transit-TV instance is live

**Configuration**:
- Custom domains can be added through Railway's dashboard
- Environment variables can be updated anytime
- Multiple instances can be deployed for different displays

**Costs**: Railway charges based on usage. Check [Railway's pricing](https://railway.com/pricing) for current rates.

**Demo instance**: [see it in action](https://transit-tv-demo.up.railway.app/)

### Option 2: Manual Cloud Platform Deployment

**Best for**: Organizations preferring other PaaS providers or needing specific features

Transit-TV works with any Docker-compatible PaaS platform. Currently it has only been tested and deployed on Railway but it *should* be supported on **Render** and **Fly.io**.

- **Railway** - Recommended, full template support
- **Render** - Good alternative, straightforward setup
- **Fly.io** - Global edge deployment, good for multi-location agencies

#### General Setup Steps

1. **Create account** on your chosen platform
2. **Create new service** from Docker image
3. **Configure Docker image**: 
   - Repository: `ghcr.io/jasonad123/transit-tv`
   - Tag: `latest` (for stable) or specific version tag
4. **Set environment variables**:
   ```
   TRANSIT_API_KEY=your_api_key_here
   SESSION_SECRET=generate_random_string
   PORT=8080
   NODE_ENV=production
   ```
5. **Optional: Configure unattended setup** (see Unattended Setup section below)
6. **Deploy** and access your instance

#### Platform-Specific Guides

**Render**:
```yaml
# render.yaml
services:
  - type: web
    name: transit-tv
    env: docker
    dockerfilePath: ./Dockerfile
    envVars:
      - key: TRANSIT_API_KEY
        sync: false
      - key: SESSION_SECRET
        generateValue: true
      - key: PORT
        value: 8080
      - key: NODE_ENV
        value: production
```

**Fly.io**:
```toml
# fly.toml
app = "your-transit-tv"

[env]
  PORT = "8080"
  NODE_ENV = "production"

[[services]]
  internal_port = 8080
  protocol = "tcp"

  [[services.ports]]
    port = 80
    handlers = ["http"]

  [[services.ports]]
    port = 443
    handlers = ["tls", "http"]
```

### Option 3: Docker Deployment (VPS or On-Premise) - Recommended for Self-Hosted

**Best for**: Organizations with existing infrastructure, on-premise requirements, or cost optimization

#### Prerequisites
- Server/VM with Docker installed
- SSH or console access to the server
- Domain name (optional but recommended)

#### Installation Steps

1. **Install Docker** (if not already installed):
   ```bash
   # Follow instructions on https://docs.docker.com/engine/install/ to add the Docker repositories for your package manager
   # Once the repositories are added - install Docker according to the right method for your distro
   
   # Ubuntu/Debian based
   sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   
   # RHEL/Fedora based
   sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

   # Start the Docker service
   sudo systemctl start docker
   
   # Test Docker
   sudo docker run hello-world
   
   ```

2. **Create environment file**:
   ```bash
   # Create a directory for Transit-TV
   mkdir -p ~/transit-tv
   cd ~/transit-tv
   
   # Create .env file
   cat > .env << EOF
   TRANSIT_API_KEY=your_api_key_here
   SESSION_SECRET=$(openssl rand -base64 32)
   PORT=8080
   NODE_ENV=production
   EOF
   ```

3. **Pull and run the Docker image**:
   ```bash
   # Pull the latest image
   docker pull ghcr.io/jasonad123/transit-tv:latest
   
   # Run the container
   docker run -d \
     --name transit-tv \
     --restart unless-stopped \
     -p 8080:8080 \
     --env-file .env \
     ghcr.io/jasonad123/transit-tv:latest
   ```

4. **Verify deployment**:
   ```bash
   # Check container status
   docker ps
   
   # View logs
   docker logs transit-tv
   ```

5. **Access your instance**:
   - Local: `http://localhost:8080`
   - Remote: `http://your-server-ip:8080`

#### Using Docker Compose (Recommended)

For easier management, use Docker Compose:

1. **Create `compose.yaml`**:
   ```yaml
   services:
     transit-tv:
       image: ghcr.io/jasonad123/transit-tv:latest
       container_name: transit-tv
       restart: unless-stopped
       ports:
         - "8080:8080"
       environment:
         - TRANSIT_API_KEY=${TRANSIT_API_KEY}
         - SESSION_SECRET=${SESSION_SECRET}
         - PORT=8080
         - NODE_ENV=production
       # Optional: for unattended setup
       # - UNATTENDED_SETUP=true
       # - UNATTENDED_LOCATION=40.7240,-74.0002
       # - UNATTENDED_TITLE=Transit Display
   ```

2. **Deploy**:
   ```bash
   # Start
   docker compose up -d
   
   # View logs
   docker compose logs -f
   
   # Stop
   docker compose down
   
   # Update to latest version
   docker compose pull
   docker compose up -d
   ```

#### Reverse Proxy Setup (Recommended for Production)

For SSL/TLS and custom domains, use a reverse proxy like Nginx or Caddy:

**Caddy** (easiest, automatic HTTPS):
```
transit.youragency.com {
    reverse_proxy localhost:8080
}
```

**Nginx**:
```nginx
server {
    listen 80;
    server_name transit.youragency.com;
    
    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
#### Reverse proxy alternatives 

**Cloudflare Tunnels**

If your organization has a Cloudflare account and uses Cloudflare for DNS, consider using Cloudflare Tunnels to serve the Transit TV service without having to open any ports.

Follow the instructions on [Cloudflare's website](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/) to get started.

**Tailscale (internally or with Funnels)**

Similarly, next-gen VPN agent Tailscale offers two ways to serve Transit TV: either peer-to-peer, internally (like in any VPN) or with [Tailscale Funnels](https://tailscale.com/kb/1223/funnel) for exposing resources publicly without opening ports or using traditional reverse proxies.

### Option 4: Direct Node.js Deployment (Development Only)

> [!CAUTION] 
> This method is **not recommended** for production deployments. Use Docker or a PaaS platform instead.

**Only use this if**: You're actively developing Transit-TV or need to make custom modifications.

#### Steps

1. **Install prerequisites**:
   ```bash
   # Install Node.js 24.x
   # See: https://nodejs.org/en/download/package-manager
   
   # Install pnpm
   npm install -g pnpm
   ```

2. **Clone and setup**:
   ```bash
   git clone https://github.com/jasonad123/Transit-TV.git
   cd Transit-TV
   
   # Install dependencies
   pnpm install
   
   # Create environment file
   cp .env.example .env
   # Edit .env with your API key
   ```

3. **Build and run**:
   ```bash
   # Build SvelteKit app
   cd svelte-app
   pnpm install
   pnpm build
   cd ..
   
   # Start the server
   USE_SVELTE=true pnpm start
   ```

4. **Access**: Navigate to `http://localhost:8080`

## Unattended Setup

Transit-TV supports automatic configuration on first launch, ideal for deploying multiple instances or kiosk-style deployments.

### Configuration Variables

Add these to your environment configuration:

```bash
# Enable unattended setup
UNATTENDED_SETUP=true

# Location (latitude,longitude)
UNATTENDED_LOCATION=40.7240,-74.0002

# Display title
UNATTENDED_TITLE=Transit Display

# Time format: "HH:mm" (24-hour) or "hh:mm A" (12-hour)
UNATTENDED_TIME_FORMAT=HH:mm

# Theme: light, dark, or auto
UNATTENDED_THEME=auto

# Header background color (hex code)
UNATTENDED_HEADER_COLOR="#FF5733"

# Number of columns: auto, 1, 2, 3, 4, 5
UNATTENDED_COLUMNS=auto

# Show QR code with Transit deeplink - riders can scan the QR code to open the Transit app at the location
UNATTENDED_SHOW_QR_CODE=true

# Maximum distance in meters to search for nearby routes: 250, 500, 750, 1000, 1250, 1500 (defaults to 500 if not set)
UNATTENDED_MAX_DISTANCE=500

```

### Example: Railway with Unattended Setup

In Railway's environment variables:
```
UNATTENDED_SETUP=true
UNATTENDED_LOCATION=40.7589,-73.9851
UNATTENDED_TITLE=Grand Central Transit
UNATTENDED_TIME_FORMAT=hh:mm A
UNATTENDED_THEME=dark
```

### Example: Docker Compose with Unattended Setup

```yaml
services:
  transit-tv:
    image: ghcr.io/jasonad123/transit-tv:latest
    environment:
      - TRANSIT_API_KEY=${TRANSIT_API_KEY}
      - SESSION_SECRET=${SESSION_SECRET}
      - UNATTENDED_SETUP=true
      - UNATTENDED_LOCATION=40.7589,-73.9851
      - UNATTENDED_TITLE=Grand Central Transit
      - UNATTENDED_TIME_FORMAT=hh:mm A
      - UNATTENDED_THEME=dark
      - UNATTENDED_HEADER_COLOR=#1E3A8A
```

## Updating Your Deployment

### Railway
Updates are automatic when new versions are tagged, or you can manually redeploy from the dashboard.

### PaaS Platforms
Most platforms support automatic updates or can be configured to pull the latest image on a schedule.

### Docker (Manual)
```bash
# Pull latest image
docker pull ghcr.io/jasonad123/transit-tv:latest

# Stop and remove old container
docker stop transit-tv
docker rm transit-tv

# Start new container (using same command as initial deployment)
docker run -d --name transit-tv --restart unless-stopped -p 8080:8080 --env-file .env ghcr.io/jasonad123/transit-tv:latest
```

### Docker Compose
```bash
docker compose pull
docker compose up -d
```

## Monitoring and Maintenance

### Health Checks

Transit-TV exposes a health check endpoint at `/health` that returns:
```json
{
  "status": "ok",
  "timestamp": "2025-12-03T20:15:30.000Z"
}
```

Use this for monitoring:
- **Cloud platforms**: Configure platform-specific health checks
- **Self-hosted**: Use monitoring tools like Uptime Kuma, Healthchecks.io

### Logs

**Docker**:
```bash
# View logs
docker logs transit-tv

# Follow logs in real-time
docker logs -f transit-tv

# Last 100 lines
docker logs --tail 100 transit-tv
```

**Docker Compose**:
```bash
docker compose logs -f
```

### Resource Requirements

**Minimum**:
- 512 MB RAM
- 1 CPU core
- 500 MB disk space

**Recommended** (for smooth operation):
- 1 GB RAM
- 2 CPU cores
- 1 GB disk space

### Quick Checks

1. **Container not starting**:
   ```bash
   docker logs transit-tv
   ```

2. **API key issues**:
   - Verify API key is correct
   - Check API quota/limits
   - Ensure key has necessary permissions

3. **Connection issues**:
   - Verify firewall allows traffic on port 8080
   - Check security group settings (cloud deployments)
   - Ensure port is not already in use

4. **Display not updating**:
   - Check API key validity
   - Verify location coordinates are correct
   - Check browser console for errors

## Support

- **Issues**: [GitHub Issues](https://github.com/jasonad123/Transit-TV/issues)

---

*This documentation was prepared with assistance from agentic coding tools.*