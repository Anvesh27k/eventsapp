# Use AWS public image
FROM public.ecr.aws/docker/library/node:slim

# Copy application Code
COPY . /app/

# Change the working directory
WORKDIR /app

# Install dependencies
RUN npm install

#Start the express app
CMD ["node", "server.js"]