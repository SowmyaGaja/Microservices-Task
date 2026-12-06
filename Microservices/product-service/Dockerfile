# Use an official lightweight Node.js image
FROM node:20-alpine

# Set the working directory inside the container
WORKDIR /app

# Install application dependencies
COPY package*.json ./
RUN npm install --omit=dev

# Copy the service source code
COPY . .

# Document the port used by this service
EXPOSE 3001

# Start the Node.js application
CMD ["node", "app.js"]
