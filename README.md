# Docker-Day-4
Continuation of all you need to know about docker

# Docker Day 4: Docker Compose

**Author:** Fahma Farah

On Day 3 I ran one container with one long command. Real apps need several containers working together. Today I used **Docker Compose** to run a website and a database with a single command.

## Task 1: Research

### What is Docker Compose?

Docker Compose is a tool that starts a whole app, made of many containers, from one file. Think of it as a **shopping list for containers**: I write the list once, and Docker gets and starts everything on it.

### Why use Compose instead of many `docker run` commands?

With `docker run`, I would type a long command for every container and remember them all. With Compose I write everything down once and start it with one command (`docker compose up`). It is faster, easier to repeat, and I can share the file with others so they get the exact same setup.

### What is a `docker-compose.yml` file?

It is a text file, written in YAML, that describes my app: which containers to run, which images they use, which ports to open, and which settings to give them. It is the recipe for the whole app. (YAML needs **spaces, not tabs**, and the indentation matters.)

### What are Services in Docker Compose?

A service is one part of my app. Each service becomes a container. In my app I have two services: `website` (Apache) and `database` (MySQL).

### What are Environment Variables, and why are they useful?

Environment variables are named settings I hand to a program from the outside, without changing its code. For example, MySQL reads `MYSQL_ROOT_PASSWORD` to know its password. They are useful because I can change settings without rebuilding anything, and the same image can behave differently in different places.

## Task 2: Create a New Workspace

```bash
mkdir Day4 && cd Day4
nano index.html
```

My `index.html` has my name, a welcome heading, a sentence saying the site is running with Docker Compose, and the 🐳 emoji.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Docker Compose Day 4</title>
</head>
<body>
  <h1>🐳 Welcome to my Docker Compose site!</h1>
  <h2>Hi, I'm Fahma</h2>
  <p>This website is running with Docker Compose.</p>
</body>
</html>
```

## Task 3: Create My First Compose File

```yaml
services:
  website:
    image: httpd:2.4
    ports:
      - "8080:80"
    volumes:
      - ./:/usr/local/apache2/htdocs/

  database:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: mydb
```

| Key | What it means |
|---|---|
| `services:` | The list of containers that make up my app |
| `image:` | Which image a container starts from |
| `ports:` | Opens a door from my computer to the container, `HOST:CONTAINER` |
| `volumes:` | A live connection between my folder and the container, like Day 3 (`./` means this folder) |
| `environment:` | Settings passed into the container as environment variables |

In the database service, `MYSQL_ROOT_PASSWORD` sets the root password and `MYSQL_DATABASE` creates a database called `mydb` when the container starts.
<img width="1920" height="1008" alt="Screenshot 2026-12-02 232728" src="https://github.com/user-attachments/assets/7edf2f4a-ae0b-4bb2-bb1f-1e8d42a0714a" />


## Task 4: Start My Application

```bash
docker compose up -d
```

`-d` runs it in the background.

**My predictions before running it:**

| Question | My prediction |
|---|---|
| How many containers? | 2 (one per service) |
| Anything besides containers? | Yes, a private network |
| If the images are missing? | Docker downloads them from Docker Hub |

**What Docker actually did:** it read my file, downloaded the images it did not have, created a private network, created both containers, and started them.

<img width="1920" height="1008" alt="Screenshot 2026-12-02 232728" src="https://github.com/user-attachments/assets/77a17139-0dce-44c7-a84b-71046361093b" />


## Task 5: Verify Everything Works

I opened **http://localhost:8080** and my page appeared.

```bash
docker compose ps
```

- **Are both containers running?** Yes, both show as `Up`.
- **Which ports are used?** The website uses my port 8080 to Apache's port 80. MySQL uses port 3306 inside its container only, so it is not open to my computer.
- **Which service shows my webpage?** The `website` service (Apache).

<img width="1920" height="1008" alt="Screenshot 2026-12-02 232751" src="https://github.com/user-attachments/assets/2a2dae33-4644-4f1d-b13e-5beea598cfd6" />


## Task 6: Explore My Compose Project

```bash
docker compose ps
docker compose images
docker network ls
docker compose config --services
```

| Question | Answer |
|---|---|
| Which containers belong to this project? | The `website` and `database` containers, shown by `docker compose ps` |
| Which images are used? | `httpd:2.4` and `mysql:8`, shown by `docker compose images` |
| Which network was created? | An automatic one, named after my folder (like `day4_default`), shown by `docker network ls` |
| What are my service names? | `website` and `database`, shown by `docker compose config --services` |

<img width="1920" height="1008" alt="Screenshot 2026-12-02 232930" src="https://github.com/user-attachments/assets/be0de88e-ee1b-4602-b13b-a0e33e3a97e8" />


## Task 7: Investigate the Logs

```bash
docker compose logs
docker compose logs website
docker compose logs database
```

| Command | What it shows |
|---|---|
| `docker compose logs` | Logs from all services together |
| `docker compose logs website` | Only the Apache website |
| `docker compose logs database` | Only the MySQL database |

**Which service produced the most output?** The database. MySQL prints a lot while it sets itself up the first time, while Apache stays quiet until someone visits.

<img width="1920" height="1008" alt="Screenshot 2026-12-02 233009" src="https://github.com/user-attachments/assets/a1256f3d-4c09-40cf-92ca-9b6f94efa26f" />


## Task 8: The Hidden Network

- **Does Compose create a network automatically?** Yes. It creates a private network and puts all my services on it.
- **Can containers talk without knowing each other's IP addresses?** Yes. Docker has a built-in "phone book" (DNS) that turns **service names** into addresses.
- **What hostname would my website use for the database?** `database`, the name of the service in my Compose file.

**Why does this make development easier?** IP addresses change every time a container restarts, but a service name never changes. My code can always say `database` and it just works, with no setup and nothing to break.

## Task 9: Leave No Zombies

```bash
docker compose stop
docker compose ps -a
docker compose down
docker ps -a
```

<img width="1920" height="1008" alt="Screenshot 2026-12-02 233120" src="https://github.com/user-attachments/assets/94f7c58f-ba99-4aa5-80c8-1d1004838be7" />


### What is the difference between `docker compose stop` and `docker compose down`?

| Command | What it does |
|---|---|
| `docker compose stop` | **Stops** the containers but keeps them (and the network). I can start them again with `docker compose start` |
| `docker compose down` | **Stops and removes** the containers and the network. `up` creates them fresh next time |

My project files stayed safe on my computer, because they live outside the containers.

## Reflection

### What surprised me most about Docker Compose?

One short command started two containers, a network, and everything I needed. The two containers can find each other just by using their service names.

## Command Cheat Sheet

| Command | What it does |
|---|---|
| `docker compose up -d` | Create and start everything in the background |
| `docker compose ps` | List the project's containers |
| `docker compose images` | List the images used |
| `docker compose logs SERVICE` | Show logs (all services if no name is given) |
| `docker compose stop` | Stop the containers, keep them |
| `docker compose start` | Start stopped containers again |
| `docker compose down` | Stop and remove containers and the network |

## Summary

Docker Compose describes a whole app in one file, `docker-compose.yml`, and starts it with `docker compose up`. Each container is a **service**. My file has a `website` service (Apache, port 8080, my folder mounted as a volume) and a `database` service (MySQL 8, with environment variables for the password and database name). Compose automatically created a private network, so the website can reach the database using the hostname `database` instead of an IP address. I checked my app with `docker compose ps`, `images` and `logs`. `docker compose stop` only stops the containers, while `docker compose down` stops and removes them along with the network.
