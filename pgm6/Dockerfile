
# Build stage
FROM node:20-alpine AS build

# Set working directory
WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy application
COPY . .

# Runtime stage
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy application files
COPY --from=build /app /app

# Expose port
EXPOSE 3000

# Start application
CMD ["node", "index.js"]
