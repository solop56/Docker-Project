# Specify the base Image
FROM node:alpine

# Set a clean working directory
WORKDIR /app

# Install some dependencies
COPY ./package.json ./
RUN npm install
COPY  ./ ./

# Default command
CMD ["npm", "start"]