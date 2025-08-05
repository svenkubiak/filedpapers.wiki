## From 3.2.0 to 3.3.0

Drop-in replacement

## From 3.1.2 to 3.2.0

Drop-in replacement

## From 3.1.0 to 3.1.2

Drop-in replacement

## From 3.0.0 to 3.1.0

Given the new additional docker container, it is mandatory to update the compose.yaml 

## From 2.3.10 to 3.0.0

Given the new additional docker container, it is mandatory to update the compose.yaml 

## From 2.3.9 to 2.3.10

Drop-in replacement

## From 2.3.8 to 2.3.9

Drop-in replacement

## From 2.3.7 to 2.3.8

Drop-in replacement

## From 2.3.6 to 2.3.7

Drop-in replacement

## From 2.3.0 to 2.3.6

Drop-in replacement

## From 2.2.3 to 2.3.0

If you want to use the new logging to file, you need to mount the /logs folder in your compose.yaml file. Create a /logs folder and in your compose.yaml set:

```
volumes:
 - ./logs:/logs
```

## From 2.2.2 to 2.2.3

Drop-in replacement

## From 2.2.1 to 2.2.2

Drop-in replacement

## From 2.2.0 to 2.2.1

Drop-in replacement

## From 2.1.15 to 2.2.0

A new option to store images locally was added (disabled by default). However, a new configuration option needs to be passed.

In your config/config.yaml add:

```
default:
  application:
  ...
    images:
      store: arg{}

```
In your .env file add:

```
# Custom configuration
STORE_IMAGES=false 
```

Set to true if you want to use the new option.

In your compose.yaml set:

```
JAVA_OPTS:
...
-Dapplication.images.store=${STORE_IMAGES}
```

## From 2.1.14 to 2.1.15

Drop-in replacement

## From 2.1.13 to 2.1.14

Drop-in replacement

## From 2.1.12 to 2.1.13

Drop-in replacement

## From 2.1.11 to 2.1.12

Drop-in replacement

## From 2.1.10 to 2.1.11

Drop-in replacement

## From 2.1.9 to 2.1.10

Drop-in replacement

## From 2.1.8 to 2.1.9

Drop-in replacement

## From 2.1.7 to 2.1.8

Drop-in replacement

## From 2.1.6 to 2.1.7

Drop-in replacement

## From 2.1.5 to 2.1.6

Drop-in replacement

## From 2.1.4 to 2.1.5

Drop-in replacement

## From 2.1.3 to 2.1.4

Drop-in replacement

## From 2.1.1 to 2.1.3

Drop-in replacement

## From 2.1.0 to 2.1.1

Drop-in replacement

## From 2.0.1 to 2.1.0

Drop-in replacement

## From 2.0.0 to 2.0.1

Drop-in replacement

## From 1.0.2 to 2.0.0

Given the breaking changes, it was already necessary to release a major version update.

When migration from 1.x you need to add and configure the following attributes to your `.env` file:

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
...
CHALLENGE_TOKEN_SECRET=your-secret
```

Make sure to set a 64 characters random value for the challenge token secret.

You also need to added the following attributes to your `compose.yaml` file:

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

You also need to added the following attributes to your `config/config.yaml` file:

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