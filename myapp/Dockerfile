FROM oven/bun:canary-alpine AS builder
WORKDIR /app

COPY package.json .
COPY bun.lockb .
COPY . .

RUN bun install
RUN bun build src/index.ts --compile --outfile demo

FROM oven/bun:canary-alpine AS runner
WORKDIR /app

COPY --from=builder /app/demo .

EXPOSE 3000

CMD [ "/app/demo" ]