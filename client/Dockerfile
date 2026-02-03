# Build Stage
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Production Stage
FROM node:16
WORKDIR /app

# Copy necessary build artifacts
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/next.config.js ./
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules

# Expose the default Next.js port
EXPOSE 3000

ENV NEXT_PUBLIC_BACKEND_URL=http://backend-service:5000
# Use 0.0.0.0 to allow external connections
CMD ["npm", "run", "start", "--", "-H", "0.0.0.0"]