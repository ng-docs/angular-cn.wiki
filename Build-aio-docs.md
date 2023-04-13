1. Run `node:lts` container

    ```sh
    docker run --rm --name node -it node:lts bash
    ```

2. Download source and build `aio`

    ```sh
    git clone https://github.com/ng-docs/angular-cn.git --depth=1
    cd angular-cn/aio/
    yarn
    yarn build
    ```
