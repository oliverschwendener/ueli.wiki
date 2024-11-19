# Requirements

-   Node.js v20: https://nodejs.org/en
-   Make sure you have [commit signing](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits) enabled
-   Optional: if you're using Visual Studio Code we recommend installing the recommended extensions

# Setup

-   Install dependencies

    ```
    $ npm install
    ```

# Running the app

-   Run app in dev mode

    ```
    $ npm run dev
    ```

# Debugging

If you're using Visual Studio Code, you can start the debugger for the main process, see screenshot:
![vscode-debugging](https://github.com/oliverschwendener/ueli/assets/15727229/b2a6cbc3-ed70-4878-bbc1-4c840b8dd3ea)

# Quality checks
-   Check formatting

    ```
    $ npm run prettier:check
    ```

-   Format the code

    ```
    $ npm run prettier:write
    ```

-   Lint files

    ```
    $ npm run lint
    ```

-   Perform typecheck

    ```
    $ npm run typecheck
    ```

-   Run tests

    ```
    $ npm run test
    ```

# Build and package the app

-   Build

    ```
    $ npm run build
    ```

-   Package
    ```
    $ npm run package
    ```
