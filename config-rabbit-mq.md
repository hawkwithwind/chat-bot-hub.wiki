first, look at ```docker-compose.yml```

```
  rabbitmq:
    restart: unless-stopped
    image: rabbitmq:3.7-management-alpine
    networks:
      - chatbothub-network
    env_file:
      - ./rabbitmq.env
    ports:
      - '5672:5672'
      - '15672:15672'
```

```rabbitmq.env``` is gitignored, it's contains env for rabbitmq user and password

```
RABBITMQ_DEFAULT_USER=user
RABBITMQ_DEFAULT_PASS=pass
```

put the same thing to config.yml

```
rabbitmq:
  user: user
  password: pass
  host: rabbitmq
  port: 5672
```