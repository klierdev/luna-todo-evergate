# Luna Todo

A small responsive personal task list. Tasks persist in browser localStorage.

## Run locally

```sh
python3 -m http.server 8080
```

Open http://localhost:8080.

## Container

The image serves `index.html` from nginx on container port 80.

```sh
docker build -t luna-todo:1.0 .
docker run --rm -p 8080:80 luna-todo:1.0
```

Evergate Web Services deployment plan: image `luna-todo:1.0`, title `Luna Todo`, port `80`, host `luna-todo` (portal sign-in enabled automatically). Run `plan_web_service` before `deploy_web_service`.
