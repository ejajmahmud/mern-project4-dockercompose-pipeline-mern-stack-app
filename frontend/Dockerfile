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
