# Backoffice
This project is built upon NextJS with typescript enabled. For managing UI we opted for Mantine due to it's extensive collection of components and ease to use.

### Your environment



#### Required

- [Node.js](https://nodejs.org/en) - Obviously
- [Docker Desktop](https://www.docker.com/) - Needed for deploy to production

#### Recomended

- [VSCode](https://code.visualstudio.com/)
- [ESLint plugin](https://eslint.org/)
- [PostCSS plugin](https://postcss.org/)
- [Editorconfig plugin](https://editorconfig.org/) - Strongly recommnded. Very simple plugin that sets all basic formatting stuff such as indentations an more. Available as plugin for VSCode.
- [NVM](https://github.com/nvm-sh/nvm) - Strongly recommended, very convenient when managing a multitude of apps that may or may not be running om similar node-versions

## [Mantine (Components)](https://ui.mantine.dev/)

We have opted to use mantine for our components. For more info check out their docs.

## [@tabler/icons-react](https://tabler.io/docs/icons/libraries/react)

We use `@tabler/icons-react` instead of fontawesome for one reason and it's due to it being recommended in mantine documentation. This lib will get evaluated further ahead and if it come short it will probably be switched out.

## [Zod (Validation)](https://zod.dev/)

This project is setup with Zod, hence all validation of form/action data should go through it. Types/interface should be generated through this lib using type inference. This could be read about [here](https://zod.dev/?id=type-inference).

## [dayjs (Dates)](https://day.js.org/)

We use dayjs because that is what mantine uses under the hood. Having multiple date-libs just adds overhead, as long as it fulfills our demands there is no reason to add/switch to another.

## [docker (Deployment)](https://www.docker.com/)

We build our images locally and then upload them directly to server hence bypassing dockerhub. This is because to we dont want to make our images public. You will need to have docker installed on your local machine since it's used for creating the image. Scripts used for this will be described in another section in this README.

## [nvm](https://github.com/nvm-sh/nvm)

We make use of nvm in this app. This is because it simplifies managing different node version across multiple apps.
In `.nvmrc` you may see the chosen node-version for this app, it's important that this same version is also used in the docker-image. If one is updated so should the other. You can see the base-image used for docker in the `FROM` segment ath the top of the Dockerfile, here is how it could look `FROM node:22-alpine AS base`

### Development


## Building blocks


## Troubleshooting
- See output from docker container. Connect to server and run `docker attach <container_name>`. After disconnecting you need to restart container.

## Initialize project

- Create a mariadb database and run `setup.sql` provided in repository
- Create a .env.local file.
- Set `DATABASE_URL` pointing towards the database you created in previous step.
- Generate a 128 bit (16 byte) string, base64 encode it, and set it as `ENCRYPTION_KEY`.
- Provide value for `APP_DISPLAY_NAME`, the name displayed in authenticator app.
- Provide value for `TWO_FACTOR_MANDATORY`, this allows you to control if user should be able to skip 2FA.


> You can use OpenSSL to quickly generate a secure key.
>
> ```bash
> openssl rand --base64 16
> ```

Install dependencies and run the application:

```
npm i
npm run dev
```

## Notes

