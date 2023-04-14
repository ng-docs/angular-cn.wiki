1. Run `node:lts` container

    ```sh
    docker run --rm --name node -it node:lts bash
    ```

2. Download source and build `aio` inside container

    ```sh
    git clone https://github.com/ng-docs/angular-cn.git --depth=1
    cd angular-cn/aio/
    yarn build
    ```

    Current issue:

    ![image](https://user-images.githubusercontent.com/88981/231904647-f1b6d604-029d-4911-a87b-665ec1c6a2e4.png)
