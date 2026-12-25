FROM node:22-slim AS builder
WORKDIR /usr/src/app/quartzV4
COPY quartzV4/package.json .
COPY quartzV4/package-lock.json* .
RUN npm ci

FROM node:22-slim
WORKDIR /usr/src/app/quartzV4
COPY --from=builder /usr/src/app/ /usr/src/app/
COPY . /usr/src/app/
CMD ["npm", "run", "quartz", "--", "build", "--serve"]
