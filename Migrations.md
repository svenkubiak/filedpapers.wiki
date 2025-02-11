## From 1.0.2 to 2.0.0

Given the breaking changes, it was already necessary to release a major version update.

When migration from 1.x you need to add and configure the following attributes to your .env file:

```
APPLICATION_URL=http://localhost
SMTP_HOST=localhost
SMTP_PORT=25
SMTP_AUTHENTICATION=true
SMTP_USERNAME=username
SMTP_PASSWORD=password
SMTP_FROM=email@localhost
SMTP_PROTOCOL=smtptls
SMTP_DEBUG=false
```

You also need to added the following values to your config.yaml

```
    environment:
      JAVA_OPTS: >
        ...
        -Dapi.challengeToken.secret=${CHALLENGE_TOKEN_SECRET}
        -Dapplication.url=${APPLICATION_URL}
        -Dsmtp.host=${SMTP_HOST}
        -Dsmtp.port=${SMTP_PORT}
        -Dsmtp.authentication=${SMTP_AUTHENTICATION}
        -Dsmtp.username=${SMTP_USERNAME}
        -Dsmtp.password=${SMTP_PASSWORD}
        -Dsmtp.from=${SMTP_FROM}
        -Dsmtp.protocol=${SMTP_PROTOCOL}
        -Dsmtp.debug=${SMTP_DEBUG}  
        ...
```

You also need to added the following values to your compose.yaml

```
default:
  application:
    ...
    url: arg{}
  ...
  authentication:
    redirect:
      login: /auth/login
      mfa: /auth/mfa
  ...
  api:
    challengeToken:
      secret: arg{}
  ...
  smtp:
    host: arg{}
    port: arg{}
    authentication: arg{}
    username: arg{}
    password: arg{}
    from: arg{}
    protocol: arg{}
    debug: arg{}
  ...

```

## From 1.0.1 to 1.0.2

Drop-in replacement

## From 1.0.0 to 1.0.1

Drop-in replacement