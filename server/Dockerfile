# server/Dockerfile - builds server inside container (no host node_modules)
FROM node:18-alpine

WORKDIR /usr/src/app

# Install build tools needed by some native modules (bcrypt)
RUN apk add --no-cache python3 make g++ bash

# Only copy package files first to leverage docker cache
COPY package*.json ./

# Install production dependencies inside the image
RUN npm ci --only=production

# Copy project files (won't overwrite node_modules because of .dockerignore)
COPY . .

# Expose port and run
EXPOSE 5000
CMD ["node", "index.js"]
