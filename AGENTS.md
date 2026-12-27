# Agent notes

[Deploy](.github/workflows/deploy.yml) builds the Dockerfile, pushes the
image to Docker Hub and applies the repository's [OpenTofu plan](infra/)
on each push to `main`. The [manifest](hosting.json) defines the Railway
service and public hostname. Redeploy by running Deploy on `main`.
Keep the Vite build served by nginx on port 80. Never deploy by hand.
