All notable changes to this project will be documented in this file.

## Version 5.0.0  - 03.08.2026

- If you have used Filedpapers prio to version 5.0.0 you need to update you healthcheck of the metascraper container as follows:

`    healthcheck:`
      `test:`
        `[`
          `"CMD",`
          `"node",`
          `"-e",`
          `"fetch('http://127.0.0.1:3000/health').then(r => { if (!r.ok) process.exit(1) }).catch(() => process.exit(1))"`
       `]`
      `interval: 60s`
      `timeout: 5s`
      `retries: 3`
      `start_period: 10s`