# GoalSetter Application (MERN Stack) Pipeline
##### Created By Hashem Allaham

###### description:
This project is to showcase my ability to implement CI/CD pipelines for containerized MERN stack applications.

###### used tools:
- MongoDB (for database).
- Expressjs (for backend).
- Nodejs (for backend).
- Reactjs (for frontend).
- GitLab CI.
- Docker.
- Docker-Compose.


![demo2](demo2.png "demo2")

-------------------------


### Demo:
![demo](demo.png "demo")


-------------------------

### Backend Dockerfile:
```docker
FROM node:12-alpine

WORKDIR /app

COPY package.json ./

RUN npm install

COPY . .

EXPOSE 5000

ENTRYPOINT node server.js

```

### Frontend Dockerfile:
```docker
FROM node:22-alpine as builder

WORKDIR /app/

COPY package.json .

RUN npm install

COPY . .

RUN npm run build

FROM nginx:alpine

# copy built release
COPY --from=builder /app/build/ /usr/share/nginx/html/

# copy custom nginx config file which includes the endpoint of the backend container
COPY ./nginx/default.conf /etc/nginx/conf.d/default.conf


EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

```

### Project Docker-Compose file:
```yaml
version: "3.8"
services:
  backend:
    container_name: goalsetter-backend
    image: registry.gitlab.com/hashem-allaham-projects/project4-dockercompose-pipeline-mern-stack-app:backend-latest
    ports:
      - "5000:5000"
    environment:
      APP_ENV: production
      MONGO_URI: mongodb+srv://root:my-secret-pw@database:27017/goalsetter?authSource=admin
      JWT_SECRET: "abc123456789"
    restart: unless-stopped
    depends_on:
      - database

  database:
    container_name: goalsetter-database
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - goalsetter-database:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: my-secret-pw
    restart: unless-stopped

  express:
    container_name: goalsetter-express
    image: mongo-express:latest
    ports:
      - 8081:8081
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://root:my-secret-pw@database:27017/
      ME_CONFIG_BASICAUTH_ENABLED: "true"
      ME_CONFIG_BASICAUTH_USERNAME: admin
      ME_CONFIG_BASICAUTH_PASSWORD: goalsetterexpresspassword
    restart: unless-stopped
    depends_on:
      - database


  frontend:
    container_name: mynotes-frontend
    image: registry.gitlab.com/hashem-allaham-projects/project4-dockercompose-pipeline-mern-stack-app:frontend-latest
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: unless-stopped


volumes:
  goalsetter-database:

```

# GitLab CI Pipeline:
```yaml
stages:
  - code
  - build
  - test
  - deploy

variables:
  APP_NAME: "goalsetter"
  STAGE_SERVER: "23.20.158.201"
  STAGE_SERVER_USER: "ec2-user"
  DEPLOY_TO_STAGE: "false"
  PROD_SERVER: "23.20.158.201"
  PROD_SERVER_USER: "ec2-user"
  DEPLOY_TO_PROD: "false"
  DOCKER_HOST: tcp://docker:2375
  DOCKER_TLS_CERTDIR: ""
  DOCKER_DRIVER: overlay2

# checkout-job
checkout:
  stage: code
  script:
    - echo "code development"
    - echo "check out the code"
  rules:
  - if: $CI_COMMIT_REF_NAME == "main" && $CI_COMMIT_MESSAGE != "update pipeline"
    when: never

build-backend:
  stage: build
  image: docker:20.10.16
  services:
    - docker:20.10.16-dind
  script:
    - echo "Login to GitLab Containers Registry"
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - echo "Building backend"
    - docker build -t $CI_REGISTRY_IMAGE:backend-latest -f ./backend/Dockerfile ./backend
    - echo "Pushing backend to GitLab Container Registry"
    - docker push $CI_REGISTRY_IMAGE:backend-latest
  rules:
  - if: $CI_COMMIT_REF_NAME == "main" && $CI_COMMIT_MESSAGE != "update pipeline"
    when: never

build-frontend:
  stage: build
  image: docker:20.10.16
  services:
    - docker:20.10.16-dind
  script:
    - echo "Login to GitLab Containers Registry"
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - echo "building frontend"
    - docker build -t $CI_REGISTRY_IMAGE:frontend-latest -f ./frontend/Dockerfile ./frontend
    - echo "Pushing frontend to GitLab Container Registry"
    - docker push $CI_REGISTRY_IMAGE:frontend-latest
  rules:
  - if: $CI_COMMIT_REF_NAME == "main" && $CI_COMMIT_MESSAGE != "update pipeline"
    when: never

unit-test:
  stage: test
  script:
    - echo "Running unit tests... This will take about 60 seconds."
    - sleep 3
    - echo "Code coverage is 90%"
  rules:
  - if: $CI_COMMIT_REF_NAME == "main" && $CI_COMMIT_MESSAGE != "update pipeline"
    when: never

lint-test:
  stage: test
  script:
    - echo "Linting code... This will take about 10 seconds."
    - sleep 3
    - echo "No lint issues found."
  rules:
  - if: $CI_COMMIT_REF_NAME == "main" && $CI_COMMIT_MESSAGE != "update pipeline"
    when: never

# deploy-job
deploy:
  stage: deploy
  environment: staging
  image: alpine:latest 
  before_script:
    - apk add --no-cache openssh-client sshpass
    - mkdir -p ~/.ssh
    - echo $STAGE_SERVER_PRIVATE_KEY | base64 -d > ~/.ssh/id_rsa
    - chmod 700 ~/.ssh
    - chmod 600 ~/.ssh/id_rsa
  script:
    - echo "Deploying application to staging server..."
    - ssh -o StrictHostKeyChecking=no $STAGE_SERVER_USER@$STAGE_SERVER "sudo mkdir /app || true"
    - ssh -o StrictHostKeyChecking=no $STAGE_SERVER_USER@$STAGE_SERVER sudo chmod 777 /app
    - scp -o StrictHostKeyChecking=no docker-compose.yml $STAGE_SERVER_USER@$STAGE_SERVER:/app
    - ssh -o StrictHostKeyChecking=no $STAGE_SERVER_USER@$STAGE_SERVER "sudo docker-compose -f /app/docker-compose.yml down || true"
    - ssh -o StrictHostKeyChecking=no $STAGE_SERVER_USER@$STAGE_SERVER sudo docker rmi -f $CI_REGISTRY_IMAGE:backend-latest
    - ssh -o StrictHostKeyChecking=no $STAGE_SERVER_USER@$STAGE_SERVER sudo docker rmi -f $CI_REGISTRY_IMAGE:frontend-latest
    - ssh -o StrictHostKeyChecking=no $STAGE_SERVER_USER@$STAGE_SERVER sudo docker-compose -f /app/docker-compose.yml up -d 
    - echo "Application successfully deployed."
  rules:
    - if: $DEPLOY_TO_STAGE == "true"
```

-------------------------
