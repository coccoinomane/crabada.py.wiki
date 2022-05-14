Crabada.py can be installed via a [Docker](https://www.docker.com/) image.

This is particularly useful to quickly deploy the bot on a remote VPS, or locally, without worrying about dependencies and compatibility.

## Steps

1. Make sure you have Docker [installed](https://www.docker.com/get-started/).
1. Clone Crabada.py (`git clone https://github.com/coccoinomane/crabada.py.git`) and enter in the project's folder.
1. Create the Docker image:
    ```bash
    docker build -t coccoinomane/crabada.py .
    ```
1. Whenever you want to use the bot, run:
    ```bash
    docker run  --env-file .env coccoinomane/crabada.py
    ```

The last command will run the `bin.mining.run` script, which takes care of all the mining chores: starting a mine, reinforcing, and settling.

## Important note on .env

Make sure to remove from your _.env_:

- all inline comments (`#`)
- all single quotes (`'`)
- all double quotes (`''`)

Otherwise, Docker will not read the _.env_ correctly, and you will get a lot of errors, among which: `ValueError: Unknown level: '"DEBUG"'`.

This is a [known issue](https://github.com/docker/compose/issues/3702) with the `--env-file` parameter of `docker run`.

