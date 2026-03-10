Below is a clean GitHub README you can directly paste into your repository. It explains the air-gapped load balancer demo, setup, and usage.

⸻

Air-Gapped Nginx Load Balancer Demo

This project demonstrates a path-based load balancer using Nginx that can run entirely in an air-gapped environment.

It routes requests to multiple backend services based on URL paths.

Example routing:

/app1  → App1 service
/app2  → App2 service
/api   → API service

The project also includes steps to export Docker images and deploy them in a fully offline environment.

⸻

Architecture

Client
   |
   v
Nginx Load Balancer
   |-------- /app1 -------> App1 container
   |-------- /app2 -------> App2 container
   |-------- /api  -------> API container

All services run using Docker containers.

⸻

Project Structure

airgap-lb-demo/
│
├── docker-compose.yml
│
├── nginx/
│   └── nginx.conf
│
├── app1/
│   └── index.html
│
├── app2/
│   └── index.html
│
├── api/
│   └── index.html
│
└── images/
    └── nginx-alpine.tar


⸻

Prerequisites

On the target machine (air-gapped):
	•	Docker installed
	•	Docker Compose installed

Check:

docker --version
docker compose version


⸻

Step 1 — Prepare Images on Internet Machine

Pull the required Docker image:

docker pull nginx:alpine

Save the image to a tar file:

docker save nginx:alpine -o images/nginx-alpine.tar


⸻

Step 2 — Compress the Project

From the project root:

tar -czvf airgap-lb-demo.tar.gz airgap-lb-demo

This creates a portable bundle containing:
	•	configuration
	•	docker compose
	•	docker images

⸻

Step 3 — Transfer to Air-Gapped Environment

Copy the archive using an approved method:
	•	USB
	•	internal artifact repository
	•	secure transfer

Example:

scp airgap-lb-demo.tar.gz user@server:/home/user


⸻

Step 4 — Extract the Project

tar -xzvf airgap-lb-demo.tar.gz
cd airgap-lb-demo


⸻

Step 5 — Load Docker Images

Load the saved Docker image locally:

docker load -i images/nginx-alpine.tar

Verify:

docker images

You should see:

nginx   alpine


⸻

Step 6 — Start the Environment

Start all services:

docker compose up -d

Check running containers:

docker ps


⸻

Step 7 — Test the Load Balancer

Open in browser:

http://localhost:8080/app1
http://localhost:8080/app2
http://localhost:8080/api

Using curl:

curl http://localhost:8080/app1
curl http://localhost:8080/app2
curl http://localhost:8080/api

Expected responses:

Hello from APP1
Hello from APP2
Hello from API service


⸻

Health Check

Test the health endpoint:

http://localhost:8080/health

or

curl http://localhost:8080/health

Expected output:

ok


⸻

Stop the Environment

docker compose down


⸻

Nginx Load Balancer Configuration

Main config file:

nginx/nginx.conf

Example routing configuration:

location /app1/ {
    proxy_pass http://app1_backend/;
}

location /app2/ {
    proxy_pass http://app2_backend/;
}

location /api/ {
    proxy_pass http://api_backend/;
}

This allows path-based routing to different services.

⸻

Why This Setup Works in Air-Gapped Environments

The project bundles:
	•	Docker images
	•	application code
	•	configuration files

No external downloads are required during deployment.

⸻

Possible Improvements

You can extend this demo by adding:
	•	multiple backend replicas
	•	round-robin load balancing
	•	TLS / HTTPS
	•	logging and monitoring
	•	rate limiting
	•	health checks

⸻

License

MIT License

⸻

If you want, I can also generate a much more realistic enterprise version of this repo that includes:
	•	multiple replicas behind the load balancer
	•	real round-robin balancing
	•	health checks
	•	metrics
	•	production-style nginx config

which is closer to Kubernetes ingress / cloud load balancers used in real systems.
