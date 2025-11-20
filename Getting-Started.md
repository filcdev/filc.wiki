## Preparing the development environment

This project is fully configured to run inside a Dev Container.

### Local setup

First, ensure you have [Docker](https://www.docker.com/get-started/) installed on your machine. Both Docker Desktop and Docker Engine are supported.

> [!TIP]
> On Linux, make sure your user has permission to run Docker commands without `sudo`. You can achieve this by adding your user to the `docker` group:
> ```bash
> sudo usermod -aG docker $USER
> ```

Next, you have two choices, depending on your code editor:

### Using Visual Studio Code

Install the Dev Containers extension from the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

Then, open the Chronos project folder in Visual Studio Code. You should see a prompt to reopen the folder in a Dev Container. Click "Reopen in Container".

In case this doesn't work for you, please open an issue in the [Chronos GitHub repository](https://github.com/filcdev/chronos).

### Using the CLI

This method is not recommended, as you have to have more runtime dependencies installed on your machine.

First, install bun by following the instructions at [https://bun.sh/](https://bun.sh/).

Then, install the Dev Container CLI by running

```bash
bun add -g @devcontainers/cli
```

> [!IMPORTANT]
> You may need to restart your terminal or add bun's global binaries to your PATH. Bun should warn you about this after installation.


Finally, navigate to the Chronos project folder in your terminal and run:

```bash
devcontainer build --workspace-folder .
devcontainer up --workspace-folder .
```

You can now edit the project files using your favorite code editor, just open the project folder.

#### Executing commands inside the Dev Container

```bash
devcontainer exec --workspace-folder . -- <command>
```

## Environment Variables

Before running the application, create a `.env` file in the project root.
Use the format shown below:

```env
CHRONOS_MODE=development
CHRONOS_PORT=3000
CHRONOS_DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres
CHRONOS_AUTH_SECRET=FILL_ME_IN
CHRONOS_BASE_URL=http://localhost:3000
CHRONOS_LOG_LEVEL=debug
CHRONOS_ADMIN_EMAIL=your.email.here@petrik.hu c
CHRONOS_ENTRA_TENANT_ID=FILL_ME_IN
CHRONOS_ENTRA_CLIENT_ID=FILL_ME_IN
CHRONOS_ENTRA_CLIENT_SECRET=FILL_ME_IN
CHRONOS_MQTT_BROKER_URL=mqtt://127.0.0.1:1883 # optional for now
```

> [!WARNING]
> Make sure to replace the placeholder values. For example, missing `CHRONOS_ADMIN_EMAIL` will prevent you from logging in as an admin user.

## Running the Project

The Dev Container is pre-configured to run the project in development mode.