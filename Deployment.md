## Apache2

The web application and API are served by a Apache2 instance running on our deployment server. One day, that too will be containerized so our project can be freely transported around.

### Proxies

Our server limits the available ports, so I created a couple of proxies for the client application and API. 

Traffic divierted based on its route using a reverse proxy; `/**/*` to the client, and`/api/**/*` to the API.

```apache
# proxy `/api` to API
ProxyPass /api http://localhost:3001
ProxyPassReverse /api http://localhost:3001

# Proxy `/` to client
ProxyPass / http://localhost:3000/
ProxyPassReverse / http://localhost:3000/
```

## Scripts

The `ainews` user has some helpful scripts in the root. Cloning the repo, staring and stopping the local docker and apache2 instances

## Installed Packages

`Docker`, `Docker compose`, and `GNU Make` should be the minimum, containers will install the rest.

## Environment

Use the `container.env`, 

## Screen

Rather than open multiple SSH sessions, I run our deployment in its own [Screen](https://linuxize.com/post/how-to-use-linux-screen/) so you can still do things while the deployment is live and easily reattach to the session running the services.

- Get active screens with `screen -ls`
- Join the running screen session with `screen -r ainews` -- where `ainews` is the user defined name of the screen
- Or, start a new screen session with `screen -S ainews`
- Exit a screen session with the keyboard shortcut `ctrl+a+d`. Using `exit` or `ctrl+c` will terminate the attached screen and its processes...

## Memory Constraints

Our server has quite low memory, be patient.