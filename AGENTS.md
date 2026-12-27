# Agent notes

[Deploy](.github/workflows/deploy.yml) calls the [shared hosting workflow](https://github.com/crvouga-organization/personal/tree/main/packages/infra/tofu/hosting)
on each push to `main`. The [manifest](hosting.json) declares the Dockerfile,
port and public hostname. Redeploy by running Deploy on `main`.
Keep the Vite build served by nginx on port 80. Never deploy by hand.
