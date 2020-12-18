Below is an example `config.json` file.

> This can also be a `toml` or `yaml` file

```json
{
  "refreshSeconds": 30,
  "hideAppsDefault": true,
  "protectAppsDefault": false,
  "appProviders": {
    "dockerUNIX": [
      {
        "friendlyName": "Local Docker",
        "socketPath": "/var/run/docker.sock",
        "traefiks": [
          {
            "url": "https://traefik.example.com",
            "user": "example",
            "password": "securepassword"
          }
        ]
      }
    ],
    "dockerTCP": [
      {
        "friendlyName": "Remote Docker",
        "socketPath": "tcp://192.168.1.75:2375"
      }
    ]
  }
}
```